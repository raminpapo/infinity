# Keywords Index: http.h

**Source:** `third_party/minio-cpp/include/miniocpp/http.h`
**Total Keywords:** 167

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_h_docs.md)

### `body`

```
  utils::Multimap headers;
  std::string_view body;
  DataFunction datafunc = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `bool`

```
struct Url {
  bool https = false;
  std::string host;
```

[↑ Back to docs](http_h_docs.md)

### `buffer`

```
  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
            ...
```

[↑ Back to docs](http_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](http_h_docs.md)

### `cert_file`

```
  bool ignore_cert_check = false;
  std::string ssl_cert_file;
  std::string key_file;
```

[↑ Back to docs](http_h_docs.md)

### `char`

```
//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;

```

[↑ Back to docs](http_h_docs.md)

### `class`

```

enum class Method { kGet, kHead, kPost, kPut, kDelete };

```

[↑ Back to docs](http_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `components`

```
/**
 * Url represents HTTP URL and it's components.
 */
```

[↑ Back to docs](http_h_docs.md)

### `const`

```
//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;

```

[↑ Back to docs](http_h_docs.md)

### `continue100_`

```
  std::string response_;
  bool continue100_ = false;
  bool status_code_read_ = false;
```

[↑ Back to docs](http_h_docs.md)

### `converts`

```

//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;
```

[↑ Back to docs](http_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_h_docs.md)

### `curlpp`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_h_docs.md)


## D

### `DataFunction`

```

struct DataFunctionArgs;

```

[↑ Back to docs](http_h_docs.md)

### `DataFunctionArgs`

```

struct DataFunctionArgs;

```

[↑ Back to docs](http_h_docs.md)

### `datachunk`

```
  Response* response = nullptr;
  std::string datachunk;
  void* userdata = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `datafunc`

```
  std::string_view body;
  DataFunction datafunc = nullptr;
  void* userdata = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `debug`

```
  void* progress_userdata = nullptr;
  bool debug = false;
  bool ignore_cert_check = false;
```

[↑ Back to docs](http_h_docs.md)

### `default`

```

  Url() = default;
  explicit Url(bool https, std::string host, unsigned int port,
```

[↑ Back to docs](http_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_HTTP_H_INCLUDED
#define MINIO_CPP_HTTP_H_INCLUDED

```

[↑ Back to docs](http_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_h_docs.md)

### `double`

```
struct ProgressFunctionArgs {
  double download_total_bytes = 0.0;
  double downloaded_bytes = 0.0;
```

[↑ Back to docs](http_h_docs.md)

### `download_speed`

```
  double uploaded_bytes = 0.0;
  double download_speed = 0.0;
  double upload_speed = 0.0;
```

[↑ Back to docs](http_h_docs.md)

### `download_total_bytes`

```
struct ProgressFunctionArgs {
  double download_total_bytes = 0.0;
  double downloaded_bytes = 0.0;
```

[↑ Back to docs](http_h_docs.md)

### `downloaded_bytes`

```
  double download_total_bytes = 0.0;
  double downloaded_bytes = 0.0;
  double upload_total_bytes = 0.0;
```

[↑ Back to docs](http_h_docs.md)


## E

### `Easy`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_h_docs.md)

### `Error`

```

  error::Error Error() const;

```

[↑ Back to docs](http_h_docs.md)

### `Execute`

```

  Response Execute();

```

[↑ Back to docs](http_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `empty`

```

  explicit operator bool() const { return !host.empty(); }

```

[↑ Back to docs](http_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_HTTP_H_INCLUDED

```

[↑ Back to docs](http_h_docs.md)

### `enum`

```

enum class Method { kGet, kHead, kPost, kPut, kDelete };

```

[↑ Back to docs](http_h_docs.md)

### `error`

```

#include "error.h"
#include "utils.h"
```

[↑ Back to docs](http_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `exception`

```
#include <curlpp/Multi.hpp>
#include <exception>
#include <functional>
```

[↑ Back to docs](http_h_docs.md)

### `execute`

```
 private:
  Response execute();
};  // struct Request
```

[↑ Back to docs](http_h_docs.md)

### `explicit`

```
  Url() = default;
  explicit Url(bool https, std::string host, unsigned int port,
               std::string path, std::string query_string)
```

[↑ Back to docs](http_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)


## F

### `false`

```
struct Url {
  bool https = false;
  std::string host;
```

[↑ Back to docs](http_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `function`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](http_h_docs.md)

### `functional`

```
#include <exception>
#include <functional>
#include <iostream>
```

[↑ Back to docs](http_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)


## H

### `HTTP`

```

#ifndef MINIO_CPP_HTTP_H_INCLUDED
#define MINIO_CPP_HTTP_H_INCLUDED
```

[↑ Back to docs](http_h_docs.md)

### `HostHeaderValue`

```
  std::string String() const;
  std::string HostHeaderValue() const;
  static Url Parse(std::string value);
```

[↑ Back to docs](http_h_docs.md)

### `handle`

```
struct DataFunctionArgs {
  curlpp::Easy* handle = nullptr;
  Response* response = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `headers`

```
  http::Url url;
  utils::Multimap headers;
  std::string_view body;
```

[↑ Back to docs](http_h_docs.md)

### `headers_read_`

```
  bool status_code_read_ = false;
  bool headers_read_ = false;

```

[↑ Back to docs](http_h_docs.md)

### `host`

```
  bool https = false;
  std::string host;
  unsigned int port = 0;
```

[↑ Back to docs](http_h_docs.md)

### `hpp`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)

### `https`

```
struct Url {
  bool https = false;
  std::string host;
```

[↑ Back to docs](http_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](http_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](http_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_HTTP_H_INCLUDED
#define MINIO_CPP_HTTP_H_INCLUDED
```

[↑ Back to docs](http_h_docs.md)

### `ignore_cert_check`

```
  bool debug = false;
  bool ignore_cert_check = false;
  std::string ssl_cert_file;
```

[↑ Back to docs](http_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `include`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_h_docs.md)

### `int`

```
  std::string host;
  unsigned int port = 0;
  std::string path;
```

[↑ Back to docs](http_h_docs.md)

### `iostream`

```
#include <functional>
#include <iostream>
#include <string>
```

[↑ Back to docs](http_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `key_file`

```
  std::string ssl_cert_file;
  std::string key_file;
  std::string cert_file;
```

[↑ Back to docs](http_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `length`

```
                          curlpp::Easy* const request, const char* const buffer,
                          size_t size, size_t length);

```

[↑ Back to docs](http_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](http_h_docs.md)


## M

### `MINIO_CPP_HTTP_H_INCLUDED`

```

#ifndef MINIO_CPP_HTTP_H_INCLUDED
#define MINIO_CPP_HTTP_H_INCLUDED
```

[↑ Back to docs](http_h_docs.md)

### `Method`

```

enum class Method { kGet, kHead, kPost, kPut, kDelete };

```

[↑ Back to docs](http_h_docs.md)

### `MethodToString`

```

//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;
```

[↑ Back to docs](http_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `Multi`

```
#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
#include <exception>
```

[↑ Back to docs](http_h_docs.md)

### `Multimap`

```
  http::Url url;
  utils::Multimap headers;
  std::string_view body;
```

[↑ Back to docs](http_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `method`

```
//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;

```

[↑ Back to docs](http_h_docs.md)

### `minio`

```

namespace minio::http {

```

[↑ Back to docs](http_h_docs.md)

### `move`

```
      : https(https),
        host(std::move(host)),
        port(port),
```

[↑ Back to docs](http_h_docs.md)


## N

### `namespace`

```

namespace minio::http {

```

[↑ Back to docs](http_h_docs.md)

### `noexcept`

```
//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;

```

[↑ Back to docs](http_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `nullptr`

```
struct DataFunctionArgs {
  curlpp::Easy* handle = nullptr;
  Response* response = nullptr;
```

[↑ Back to docs](http_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_h_docs.md)

### `operator`

```

  explicit operator bool() const { return !host.empty(); }

```

[↑ Back to docs](http_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)


## P

### `Parse`

```
  std::string HostHeaderValue() const;
  static Url Parse(std::string value);
};  // struct Url
```

[↑ Back to docs](http_h_docs.md)

### `ProgressFunction`

```

struct ProgressFunctionArgs;

```

[↑ Back to docs](http_h_docs.md)

### `ProgressFunctionArgs`

```

struct ProgressFunctionArgs;

```

[↑ Back to docs](http_h_docs.md)

### `path`

```
  unsigned int port = 0;
  std::string path;
  std::string query_string;
```

[↑ Back to docs](http_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)

### `port`

```
  std::string host;
  unsigned int port = 0;
  std::string path;
```

[↑ Back to docs](http_h_docs.md)

### `private`

```

 private:
  Response execute();
```

[↑ Back to docs](http_h_docs.md)

### `progress_userdata`

```
  ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
  bool debug = false;
```

[↑ Back to docs](http_h_docs.md)

### `progressfunc`

```
  void* userdata = nullptr;
  ProgressFunction progressfunc = nullptr;
  void* progress_userdata = nullptr;
```

[↑ Back to docs](http_h_docs.md)


## Q

### `query_string`

```
  std::string path;
  std::string query_string;

```

[↑ Back to docs](http_h_docs.md)


## R

### `ReadHeaders`

```
  error::Error ReadStatusCode();
  error::Error ReadHeaders();
};  // struct Response
```

[↑ Back to docs](http_h_docs.md)

### `ReadStatusCode`

```

  error::Error ReadStatusCode();
  error::Error ReadHeaders();
```

[↑ Back to docs](http_h_docs.md)

### `Request`

```

struct Request {
  Method method;
```

[↑ Back to docs](http_h_docs.md)

### `Response`

```

struct Response;

```

[↑ Back to docs](http_h_docs.md)

### `ResponseCallback`

```

  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
```

[↑ Back to docs](http_h_docs.md)

### `represents`

```
/**
 * Url represents HTTP URL and it's components.
 */
```

[↑ Back to docs](http_h_docs.md)

### `request`

```

  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
```

[↑ Back to docs](http_h_docs.md)

### `requests`

```

  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
```

[↑ Back to docs](http_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `response`

```
  curlpp::Easy* handle = nullptr;
  Response* response = nullptr;
  std::string datachunk;
```

[↑ Back to docs](http_h_docs.md)

### `response_`

```
 private:
  std::string response_;
  bool continue100_ = false;
```

[↑ Back to docs](http_h_docs.md)

### `return`

```

  explicit operator bool() const { return !host.empty(); }

```

[↑ Back to docs](http_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](http_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `String`

```

//! MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept;
```

[↑ Back to docs](http_h_docs.md)

### `size`

```

  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
```

[↑ Back to docs](http_h_docs.md)

### `size_t`

```

  size_t ResponseCallback(curlpp::Multi* const requests,
                          curlpp::Easy* const request, const char* const buffer,
```

[↑ Back to docs](http_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_h_docs.md)

### `ssl_cert_file`

```
  bool ignore_cert_check = false;
  std::string ssl_cert_file;
  std::string key_file;
```

[↑ Back to docs](http_h_docs.md)

### `static`

```
  std::string HostHeaderValue() const;
  static Url Parse(std::string value);
};  // struct Url
```

[↑ Back to docs](http_h_docs.md)

### `static_cast`

```
    if (method < Method::kGet || method > Method::kDelete) return false;
    return static_cast<bool>(url);
  }
```

[↑ Back to docs](http_h_docs.md)

### `status_code`

```
  void* userdata = nullptr;
  int status_code = 0;
  utils::Multimap headers;
```

[↑ Back to docs](http_h_docs.md)

### `status_code_read_`

```
  bool continue100_ = false;
  bool status_code_read_ = false;
  bool headers_read_ = false;
```

[↑ Back to docs](http_h_docs.md)

### `std`

```
  bool https = false;
  std::string host;
  unsigned int port = 0;
```

[↑ Back to docs](http_h_docs.md)

### `string`

```
#include <iostream>
#include <string>
#include <type_traits>
```

[↑ Back to docs](http_h_docs.md)

### `string_view`

```
  utils::Multimap headers;
  std::string_view body;
  DataFunction datafunc = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `struct`

```
 */
struct Url {
  bool https = false;
```

[↑ Back to docs](http_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `to`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](http_h_docs.md)


## U

### `URL`

```
/**
 * Url represents HTTP URL and it's components.
 */
```

[↑ Back to docs](http_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `Url`

```
/**
 * Url represents HTTP URL and it's components.
 */
```

[↑ Back to docs](http_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `unsigned`

```
  std::string host;
  unsigned int port = 0;
  std::string path;
```

[↑ Back to docs](http_h_docs.md)

### `upload_speed`

```
  double download_speed = 0.0;
  double upload_speed = 0.0;
  void* userdata = nullptr;
```

[↑ Back to docs](http_h_docs.md)

### `upload_total_bytes`

```
  double downloaded_bytes = 0.0;
  double upload_total_bytes = 0.0;
  double uploaded_bytes = 0.0;
```

[↑ Back to docs](http_h_docs.md)

### `uploaded_bytes`

```
  double upload_total_bytes = 0.0;
  double uploaded_bytes = 0.0;
  double download_speed = 0.0;
```

[↑ Back to docs](http_h_docs.md)

### `url`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `userdata`

```
  std::string datachunk;
  void* userdata = nullptr;

```

[↑ Back to docs](http_h_docs.md)

### `using`

```

using DataFunction = std::function<bool(DataFunctionArgs)>;

```

[↑ Back to docs](http_h_docs.md)

### `utils`

```
#include "error.h"
#include "utils.h"

```

[↑ Back to docs](http_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_h_docs.md)

### `value`

```
  std::string HostHeaderValue() const;
  static Url Parse(std::string value);
};  // struct Url
```

[↑ Back to docs](http_h_docs.md)

### `void`

```
  std::string datachunk;
  void* userdata = nullptr;

```

[↑ Back to docs](http_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
