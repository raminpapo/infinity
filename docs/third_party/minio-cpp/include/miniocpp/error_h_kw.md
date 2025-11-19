# Keywords Index: error.h

**Source:** `third_party/minio-cpp/include/miniocpp/error.h`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `args`

```
template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
  return T_RESULT{Error(std::forward<TA>(args)...)};
```

[↑ Back to docs](error_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](error_h_docs.md)

### `bool`

```
  const std::string& String() const { return msg_; }
  explicit operator bool() const { return !msg_.empty(); }

```

[↑ Back to docs](error_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](error_h_docs.md)

### `class`

```

class Error {
 private:
```

[↑ Back to docs](error_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `const`

```

  Error(const Error&) = default;
  Error(Error&& v) = default;
```

[↑ Back to docs](error_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](error_h_docs.md)


## D

### `default`

```
 public:
  Error() = default;

```

[↑ Back to docs](error_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_ERROR_H_INCLUDED
#define MINIO_CPP_ERROR_H_INCLUDED

```

[↑ Back to docs](error_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](error_h_docs.md)


## E

### `Error`

```

class Error {
 private:
```

[↑ Back to docs](error_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `empty`

```
  const std::string& String() const { return msg_; }
  explicit operator bool() const { return !msg_.empty(); }

```

[↑ Back to docs](error_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_ERROR_H_INCLUDED

```

[↑ Back to docs](error_h_docs.md)

### `error`

```

namespace minio::error {

```

[↑ Back to docs](error_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `explicit`

```

  explicit Error(std::string msg) : msg_(std::move(msg)) {}

```

[↑ Back to docs](error_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `extern`

```

extern const Error SUCCESS;

```

[↑ Back to docs](error_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `forward`

```
inline T_RESULT make(TA&&... args) {
  return T_RESULT{Error(std::forward<TA>(args)...)};
}
```

[↑ Back to docs](error_h_docs.md)

### `friend`

```

  friend std::ostream& operator<<(std::ostream& s, const Error& e) {
    return s << e.msg_;
```

[↑ Back to docs](error_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)


## H

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](error_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](error_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_ERROR_H_INCLUDED
#define MINIO_CPP_ERROR_H_INCLUDED
```

[↑ Back to docs](error_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `include`

```

#include <ostream>
#include <string>
```

[↑ Back to docs](error_h_docs.md)

### `inline`

```
template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
  return T_RESULT{Error(std::forward<TA>(args)...)};
```

[↑ Back to docs](error_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](error_h_docs.md)


## M

### `MINIO_CPP_ERROR_H_INCLUDED`

```

#ifndef MINIO_CPP_ERROR_H_INCLUDED
#define MINIO_CPP_ERROR_H_INCLUDED
```

[↑ Back to docs](error_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `make`

```
template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
  return T_RESULT{Error(std::forward<TA>(args)...)};
```

[↑ Back to docs](error_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `minio`

```

namespace minio::error {

```

[↑ Back to docs](error_h_docs.md)

### `move`

```

  explicit Error(std::string msg) : msg_(std::move(msg)) {}

```

[↑ Back to docs](error_h_docs.md)

### `msg`

```
 private:
  std::string msg_;

```

[↑ Back to docs](error_h_docs.md)

### `msg_`

```
 private:
  std::string msg_;

```

[↑ Back to docs](error_h_docs.md)


## N

### `namespace`

```

namespace minio::error {

```

[↑ Back to docs](error_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](error_h_docs.md)

### `operator`

```

  Error& operator=(const Error&) = default;
  Error& operator=(Error&& v) = default;
```

[↑ Back to docs](error_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)

### `ostream`

```

#include <ostream>
#include <string>
```

[↑ Back to docs](error_h_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)

### `private`

```
class Error {
 private:
  std::string msg_;
```

[↑ Back to docs](error_h_docs.md)

### `public`

```

 public:
  Error() = default;
```

[↑ Back to docs](error_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `return`

```

  const std::string& String() const { return msg_; }
  explicit operator bool() const { return !msg_.empty(); }
```

[↑ Back to docs](error_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](error_h_docs.md)

### `SUCCESS`

```

extern const Error SUCCESS;

```

[↑ Back to docs](error_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](error_h_docs.md)

### `String`

```

  const std::string& String() const { return msg_; }
  explicit operator bool() const { return !msg_.empty(); }
```

[↑ Back to docs](error_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](error_h_docs.md)

### `std`

```
 private:
  std::string msg_;

```

[↑ Back to docs](error_h_docs.md)

### `string`

```
#include <ostream>
#include <string>
#include <type_traits>
```

[↑ Back to docs](error_h_docs.md)


## T

### `T_RESULT`

```

template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
```

[↑ Back to docs](error_h_docs.md)

### `template`

```

template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
```

[↑ Back to docs](error_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `type_traits`

```
#include <string>
#include <type_traits>

```

[↑ Back to docs](error_h_docs.md)

### `typename`

```

template <typename T_RESULT, typename... TA>
inline T_RESULT make(TA&&... args) {
```

[↑ Back to docs](error_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](error_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](error_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](error_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](error_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](error_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](error_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
