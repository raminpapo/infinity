# Keywords Index: client.h

**Source:** `third_party/minio-cpp/include/miniocpp/client.h`
**Total Keywords:** 153

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `aka`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `args`

```

#include "args.h"
#include "baseclient.h"
```

[↑ Back to docs](client_h_docs.md)

### `args_`

```
  Client* client_ = nullptr;
  ListObjectsArgs args_;
  bool failed_ = false;
```

[↑ Back to docs](client_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](client_h_docs.md)

### `BaseClient`

```
 */
class Client : public BaseClient {
 protected:
```

[↑ Back to docs](client_h_docs.md)

### `BaseUrl`

```
 public:
  explicit Client(BaseUrl& base_url, creds::Provider* const provider = nullptr);
  ~Client() = default;
```

[↑ Back to docs](client_h_docs.md)

### `base_url`

```
 public:
  explicit Client(BaseUrl& base_url, creds::Provider* const provider = nullptr);
  ~Client() = default;
```

[↑ Back to docs](client_h_docs.md)

### `baseclient`

```
#include "args.h"
#include "baseclient.h"
#include "error.h"
```

[↑ Back to docs](client_h_docs.md)

### `bool`

```
  ListObjectsArgs args_;
  bool failed_ = false;
  ListObjectsResponse resp_;
```

[↑ Back to docs](client_h_docs.md)

### `bucket`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `buf`

```
  PutObjectResponse PutObject(PutObjectArgs args, std::string& upload_id,
                              char* buf);

```

[↑ Back to docs](client_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `CalculatePartCount`

```
 protected:
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
```

[↑ Back to docs](client_h_docs.md)

### `Client`

```

class Client;

```

[↑ Back to docs](client_h_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `ComposeObject`

```
                                        std::list<ComposeSource> sources);
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `ComposeObjectArgs`

```
                                        std::list<ComposeSource> sources);
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `ComposeObjectResponse`

```
                                        std::list<ComposeSource> sources);
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `ComposeSource`

```
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
  ComposeObject...
```

[↑ Back to docs](client_h_docs.md)

### `CopyObject`

```
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args);
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse Download...
```

[↑ Back to docs](client_h_docs.md)

### `CopyObjectArgs`

```
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args);
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse Download...
```

[↑ Back to docs](client_h_docs.md)

### `CopyObjectResponse`

```
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args);
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse Download...
```

[↑ Back to docs](client_h_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](client_h_docs.md)

### `char`

```
  PutObjectResponse PutObject(PutObjectArgs args, std::string& upload_id,
                              char* buf);

```

[↑ Back to docs](client_h_docs.md)

### `class`

```

class Client;

```

[↑ Back to docs](client_h_docs.md)

### `client`

```
#include "args.h"
#include "baseclient.h"
#include "error.h"
```

[↑ Back to docs](client_h_docs.md)

### `client_`

```
 private:
  Client* client_ = nullptr;
  ListObjectsArgs args_;
```

[↑ Back to docs](client_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `const`

```
  explicit ListObjectsResult(error::Error err);
  ListObjectsResult(Client* const client, const ListObjectsArgs& args);
  ListObjectsResult(Client* co...
```

[↑ Back to docs](client_h_docs.md)

### `contents`

```
  Item& operator*() const { return *itr_; }
  explicit operator bool() const { return itr_ != resp_.contents.end(); }

```

[↑ Back to docs](client_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_h_docs.md)

### `creds`

```
 public:
  explicit Client(BaseUrl& base_url, creds::Provider* const provider = nullptr);
  ~Client() = default;
```

[↑ Back to docs](client_h_docs.md)

### `curr`

```
  ListObjectsResult operator++(int) {
    ListObjectsResult curr = *this;
    ++(*this);
```

[↑ Back to docs](client_h_docs.md)


## D

### `DeleteError`

```
  RemoveObjectsResponse resp_;
  std::list<DeleteError>::iterator itr_;

```

[↑ Back to docs](client_h_docs.md)

### `DownloadObject`

```
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse DownloadObject(DownloadObjectArgs args);
  ListObjectsResult ListObject...
```

[↑ Back to docs](client_h_docs.md)

### `DownloadObjectArgs`

```
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse DownloadObject(DownloadObjectArgs args);
  ListObjectsResult ListObject...
```

[↑ Back to docs](client_h_docs.md)

### `DownloadObjectResponse`

```
  CopyObjectResponse CopyObject(CopyObjectArgs args);
  DownloadObjectResponse DownloadObject(DownloadObjectArgs args);
  ListObjectsResult ListObject...
```

[↑ Back to docs](client_h_docs.md)

### `default`

```
  ListObjectsResult(Client* const client, ListObjectsArgs&& args);
  ~ListObjectsResult() = default;

```

[↑ Back to docs](client_h_docs.md)

### `define`

```
#ifndef MINIO_CPP_CLIENT_H_INCLUDED
#define MINIO_CPP_CLIENT_H_INCLUDED

```

[↑ Back to docs](client_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](client_h_docs.md)

### `done_`

```
  RemoveObjectsArgs args_;
  bool done_ = false;
  RemoveObjectsResponse resp_;
```

[↑ Back to docs](client_h_docs.md)


## E

### `Error`

```
 public:
  explicit ListObjectsResult(error::Error err);
  ListObjectsResult(Client* const client, const ListObjectsArgs& args);
```

[↑ Back to docs](client_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `end`

```
  Item& operator*() const { return *itr_; }
  explicit operator bool() const { return itr_ != resp_.contents.end(); }

```

[↑ Back to docs](client_h_docs.md)

### `endif`

```

#endif  // MINIO_CPP_CLIENT_H_INCLUDED

```

[↑ Back to docs](client_h_docs.md)

### `err`

```
#include "baseclient.h"
#include "error.h"
#include "providers.h"
```

[↑ Back to docs](client_h_docs.md)

### `error`

```
#include "baseclient.h"
#include "error.h"
#include "providers.h"
```

[↑ Back to docs](client_h_docs.md)

### `errors`

```
  DeleteError& operator*() const { return *itr_; }
  explicit operator bool() const { return itr_ != resp_.errors.end(); }
  RemoveObjectsResult& oper...
```

[↑ Back to docs](client_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `explicit`

```
 public:
  explicit ListObjectsResult(error::Error err);
  ListObjectsResult(Client* const client, const ListObjectsArgs& args);
```

[↑ Back to docs](client_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)


## F

### `failed_`

```
  ListObjectsArgs args_;
  bool failed_ = false;
  ListObjectsResponse resp_;
```

[↑ Back to docs](client_h_docs.md)

### `false`

```
  ListObjectsArgs args_;
  bool failed_ = false;
  ListObjectsResponse resp_;
```

[↑ Back to docs](client_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)


## H

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](client_h_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](client_h_docs.md)

### `Item`

```
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;

```

[↑ Back to docs](client_h_docs.md)

### `ifndef`

```

#ifndef MINIO_CPP_CLIENT_H_INCLUDED
#define MINIO_CPP_CLIENT_H_INCLUDED
```

[↑ Back to docs](client_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `include`

```

#include <list>
#include <string>
```

[↑ Back to docs](client_h_docs.md)

### `int`

```

  ListObjectsResult operator++(int) {
    ListObjectsResult curr = *this;
```

[↑ Back to docs](client_h_docs.md)

### `is_truncated`

```
    itr_++;
    if (!failed_ && itr_ == resp_.contents.end() && resp_.is_truncated) {
      Populate();
```

[↑ Back to docs](client_h_docs.md)

### `iterator`

```
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;

```

[↑ Back to docs](client_h_docs.md)

### `itr_`

```
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;

```

[↑ Back to docs](client_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `ListObjects`

```

class ListObjectsResult {
 private:
```

[↑ Back to docs](client_h_docs.md)

### `ListObjectsArgs`

```
  Client* client_ = nullptr;
  ListObjectsArgs args_;
  bool failed_ = false;
```

[↑ Back to docs](client_h_docs.md)

### `ListObjectsResponse`

```
  bool failed_ = false;
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;
```

[↑ Back to docs](client_h_docs.md)

### `ListObjectsResult`

```

class ListObjectsResult {
 private:
```

[↑ Back to docs](client_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](client_h_docs.md)

### `list`

```

#include <list>
#include <string>
```

[↑ Back to docs](client_h_docs.md)


## M

### `MINIO_CPP_CLIENT_H_INCLUDED`

```

#ifndef MINIO_CPP_CLIENT_H_INCLUDED
#define MINIO_CPP_CLIENT_H_INCLUDED
```

[↑ Back to docs](client_h_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `minio`

```

namespace minio::s3 {

```

[↑ Back to docs](client_h_docs.md)


## N

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](client_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `nullptr`

```
 private:
  Client* client_ = nullptr;
  ListObjectsArgs args_;
```

[↑ Back to docs](client_h_docs.md)


## O

### `object`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_h_docs.md)

### `operations`

```
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
 */
```

[↑ Back to docs](client_h_docs.md)

### `operator`

```

  Item& operator*() const { return *itr_; }
  explicit operator bool() const { return itr_ != resp_.contents.end(); }
```

[↑ Back to docs](client_h_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)


## P

### `Populate`

```

  void Populate();

```

[↑ Back to docs](client_h_docs.md)

### `Provider`

```
 public:
  explicit Client(BaseUrl& base_url, creds::Provider* const provider = nullptr);
  ~Client() = default;
```

[↑ Back to docs](client_h_docs.md)

### `PutObject`

```
                                      std::string& upload_id);
  PutObjectResponse PutObject(PutObjectArgs args, std::string& upload_id,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `PutObjectArgs`

```
                                      std::string& upload_id);
  PutObjectResponse PutObject(PutObjectArgs args, std::string& upload_id,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `PutObjectResponse`

```
                                      std::string& upload_id);
  PutObjectResponse PutObject(PutObjectArgs args, std::string& upload_id,
             ...
```

[↑ Back to docs](client_h_docs.md)

### `part_count`

```
 protected:
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
```

[↑ Back to docs](client_h_docs.md)

### `perform`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)

### `private`

```
class ListObjectsResult {
 private:
  Client* client_ = nullptr;
```

[↑ Back to docs](client_h_docs.md)

### `protected`

```
class Client : public BaseClient {
 protected:
  StatObjectResponse CalculatePartCount(size_t& part_count,
```

[↑ Back to docs](client_h_docs.md)

### `provider`

```
#include "error.h"
#include "providers.h"
#include "request.h"
```

[↑ Back to docs](client_h_docs.md)

### `providers`

```
#include "error.h"
#include "providers.h"
#include "request.h"
```

[↑ Back to docs](client_h_docs.md)

### `public`

```

 public:
  explicit ListObjectsResult(error::Error err);
```

[↑ Back to docs](client_h_docs.md)


## R

### `RemoveObjects`

```

class RemoveObjectsResult {
 private:
```

[↑ Back to docs](client_h_docs.md)

### `RemoveObjectsArgs`

```
  Client* client_ = nullptr;
  RemoveObjectsArgs args_;
  bool done_ = false;
```

[↑ Back to docs](client_h_docs.md)

### `RemoveObjectsResponse`

```
  bool done_ = false;
  RemoveObjectsResponse resp_;
  std::list<DeleteError>::iterator itr_;
```

[↑ Back to docs](client_h_docs.md)

### `RemoveObjectsResult`

```

class RemoveObjectsResult {
 private:
```

[↑ Back to docs](client_h_docs.md)

### `request`

```
#include "providers.h"
#include "request.h"
#include "response.h"
```

[↑ Back to docs](client_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `resp_`

```
  bool failed_ = false;
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;
```

[↑ Back to docs](client_h_docs.md)

### `response`

```
#include "request.h"
#include "response.h"

```

[↑ Back to docs](client_h_docs.md)

### `return`

```

  Item& operator*() const { return *itr_; }
  explicit operator bool() const { return itr_ != resp_.contents.end(); }
```

[↑ Back to docs](client_h_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](client_h_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)

### `Service`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `Simple`

```
/**
 * Simple Storage Service (aka S3) client to perform bucket and object
 * operations.
```

[↑ Back to docs](client_h_docs.md)

### `StatObjectResponse`

```
 protected:
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
```

[↑ Back to docs](client_h_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_h_docs.md)

### `size_t`

```
 protected:
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
```

[↑ Back to docs](client_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `sources`

```
  StatObjectResponse CalculatePartCount(size_t& part_count,
                                        std::list<ComposeSource> sources);
  ComposeObject...
```

[↑ Back to docs](client_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_h_docs.md)

### `std`

```
  ListObjectsResponse resp_;
  std::list<Item>::iterator itr_;

```

[↑ Back to docs](client_h_docs.md)

### `string`

```
#include <list>
#include <string>

```

[↑ Back to docs](client_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `UploadObject`

```
  PutObjectResponse PutObject(PutObjectArgs args);
  UploadObjectResponse UploadObject(UploadObjectArgs args);
  RemoveObjectsResult RemoveObjects(Rem...
```

[↑ Back to docs](client_h_docs.md)

### `UploadObjectArgs`

```
  PutObjectResponse PutObject(PutObjectArgs args);
  UploadObjectResponse UploadObject(UploadObjectArgs args);
  RemoveObjectsResult RemoveObjects(Rem...
```

[↑ Back to docs](client_h_docs.md)

### `UploadObjectResponse`

```
  PutObjectResponse PutObject(PutObjectArgs args);
  UploadObjectResponse UploadObject(UploadObjectArgs args);
  RemoveObjectsResult RemoveObjects(Rem...
```

[↑ Back to docs](client_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `upload_id`

```
  ComposeObjectResponse ComposeObject(ComposeObjectArgs args,
                                      std::string& upload_id);
  PutObjectResponse PutOb...
```

[↑ Back to docs](client_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_h_docs.md)

### `void`

```

  void Populate();

```

[↑ Back to docs](client_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_h_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
