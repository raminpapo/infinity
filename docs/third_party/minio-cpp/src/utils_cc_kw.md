# Keywords Index: utils.cc

**Source:** `third_party/minio-cpp/src/utils.cc`
**Total Keywords:** 423

---


## A

### `ABORT`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `Add`

```

void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
```

[↑ Back to docs](utils_cc_docs.md)

### `AddAll`

```

void Multimap::AddAll(const Multimap& headers) {
  auto m = headers.map_;
```

[↑ Back to docs](utils_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `Apr`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `Aug`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `address`

```
  if (std::regex_match(bucket_name.data(), IPV4_REGEX)) {
    return error::Error("bucket name cannot be an IP address");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `agent`

```
    std::string key = ToLower(k);
    if ("authorization" == key || "user-agent" == key) continue;
    if (std::find(signed_headerslist.begin(), signe...
```

[↑ Back to docs](utils_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `algorithm`

```

#include <algorithm>
#include <cctype>
```

[↑ Back to docs](utils_cc_docs.md)

### `allocate`

```
  if (digest == nullptr) {
    std::cerr << "failed to allocate memory for hash value" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `allowed`

```

  // unallowed successive characters check.
  if (Contains(bucket_name, "..") || Contains(bucket_name, ".-") ||
```

[↑ Back to docs](utils_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `authorization`

```
    std::string key = ToLower(k);
    if ("authorization" == key || "user-agent" == key) continue;
    if (std::find(signed_headerslist.begin(), signe...
```

[↑ Back to docs](utils_cc_docs.md)

### `auto`

```
  std::stringstream ss;
  for (auto& ch : s) {
    if (ch < 33 || ch > 126) {
```

[↑ Back to docs](utils_cc_docs.md)

### `available`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_f_base64`

```
  const auto base64_memory = BIO_new(BIO_s_mem());
  auto base64 = BIO_new(BIO_f_base64());
  base64 = BIO_push(base64, base64_memory);
```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_flush`

```
  BIO_write(base64, str.data(), static_cast<int>(str.size()));
  BIO_flush(base64);

```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_free_all`

```

  BIO_free_all(base64);

```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_get_mem_ptr`

```
  BUF_MEM* buf_mem{};
  BIO_get_mem_ptr(base64, &buf_mem);
  auto base64_encoded = std::string(buf_mem->data, buf_mem->length - 1);
```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_new`

```
std::string Base64Encode(std::string_view str) {
  const auto base64_memory = BIO_new(BIO_s_mem());
  auto base64 = BIO_new(BIO_f_base64());
```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_push`

```
  auto base64 = BIO_new(BIO_f_base64());
  base64 = BIO_push(base64, base64_memory);

```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_s_mem`

```
std::string Base64Encode(std::string_view str) {
  const auto base64_memory = BIO_new(BIO_s_mem());
  auto base64 = BIO_new(BIO_f_base64());
```

[↑ Back to docs](utils_cc_docs.md)

### `BIO_write`

```

  BIO_write(base64, str.data(), static_cast<int>(str.size()));
  BIO_flush(base64);
```

[↑ Back to docs](utils_cc_docs.md)

### `BUCKET_NAME_REGEX`

```

static const std::regex BUCKET_NAME_REGEX(
    "^[a-z0-9][a-z0-9\\.\\-]{1,61}[a-z0-9]$");
```

[↑ Back to docs](utils_cc_docs.md)

### `BUF_MEM`

```

  BUF_MEM* buf_mem{};
  BIO_get_mem_ptr(base64, &buf_mem);
```

[↑ Back to docs](utils_cc_docs.md)

### `Base64Encode`

```

std::string Base64Encode(std::string_view str) {
  const auto base64_memory = BIO_new(BIO_s_mem());
```

[↑ Back to docs](utils_cc_docs.md)

### `Bucket`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `base64`

```
std::string Base64Encode(std::string_view str) {
  const auto base64_memory = BIO_new(BIO_s_mem());
  auto base64 = BIO_new(BIO_f_base64());
```

[↑ Back to docs](utils_cc_docs.md)

### `base64_encoded`

```
  BIO_get_mem_ptr(base64, &buf_mem);
  auto base64_encoded = std::string(buf_mem->data, buf_mem->length - 1);

```

[↑ Back to docs](utils_cc_docs.md)

### `base64_memory`

```
std::string Base64Encode(std::string_view str) {
  const auto base64_memory = BIO_new(BIO_s_mem());
  auto base64 = BIO_new(BIO_f_base64());
```

[↑ Back to docs](utils_cc_docs.md)

### `because`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)

### `beg`

```
  std::string s(str);
  std::transform(s.begin(), s.end(), s.begin(), ::tolower);
  return s;
```

[↑ Back to docs](utils_cc_docs.md)

### `begin`

```
  std::string s(str);
  std::transform(s.begin(), s.end(), s.begin(), ::tolower);
  return s;
```

[↑ Back to docs](utils_cc_docs.md)

### `bio`

```

#include <openssl/bio.h>
#include <openssl/buffer.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `bool`

```

bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
```

[↑ Back to docs](utils_cc_docs.md)

### `bucket`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `bucket_name`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `buf`

```
#include <openssl/bio.h>
#include <openssl/buffer.h>
#include <openssl/crypto.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `buf_mem`

```

  BUF_MEM* buf_mem{};
  BIO_get_mem_ptr(base64, &buf_mem);
```

[↑ Back to docs](utils_cc_docs.md)

### `buffer`

```
#include <openssl/bio.h>
#include <openssl/buffer.h>
#include <openssl/crypto.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `bytes_read`

```
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
                      size_t& bytes_read) {
  stream.read(buf, size);
```

[↑ Back to docs](utils_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `CRC32`

```

unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
```

[↑ Back to docs](utils_cc_docs.md)

### `CalcPartInfo`

```

error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
```

[↑ Back to docs](utils_cc_docs.md)

### `Calculate`

```
  if (part_size <= 0) {
    // Calculate part size by multiple of kMinPartSize.
    double psize = std::ceil((double)object_size / kMaxMultipartCount)...
```

[↑ Back to docs](utils_cc_docs.md)

### `CharBuffer`

```

CharBuffer::~CharBuffer() {}

```

[↑ Back to docs](utils_cc_docs.md)

### `CheckBucketName`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `CheckNonEmptyString`

```

bool CheckNonEmptyString(std::string_view str) {
  return !str.empty() && Trim(str) == str;
```

[↑ Back to docs](utils_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `Compare`

```

int UtcTime::Compare(const UtcTime& rhs) const {
  if (secs_ != rhs.secs_) {
```

[↑ Back to docs](utils_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `Contains`

```

bool Contains(std::string_view str, char ch) {
  return str.find(ch) != std::string::npos;
```

[↑ Back to docs](utils_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](utils_cc_docs.md)

### `c_str`

```
  std::tm day{};
  strptime(s.substr(5, 2).c_str(), "%d", &day);
  if (s.at(7) != ' ') return UtcTime();
```

[↑ Back to docs](utils_cc_docs.md)

### `cannot`

```
  if (Trim(bucket_name).empty()) {
    return error::Error("bucket name cannot be empty");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `canonical_headers`

```
void Multimap::GetCanonicalHeaders(std::string& signed_headers,
                                   std::string& canonical_headers) const {
  std::vect...
```

[↑ Back to docs](utils_cc_docs.md)

### `canonical_headerslist`

```

  std::vector<std::string> canonical_headerslist;
  for (auto& [key, value] : map) {
```

[↑ Back to docs](utils_cc_docs.md)

### `cctype`

```
#include <algorithm>
#include <cctype>
#include <chrono>
```

[↑ Back to docs](utils_cc_docs.md)

### `ceil`

```
    // Calculate part size by multiple of kMinPartSize.
    double psize = std::ceil((double)object_size / kMaxMultipartCount);
    part_size = (size_...
```

[↑ Back to docs](utils_cc_docs.md)

### `cend`

```

  if (const auto i = keys_.find(ToLower(std::string(key))); i != keys_.cend()) {
    for (auto& k : i->second) {
```

[↑ Back to docs](utils_cc_docs.md)

### `cerr`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `char`

```
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istring...
```

[↑ Back to docs](utils_cc_docs.md)

### `characters`

```
  if (bucket_name.length() < 3) {
    return error::Error("bucket name cannot be less than 3 characters");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `check`

```

  // unallowed successive characters check.
  if (Contains(bucket_name, "..") || Contains(bucket_name, ".-") ||
```

[↑ Back to docs](utils_cc_docs.md)

### `chrono`

```
#include <cctype>
#include <chrono>
#include <clocale>
```

[↑ Back to docs](utils_cc_docs.md)

### `clocale`

```
#include <chrono>
#include <clocale>
#include <cmath>
```

[↑ Back to docs](utils_cc_docs.md)

### `cmath`

```
#include <clocale>
#include <cmath>
#include <cstdio>
```

[↑ Back to docs](utils_cc_docs.md)

### `compare`

```
  return (str.size() >= prefix.size() &&
          str.compare(0, prefix.size(), prefix) == 0);
}
```

[↑ Back to docs](utils_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `const`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `contains`

```
    return error::Error(
        "Bucket name contains invalid successive characters '..', '.-' or "
        "'-.'");
```

[↑ Back to docs](utils_cc_docs.md)

### `continue`

```
    std::string key = ToLower(k);
    if ("authorization" == key || "user-agent" == key) continue;
    if (std::find(signed_headerslist.begin(), signe...
```

[↑ Back to docs](utils_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_cc_docs.md)

### `corecrt`

```
#define _CRT_SECURE_NO_WARNINGS
#include <corecrt.h>
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `crc32`

```
unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str...
```

[↑ Back to docs](utils_cc_docs.md)

### `create`

```
std::string Sha256Hash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
  if (ctx == nullptr) {
```

[↑ Back to docs](utils_cc_docs.md)

### `crypto`

```
#include <openssl/buffer.h>
#include <openssl/crypto.h>
#include <openssl/evp.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `cstdio`

```
#include <cmath>
#include <cstdio>
#include <cstdlib>
```

[↑ Back to docs](utils_cc_docs.md)

### `cstdlib`

```
#include <cstdio>
#include <cstdlib>
#include <ctime>
```

[↑ Back to docs](utils_cc_docs.md)

### `ctime`

```
#include <cstdlib>
#include <ctime>
#include <curlpp/cURLpp.hpp>
```

[↑ Back to docs](utils_cc_docs.md)

### `ctx`

```
std::string Sha256Hash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
  if (ctx == nullptr) {
```

[↑ Back to docs](utils_cc_docs.md)

### `cur`

```
#include <ctime>
#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](utils_cc_docs.md)

### `curlpp`

```
#include <ctime>
#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](utils_cc_docs.md)


## D

### `Dec`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `data`

```
unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str...
```

[↑ Back to docs](utils_cc_docs.md)

### `day`

```
  std::stringstream ss;
  ss << WEEK_DAYS[tm.tm_wday] << ", " << FormatTime(tm, "%d ")
     << MONTHS[tm.tm_mon] << FormatTime(tm, " %Y %H:%M:%S GMT")...
```

[↑ Back to docs](utils_cc_docs.md)

### `define`

```
#ifdef _WIN32
#define _CRT_SECURE_NO_WARNINGS
#include <corecrt.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `defined`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)

### `delimiter`

```
std::string Join(const std::list<std::string>& values,
                 const std::string& delimiter) {
  std::string result;
```

[↑ Back to docs](utils_cc_docs.md)

### `digest`

```
  if (1 != EVP_DigestInit_ex(ctx, EVP_sha256(), nullptr)) {
    std::cerr << "failed to init SHA-256 digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `dir`

```
  if (GetEnv(home, "HOME")) return home;
  return getpwuid(getuid())->pw_dir;
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_cc_docs.md)

### `does`

```
    if (!std::regex_match(bucket_name.data(), BUCKET_NAME_REGEX)) {
      return error::Error("bucket name does not follow S3 standards strictly");
  ...
```

[↑ Back to docs](utils_cc_docs.md)

### `double`

```
    // Calculate part size by multiple of kMinPartSize.
    double psize = std::ceil((double)object_size / kMaxMultipartCount);
    part_size = (size_...
```

[↑ Back to docs](utils_cc_docs.md)


## E

### `EVP_DigestFinal_ex`

```

  if (1 != EVP_DigestFinal_ex(ctx, digest, &length)) {
    OPENSSL_free(digest);
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_DigestInit_ex`

```

  if (1 != EVP_DigestInit_ex(ctx, EVP_sha256(), nullptr)) {
    std::cerr << "failed to init SHA-256 digest" << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_DigestUpdate`

```

  if (1 != EVP_DigestUpdate(ctx, str.data(), str.size())) {
    std::cerr << "failed to update digest" << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_MD_CTX`

```
std::string Sha256Hash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
  if (ctx == nullptr) {
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_MD_CTX_create`

```
std::string Sha256Hash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
  if (ctx == nullptr) {
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_MD_CTX_destroy`

```

  EVP_MD_CTX_destroy(ctx);

```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_MD_size`

```

  unsigned int length = static_cast<unsigned>(EVP_MD_size(EVP_sha256()));
  unsigned char* digest = (unsigned char*)OPENSSL_malloc(length);
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_md5`

```

  if (1 != EVP_DigestInit_ex(ctx, EVP_md5(), nullptr)) {
    std::cerr << "failed to init MD5 digest" << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `EVP_sha256`

```

  if (1 != EVP_DigestInit_ex(ctx, EVP_sha256(), nullptr)) {
    std::cerr << "failed to init SHA-256 digest" << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `EncodePath`

```

std::string EncodePath(const std::string& path) {
  std::stringstream str_stream(path);
```

[↑ Back to docs](utils_cc_docs.md)

### `EndsWith`

```

bool EndsWith(std::string_view str, std::string_view suffix) {
  return (str.size() >= suffix.size() &&
```

[↑ Back to docs](utils_cc_docs.md)

### `Error`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `eback`

```
  else if (dir == std::ios_base::end)
    setg(eback(), egptr() + off, egptr());
  else if (dir == std::ios_base::beg)
```

[↑ Back to docs](utils_cc_docs.md)

### `egptr`

```
  else if (dir == std::ios_base::end)
    setg(eback(), egptr() + off, egptr());
  else if (dir == std::ios_base::beg)
```

[↑ Back to docs](utils_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `else`

```
  return home;
#else
  if (GetEnv(home, "HOME")) return home;
```

[↑ Back to docs](utils_cc_docs.md)

### `empty`

```
bool CheckNonEmptyString(std::string_view str) {
  return !str.empty() && Trim(str) == str;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `end`

```
#include <corecrt.h>
#endif

```

[↑ Back to docs](utils_cc_docs.md)

### `endif`

```
#include <corecrt.h>
#endif

```

[↑ Back to docs](utils_cc_docs.md)

### `endl`

```
  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
  std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"

```

[↑ Back to docs](utils_cc_docs.md)

### `escape`

```
      if (!out.empty()) out += "/";
      out += curlpp::escape(token);
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `evp`

```
#include <openssl/crypto.h>
#include <openssl/evp.h>
#include <openssl/types.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `exception`

```
#include <curlpp/cURLpp.hpp>
#include <exception>
#include <iomanip>
```

[↑ Back to docs](utils_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)


## F

### `Feb`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `FormatTime`

```

std::string FormatTime(const std::tm& time, const char* format) {
  char buf[128];
```

[↑ Back to docs](utils_cc_docs.md)

### `Fri`

```
static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
static const std::st...
```

[↑ Back to docs](utils_cc_docs.md)

### `FromHttpHeaderValue`

```

UtcTime UtcTime::FromHttpHeaderValue(const char* value) {
  std::string s(value);
```

[↑ Back to docs](utils_cc_docs.md)

### `FromISO8601UTC`

```

UtcTime UtcTime::FromISO8601UTC(const char* value) {
  std::tm t{};
```

[↑ Back to docs](utils_cc_docs.md)

### `fail`

```
  input >> std::get_time(tm, f);
  if (input.fail()) {
    return nullptr;
```

[↑ Back to docs](utils_cc_docs.md)

### `failed`

```
  if (ctx == nullptr) {
    std::cerr << "failed to create EVP_MD_CTX" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `finalize`

```
    OPENSSL_free(digest);
    std::cerr << "failed to finalize digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `find`

```
bool Contains(std::string_view str, char ch) {
  return str.find(ch) != std::string::npos;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `follow`

```
    if (!std::regex_match(bucket_name.data(), BUCKET_NAME_REGEX)) {
      return error::Error("bucket name does not follow S3 standards strictly");
  ...
```

[↑ Back to docs](utils_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `format`

```

std::string FormatTime(const std::tm& time, const char* format) {
  char buf[128];
```

[↑ Back to docs](utils_cc_docs.md)

### `front`

```
  std::list<std::string> values = Get(key);
  return (values.size() > 0) ? values.front() : std::string();
}
```

[↑ Back to docs](utils_cc_docs.md)


## G

### `GMT`

```
  ss << WEEK_DAYS[tm.tm_wday] << ", " << FormatTime(tm, "%d ")
     << MONTHS[tm.tm_mon] << FormatTime(tm, " %Y %H:%M:%S GMT");
  return ss.str();
```

[↑ Back to docs](utils_cc_docs.md)

### `Get`

```

bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
```

[↑ Back to docs](utils_cc_docs.md)

### `GetCanonicalHeaders`

```

void Multimap::GetCanonicalHeaders(std::string& signed_headers,
                                   std::string& canonical_headers) const {
```

[↑ Back to docs](utils_cc_docs.md)

### `GetCanonicalQueryString`

```

std::string Multimap::GetCanonicalQueryString() const {
  std::vector<std::string> keys;
```

[↑ Back to docs](utils_cc_docs.md)

### `GetEnv`

```

bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
```

[↑ Back to docs](utils_cc_docs.md)

### `GetFront`

```

std::string Multimap::GetFront(std::string_view key) const {
  std::list<std::string> values = Get(key);
```

[↑ Back to docs](utils_cc_docs.md)

### `GetHomeDir`

```

std::string GetHomeDir() {
  std::string home;
```

[↑ Back to docs](utils_cc_docs.md)

### `gbump`

```
  if (dir == std::ios_base::cur)
    gbump(static_cast<int>(off));
  else if (dir == std::ios_base::end)
```

[↑ Back to docs](utils_cc_docs.md)

### `gcount`

```
  stream.read(buf, size);
  bytes_read = stream.gcount();
  return error::SUCCESS;
```

[↑ Back to docs](utils_cc_docs.md)

### `get_time`

```
  input.imbue(std::locale(setlocale(LC_ALL, nullptr)));
  input >> std::get_time(tm, f);
  if (input.fail()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `getenv`

```
bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
    var = value;
```

[↑ Back to docs](utils_cc_docs.md)

### `getline`

```
  std::string out;
  while (std::getline(str_stream, token, '/')) {
    if (!token.empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `getpwuid`

```
  if (GetEnv(home, "HOME")) return home;
  return getpwuid(getuid())->pw_dir;
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `getuid`

```
  if (GetEnv(home, "HOME")) return home;
  return getpwuid(getuid())->pw_dir;
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `gmtime_r`

```
#else
  gmtime_r(&secs_local, &result);
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `gmtime_s`

```
#ifdef _WIN32
  gmtime_s(&result, &secs_local);
#else
```

[↑ Back to docs](utils_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `gptr`

```
  else if (dir == std::ios_base::end)
    setg(eback(), egptr() + off, egptr());
  else if (dir == std::ios_base::beg)
```

[↑ Back to docs](utils_cc_docs.md)

### `greater`

```
  if (bucket_name.length() > 63) {
    return error::Error("Bucket name cannot be greater than 63 characters");
  }
```

[↑ Back to docs](utils_cc_docs.md)


## H

### `HOME`

```
#else
  if (GetEnv(home, "HOME")) return home;
  return getpwuid(getuid())->pw_dir;
```

[↑ Back to docs](utils_cc_docs.md)

### `happen`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `hash`

```
  if (digest == nullptr) {
    std::cerr << "failed to allocate memory for hash value" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `headers`

```

void Multimap::AddAll(const Multimap& headers) {
  auto m = headers.map_;
```

[↑ Back to docs](utils_cc_docs.md)

### `here`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)

### `hex`

```
    if (ch < 33 || ch > 126) {
      ss << "\\x" << std::hex << std::setfill('0') << std::setw(2)
         << (ch & 0xff);
```

[↑ Back to docs](utils_cc_docs.md)

### `home`

```
std::string GetHomeDir() {
  std::string home;
#ifdef _WIN32
```

[↑ Back to docs](utils_cc_docs.md)

### `hpp`

```
#include <ctime>
#include <curlpp/cURLpp.hpp>
#include <exception>
```

[↑ Back to docs](utils_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)


## I

### `IPV4_REGEX`

```
    "^[a-z0-9][a-z0-9_\\.\\-\\:]{1,61}[a-z0-9]$", std::regex_constants::icase);
static const std::regex IPV4_REGEX(
    "^((25[0-5]|2[0-4][0-9]|1[0-9]...
```

[↑ Back to docs](utils_cc_docs.md)

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](utils_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](utils_cc_docs.md)

### `Int`

```
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str.size()));
}
```

[↑ Back to docs](utils_cc_docs.md)

### `icase`

```
static const std::regex OLD_BUCKET_NAME_REGEX(
    "^[a-z0-9][a-z0-9_\\.\\-\\:]{1,61}[a-z0-9]$", std::regex_constants::icase);
static const std::regex...
```

[↑ Back to docs](utils_cc_docs.md)

### `ifdef`

```

#ifdef _WIN32
#define _CRT_SECURE_NO_WARNINGS
```

[↑ Back to docs](utils_cc_docs.md)

### `imbue`

```
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullptr)));
  input >> std::get_time(tm, f);
```

[↑ Back to docs](utils_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `include`

```

#include "miniocpp/utils.h"

```

[↑ Back to docs](utils_cc_docs.md)

### `init`

```
  if (1 != EVP_DigestInit_ex(ctx, EVP_sha256(), nullptr)) {
    std::cerr << "failed to init SHA-256 digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `input`

```
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullpt...
```

[↑ Back to docs](utils_cc_docs.md)

### `insert`

```
void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
  keys_[ToLower(key)].insert(std::move(key));
```

[↑ Back to docs](utils_cc_docs.md)

### `int`

```

std::string Printable(const std::string& s) {
  std::stringstream ss;
```

[↑ Back to docs](utils_cc_docs.md)

### `invalid`

```
    return error::Error(
        "Bucket name contains invalid successive characters '..', '.-' or "
        "'-.'");
```

[↑ Back to docs](utils_cc_docs.md)

### `iomanip`

```
#include <exception>
#include <iomanip>
#include <ios>
```

[↑ Back to docs](utils_cc_docs.md)

### `ios`

```
#include <iomanip>
#include <ios>
#include <iosfwd>
```

[↑ Back to docs](utils_cc_docs.md)

### `ios_base`

```
std::streambuf::pos_type CharBuffer::seekpos(pos_type sp,
                                             std::ios_base::openmode which) {
  return seeko...
```

[↑ Back to docs](utils_cc_docs.md)

### `iosfwd`

```
#include <ios>
#include <iosfwd>
#include <iostream>
```

[↑ Back to docs](utils_cc_docs.md)

### `iostream`

```
#include <iosfwd>
#include <iostream>
#include <list>
```

[↑ Back to docs](utils_cc_docs.md)

### `istream`

```

error::Error ReadPart(std::istream& stream, char* buf, size_t size,
                      size_t& bytes_read) {
```

[↑ Back to docs](utils_cc_docs.md)

### `istringstream`

```
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullpt...
```

[↑ Back to docs](utils_cc_docs.md)


## J

### `Jan`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `Join`

```

std::string Join(const std::list<std::string>& values,
                 const std::string& delimiter) {
```

[↑ Back to docs](utils_cc_docs.md)

### `Jul`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `Jun`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `Keys`

```

std::list<std::string> Multimap::Keys() const {
  std::list<std::string> keys;
```

[↑ Back to docs](utils_cc_docs.md)

### `key`

```

void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
```

[↑ Back to docs](utils_cc_docs.md)

### `keys`

```
  map_[key].insert(std::move(value));
  keys_[ToLower(key)].insert(std::move(key));
}
```

[↑ Back to docs](utils_cc_docs.md)

### `keys_`

```
  map_[key].insert(std::move(value));
  keys_[ToLower(key)].insert(std::move(key));
}
```

[↑ Back to docs](utils_cc_docs.md)


## L

### `LC_ALL`

```
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullptr)));
  input >> std::get_time(tm, f);
```

[↑ Back to docs](utils_cc_docs.md)

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `len`

```
std::string Trim(std::string_view str, char ch) {
  std::size_t start, len;
  for (start = 0; start < str.size() && str[start] == ch; start++);
```

[↑ Back to docs](utils_cc_docs.md)

### `length`

```

  unsigned int length = static_cast<unsigned>(EVP_MD_size(EVP_sha256()));
  unsigned char* digest = (unsigned char*)OPENSSL_malloc(length);
```

[↑ Back to docs](utils_cc_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](utils_cc_docs.md)

### `list`

```
#include <iostream>
#include <list>
#include <locale>
```

[↑ Back to docs](utils_cc_docs.md)

### `locale`

```
#include <chrono>
#include <clocale>
#include <cmath>
```

[↑ Back to docs](utils_cc_docs.md)

### `localtime_r`

```
#else
  localtime_r(&time, &result);
#endif
```

[↑ Back to docs](utils_cc_docs.md)

### `localtime_s`

```
#ifdef _WIN32
  localtime_s(&result, &time);
#else
```

[↑ Back to docs](utils_cc_docs.md)

### `long`

```

unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
```

[↑ Back to docs](utils_cc_docs.md)

### `ltm`

```
  // Parse rest of values.
  std::tm ltm{};
  strptime(s.substr(11).c_str(), " %Y %H:%M:%S GMT", &ltm);
```

[↑ Back to docs](utils_cc_docs.md)


## M

### `MD5`

```
  if (1 != EVP_DigestInit_ex(ctx, EVP_md5(), nullptr)) {
    std::cerr << "failed to init MD5 digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `MONTHS`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `MULTI_SPACE_REGEX`

```
                                     "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"};
static const std::regex MULTI_SPACE_REGEX("( +)");

```

[↑ Back to docs](utils_cc_docs.md)

### `Mar`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `May`

```
                                        "Thu", "Fri", "Sat"};
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
         ...
```

[↑ Back to docs](utils_cc_docs.md)

### `Md5sumHash`

```

std::string Md5sumHash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
```

[↑ Back to docs](utils_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `Mon`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `Multimap`

```

void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
```

[↑ Back to docs](utils_cc_docs.md)

### `make`

```
        "object size " + std::to_string(object_size) + " and part size " +
        std::to_string(part_size) + " make more than " +
        std::to_st...
```

[↑ Back to docs](utils_cc_docs.md)

### `map`

```
#include <locale>
#include <map>
#include <memory>
```

[↑ Back to docs](utils_cc_docs.md)

### `map_`

```
void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
  keys_[ToLower(key)].insert(std::move(key));
```

[↑ Back to docs](utils_cc_docs.md)

### `maximum`

```
      return error::Error("part size " + std::to_string(part_size) +
                          " is not supported; maximum allowed 5GiB");
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `memory`

```
#include <map>
#include <memory>
#include <ostream>
```

[↑ Back to docs](utils_cc_docs.md)

### `microseconds`

```
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
                  std::chrono::microseconds(1);
  return UtcTime(toUtcSeconds(...
```

[↑ Back to docs](utils_cc_docs.md)

### `minimum`

```
      return error::Error("part size " + std::to_string(part_size) +
                          " is not supported; minimum allowed 5MiB");
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `minio`

```

#include "miniocpp/utils.h"

```

[↑ Back to docs](utils_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/utils.h"

```

[↑ Back to docs](utils_cc_docs.md)

### `mktime`

```
  result.tm_isdst = -1;
  return std::mktime(&result);
}
```

[↑ Back to docs](utils_cc_docs.md)

### `month`

```

  // Parse month.
  pos = std::find(std::begin(MONTHS), std::end(MONTHS), s.substr(8, 3));
```

[↑ Back to docs](utils_cc_docs.md)

### `more`

```
        "object size " + std::to_string(object_size) + " and part size " +
        std::to_string(part_size) + " make more than " +
        std::to_st...
```

[↑ Back to docs](utils_cc_docs.md)

### `move`

```
void Multimap::Add(std::string key, std::string value) {
  map_[key].insert(std::move(value));
  keys_[ToLower(key)].insert(std::move(key));
```

[↑ Back to docs](utils_cc_docs.md)

### `multiple`

```
  if (part_size <= 0) {
    // Calculate part size by multiple of kMinPartSize.
    double psize = std::ceil((double)object_size / kMaxMultipartCount)...
```

[↑ Back to docs](utils_cc_docs.md)

### `must`

```
    return error::Error(
        "valid part size must be provided when object size is unknown");
  }
```

[↑ Back to docs](utils_cc_docs.md)


## N

### `Nov`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `Now`

```

UtcTime UtcTime::Now() {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
```

[↑ Back to docs](utils_cc_docs.md)

### `name`

```

namespace minio::utils {

```

[↑ Back to docs](utils_cc_docs.md)

### `namespace`

```

namespace minio::utils {

```

[↑ Back to docs](utils_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `now`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `npos`

```
bool Contains(std::string_view str, char ch) {
  return str.find(ch) != std::string::npos;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `nullptr`

```
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullptr)));
  input >> std::get_time(tm, f);
```

[↑ Back to docs](utils_cc_docs.md)


## O

### `OLD_BUCKET_NAME_REGEX`

```
    "^[a-z0-9][a-z0-9\\.\\-]{1,61}[a-z0-9]$");
static const std::regex OLD_BUCKET_NAME_REGEX(
    "^[a-z0-9][a-z0-9_\\.\\-\\:]{1,61}[a-z0-9]$", std::r...
```

[↑ Back to docs](utils_cc_docs.md)

### `OPENSSL_free`

```
  if (1 != EVP_DigestFinal_ex(ctx, digest, &length)) {
    OPENSSL_free(digest);
    std::cerr << "failed to finalize digest" << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `OPENSSL_malloc`

```
  unsigned int length = static_cast<unsigned>(EVP_MD_size(EVP_sha256()));
  unsigned char* digest = (unsigned char*)OPENSSL_malloc(length);
  if (dige...
```

[↑ Back to docs](utils_cc_docs.md)

### `Oct`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `object`

```

error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
```

[↑ Back to docs](utils_cc_docs.md)

### `object_size`

```

error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
```

[↑ Back to docs](utils_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_cc_docs.md)

### `off`

```
                                             std::ios_base::openmode which) {
  return seekoff(sp - pos_type(off_type(0)), std::ios_base::beg, which);...
```

[↑ Back to docs](utils_cc_docs.md)

### `off_type`

```
                                             std::ios_base::openmode which) {
  return seekoff(sp - pos_type(off_type(0)), std::ios_base::beg, which);...
```

[↑ Back to docs](utils_cc_docs.md)

### `openmode`

```
std::streambuf::pos_type CharBuffer::seekpos(pos_type sp,
                                             std::ios_base::openmode which) {
  return seeko...
```

[↑ Back to docs](utils_cc_docs.md)

### `openssl`

```

#include <openssl/bio.h>
#include <openssl/buffer.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)

### `ostream`

```
#include <iosfwd>
#include <iostream>
#include <list>
```

[↑ Back to docs](utils_cc_docs.md)

### `out`

```
  std::string token;
  std::string out;
  while (std::getline(str_stream, token, '/')) {
```

[↑ Back to docs](utils_cc_docs.md)


## P

### `Parse`

```

  // Parse week day.
  auto pos =
```

[↑ Back to docs](utils_cc_docs.md)

### `Printable`

```

std::string Printable(const std::string& s) {
  std::stringstream ss;
```

[↑ Back to docs](utils_cc_docs.md)

### `part`

```

error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
```

[↑ Back to docs](utils_cc_docs.md)

### `part_count`

```
error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
  if (part_size > 0) {
```

[↑ Back to docs](utils_cc_docs.md)

### `part_size`

```

error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count) {
```

[↑ Back to docs](utils_cc_docs.md)

### `parts`

```
        std::to_string(part_size) + " make more than " +
        std::to_string(kMaxMultipartCount) + "parts for upload");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `path`

```

std::string EncodePath(const std::string& path) {
  std::stringstream str_stream(path);
```

[↑ Back to docs](utils_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `pos`

```
bool Contains(std::string_view str, char ch) {
  return str.find(ch) != std::string::npos;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `pos_type`

```

std::streambuf::pos_type CharBuffer::seekpos(pos_type sp,
                                             std::ios_base::openmode which) {
```

[↑ Back to docs](utils_cc_docs.md)

### `prefix`

```

bool StartsWith(std::string_view str, std::string_view prefix) {
  return (str.size() >= prefix.size() &&
```

[↑ Back to docs](utils_cc_docs.md)

### `provided`

```
    return error::Error(
        "valid part size must be provided when object size is unknown");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `psize`

```
    // Calculate part size by multiple of kMinPartSize.
    double psize = std::ceil((double)object_size / kMaxMultipartCount);
    part_size = (size_...
```

[↑ Back to docs](utils_cc_docs.md)

### `push_back`

```
    for (auto& value : values) {
      headers.push_back(key + ": " + value);
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `pw_dir`

```
  if (GetEnv(home, "HOME")) return home;
  return getpwuid(getuid())->pw_dir;
#endif
```

[↑ Back to docs](utils_cc_docs.md)


## Q

### `query_string`

```
std::string Multimap::ToQueryString() const {
  std::string query_string;
  for (auto& [key, values] : map_) {
```

[↑ Back to docs](utils_cc_docs.md)


## R

### `ReadPart`

```

error::Error ReadPart(std::istream& stream, char* buf, size_t size,
                      size_t& bytes_read) {
```

[↑ Back to docs](utils_cc_docs.md)

### `read`

```
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
                      size_t& bytes_read) {
  stream.read(buf, size);
```

[↑ Back to docs](utils_cc_docs.md)

### `regex`

```
#include <ostream>
#include <regex>
#include <sstream>
```

[↑ Back to docs](utils_cc_docs.md)

### `regex_constants`

```
static const std::regex OLD_BUCKET_NAME_REGEX(
    "^[a-z0-9][a-z0-9_\\.\\-\\:]{1,61}[a-z0-9]$", std::regex_constants::icase);
static const std::regex...
```

[↑ Back to docs](utils_cc_docs.md)

### `regex_match`

```

  if (std::regex_match(bucket_name.data(), IPV4_REGEX)) {
    return error::Error("bucket name cannot be an IP address");
```

[↑ Back to docs](utils_cc_docs.md)

### `regex_replace`

```
      if (!value.empty()) value += ",";
      value += utils::Trim(std::regex_replace(v, MULTI_SPACE_REGEX, " "));
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `reinterpret_cast`

```
unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str...
```

[↑ Back to docs](utils_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `rest`

```

  // Parse rest of values.
  std::tm ltm{};
```

[↑ Back to docs](utils_cc_docs.md)

### `result`

```
                 const std::string& delimiter) {
  std::string result;
  for (const auto& value : values) {
```

[↑ Back to docs](utils_cc_docs.md)

### `return`

```
  if (input.fail()) {
    return nullptr;
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `rhs`

```

int UtcTime::Compare(const UtcTime& rhs) const {
  if (secs_ != rhs.secs_) {
```

[↑ Back to docs](utils_cc_docs.md)


## S

### `SHA`

```
  if (1 != EVP_DigestInit_ex(ctx, EVP_sha256(), nullptr)) {
    std::cerr << "failed to init SHA-256 digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](utils_cc_docs.md)

### `SUCCESS`

```

  return error::SUCCESS;
}
```

[↑ Back to docs](utils_cc_docs.md)

### `Sat`

```
static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
static const std::st...
```

[↑ Back to docs](utils_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `Sep`

```
static const std::string MONTHS[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun",
                                     "Jul", "Aug", "Sep", "Oct", "Nov",...
```

[↑ Back to docs](utils_cc_docs.md)

### `Sha256Hash`

```

std::string Sha256Hash(std::string_view str) {
  EVP_MD_CTX* ctx = EVP_MD_CTX_create();
```

[↑ Back to docs](utils_cc_docs.md)

### `StartsWith`

```

bool StartsWith(std::string_view str, std::string_view prefix) {
  return (str.size() >= prefix.size() &&
```

[↑ Back to docs](utils_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_cc_docs.md)

### `StringToBool`

```

bool StringToBool(const std::string& str) {
  std::string s = ToLower(str);
```

[↑ Back to docs](utils_cc_docs.md)

### `Sun`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `second`

```
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
                  std::chrono::microseconds(1);
  return UtcTime(toUtcSeconds(...
```

[↑ Back to docs](utils_cc_docs.md)

### `secs`

```

std::time_t UtcTime::toUtcSeconds(const std::time_t secs_local) {
  std::tm result{};
```

[↑ Back to docs](utils_cc_docs.md)

### `secs_`

```

std::time_t UtcTime::toUtcSeconds(const std::time_t secs_local) {
  std::tm result{};
```

[↑ Back to docs](utils_cc_docs.md)

### `secs_local`

```

std::time_t UtcTime::toUtcSeconds(const std::time_t secs_local) {
  std::tm result{};
```

[↑ Back to docs](utils_cc_docs.md)

### `seekdir`

```
std::streambuf::pos_type CharBuffer::seekoff(
    off_type off, std::ios_base::seekdir dir,
    std::ios_base::openmode /* which */) {
```

[↑ Back to docs](utils_cc_docs.md)

### `seekoff`

```
                                             std::ios_base::openmode which) {
  return seekoff(sp - pos_type(off_type(0)), std::ios_base::beg, which);...
```

[↑ Back to docs](utils_cc_docs.md)

### `seekpos`

```

std::streambuf::pos_type CharBuffer::seekpos(pos_type sp,
                                             std::ios_base::openmode which) {
```

[↑ Back to docs](utils_cc_docs.md)

### `setfill`

```
    if (ch < 33 || ch > 126) {
      ss << "\\x" << std::hex << std::setfill('0') << std::setw(2)
         << (ch & 0xff);
```

[↑ Back to docs](utils_cc_docs.md)

### `setg`

```
  else if (dir == std::ios_base::end)
    setg(eback(), egptr() + off, egptr());
  else if (dir == std::ios_base::beg)
```

[↑ Back to docs](utils_cc_docs.md)

### `setlocale`

```
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullptr)));
  input >> std::get_time(tm, f);
```

[↑ Back to docs](utils_cc_docs.md)

### `setw`

```
    if (ch < 33 || ch > 126) {
      ss << "\\x" << std::hex << std::setfill('0') << std::setw(2)
         << (ch & 0xff);
```

[↑ Back to docs](utils_cc_docs.md)

### `should`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `signed_headers`

```

void Multimap::GetCanonicalHeaders(std::string& signed_headers,
                                   std::string& canonical_headers) const {
```

[↑ Back to docs](utils_cc_docs.md)

### `signed_headerslist`

```
                                   std::string& canonical_headers) const {
  std::vector<std::string> signed_headerslist;
  std::map<std::string, std:...
```

[↑ Back to docs](utils_cc_docs.md)

### `size`

```
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str.size()));
}
```

[↑ Back to docs](utils_cc_docs.md)

### `size_t`

```
std::string Trim(std::string_view str, char ch) {
  std::size_t start, len;
  for (start = 0; start < str.size() && str[start] == ch; start++);
```

[↑ Back to docs](utils_cc_docs.md)

### `snprintf`

```
  for (unsigned int i = 0; i < length; ++i) {
    snprintf(buf, 3, "%02x", digest[i]);
    hash += buf;
```

[↑ Back to docs](utils_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `sort`

```

  std::sort(signed_headerslist.begin(), signed_headerslist.end());
  signed_headers = utils::Join(signed_headerslist, ";");
```

[↑ Back to docs](utils_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_cc_docs.md)

### `sscanf`

```
#ifdef _WIN32
  static_cast<void>(sscanf_s(rv, ".%lu", &ul));
#else
```

[↑ Back to docs](utils_cc_docs.md)

### `sscanf_s`

```
#ifdef _WIN32
  static_cast<void>(sscanf_s(rv, ".%lu", &ul));
#else
```

[↑ Back to docs](utils_cc_docs.md)

### `sstream`

```
#include <regex>
#include <sstream>
#include <streambuf>
```

[↑ Back to docs](utils_cc_docs.md)

### `standards`

```
    if (!std::regex_match(bucket_name.data(), BUCKET_NAME_REGEX)) {
      return error::Error("bucket name does not follow S3 standards strictly");
  ...
```

[↑ Back to docs](utils_cc_docs.md)

### `start`

```
std::string Trim(std::string_view str, char ch) {
  std::size_t start, len;
  for (start = 0; start < str.size() && str[start] == ch; start++);
```

[↑ Back to docs](utils_cc_docs.md)

### `static`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `static_cast`

```
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
               static_cast<uInt>(str.size()));
}
```

[↑ Back to docs](utils_cc_docs.md)

### `std`

```
#include <cmath>
#include <cstdio>
#include <cstdlib>
```

[↑ Back to docs](utils_cc_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_cc_docs.md)

### `str_stream`

```
std::string EncodePath(const std::string& path) {
  std::stringstream str_stream(path);
  std::string token;
```

[↑ Back to docs](utils_cc_docs.md)

### `stream`

```
#include <iosfwd>
#include <iostream>
#include <list>
```

[↑ Back to docs](utils_cc_docs.md)

### `streambuf`

```
#include <sstream>
#include <streambuf>
#include <string>
```

[↑ Back to docs](utils_cc_docs.md)

### `strftime`

```
  char buf[128];
  std::strftime(buf, 128, format, &time);
  return std::string(buf);
```

[↑ Back to docs](utils_cc_docs.md)

### `strict`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict) {
  if (Trim(bucket_name).empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `strictly`

```
    if (!std::regex_match(bucket_name.data(), BUCKET_NAME_REGEX)) {
      return error::Error("bucket name does not follow S3 standards strictly");
  ...
```

[↑ Back to docs](utils_cc_docs.md)

### `string`

```
#include <streambuf>
#include <string>
#include <type_traits>
```

[↑ Back to docs](utils_cc_docs.md)

### `string_view`

```

unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
```

[↑ Back to docs](utils_cc_docs.md)

### `stringstream`

```
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istringstream input(s);
  input.imbue(std::locale(setlocale(LC_ALL, nullpt...
```

[↑ Back to docs](utils_cc_docs.md)

### `strptime`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)

### `struct`

```
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istring...
```

[↑ Back to docs](utils_cc_docs.md)

### `substr`

```
  for (len = str.size() - start; len > 0 && str[start + len - 1] == ch; len--);
  return std::string(str.substr(start, len));
}
```

[↑ Back to docs](utils_cc_docs.md)

### `successive`

```

  // unallowed successive characters check.
  if (Contains(bucket_name, "..") || Contains(bucket_name, ".-") ||
```

[↑ Back to docs](utils_cc_docs.md)

### `suffix`

```

bool EndsWith(std::string_view str, std::string_view suffix) {
  return (str.size() >= suffix.size() &&
```

[↑ Back to docs](utils_cc_docs.md)

### `supported`

```
      return error::Error("part size " + std::to_string(part_size) +
                          " is not supported; minimum allowed 5MiB");
    }
```

[↑ Back to docs](utils_cc_docs.md)

### `system_clock`

```
UtcTime UtcTime::Now() {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
                  std::chrono::microseconds(1);
```

[↑ Back to docs](utils_cc_docs.md)


## T

### `This`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `Thu`

```
static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
static const std::st...
```

[↑ Back to docs](utils_cc_docs.md)

### `ToAmzDate`

```

std::string UtcTime::ToAmzDate() const {
  return FormatTime(getBrokenDownTime(), "%Y%m%dT%H%M%SZ");
```

[↑ Back to docs](utils_cc_docs.md)

### `ToHttpHeaderValue`

```

std::string UtcTime::ToHttpHeaderValue() const {
  const auto tm = getBrokenDownTime();
```

[↑ Back to docs](utils_cc_docs.md)

### `ToHttpHeaders`

```

std::list<std::string> Multimap::ToHttpHeaders() const {
  std::list<std::string> headers;
```

[↑ Back to docs](utils_cc_docs.md)

### `ToISO8601UTC`

```

std::string UtcTime::ToISO8601UTC() const {
  char buf[64];
```

[↑ Back to docs](utils_cc_docs.md)

### `ToLocalTime`

```

void UtcTime::ToLocalTime(std::tm& time) {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
```

[↑ Back to docs](utils_cc_docs.md)

### `ToLower`

```
bool StringToBool(const std::string& str) {
  std::string s = ToLower(str);
  if (s == "false") return false;
```

[↑ Back to docs](utils_cc_docs.md)

### `ToQueryString`

```

std::string Multimap::ToQueryString() const {
  std::string query_string;
```

[↑ Back to docs](utils_cc_docs.md)

### `ToSignerDate`

```

std::string UtcTime::ToSignerDate() const {
  return FormatTime(getBrokenDownTime(), "%Y%m%d");
```

[↑ Back to docs](utils_cc_docs.md)

### `Trim`

```

std::string Trim(std::string_view str, char ch) {
  std::size_t start, len;
```

[↑ Back to docs](utils_cc_docs.md)

### `Tue`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `tellg`

```
  }
  return (char*)(s + input.tellg());
}
```

[↑ Back to docs](utils_cc_docs.md)

### `terminate`

```
            << std::endl;
  std::terminate();

```

[↑ Back to docs](utils_cc_docs.md)

### `than`

```
  if (bucket_name.length() < 3) {
    return error::Error("bucket name cannot be less than 3 characters");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `time`

```
#include <openssl/types.h>
#include <time.h>
#include <zconf.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `time_since_epoch`

```
UtcTime UtcTime::Now() {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
                  std::chrono::microseconds(1);
```

[↑ Back to docs](utils_cc_docs.md)

### `time_t`

```

std::tm UtcTime::auxLocaltime(const std::time_t& time) {
  std::tm result{};
```

[↑ Back to docs](utils_cc_docs.md)

### `tm`

```
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
  std::istring...
```

[↑ Back to docs](utils_cc_docs.md)

### `tm_isdst`

```
#endif
  result.tm_isdst = -1;
  return std::mktime(&result);
```

[↑ Back to docs](utils_cc_docs.md)

### `tm_mday`

```
  strptime(s.substr(11).c_str(), " %Y %H:%M:%S GMT", &ltm);
  ltm.tm_mday = day.tm_mday;
  ltm.tm_mon = static_cast<int>(month);
```

[↑ Back to docs](utils_cc_docs.md)

### `tm_mon`

```
  ss << WEEK_DAYS[tm.tm_wday] << ", " << FormatTime(tm, "%d ")
     << MONTHS[tm.tm_mon] << FormatTime(tm, " %Y %H:%M:%S GMT");
  return ss.str();
```

[↑ Back to docs](utils_cc_docs.md)

### `tm_wday`

```
  std::stringstream ss;
  ss << WEEK_DAYS[tm.tm_wday] << ", " << FormatTime(tm, "%d ")
     << MONTHS[tm.tm_mon] << FormatTime(tm, " %Y %H:%M:%S GMT")...
```

[↑ Back to docs](utils_cc_docs.md)

### `to_string`

```
    if (part_size < kMinPartSize) {
      return error::Error("part size " + std::to_string(part_size) +
                          " is not supported;...
```

[↑ Back to docs](utils_cc_docs.md)

### `token`

```
  std::stringstream str_stream(path);
  std::string token;
  std::string out;
```

[↑ Back to docs](utils_cc_docs.md)

### `tolower`

```
  std::string s(str);
  std::transform(s.begin(), s.end(), s.begin(), ::tolower);
  return s;
```

[↑ Back to docs](utils_cc_docs.md)

### `transform`

```
  std::string s(str);
  std::transform(s.begin(), s.end(), s.begin(), ::tolower);
  return s;
```

[↑ Back to docs](utils_cc_docs.md)

### `true`

```
    var = value;
    return true;
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>
#include <vector>
```

[↑ Back to docs](utils_cc_docs.md)

### `types`

```
#include <openssl/evp.h>
#include <openssl/types.h>
#include <time.h>
```

[↑ Back to docs](utils_cc_docs.md)


## U

### `USERPROFILE`

```
#ifdef _WIN32
  GetEnv(home, "USERPROFILE");
  return home;
```

[↑ Back to docs](utils_cc_docs.md)

### `Unknown`

```

  std::cerr << "ABORT: Unknown bool string. This should not happen."
            << std::endl;
```

[↑ Back to docs](utils_cc_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `UtcTime`

```

std::tm UtcTime::auxLocaltime(const std::time_t& time) {
  std::tm result{};
```

[↑ Back to docs](utils_cc_docs.md)

### `uint64_t`

```
  if (object_size >= 0) {
    if (static_cast<uint64_t>(object_size) > kMaxObjectSize) {
      return error::Error("object size " + std::to_string(obj...
```

[↑ Back to docs](utils_cc_docs.md)

### `unallowed`

```

  // unallowed successive characters check.
  if (Contains(bucket_name, "..") || Contains(bucket_name, ".-") ||
```

[↑ Back to docs](utils_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `unknown`

```
    return error::Error(
        "valid part size must be provided when object size is unknown");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `unsigned`

```

unsigned long CRC32(std::string_view str) {
  return crc32(0, reinterpret_cast<const unsigned char*>(str.data()),
```

[↑ Back to docs](utils_cc_docs.md)

### `update`

```
  if (1 != EVP_DigestUpdate(ctx, str.data(), str.size())) {
    std::cerr << "failed to update digest" << std::endl;
    std::terminate();
```

[↑ Back to docs](utils_cc_docs.md)

### `upload`

```
        std::to_string(part_size) + " make more than " +
        std::to_string(kMaxMultipartCount) + "parts for upload");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `usec_now`

```
UtcTime UtcTime::Now() {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
                  std::chrono::microseconds(1);
```

[↑ Back to docs](utils_cc_docs.md)

### `usec_str`

```
  snprintf(buf, 64, "%03ld", (long int)usecs_);
  std::string usec_str(buf);
  if (usec_str.size() > 3) usec_str = usec_str.substr(0, 3);
```

[↑ Back to docs](utils_cc_docs.md)

### `usecs`

```
  char buf[64];
  snprintf(buf, 64, "%03ld", (long int)usecs_);
  std::string usec_str(buf);
```

[↑ Back to docs](utils_cc_docs.md)

### `usecs_`

```
  char buf[64];
  snprintf(buf, 64, "%03ld", (long int)usecs_);
  std::string usec_str(buf);
```

[↑ Back to docs](utils_cc_docs.md)

### `user`

```
    std::string key = ToLower(k);
    if ("authorization" == key || "user-agent" == key) continue;
    if (std::find(signed_headerslist.begin(), signe...
```

[↑ Back to docs](utils_cc_docs.md)

### `utils`

```

#include "miniocpp/utils.h"

```

[↑ Back to docs](utils_cc_docs.md)


## V

### `Validate`

```

  // Validate week day.
  auto t = auxLocaltime(std::mktime(&ltm));
```

[↑ Back to docs](utils_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_cc_docs.md)

### `valid`

```
    return error::Error(
        "Bucket name contains invalid successive characters '..', '.-' or "
        "'-.'");
```

[↑ Back to docs](utils_cc_docs.md)

### `value`

```
bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
    var = value;
```

[↑ Back to docs](utils_cc_docs.md)

### `values`

```

std::string Join(const std::list<std::string>& values,
                 const std::string& delimiter) {
```

[↑ Back to docs](utils_cc_docs.md)

### `var`

```

bool GetEnv(std::string& var, const char* name) {
  if (const char* value = std::getenv(name)) {
```

[↑ Back to docs](utils_cc_docs.md)

### `vector`

```
#include <type_traits>
#include <vector>

```

[↑ Back to docs](utils_cc_docs.md)

### `void`

```

void UtcTime::ToLocalTime(std::tm& time) {
  auto usec_now = std::chrono::system_clock::now().time_since_epoch() /
```

[↑ Back to docs](utils_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `WEEK_DAYS`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_cc_docs.md)

### `Wed`

```

static const std::string WEEK_DAYS[] = {"Sun", "Mon", "Tue", "Wed",
                                        "Thu", "Fri", "Sat"};
```

[↑ Back to docs](utils_cc_docs.md)

### `Windows`

```
#ifdef _WIN32
// strptime is defined here because it's not available on Windows.
static char* strptime(const char* s, const char* f, struct tm* tm) {
```

[↑ Back to docs](utils_cc_docs.md)

### `week`

```

  // Parse week day.
  auto pos =
```

[↑ Back to docs](utils_cc_docs.md)

### `week_day`

```
  if (s.at(4) != ' ') return UtcTime();
  auto week_day = pos - std::begin(WEEK_DAYS);

```

[↑ Back to docs](utils_cc_docs.md)

### `when`

```
    return error::Error(
        "valid part size must be provided when object size is unknown");
  }
```

[↑ Back to docs](utils_cc_docs.md)

### `which`

```
std::streambuf::pos_type CharBuffer::seekpos(pos_type sp,
                                             std::ios_base::openmode which) {
  return seeko...
```

[↑ Back to docs](utils_cc_docs.md)

### `while`

```
  std::string out;
  while (std::getline(str_stream, token, '/')) {
    if (!token.empty()) {
```

[↑ Back to docs](utils_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_cc_docs.md)


## Z

### `zconf`

```
#include <time.h>
#include <zconf.h>
#include <zlib.h>
```

[↑ Back to docs](utils_cc_docs.md)

### `zlib`

```
#include <zconf.h>
#include <zlib.h>

```

[↑ Back to docs](utils_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
