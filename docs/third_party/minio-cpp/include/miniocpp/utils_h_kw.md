# Keywords Index: utils.h

**Source:** `third_party/minio-cpp/include/miniocpp/utils.h`
**Total Keywords:** 252

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `Add`

```

  void Add(std::time_t seconds) { secs_ += seconds; }

```

[↑ Back to docs](utils_h_docs.md)

### `AddAll`

```

  void AddAll(const Multimap& headers);

```

[↑ Back to docs](utils_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `after`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `also`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `array`

```
/**
 * CharBuffer represents stream buffer wrapping character array and its size.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `auto`

```
#if __cplusplus >= 202002L
  auto operator<=>(const UtcTime& rhs) const { return Compare(rhs); }
#endif
```

[↑ Back to docs](utils_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_h_docs.md)

### `Base64`

```

// Base64Encode encodes string to base64.
std::string Base64Encode(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `Base64Encode`

```

// Base64Encode encodes string to base64.
std::string Base64Encode(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `BoolToString`

```

// BoolToString converts bool to string.
inline const char* BoolToString(bool b) { return b ? "true" : "false"; }
```

[↑ Back to docs](utils_h_docs.md)

### `base64`

```

// Base64Encode encodes string to base64.
std::string Base64Encode(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `bool`

```
// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);

```

[↑ Back to docs](utils_h_docs.md)

### `bucket_name`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
```

[↑ Back to docs](utils_h_docs.md)

### `buf`

```
#include <set>
#include <streambuf>
#include <string>
```

[↑ Back to docs](utils_h_docs.md)

### `buffer`

```
/**
 * CharBuffer represents stream buffer wrapping character array and its size.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `bytes_read`

```
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
                      size_t& bytes_read);
error::Error CalcPartInfo(long object_s...
```

[↑ Back to docs](utils_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `CRC32`

```

unsigned long CRC32(std::string_view str);

```

[↑ Back to docs](utils_h_docs.md)

### `CalcPartInfo`

```
                      size_t& bytes_read);
error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count);
```

[↑ Back to docs](utils_h_docs.md)

### `CharBuffer`

```
/**
 * CharBuffer represents stream buffer wrapping character array and its size.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `CheckBucketName`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
```

[↑ Back to docs](utils_h_docs.md)

### `CheckNonEmptyString`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `Compare`

```

  int Compare(const UtcTime& rhs) const;

```

[↑ Back to docs](utils_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `Contains`

```

// Contains returns whether str has ch.
bool Contains(std::string_view str, char ch);
```

[↑ Back to docs](utils_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](utils_h_docs.md)

### `canonical_headers`

```
  void GetCanonicalHeaders(std::string& signed_headers,
                           std::string& canonical_headers) const;

```

[↑ Back to docs](utils_h_docs.md)

### `case`

```

// ToLower converts string to lower case.
std::string ToLower(const std::string& str);
```

[↑ Back to docs](utils_h_docs.md)

### `char`

```
// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);

```

[↑ Back to docs](utils_h_docs.md)

### `character`

```

// Trim trims leading and trailing character of a string.
std::string Trim(std::string_view str, char ch = ' ');
```

[↑ Back to docs](utils_h_docs.md)

### `checks`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `class`

```
 */
class UtcTime {
 private:
```

[↑ Back to docs](utils_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `computes`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `const`

```

inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
```

[↑ Back to docs](utils_h_docs.md)

### `constexpr`

```

inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
```

[↑ Back to docs](utils_h_docs.md)

### `converts`

```

// StringToBool converts string to bool.
bool StringToBool(const std::string& str);
```

[↑ Back to docs](utils_h_docs.md)

### `copies`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_h_docs.md)

### `ctime`

```

#include <ctime>
#include <ios>
```

[↑ Back to docs](utils_h_docs.md)


## D

### `data`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `date`

```
/**
 * UtcTime represents date and time in UTC timezone.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `default`

```
 public:
  UtcTime() = default;

```

[↑ Back to docs](utils_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_UTILS_H_INCLUDED
#define MINIO_CPP_UTILS_H_INCLUDED

```

[↑ Back to docs](utils_h_docs.md)

### `delimiter`

```

// Join returns a string of joined values by delimiter.
std::string Join(const std::list<std::string>& values,
```

[↑ Back to docs](utils_h_docs.md)

### `dictionary`

```
/**
 * Multimap represents dictionary of keys and their multiple values.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `dir`

```
  virtual pos_type seekoff(
      off_type off, std::ios_base::seekdir dir,
      std::ios_base::openmode which = std::ios_base::in) override;
```

[↑ Back to docs](utils_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_h_docs.md)

### `does`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)


## E

### `EncodePath`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `EndsWith`

```

// EndsWith returns whether str ends with suffix or not.
bool EndsWith(std::string_view str, std::string_view suffix);
```

[↑ Back to docs](utils_h_docs.md)

### `Equal`

```

  bool Equal(const UtcTime& rhs) const { return Compare(rhs) == 0; }

```

[↑ Back to docs](utils_h_docs.md)

### `Error`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
```

[↑ Back to docs](utils_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `empty`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `encoded`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `encodes`

```

// Base64Encode encodes string to base64.
std::string Base64Encode(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `encoding`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `endif`

```
#include <pwd.h>
#endif

```

[↑ Back to docs](utils_h_docs.md)

### `ends`

```

// EndsWith returns whether str ends with suffix or not.
bool EndsWith(std::string_view str, std::string_view suffix);
```

[↑ Back to docs](utils_h_docs.md)

### `environment`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `error`

```

#include "error.h"

```

[↑ Back to docs](utils_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `explicit`

```

  explicit operator bool() const { return secs_ != 0 && usecs_ != 0; }

```

[↑ Back to docs](utils_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)


## F

### `FormatTime`

```

// FormatTime formats time as per format.
std::string FormatTime(const std::tm& time, const char* format);
```

[↑ Back to docs](utils_h_docs.md)

### `FromHttpHeaderValue`

```

  static UtcTime FromHttpHeaderValue(const char* value);

```

[↑ Back to docs](utils_h_docs.md)

### `FromISO8601UTC`

```

  static UtcTime FromISO8601UTC(const char* value);

```

[↑ Back to docs](utils_h_docs.md)

### `false`

```
// BoolToString converts bool to string.
inline const char* BoolToString(bool b) { return b ? "true" : "false"; }

```

[↑ Back to docs](utils_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `format`

```

// FormatTime formats time as per format.
std::string FormatTime(const std::tm& time, const char* format);
```

[↑ Back to docs](utils_h_docs.md)

### `formats`

```

// FormatTime formats time as per format.
std::string FormatTime(const std::tm& time, const char* format);
```

[↑ Back to docs](utils_h_docs.md)

### `friend`

```

  friend std::ostream& operator<<(std::ostream& s, const UtcTime& v) {
    return s << v.ToISO8601UTC();
```

[↑ Back to docs](utils_h_docs.md)


## G

### `Get`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `GetCanonicalHeaders`

```

  void GetCanonicalHeaders(std::string& signed_headers,
                           std::string& canonical_headers) const;
```

[↑ Back to docs](utils_h_docs.md)

### `GetCanonicalQueryString`

```

  std::string GetCanonicalQueryString() const;
};  // class Multimap
```

[↑ Back to docs](utils_h_docs.md)

### `GetEnv`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `GetFront`

```

  std::string GetFront(std::string_view key) const;

```

[↑ Back to docs](utils_h_docs.md)

### `GetHomeDir`

```

std::string GetHomeDir();

```

[↑ Back to docs](utils_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)


## H

### `has`

```

// Contains returns whether str has ch.
bool Contains(std::string_view str, char ch);
```

[↑ Back to docs](utils_h_docs.md)

### `hash`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `headers`

```
  Multimap() = default;
  Multimap(const Multimap& headers) = default;
  Multimap& operator=(const Multimap& headers) = default;
```

[↑ Back to docs](utils_h_docs.md)

### `hex`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](utils_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](utils_h_docs.md)

### `Int`

```

unsigned int Int(std::string_view str);

```

[↑ Back to docs](utils_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_UTILS_H_INCLUDED
#define MINIO_CPP_UTILS_H_INCLUDED
```

[↑ Back to docs](utils_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `include`

```

#include <stdint.h>

```

[↑ Back to docs](utils_h_docs.md)

### `inline`

```

inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
```

[↑ Back to docs](utils_h_docs.md)

### `int`

```

#include <stdint.h>

```

[↑ Back to docs](utils_h_docs.md)

### `into`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `ios`

```
#include <ctime>
#include <ios>
#include <list>
```

[↑ Back to docs](utils_h_docs.md)

### `ios_base`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)

### `istream`

```
error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
 ...
```

[↑ Back to docs](utils_h_docs.md)

### `its`

```
/**
 * CharBuffer represents stream buffer wrapping character array and its size.
 */
```

[↑ Back to docs](utils_h_docs.md)


## J

### `Join`

```

// Join returns a string of joined values by delimiter.
std::string Join(const std::list<std::string>& values,
```

[↑ Back to docs](utils_h_docs.md)

### `joined`

```

// Join returns a string of joined values by delimiter.
std::string Join(const std::list<std::string>& values,
```

[↑ Back to docs](utils_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `Keys`

```

  std::list<std::string> Keys() const;

```

[↑ Back to docs](utils_h_docs.md)

### `key`

```
/**
 * Multimap represents dictionary of keys and their multiple values.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `keys`

```
/**
 * Multimap represents dictionary of keys and their multiple values.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `keys_`

```
  std::map<std::string, std::set<std::string>> map_;
  std::map<std::string, std::set<std::string>> keys_;

```

[↑ Back to docs](utils_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `leading`

```

// Trim trims leading and trailing character of a string.
std::string Trim(std::string_view str, char ch = ' ');
```

[↑ Back to docs](utils_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](utils_h_docs.md)

### `list`

```
#include <ios>
#include <list>
#include <map>
```

[↑ Back to docs](utils_h_docs.md)

### `long`

```

unsigned long CRC32(std::string_view str);

```

[↑ Back to docs](utils_h_docs.md)

### `lower`

```

// ToLower converts string to lower case.
std::string ToLower(const std::string& str);
```

[↑ Back to docs](utils_h_docs.md)


## M

### `MD5`

```

// Md5sumHash computes MD5 of data and return hash as Base64 encoded value.
std::string Md5sumHash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `MINIO_CPP_UTILS_H_INCLUDED`

```

#ifndef MINIO_CPP_UTILS_H_INCLUDED
#define MINIO_CPP_UTILS_H_INCLUDED
```

[↑ Back to docs](utils_h_docs.md)

### `Md5sumHash`

```

// Md5sumHash computes MD5 of data and return hash as Base64 encoded value.
std::string Md5sumHash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `Multimap`

```
/**
 * Multimap represents dictionary of keys and their multiple values.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `map`

```
#include <list>
#include <map>
#include <set>
```

[↑ Back to docs](utils_h_docs.md)

### `map_`

```
 private:
  std::map<std::string, std::set<std::string>> map_;
  std::map<std::string, std::set<std::string>> keys_;
```

[↑ Back to docs](utils_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `minio`

```

namespace minio::utils {

```

[↑ Back to docs](utils_h_docs.md)

### `multiple`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)


## N

### `Now`

```

  static UtcTime Now();

```

[↑ Back to docs](utils_h_docs.md)

### `name`

```

namespace minio::utils {

```

[↑ Back to docs](utils_h_docs.md)

### `namespace`

```

namespace minio::utils {

```

[↑ Back to docs](utils_h_docs.md)

### `normalizes`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)


## O

### `object_size`

```
                      size_t& bytes_read);
error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count);
```

[↑ Back to docs](utils_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_h_docs.md)

### `off`

```

  virtual pos_type seekoff(
      off_type off, std::ios_base::seekdir dir,
```

[↑ Back to docs](utils_h_docs.md)

### `off_type`

```
  virtual pos_type seekoff(
      off_type off, std::ios_base::seekdir dir,
      std::ios_base::openmode which = std::ios_base::in) override;
```

[↑ Back to docs](utils_h_docs.md)

### `openmode`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)

### `operator`

```

  explicit operator bool() const { return secs_ != 0 && usecs_ != 0; }

```

[↑ Back to docs](utils_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)

### `ostream`

```

  friend std::ostream& operator<<(std::ostream& s, const UtcTime& v) {
    return s << v.ToISO8601UTC();
```

[↑ Back to docs](utils_h_docs.md)

### `override`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)


## P

### `Printable`

```

std::string Printable(const std::string& s);

```

[↑ Back to docs](utils_h_docs.md)

### `part_count`

```
error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count);

```

[↑ Back to docs](utils_h_docs.md)

### `part_size`

```
                      size_t& bytes_read);
error::Error CalcPartInfo(long object_size, size_t& part_size,
                          long& part_count);
```

[↑ Back to docs](utils_h_docs.md)

### `parts`

```

inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
```

[↑ Back to docs](utils_h_docs.md)

### `path`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `pos_type`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)

### `prefix`

```

// StartsWith returns whether str starts with prefix or not.
bool StartsWith(std::string_view str, std::string_view prefix);
```

[↑ Back to docs](utils_h_docs.md)

### `private`

```
class UtcTime {
 private:
  std::time_t secs_ = {};
```

[↑ Back to docs](utils_h_docs.md)

### `public`

```

 public:
  UtcTime() = default;
```

[↑ Back to docs](utils_h_docs.md)

### `pwd`

```
#ifndef _WIN32
#include <pwd.h>
#endif
```

[↑ Back to docs](utils_h_docs.md)


## R

### `ReadPart`

```
error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
 ...
```

[↑ Back to docs](utils_h_docs.md)

### `represents`

```
/**
 * UtcTime represents date and time in UTC timezone.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `return`

```
// BoolToString converts bool to string.
inline const char* BoolToString(bool b) { return b ? "true" : "false"; }

```

[↑ Back to docs](utils_h_docs.md)

### `returns`

```

// StartsWith returns whether str starts with prefix or not.
bool StartsWith(std::string_view str, std::string_view prefix);
```

[↑ Back to docs](utils_h_docs.md)

### `rhs`

```

  int Compare(const UtcTime& rhs) const;

```

[↑ Back to docs](utils_h_docs.md)


## S

### `SHA`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](utils_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `Sha256Hash`

```
// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);

```

[↑ Back to docs](utils_h_docs.md)

### `Sha256hash`

```

// Sha256hash computes SHA-256 of data and return hash as hex encoded value.
std::string Sha256Hash(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `StartsWith`

```

// StartsWith returns whether str starts with prefix or not.
bool StartsWith(std::string_view str, std::string_view prefix);
```

[↑ Back to docs](utils_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](utils_h_docs.md)

### `StringToBool`

```

// StringToBool converts string to bool.
bool StringToBool(const std::string& str);
```

[↑ Back to docs](utils_h_docs.md)

### `seconds`

```

  void Add(std::time_t seconds) { secs_ += seconds; }

```

[↑ Back to docs](utils_h_docs.md)

### `secs`

```
 private:
  std::time_t secs_ = {};
  long usecs_ = 0L;
```

[↑ Back to docs](utils_h_docs.md)

### `secs_`

```
 private:
  std::time_t secs_ = {};
  long usecs_ = 0L;
```

[↑ Back to docs](utils_h_docs.md)

### `seekdir`

```
  virtual pos_type seekoff(
      off_type off, std::ios_base::seekdir dir,
      std::ios_base::openmode which = std::ios_base::in) override;
```

[↑ Back to docs](utils_h_docs.md)

### `seekoff`

```

  virtual pos_type seekoff(
      off_type off, std::ios_base::seekdir dir,
```

[↑ Back to docs](utils_h_docs.md)

### `seekpos`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)

### `set`

```
#include <map>
#include <set>
#include <streambuf>
```

[↑ Back to docs](utils_h_docs.md)

### `setg`

```
struct CharBuffer : std::streambuf {
  CharBuffer(char* buf, size_t size) { this->setg(buf, buf, buf + size); }
  virtual ~CharBuffer();
```

[↑ Back to docs](utils_h_docs.md)

### `signed_headers`

```

  void GetCanonicalHeaders(std::string& signed_headers,
                           std::string& canonical_headers) const;
```

[↑ Back to docs](utils_h_docs.md)

### `size`

```
error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
 ...
```

[↑ Back to docs](utils_h_docs.md)

### `size_t`

```
error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
 ...
```

[↑ Back to docs](utils_h_docs.md)

### `slashes`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utils_h_docs.md)

### `starts`

```

// StartsWith returns whether str starts with prefix or not.
bool StartsWith(std::string_view str, std::string_view prefix);
```

[↑ Back to docs](utils_h_docs.md)

### `static`

```

  static std::tm auxLocaltime(const std::time_t& time);
  std::tm getBrokenDownTime() const { return auxLocaltime(secs_); }
```

[↑ Back to docs](utils_h_docs.md)

### `std`

```

#include <stdint.h>

```

[↑ Back to docs](utils_h_docs.md)

### `stdint`

```

#include <stdint.h>

```

[↑ Back to docs](utils_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utils_h_docs.md)

### `stream`

```
#include <set>
#include <streambuf>
#include <string>
```

[↑ Back to docs](utils_h_docs.md)

### `streambuf`

```
#include <set>
#include <streambuf>
#include <string>
```

[↑ Back to docs](utils_h_docs.md)

### `strict`

```

error::Error CheckBucketName(std::string_view bucket_name, bool strict = false);
error::Error ReadPart(std::istream& stream, char* buf, size_t size,
```

[↑ Back to docs](utils_h_docs.md)

### `string`

```
#include <streambuf>
#include <string>
#include <vector>
```

[↑ Back to docs](utils_h_docs.md)

### `string_view`

```

unsigned long CRC32(std::string_view str);

```

[↑ Back to docs](utils_h_docs.md)

### `struct`

```
 */
struct CharBuffer : std::streambuf {
  CharBuffer(char* buf, size_t size) { this->setg(buf, buf, buf + size); }
```

[↑ Back to docs](utils_h_docs.md)

### `substr`

```

// Contains returns whether str has substr.
bool Contains(std::string_view str, std::string_view substr);
```

[↑ Back to docs](utils_h_docs.md)

### `suffix`

```

// EndsWith returns whether str ends with suffix or not.
bool EndsWith(std::string_view str, std::string_view suffix);
```

[↑ Back to docs](utils_h_docs.md)


## T

### `ToAmzDate`

```

  std::string ToAmzDate() const;

```

[↑ Back to docs](utils_h_docs.md)

### `ToHttpHeaderValue`

```

  std::string ToHttpHeaderValue() const;

```

[↑ Back to docs](utils_h_docs.md)

### `ToHttpHeaders`

```

  std::list<std::string> ToHttpHeaders() const;

```

[↑ Back to docs](utils_h_docs.md)

### `ToISO8601UTC`

```

  std::string ToISO8601UTC() const;

```

[↑ Back to docs](utils_h_docs.md)

### `ToLocalTime`

```

  void ToLocalTime(std::tm& time);

```

[↑ Back to docs](utils_h_docs.md)

### `ToLower`

```

// ToLower converts string to lower case.
std::string ToLower(const std::string& str);
```

[↑ Back to docs](utils_h_docs.md)

### `ToQueryString`

```

  std::string ToQueryString() const;

```

[↑ Back to docs](utils_h_docs.md)

### `ToSignerDate`

```

  std::string ToSignerDate() const;

```

[↑ Back to docs](utils_h_docs.md)

### `Trim`

```

// Trim trims leading and trailing character of a string.
std::string Trim(std::string_view str, char ch = ' ');
```

[↑ Back to docs](utils_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `their`

```
/**
 * Multimap represents dictionary of keys and their multiple values.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `time`

```

#include <ctime>
#include <ios>
```

[↑ Back to docs](utils_h_docs.md)

### `time_t`

```
 private:
  std::time_t secs_ = {};
  long usecs_ = 0L;
```

[↑ Back to docs](utils_h_docs.md)

### `timezone`

```
/**
 * UtcTime represents date and time in UTC timezone.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `trailing`

```

// Trim trims leading and trailing character of a string.
std::string Trim(std::string_view str, char ch = ' ');
```

[↑ Back to docs](utils_h_docs.md)

### `trimming`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `trims`

```

// Trim trims leading and trailing character of a string.
std::string Trim(std::string_view str, char ch = ' ');
```

[↑ Back to docs](utils_h_docs.md)

### `true`

```
// BoolToString converts bool to string.
inline const char* BoolToString(bool b) { return b ? "true" : "false"; }

```

[↑ Back to docs](utils_h_docs.md)


## U

### `URL`

```

// EncodePath does URL encoding of path. It also normalizes multiple slashes.
std::string EncodePath(const std::string& path);
```

[↑ Back to docs](utils_h_docs.md)

### `UTC`

```
/**
 * UtcTime represents date and time in UTC timezone.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `UtcTime`

```
/**
 * UtcTime represents date and time in UTC timezone.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `uint64_t`

```
inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
i...
```

[↑ Back to docs](utils_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `unsigned`

```

inline constexpr unsigned int kMaxMultipartCount = 10000;      // 10000 parts
inline constexpr uint64_t kMaxObjectSize = 5'497'558'138'880;  // 5TiB
```

[↑ Back to docs](utils_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `usecs`

```
  std::time_t secs_ = {};
  long usecs_ = 0L;

```

[↑ Back to docs](utils_h_docs.md)

### `usecs_`

```
  std::time_t secs_ = {};
  long usecs_ = 0L;

```

[↑ Back to docs](utils_h_docs.md)

### `utils`

```

namespace minio::utils {

```

[↑ Back to docs](utils_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_h_docs.md)

### `value`

```

// Join returns a string of joined values by delimiter.
std::string Join(const std::list<std::string>& values,
```

[↑ Back to docs](utils_h_docs.md)

### `values`

```

// Join returns a string of joined values by delimiter.
std::string Join(const std::list<std::string>& values,
```

[↑ Back to docs](utils_h_docs.md)

### `var`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `variable`

```

// GetEnv copies the environment variable name into var
bool GetEnv(std::string& var, const char* name);
```

[↑ Back to docs](utils_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](utils_h_docs.md)

### `virtual`

```
  CharBuffer(char* buf, size_t size) { this->setg(buf, buf, buf + size); }
  virtual ~CharBuffer();

```

[↑ Back to docs](utils_h_docs.md)

### `void`

```

  void Add(std::time_t seconds) { secs_ += seconds; }

```

[↑ Back to docs](utils_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utils_h_docs.md)

### `whether`

```

// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
```

[↑ Back to docs](utils_h_docs.md)

### `which`

```

  virtual pos_type seekpos(pos_type sp, std::ios_base::openmode which) override;

```

[↑ Back to docs](utils_h_docs.md)

### `whitespaces`

```
// CheckNonEmptyString checks whether string is not empty after trimming
// whitespaces.
bool CheckNonEmptyString(std::string_view str);
```

[↑ Back to docs](utils_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)

### `wrapping`

```
/**
 * CharBuffer represents stream buffer wrapping character array and its size.
 */
```

[↑ Back to docs](utils_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utils_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utils_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utils_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
