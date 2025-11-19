# Keywords Index: http.cc

**Source:** `third_party/minio-cpp/src/http.cc`
**Total Keywords:** 338

---


## A

### `ABORT`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `AF_INET6`

```
#include <WinSock2.h>
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
```

[↑ Back to docs](http_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `Add`

```
    if (pos != std::string::npos) {
      headers.Add(line.substr(0, pos), line.substr(pos + 2));
      return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `After`

```
    if (!line.empty()) {
      // After '100 Continue', next line must be empty new line.
      return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `add`

```
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
#include <ws2tcpip.h>
```

[↑ Back to docs](http_cc_docs.md)

### `add_header`

```

  auto add_header = [&headers = headers](std::string line) -> error::Error {
    size_t pos = line.find(": ");
```

[↑ Back to docs](http_cc_docs.md)

### `after`

```
    if (pos == std::string::npos) {
      // Not yet received the first line after '100 Continue'.
      return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)

### `append`

```
  if (!status_code_read_ || !headers_read_) {
    response_.append(buffer, length);
  }
```

[↑ Back to docs](http_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `args`

```
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
      DataFunctionArgs args(request, this, std::string(this->response_),
  ...
```

[↑ Back to docs](http_cc_docs.md)

### `around`

```

    /* set a suitable timeout to play around with */
    timeout.tv_sec = 1;
```

[↑ Back to docs](http_cc_docs.md)

### `arpa`

```
#else
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](http_cc_docs.md)

### `auto`

```

  auto add_header = [&headers = headers](std::string line) -> error::Error {
    size_t pos = line.find(": ");
```

[↑ Back to docs](http_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_cc_docs.md)

### `back`

```
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
    if (host.front() != '[' || host.back() != ']') {
      std::stringstream ss(host...
```

[↑ Back to docs](http_cc_docs.md)

### `bind`

```
  request.setOpt(new curlpp::options::WriteFunction(
      std::bind(&Response::ResponseCallback, &response, &requests, &request, _1,
                ...
```

[↑ Back to docs](http_cc_docs.md)

### `body`

```
    } else {
      body = response_;
    }
```

[↑ Back to docs](http_cc_docs.md)

### `body_stream`

```
  utils::CharBuffer charbuf((char*)body.data(), body.size());
  std::istream body_stream(&charbuf);

```

[↑ Back to docs](http_cc_docs.md)

### `bool`

```

  bool https = (scheme.empty() || scheme == "https");

```

[↑ Back to docs](http_cc_docs.md)

### `break`

```
    case Method::kGet:
      break;
    case Method::kHead:
```

[↑ Back to docs](http_cc_docs.md)

### `buffer`

```
                                  curlpp::Easy* const request,
                                  const char* const buffer, size_t size,
              ...
```

[↑ Back to docs](http_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `CURL_PROGRESSFUNC_CONTINUE`

```
    if (progressfunc(args)) {
      return CURL_PROGRESSFUNC_CONTINUE;
    }
```

[↑ Back to docs](http_cc_docs.md)

### `CaInfo`

```
      request.setOpt(new curlpp::Options::SslVerifyPeer(true));
      request.setOpt(new curlpp::Options::CaInfo(ssl_cert_file));
    }
```

[↑ Back to docs](http_cc_docs.md)

### `CharBuffer`

```

  utils::CharBuffer charbuf((char*)body.data(), body.size());
  std::istream body_stream(&charbuf);
```

[↑ Back to docs](http_cc_docs.md)

### `Cleanup`

```
Response Request::execute() {
  curlpp::Cleanup cleaner;
  curlpp::Easy request;
```

[↑ Back to docs](http_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `Code`

```

error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `Contains`

```
    case Method::kPost:
      if (!headers.Contains("Content-Length")) {
        headers.Add("Content-Length", std::to_string(body.size()));
```

[↑ Back to docs](http_cc_docs.md)

### `Content`

```
    case Method::kPost:
      if (!headers.Contains("Content-Length")) {
        headers.Add("Content-Length", std::to_string(body.size()));
```

[↑ Back to docs](http_cc_docs.md)

### `Continue`

```
    if (!line.empty()) {
      // After '100 Continue', next line must be empty new line.
      return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](http_cc_docs.md)

### `CustomRequest`

```
  // Request settings.
  request.setOpt(new curlpp::options::CustomRequest{MethodToString(method)});
  std::string urlstring = url.String();
```

[↑ Back to docs](http_cc_docs.md)

### `c_str`

```
  struct sockaddr_in6 dst;
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
    if (host.front() != '[' || host.back() != ']') {
```

[↑ Back to docs](http_cc_docs.md)

### `cancel`

```

  // If error occurred previously, just cancel the request.
  if (!error.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `case`

```
  switch (method) {
    case Method::kGet:
      return "GET";
```

[↑ Back to docs](http_cc_docs.md)

### `catch`

```
          host = host.substr(0, host.rfind(":" + portstr));
        } catch (const std::invalid_argument&) {
          port = 0;
```

[↑ Back to docs](http_cc_docs.md)

### `cerr`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `cert_file`

```
  this->url = url;
  std::string ssl_cert_file;
  if (url.https && utils::GetEnv(ssl_cert_file, "SSL_CERT_FILE")) {
```

[↑ Back to docs](http_cc_docs.md)

### `char`

```
// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
  switch (method) {
```

[↑ Back to docs](http_cc_docs.md)

### `charbuf`

```

  utils::CharBuffer charbuf((char*)body.data(), body.size());
  std::istream body_stream(&charbuf);
```

[↑ Back to docs](http_cc_docs.md)

### `cleaner`

```
Response Request::execute() {
  curlpp::Cleanup cleaner;
  curlpp::Easy request;
```

[↑ Back to docs](http_cc_docs.md)

### `code`

```

  // Read status code.
  pos = line.find(" ");
```

[↑ Back to docs](http_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `const`

```
// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
  switch (method) {
```

[↑ Back to docs](http_cc_docs.md)

### `contain`

```
  if (pos == std::string::npos) {
    // The line must contain second token.
    return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `continue`

```

  if (continue100_) {
    if (!line.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `continue100_`

```

  if (continue100_) {
    if (!line.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `converts`

```

// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
```

[↑ Back to docs](http_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_cc_docs.md)

### `curl`

```

#include <curl/curl.h>

```

[↑ Back to docs](http_cc_docs.md)

### `curl_timeo`

```

    long curl_timeo = -1;

```

[↑ Back to docs](http_cc_docs.md)

### `curlpp`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Exception.hpp>
```

[↑ Back to docs](http_cc_docs.md)


## D

### `DELETE`

```
    case Method::kDelete:
      return "DELETE";
    default: {
```

[↑ Back to docs](http_cc_docs.md)

### `DataFunctionArgs`

```
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
      DataFunctionArgs args(request, this, std::string(this->response_),
  ...
```

[↑ Back to docs](http_cc_docs.md)

### `Disable`

```
  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
  request.setO...
```

[↑ Back to docs](http_cc_docs.md)

### `data`

```

    // If data function is set and the request is successful, send data.
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
```

[↑ Back to docs](http_cc_docs.md)

### `datafunc`

```
    // If data function is set and the request is successful, send data.
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
  ...
```

[↑ Back to docs](http_cc_docs.md)

### `debug`

```
  request.setOpt(new curlpp::Options::Url(urlstring));
  if (debug) request.setOpt(new curlpp::Options::Verbose(true));
  if (ignore_cert_check) {
```

[↑ Back to docs](http_cc_docs.md)

### `default`

```
      return "DELETE";
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
```

[↑ Back to docs](http_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](http_cc_docs.md)

### `dlnow`

```
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal, double ulnow) ->...
```

[↑ Back to docs](http_cc_docs.md)

### `dltotal`

```
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal, double ulnow) ->...
```

[↑ Back to docs](http_cc_docs.md)

### `double`

```
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal, double ulnow) ->...
```

[↑ Back to docs](http_cc_docs.md)

### `download_speed`

```
    curlpp::infos::SpeedUpload::get(request, args.upload_speed);
    curlpp::infos::SpeedDownload::get(request, args.download_speed);
    progressfunc...
```

[↑ Back to docs](http_cc_docs.md)

### `download_total_bytes`

```
    ProgressFunctionArgs args;
    args.download_total_bytes = dltotal;
    args.downloaded_bytes = dlnow;
```

[↑ Back to docs](http_cc_docs.md)

### `downloaded_bytes`

```
    args.download_total_bytes = dltotal;
    args.downloaded_bytes = dlnow;
    args.upload_total_bytes = ultotal;
```

[↑ Back to docs](http_cc_docs.md)

### `dst`

```
  unsigned int port = 0;
  struct sockaddr_in6 dst;
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
```

[↑ Back to docs](http_cc_docs.md)


## E

### `Easy`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Exception.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `Error`

```

error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `Exception`

```
#include <curlpp/Easy.hpp>
#include <curlpp/Exception.hpp>
#include <curlpp/Infos.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `Execute`

```

  // Execute.
  while (!requests.perform(&left)) {
```

[↑ Back to docs](http_cc_docs.md)

### `Expect`

```
  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
  request.setO...
```

[↑ Back to docs](http_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `else`

```
#include <ws2tcpip.h>
#else
#include <arpa/inet.h>
```

[↑ Back to docs](http_cc_docs.md)

### `empty`

```
std::string Url::String() const {
  if (host.empty()) return {};

```

[↑ Back to docs](http_cc_docs.md)

### `endif`

```
#include <arpa/inet.h>
#endif

```

[↑ Back to docs](http_cc_docs.md)

### `endl`

```
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
      std::terminate();
```

[↑ Back to docs](http_cc_docs.md)

### `enum`

```

// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
```

[↑ Back to docs](http_cc_docs.md)

### `erase`

```
    scheme = value.substr(0, pos);
    value.erase(0, pos + 3);
  }
```

[↑ Back to docs](http_cc_docs.md)

### `err`

```

#include "miniocpp/error.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](http_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](http_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `exception`

```
#include <curlpp/cURLpp.hpp>
#include <exception>
#include <functional>
```

[↑ Back to docs](http_cc_docs.md)

### `execute`

```

Response Request::execute() {
  curlpp::Cleanup cleaner;
```

[↑ Back to docs](http_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)


## F

### `FD_ZERO`

```

    FD_ZERO(&fdread);
    FD_ZERO(&fdwrite);
```

[↑ Back to docs](http_cc_docs.md)

### `First`

```
  if (pos == std::string::npos) {
    // First token must be HTTP/1.x
    return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `failed`

```
  if (status_code && (status_code < 200 || status_code > 299)) {
    return error::Error("failed with HTTP status code " +
                        std...
```

[↑ Back to docs](http_cc_docs.md)

### `false`

```

    continue100_ = false;

```

[↑ Back to docs](http_cc_docs.md)

### `fd_set`

```
    struct timeval timeout;
    fd_set fdread{};
    fd_set fdwrite{};
```

[↑ Back to docs](http_cc_docs.md)

### `fdexcep`

```
    fd_set fdwrite{};
    fd_set fdexcep{};
    int maxfd = 0;
```

[↑ Back to docs](http_cc_docs.md)

### `fdread`

```
    struct timeval timeout;
    fd_set fdread{};
    fd_set fdwrite{};
```

[↑ Back to docs](http_cc_docs.md)

### `fdset`

```

    requests.fdset(&fdread, &fdwrite, &fdexcep, &maxfd);

```

[↑ Back to docs](http_cc_docs.md)

### `fdwrite`

```
    fd_set fdread{};
    fd_set fdwrite{};
    fd_set fdexcep{};
```

[↑ Back to docs](http_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `find`

```
  std::string scheme;
  size_t pos = value.find("://");
  if (pos != std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `first`

```
  if (pos == std::string::npos) {
    // Not yet received the first line.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `from`

```
  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
  request.setO...
```

[↑ Back to docs](http_cc_docs.md)

### `front`

```
  if (!path.empty()) {
    if (path.front() != '/') url += '/';
    url += path;
```

[↑ Back to docs](http_cc_docs.md)

### `function`

```
#include <exception>
#include <functional>
#include <iosfwd>
```

[↑ Back to docs](http_cc_docs.md)

### `functional`

```
#include <exception>
#include <functional>
#include <iosfwd>
```

[↑ Back to docs](http_cc_docs.md)


## G

### `GET`

```
    case Method::kGet:
      return "GET";
    case Method::kHead:
```

[↑ Back to docs](http_cc_docs.md)

### `GetEnv`

```
  std::string ssl_cert_file;
  if (url.https && utils::GetEnv(ssl_cert_file, "SSL_CERT_FILE")) {
    this->ssl_cert_file = ssl_cert_file;
```

[↑ Back to docs](http_cc_docs.md)

### `get`

```
      std::string portstr;
      while (std::getline(ss, portstr, ':')) {
      }
```

[↑ Back to docs](http_cc_docs.md)

### `getline`

```
      std::string portstr;
      while (std::getline(ss, portstr, ':')) {
      }
```

[↑ Back to docs](http_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)


## H

### `HEAD`

```
    case Method::kHead:
      return "HEAD";
    case Method::kPost:
```

[↑ Back to docs](http_cc_docs.md)

### `HTTP`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `Header`

```

std::string Url::HostHeaderValue() const {
  if (!port) {
```

[↑ Back to docs](http_cc_docs.md)

### `HostHeaderValue`

```

std::string Url::HostHeaderValue() const {
  if (!port) {
```

[↑ Back to docs](http_cc_docs.md)

### `HttpHeader`

```

  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
```

[↑ Back to docs](http_cc_docs.md)

### `happen`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `header`

```
  if (pos == std::string::npos) {
    // Not yet received the headers.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `headerlist`

```

  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
```

[↑ Back to docs](http_cc_docs.md)

### `headers`

```
  if (pos == std::string::npos) {
    // Not yet received the headers.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `headers_read_`

```

  headers_read_ = true;

```

[↑ Back to docs](http_cc_docs.md)

### `host`

```
std::string Url::String() const {
  if (host.empty()) return {};

```

[↑ Back to docs](http_cc_docs.md)

### `hpp`

```

#include <curlpp/Easy.hpp>
#include <curlpp/Exception.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)

### `https`

```

  std::string url = (https ? "https://" : "http://") + host;
  if (port) url += ":" + std::to_string(port);
```

[↑ Back to docs](http_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](http_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](http_cc_docs.md)

### `InfileSize`

```
      request.setOpt(
          new curlpp::Options::InfileSize(static_cast<long>(body.size())));
      request.setOpt(new curlpp::Options::Upload(tru...
```

[↑ Back to docs](http_cc_docs.md)

### `Infos`

```
#include <curlpp/Exception.hpp>
#include <curlpp/Infos.hpp>
#include <curlpp/Multi.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `ifdef`

```

#ifdef _WIN32
#include <WinSock2.h>
```

[↑ Back to docs](http_cc_docs.md)

### `ignore_cert_check`

```
  if (debug) request.setOpt(new curlpp::Options::Verbose(true));
  if (ignore_cert_check) {
    request.setOpt(new curlpp::Options::SslVerifyPeer(fals...
```

[↑ Back to docs](http_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `include`

```

#include "miniocpp/http.h"

```

[↑ Back to docs](http_cc_docs.md)

### `inet`

```
#else
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](http_cc_docs.md)

### `inet_pton`

```
  struct sockaddr_in6 dst;
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
    if (host.front() != '[' || host.back() != ']') {
```

[↑ Back to docs](http_cc_docs.md)

### `infos`

```
    args.userdata = progress_userdata;
    curlpp::infos::SpeedUpload::get(request, args.upload_speed);
    curlpp::infos::SpeedDownload::get(request,...
```

[↑ Back to docs](http_cc_docs.md)

### `int`

```

  unsigned int port = 0;
  struct sockaddr_in6 dst;
```

[↑ Back to docs](http_cc_docs.md)

### `invalid`

```
          host = host.substr(0, host.rfind(":" + portstr));
        } catch (const std::invalid_argument&) {
          port = 0;
```

[↑ Back to docs](http_cc_docs.md)

### `invalid_argument`

```
          host = host.substr(0, host.rfind(":" + portstr));
        } catch (const std::invalid_argument&) {
          port = 0;
```

[↑ Back to docs](http_cc_docs.md)

### `iosfwd`

```
#include <functional>
#include <iosfwd>
#include <iostream>
```

[↑ Back to docs](http_cc_docs.md)

### `iostream`

```
#include <iosfwd>
#include <iostream>
#include <list>
```

[↑ Back to docs](http_cc_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `istream`

```
  utils::CharBuffer charbuf((char*)body.data(), body.size());
  std::istream body_stream(&charbuf);

```

[↑ Back to docs](http_cc_docs.md)


## J

### `just`

```

  // If error occurred previously, just cancel the request.
  if (!error.empty()) {
```

[↑ Back to docs](http_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `key_file`

```
    }
    if (!key_file.empty()) {
      request.setOpt(new curlpp::Options::SslKey(key_file));
```

[↑ Back to docs](http_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)

### `Length`

```
    case Method::kPost:
      if (!headers.Contains("Content-Length")) {
        headers.Add("Content-Length", std::to_string(body.size()));
```

[↑ Back to docs](http_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `LogicError`

```
    return execute();
  } catch (curlpp::LogicError& e) {
    Response response;
```

[↑ Back to docs](http_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `left`

```

  int left = 0;
  requests.add(&request);
```

[↑ Back to docs](http_cc_docs.md)

### `length`

```
                                  const char* const buffer, size_t size,
                                  size_t length) {
  size_t realsize = size *...
```

[↑ Back to docs](http_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](http_cc_docs.md)

### `line`

```
      std::string portstr;
      while (std::getline(ss, portstr, ':')) {
      }
```

[↑ Back to docs](http_cc_docs.md)

### `lines`

```

  std::string lines = response_.substr(0, pos);
  response_.erase(0, pos + 4);
```

[↑ Back to docs](http_cc_docs.md)

### `list`

```
#include <iostream>
#include <list>
#include <ostream>
```

[↑ Back to docs](http_cc_docs.md)

### `long`

```
      request.setOpt(
          new curlpp::Options::InfileSize(static_cast<long>(body.size())));
      request.setOpt(new curlpp::Options::Upload(tru...
```

[↑ Back to docs](http_cc_docs.md)


## M

### `Method`

```

// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
```

[↑ Back to docs](http_cc_docs.md)

### `MethodToString`

```

// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
```

[↑ Back to docs](http_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `Multi`

```
#include <curlpp/Infos.hpp>
#include <curlpp/Multi.hpp>
#include <curlpp/Options.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `maxfd`

```
    fd_set fdexcep{};
    int maxfd = 0;

```

[↑ Back to docs](http_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `method`

```
// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
  switch (method) {
```

[↑ Back to docs](http_cc_docs.md)

### `minio`

```

#include "miniocpp/http.h"

```

[↑ Back to docs](http_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/http.h"

```

[↑ Back to docs](http_cc_docs.md)

### `move`

```

  return Url(https, std::move(host), port, std::move(path),
             std::move(query_string));
```

[↑ Back to docs](http_cc_docs.md)

### `must`

```
    if (!line.empty()) {
      // After '100 Continue', next line must be empty new line.
      return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)


## N

### `NOTE`

```
#include <WinSock2.h>
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
```

[↑ Back to docs](http_cc_docs.md)

### `NULL`

```
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
      select(0, NULL, NULL, NULL, &wait);
#endif
```

[↑ Back to docs](http_cc_docs.md)

### `NoBody`

```
    case Method::kHead:
      request.setOpt(new curlpp::options::NoBody(true));
      break;
```

[↑ Back to docs](http_cc_docs.md)

### `NoProgress`

```
  if (progressfunc != nullptr) {
    request.setOpt(new curlpp::options::NoProgress(false));
    request.setOpt(new curlpp::options::ProgressFunction(...
```

[↑ Back to docs](http_cc_docs.md)

### `Not`

```
  if (pos == std::string::npos) {
    // Not yet received the first line.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `namespace`

```

namespace minio::http {

```

[↑ Back to docs](http_cc_docs.md)

### `needed`

```
#include <WinSock2.h>
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
```

[↑ Back to docs](http_cc_docs.md)

### `new`

```
    if (!line.empty()) {
      // After '100 Continue', next line must be empty new line.
      return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `next`

```
    if (!line.empty()) {
      // After '100 Continue', next line must be empty new line.
      return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `noexcept`

```
// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
  switch (method) {
```

[↑ Back to docs](http_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `npos`

```
  size_t pos = value.find("://");
  if (pos != std::string::npos) {
    scheme = value.substr(0, pos);
```

[↑ Back to docs](http_cc_docs.md)

### `nullptr`

```
  }
  return nullptr;
}
```

[↑ Back to docs](http_cc_docs.md)

### `number`

```
  if (st == std::string::npos) {
    // Code must be a number.
    return error::Error("invalid HTTP response code " + code);
```

[↑ Back to docs](http_cc_docs.md)


## O

### `Options`

```
#include <curlpp/Multi.hpp>
#include <curlpp/Options.hpp>
#include <curlpp/cURLpp.hpp>
```

[↑ Back to docs](http_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_cc_docs.md)

### `occurred`

```

  // If error occurred previously, just cancel the request.
  if (!error.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `options`

```
  // Request settings.
  request.setOpt(new curlpp::options::CustomRequest{MethodToString(method)});
  std::string urlstring = url.String();
```

[↑ Back to docs](http_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)

### `ostream`

```
#include <iosfwd>
#include <iostream>
#include <list>
```

[↑ Back to docs](http_cc_docs.md)

### `other`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)


## P

### `POST`

```
    case Method::kPost:
      return "POST";
    case Method::kPut:
```

[↑ Back to docs](http_cc_docs.md)

### `PUT`

```
    case Method::kPut:
      return "PUT";
    case Method::kDelete:
```

[↑ Back to docs](http_cc_docs.md)

### `Parse`

```

Url Url::Parse(std::string value) {
  std::string scheme;
```

[↑ Back to docs](http_cc_docs.md)

### `Portable`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)

### `ProgressFunction`

```
          double dltotal, double dlnow, double ultotal, double ulnow) -> int {
    ProgressFunctionArgs args;
    args.download_total_bytes = dltotal;
```

[↑ Back to docs](http_cc_docs.md)

### `ProgressFunctionArgs`

```
          double dltotal, double dlnow, double ultotal, double ulnow) -> int {
    ProgressFunctionArgs args;
    args.download_total_bytes = dltotal;
```

[↑ Back to docs](http_cc_docs.md)

### `path`

```
  if (port) url += ":" + std::to_string(port);
  if (!path.empty()) {
    if (path.front() != '/') url += '/';
```

[↑ Back to docs](http_cc_docs.md)

### `perform`

```
  // Execute.
  while (!requests.perform(&left)) {
  }
```

[↑ Back to docs](http_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)

### `placeholders`

```

  using namespace std::placeholders;
  request.setOpt(new curlpp::options::WriteFunction(
```

[↑ Back to docs](http_cc_docs.md)

### `platforms`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)

### `play`

```

    /* set a suitable timeout to play around with */
    timeout.tv_sec = 1;
```

[↑ Back to docs](http_cc_docs.md)

### `port`

```
  std::string url = (https ? "https://" : "http://") + host;
  if (port) url += ":" + std::to_string(port);
  if (!path.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `portstr`

```
      std::stringstream ss(host);
      std::string portstr;
      while (std::getline(ss, portstr, ':')) {
```

[↑ Back to docs](http_cc_docs.md)

### `pos`

```
  std::string scheme;
  size_t pos = value.find("://");
  if (pos != std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `previously`

```

  // If error occurred previously, just cancel the request.
  if (!error.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `progress`

```

  auto progress =
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
```

[↑ Back to docs](http_cc_docs.md)

### `progress_userdata`

```
  auto progress =
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal...
```

[↑ Back to docs](http_cc_docs.md)

### `progressfunc`

```
  auto progress =
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal...
```

[↑ Back to docs](http_cc_docs.md)

### `push_back`

```
  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
  request.setO...
```

[↑ Back to docs](http_cc_docs.md)


## Q

### `query_string`

```
  }
  if (!query_string.empty()) url += "?" + query_string;

```

[↑ Back to docs](http_cc_docs.md)


## R

### `Read`

```

error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `ReadHeaders`

```

error::Error Response::ReadHeaders() {
  size_t pos = response_.find("\r\n\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `ReadStatusCode`

```

error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `ReadStream`

```
      }
      request.setOpt(new curlpp::Options::ReadStream(&body_stream));
      request.setOpt(
```

[↑ Back to docs](http_cc_docs.md)

### `Request`

```

Request::Request(Method method, Url url) {
  this->method = method;
```

[↑ Back to docs](http_cc_docs.md)

### `Response`

```

error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
```

[↑ Back to docs](http_cc_docs.md)

### `ResponseCallback`

```

size_t Response::ResponseCallback(curlpp::Multi* const requests,
                                  curlpp::Easy* const request,
```

[↑ Back to docs](http_cc_docs.md)

### `RuntimeError`

```
    return response;
  } catch (curlpp::RuntimeError& e) {
    Response response;
```

[↑ Back to docs](http_cc_docs.md)

### `realsize`

```
                                  size_t length) {
  size_t realsize = size * length;

```

[↑ Back to docs](http_cc_docs.md)

### `received`

```
  if (pos == std::string::npos) {
    // Not yet received the first line.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `remove`

```
  if (!error.empty()) {
    requests->remove(request);
    return realsize;
```

[↑ Back to docs](http_cc_docs.md)

### `request`

```

size_t Response::ResponseCallback(curlpp::Multi* const requests,
                                  curlpp::Easy* const request,
```

[↑ Back to docs](http_cc_docs.md)

### `requests`

```

size_t Response::ResponseCallback(curlpp::Multi* const requests,
                                  curlpp::Easy* const request,
```

[↑ Back to docs](http_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `response`

```
error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
  if (pos == std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `response_`

```
error::Error Response::ReadStatusCode() {
  size_t pos = response_.find("\r\n");
  if (pos == std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `return`

```
    case Method::kGet:
      return "GET";
    case Method::kHead:
```

[↑ Back to docs](http_cc_docs.md)

### `rfind`

```
          port = static_cast<unsigned>(std::stoi(portstr));
          host = host.substr(0, host.rfind(":" + portstr));
        } catch (const std::in...
```

[↑ Back to docs](http_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](http_cc_docs.md)

### `SSL_CERT_FILE`

```
  std::string ssl_cert_file;
  if (url.https && utils::GetEnv(ssl_cert_file, "SSL_CERT_FILE")) {
    this->ssl_cert_file = ssl_cert_file;
```

[↑ Back to docs](http_cc_docs.md)

### `SUCCESS`

```
    // Not yet received the first line.
    return error::SUCCESS;
  }
```

[↑ Back to docs](http_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)

### `Skip`

```

  // Skip HTTP/1.x.
  pos = line.find(" ");
```

[↑ Back to docs](http_cc_docs.md)

### `Sleep`

```
#ifdef _WIN32
      Sleep(100);
#else
```

[↑ Back to docs](http_cc_docs.md)

### `SpeedDownload`

```
    curlpp::infos::SpeedUpload::get(request, args.upload_speed);
    curlpp::infos::SpeedDownload::get(request, args.download_speed);
    progressfunc...
```

[↑ Back to docs](http_cc_docs.md)

### `SpeedUpload`

```
    args.userdata = progress_userdata;
    curlpp::infos::SpeedUpload::get(request, args.upload_speed);
    curlpp::infos::SpeedDownload::get(request,...
```

[↑ Back to docs](http_cc_docs.md)

### `SslCert`

```
    if (!cert_file.empty()) {
      request.setOpt(new curlpp::Options::SslCert(cert_file));
    }
```

[↑ Back to docs](http_cc_docs.md)

### `SslKey`

```
    if (!key_file.empty()) {
      request.setOpt(new curlpp::Options::SslKey(key_file));
    }
```

[↑ Back to docs](http_cc_docs.md)

### `SslVerifyHost`

```
    request.setOpt(new curlpp::Options::SslVerifyPeer(false));
    request.setOpt(new curlpp::Options::SslVerifyHost(0L));
  }
```

[↑ Back to docs](http_cc_docs.md)

### `SslVerifyPeer`

```
  if (ignore_cert_check) {
    request.setOpt(new curlpp::Options::SslVerifyPeer(false));
    request.setOpt(new curlpp::Options::SslVerifyHost(0L));
```

[↑ Back to docs](http_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `String`

```

// MethodToString converts http Method enum to string.
const char* MethodToString(Method method) noexcept {
```

[↑ Back to docs](http_cc_docs.md)

### `scheme`

```
Url Url::Parse(std::string value) {
  std::string scheme;
  size_t pos = value.find("://");
```

[↑ Back to docs](http_cc_docs.md)

### `second`

```
  if (pos == std::string::npos) {
    // The line must contain second token.
    return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `select`

```
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
      select(0, NULL, NULL, NULL, &wait);
#endif
```

[↑ Back to docs](http_cc_docs.md)

### `send`

```

    // If data function is set and the request is successful, send data.
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
```

[↑ Back to docs](http_cc_docs.md)

### `server`

```
  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
  request.setO...
```

[↑ Back to docs](http_cc_docs.md)

### `set`

```

    // If data function is set and the request is successful, send data.
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
```

[↑ Back to docs](http_cc_docs.md)

### `settings`

```

  // Request settings.
  request.setOpt(new curlpp::options::CustomRequest{MethodToString(method)});
```

[↑ Back to docs](http_cc_docs.md)

### `should`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `sin6_addr`

```
  struct sockaddr_in6 dst;
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
    if (host.front() != '[' || host.back() != ']') {
```

[↑ Back to docs](http_cc_docs.md)

### `size`

```
  std::string scheme;
  size_t pos = value.find("://");
  if (pos != std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `size_t`

```
  std::string scheme;
  size_t pos = value.find("://");
  if (pos != std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `size_type`

```
  std::string code = line.substr(0, pos);
  std::string::size_type st;
  status_code = std::stoi(code, &st);
```

[↑ Back to docs](http_cc_docs.md)

### `sleep`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)

### `sockaddr_in6`

```
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
#include <ws2tcpip.h>
```

[↑ Back to docs](http_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](http_cc_docs.md)

### `ssl_cert_file`

```
  this->url = url;
  std::string ssl_cert_file;
  if (url.https && utils::GetEnv(ssl_cert_file, "SSL_CERT_FILE")) {
```

[↑ Back to docs](http_cc_docs.md)

### `sstream`

```
#include <ostream>
#include <sstream>
#include <stdexcept>
```

[↑ Back to docs](http_cc_docs.md)

### `static_cast`

```
        try {
          port = static_cast<unsigned>(std::stoi(portstr));
          host = host.substr(0, host.rfind(":" + portstr));
```

[↑ Back to docs](http_cc_docs.md)

### `status`

```

  // Read status code.
  pos = line.find(" ");
```

[↑ Back to docs](http_cc_docs.md)

### `status_code`

```
  std::string::size_type st;
  status_code = std::stoi(code, &st);
  if (st == std::string::npos) {
```

[↑ Back to docs](http_cc_docs.md)

### `status_code_read_`

```
  } else {
    status_code_read_ = true;
  }
```

[↑ Back to docs](http_cc_docs.md)

### `std`

```
#include <sstream>
#include <stdexcept>
#include <string>
```

[↑ Back to docs](http_cc_docs.md)

### `stdexcept`

```
#include <sstream>
#include <stdexcept>
#include <string>
```

[↑ Back to docs](http_cc_docs.md)

### `stoi`

```
        try {
          port = static_cast<unsigned>(std::stoi(portstr));
          host = host.substr(0, host.rfind(":" + portstr));
```

[↑ Back to docs](http_cc_docs.md)

### `string`

```
#include <stdexcept>
#include <string>
#include <type_traits>
```

[↑ Back to docs](http_cc_docs.md)

### `stringstream`

```
    if (host.front() != '[' || host.back() != ']') {
      std::stringstream ss(host);
      std::string portstr;
```

[↑ Back to docs](http_cc_docs.md)

### `struct`

```
  unsigned int port = 0;
  struct sockaddr_in6 dst;
  if (inet_pton(AF_INET6, host.c_str(), &(dst.sin6_addr)) <= 0) {
```

[↑ Back to docs](http_cc_docs.md)

### `substr`

```
  if (pos != std::string::npos) {
    scheme = value.substr(0, pos);
    value.erase(0, pos + 3);
```

[↑ Back to docs](http_cc_docs.md)

### `successful`

```

    // If data function is set and the request is successful, send data.
    if (datafunc != nullptr && status_code >= 200 && status_code <= 299) {
```

[↑ Back to docs](http_cc_docs.md)

### `suitable`

```

    /* set a suitable timeout to play around with */
    timeout.tv_sec = 1;
```

[↑ Back to docs](http_cc_docs.md)

### `switch`

```
const char* MethodToString(Method method) noexcept {
  switch (method) {
    case Method::kGet:
```

[↑ Back to docs](http_cc_docs.md)


## T

### `The`

```
  if (pos == std::string::npos) {
    // The line must contain second token.
    return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `This`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `ToHttpHeaders`

```

  std::list<std::string> headerlist = headers.ToHttpHeaders();
  headerlist.push_back("Expect:");  // Disable 100 continue from server.
```

[↑ Back to docs](http_cc_docs.md)

### `ToLower`

```
  }
  scheme = utils::ToLower(scheme);

```

[↑ Back to docs](http_cc_docs.md)

### `terminate`

```
                << std::endl;
      std::terminate();
    }
```

[↑ Back to docs](http_cc_docs.md)

### `than`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `timeout`

```
  while (left) {
    struct timeval timeout;
    fd_set fdread{};
```

[↑ Back to docs](http_cc_docs.md)

### `timeval`

```
  while (left) {
    struct timeval timeout;
    fd_set fdread{};
```

[↑ Back to docs](http_cc_docs.md)

### `to`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](http_cc_docs.md)

### `to_string`

```
  std::string url = (https ? "https://" : "http://") + host;
  if (port) url += ":" + std::to_string(port);
  if (!path.empty()) {
```

[↑ Back to docs](http_cc_docs.md)

### `token`

```
  if (pos == std::string::npos) {
    // First token must be HTTP/1.x
    return error::Error("invalid HTTP response");
```

[↑ Back to docs](http_cc_docs.md)

### `true`

```
  if (status_code == 100) {
    continue100_ = true;
  } else {
```

[↑ Back to docs](http_cc_docs.md)

### `try`

```
      if (!portstr.empty()) {
        try {
          port = static_cast<unsigned>(std::stoi(portstr));
```

[↑ Back to docs](http_cc_docs.md)

### `tv_sec`

```
    /* set a suitable timeout to play around with */
    timeout.tv_sec = 1;
    timeout.tv_usec = 0;
```

[↑ Back to docs](http_cc_docs.md)

### `tv_usec`

```
    timeout.tv_sec = 1;
    timeout.tv_usec = 0;
    
```

[↑ Back to docs](http_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](http_cc_docs.md)


## U

### `Unimplemented`

```
    default: {
      std::cerr << "ABORT: Unimplemented HTTP method. This should not happen."
                << std::endl;
```

[↑ Back to docs](http_cc_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `Upload`

```
          new curlpp::Options::InfileSize(static_cast<long>(body.size())));
      request.setOpt(new curlpp::Options::Upload(true));
      break;
```

[↑ Back to docs](http_cc_docs.md)

### `Url`

```

std::string Url::String() const {
  if (host.empty()) return {};
```

[↑ Back to docs](http_cc_docs.md)

### `ulnow`

```
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal, double ulnow) ->...
```

[↑ Back to docs](http_cc_docs.md)

### `ultotal`

```
      [&progressfunc = progressfunc, &progress_userdata = progress_userdata](
          double dltotal, double dlnow, double ultotal, double ulnow) ->...
```

[↑ Back to docs](http_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `unsigned`

```

  unsigned int port = 0;
  struct sockaddr_in6 dst;
```

[↑ Back to docs](http_cc_docs.md)

### `upload_speed`

```
    args.userdata = progress_userdata;
    curlpp::infos::SpeedUpload::get(request, args.upload_speed);
    curlpp::infos::SpeedDownload::get(request,...
```

[↑ Back to docs](http_cc_docs.md)

### `upload_total_bytes`

```
    args.downloaded_bytes = dlnow;
    args.upload_total_bytes = ultotal;
    args.uploaded_bytes = ulnow;
```

[↑ Back to docs](http_cc_docs.md)

### `uploaded_bytes`

```
    args.upload_total_bytes = ultotal;
    args.uploaded_bytes = ulnow;
    args.userdata = progress_userdata;
```

[↑ Back to docs](http_cc_docs.md)

### `url`

```

#include <curl/curl.h>

```

[↑ Back to docs](http_cc_docs.md)

### `urlstring`

```
  request.setOpt(new curlpp::options::CustomRequest{MethodToString(method)});
  std::string urlstring = url.String();
  request.setOpt(new curlpp::Opt...
```

[↑ Back to docs](http_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `userdata`

```
      DataFunctionArgs args(request, this, std::string(this->response_),
                            userdata);
      if (!datafunc(args)) requests->r...
```

[↑ Back to docs](http_cc_docs.md)

### `using`

```

  using namespace std::placeholders;
  request.setOpt(new curlpp::options::WriteFunction(
```

[↑ Back to docs](http_cc_docs.md)

### `utils`

```
#include "miniocpp/error.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](http_cc_docs.md)


## V

### `Verbose`

```
  request.setOpt(new curlpp::Options::Url(urlstring));
  if (debug) request.setOpt(new curlpp::Options::Verbose(true));
  if (ignore_cert_check) {
```

[↑ Back to docs](http_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](http_cc_docs.md)

### `value`

```

Url Url::Parse(std::string value) {
  std::string scheme;
```

[↑ Back to docs](http_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](http_cc_docs.md)

### `WinSock2`

```
#ifdef _WIN32
#include <WinSock2.h>
#include <ws2def.h>    // NOTE needed for AF_INET6
```

[↑ Back to docs](http_cc_docs.md)

### `Windows`

```
#else
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
```

[↑ Back to docs](http_cc_docs.md)

### `WriteFunction`

```
  using namespace std::placeholders;
  request.setOpt(new curlpp::options::WriteFunction(
      std::bind(&Response::ResponseCallback, &response, &req...
```

[↑ Back to docs](http_cc_docs.md)

### `wait`

```
      /* Portable sleep for platforms other than Windows. */
      struct timeval wait = { 0, 100 * 1000 }; /* 100ms */
      select(0, NULL, NULL, NU...
```

[↑ Back to docs](http_cc_docs.md)

### `what`

```
    Response response;
    response.error = std::string("curlpp::LogicError: ") + e.what();
    return response;
```

[↑ Back to docs](http_cc_docs.md)

### `while`

```
      std::string portstr;
      while (std::getline(ss, portstr, ':')) {
      }
```

[↑ Back to docs](http_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](http_cc_docs.md)

### `ws2def`

```
#include <WinSock2.h>
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
```

[↑ Back to docs](http_cc_docs.md)

### `ws2ipdef`

```
#include <ws2def.h>    // NOTE needed for AF_INET6
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
#include <ws2tcpip.h>
```

[↑ Back to docs](http_cc_docs.md)

### `ws2tcpip`

```
#include <ws2ipdef.h>  // NOTE needed for sockaddr_in6
#include <ws2tcpip.h>
#else
```

[↑ Back to docs](http_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](http_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](http_cc_docs.md)

### `yet`

```
  if (pos == std::string::npos) {
    // Not yet received the first line.
    return error::SUCCESS;
```

[↑ Back to docs](http_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](http_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
