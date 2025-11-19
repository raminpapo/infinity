# Keywords Index: client.cc

**Source:** `third_party/minio-cpp/src/client.cc`
**Total Keywords:** 362

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `AbortMultipartUpload`

```
  if (!resp && !upload_id.empty()) {
    AbortMultipartUploadArgs amu_args;
    amu_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `AbortMultipartUploadArgs`

```
  if (!resp && !upload_id.empty()) {
    AbortMultipartUploadArgs amu_args;
    amu_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `Add`

```
    utils::Multimap headers;
    headers.AddAll(source.Headers());
    headers.AddAll(ssecheaders);
```

[↑ Back to docs](client_cc_docs.md)

### `AddAll`

```
    utils::Multimap headers;
    headers.AddAll(source.Headers());
    headers.AddAll(ssecheaders);
```

[↑ Back to docs](client_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `aborted`

```
          return UploadPartResponse(
              error::Error("aborted by progress function"));
        }
```

[↑ Back to docs](client_cc_docs.md)

### `actual_args`

```

        http::ProgressFunctionArgs actual_args;
        actual_args.upload_total_bytes = static_cast<double>(object_size);
```

[↑ Back to docs](client_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `allowed`

```
      return error::make<StatObjectResponse>(
          "Compose sources create more than allowed multipart count " +
          std::to_string(utils::...
```

[↑ Back to docs](client_cc_docs.md)

### `amu_args`

```
  if (!resp && !upload_id.empty()) {
    AbortMultipartUploadArgs amu_args;
    amu_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `amz`

```
      if (source.length != nullptr) {
        headers.Add("x-amz-copy-source-range",
                    "bytes=" + std::to_string(offset) + "-" +
```

[↑ Back to docs](client_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)

### `api_args`

```
    if (part_count == 1) {
      PutObjectApiArgs api_args;
      api_args.extra_query_params = args.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `application`

```
    if (args.content_type.empty()) {
      headers.Add("Content-Type", "application/octet-stream");
    } else {
```

[↑ Back to docs](client_cc_docs.md)

### `args`

```

#include "miniocpp/args.h"
#include "miniocpp/baseclient.h"
```

[↑ Back to docs](client_cc_docs.md)

### `args_`

```
                                     const ListObjectsArgs& args)
    : client_(client), args_(args) {
  Populate();
```

[↑ Back to docs](client_cc_docs.md)

### `auto`

```
  size_t i = 0;
  for (auto& source : sources) {
    if (source.ssec != nullptr && !base_url_.https) {
```

[↑ Back to docs](client_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](client_cc_docs.md)

### `BaseClient`

```
    if (args.objects.size() != 0) {
      resp_ = client_->BaseClient::RemoveObjects(args);
      if (!resp_) {
```

[↑ Back to docs](client_cc_docs.md)

### `BaseUrl`

```

Client::Client(BaseUrl& base_url, creds::Provider* const provider)
    : BaseClient(base_url, provider) {}
```

[↑ Back to docs](client_cc_docs.md)

### `BuildHeaders`

```
    size = resp.size;
    if (error::Error err = source.BuildHeaders(size, etag)) {
      return StatObjectResponse(err);
```

[↑ Back to docs](client_cc_docs.md)

### `badbit`

```
  std::ifstream file;
  file.exceptions(std::ifstream::failbit | std::ifstream::badbit);
  try {
```

[↑ Back to docs](client_cc_docs.md)

### `base_url`

```

Client::Client(BaseUrl& base_url, creds::Provider* const provider)
    : BaseClient(base_url, provider) {}
```

[↑ Back to docs](client_cc_docs.md)

### `base_url_`

```
  for (auto& source : sources) {
    if (source.ssec != nullptr && !base_url_.https) {
      std::string msg = "source " + source.bucket + "/" + sourc...
```

[↑ Back to docs](client_cc_docs.md)

### `baseclient`

```
#include "miniocpp/args.h"
#include "miniocpp/baseclient.h"
#include "miniocpp/error.h"
```

[↑ Back to docs](client_cc_docs.md)

### `begin`

```
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_.contents.begin();
}
```

[↑ Back to docs](client_cc_docs.md)

### `bool`

```
  std::string one_byte;
  bool stop = false;
  std::list<Part> parts;
```

[↑ Back to docs](client_cc_docs.md)

### `break`

```
      if (!args_.func(object)) {
        break;
      }
```

[↑ Back to docs](client_cc_docs.md)

### `bucket`

```
  std::string region;
  if (GetRegionResponse resp = client_->GetRegion(args_.bucket, args_.region)) {
    region = resp.region;
```

[↑ Back to docs](client_cc_docs.md)

### `bucket_name`

```
              args.extra_query_params);
  req.bucket_name = args.bucket;
  req.object_name = args.object;
```

[↑ Back to docs](client_cc_docs.md)

### `buf`

```
PutObjectResponse Client::PutObject(PutObjectArgs args, std::string& upload_id,
                                    char* buf) {
  utils::Multimap hea...
```

[↑ Back to docs](client_cc_docs.md)

### `bypass_governance_mode`

```
    args.quiet = true;
    args.bypass_governance_mode = args_.bypass_governance_mode;

```

[↑ Back to docs](client_cc_docs.md)

### `bytes`

```
        headers.Add("x-amz-copy-source-range",
                    "bytes=" + std::to_string(offset) + "-" +
                        std::to_string(of...
```

[↑ Back to docs](client_cc_docs.md)

### `bytes_read`

```

    size_t bytes_read = 0;
    if (part_count > 0) {
```

[↑ Back to docs](client_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `COPY`

```
      return error::make<CopyObjectResponse>(
          "COPY metadata directive is not applicable to source object size "
          "greater than 5 G...
```

[↑ Back to docs](client_cc_docs.md)

### `CalculatePartCount`

```

StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
```

[↑ Back to docs](client_cc_docs.md)

### `Client`

```

ListObjectsResult::ListObjectsResult(Client* const client,
                                     const ListObjectsArgs& args)
```

[↑ Back to docs](client_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `CompleteMultipartUpload`

```

  CompleteMultipartUploadArgs cmu_args;
  cmu_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `CompleteMultipartUploadArgs`

```

  CompleteMultipartUploadArgs cmu_args;
  cmu_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `CompleteMultipartUploadResponse`

```
  cmu_args.parts = parts;
  CompleteMultipartUploadResponse resp = CompleteMultipartUpload(cmu_args);
  if (resp && args.progressfunc != nullptr) {
```

[↑ Back to docs](client_cc_docs.md)

### `Compose`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `ComposeObject`

```

ComposeObjectResponse Client::ComposeObject(ComposeObjectArgs args,
                                            std::string& upload_id) {
```

[↑ Back to docs](client_cc_docs.md)

### `ComposeObjectArgs`

```

ComposeObjectResponse Client::ComposeObject(ComposeObjectArgs args,
                                            std::string& upload_id) {
```

[↑ Back to docs](client_cc_docs.md)

### `ComposeObjectResponse`

```

ComposeObjectResponse Client::ComposeObject(ComposeObjectArgs args,
                                            std::string& upload_id) {
```

[↑ Back to docs](client_cc_docs.md)

### `ComposeSource`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `Contains`

```
  utils::Multimap headers = args.Headers();
  if (!headers.Contains("Content-Type")) {
    if (args.content_type.empty()) {
```

[↑ Back to docs](client_cc_docs.md)

### `Content`

```
  utils::Multimap headers = args.Headers();
  if (!headers.Contains("Content-Type")) {
    if (args.content_type.empty()) {
```

[↑ Back to docs](client_cc_docs.md)

### `CopyHeaders`

```
  }
  headers.AddAll(args.source.CopyHeaders());

```

[↑ Back to docs](client_cc_docs.md)

### `CopyObject`

```
  if (part_count == 1 && source.offset == nullptr && source.length == nullptr) {
    CopyObjectArgs coargs;
    coargs.extra_headers = args.extra_head...
```

[↑ Back to docs](client_cc_docs.md)

### `CopyObjectArgs`

```
  if (part_count == 1 && source.offset == nullptr && source.length == nullptr) {
    CopyObjectArgs coargs;
    coargs.extra_headers = args.extra_head...
```

[↑ Back to docs](client_cc_docs.md)

### `CopyObjectResponse`

```

CopyObjectResponse Client::CopyObject(CopyObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](client_cc_docs.md)

### `CreateMultipartUpload`

```
  {
    CreateMultipartUploadArgs cmu_args;
    cmu_args.extra_query_params = args.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `CreateMultipartUploadArgs`

```
  {
    CreateMultipartUploadArgs cmu_args;
    cmu_args.extra_query_params = args.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `CreateMultipartUploadResponse`

```
    cmu_args.headers = headers;
    if (CreateMultipartUploadResponse resp = CreateMultipartUpload(cmu_args)) {
      upload_id = resp.upload_id;
```

[↑ Back to docs](client_cc_docs.md)

### `catch`

```
    file.open(args.filename);
  } catch (std::system_error& err) {
    return error::make<UploadObjectResponse>(
```

[↑ Back to docs](client_cc_docs.md)

### `char`

```
PutObjectResponse Client::PutObject(PutObjectArgs args, std::string& upload_id,
                                    char* buf) {
  utils::Multimap hea...
```

[↑ Back to docs](client_cc_docs.md)

### `client`

```

#include "miniocpp/client.h"

```

[↑ Back to docs](client_cc_docs.md)

### `client_`

```
                                     const ListObjectsArgs& args)
    : client_(client), args_(args) {
  Populate();
```

[↑ Back to docs](client_cc_docs.md)

### `close`

```
  Response response = Execute(req);
  fout.close();
  if (response) {
```

[↑ Back to docs](client_cc_docs.md)

### `cmu_args`

```
  {
    CreateMultipartUploadArgs cmu_args;
    cmu_args.extra_query_params = args.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `coargs`

```
  if (part_count == 1 && source.offset == nullptr && source.length == nullptr) {
    CopyObjectArgs coargs;
    coargs.extra_headers = args.extra_head...
```

[↑ Back to docs](client_cc_docs.md)

### `code`

```
    return error::make<UploadObjectResponse>(
        "unable to open file " + args.filename + "; " + err.code().message());
  }
```

[↑ Back to docs](client_cc_docs.md)

### `completed`

```
    actual_args.userdata = args.progress_userdata;
    // ignore the return value as we completed the upload
    args.progressfunc(actual_args);
```

[↑ Back to docs](client_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `connection`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)

### `const`

```

ListObjectsResult::ListObjectsResult(Client* const client,
                                     const ListObjectsArgs& args)
```

[↑ Back to docs](client_cc_docs.md)

### `content_type`

```
  if (!headers.Contains("Content-Type")) {
    if (args.content_type.empty()) {
      headers.Add("Content-Type", "application/octet-stream");
```

[↑ Back to docs](client_cc_docs.md)

### `contents`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)

### `continuation_token`

```
    args_.start_after = resp_.start_after;
    args_.continuation_token = resp_.next_continuation_token;
  }
```

[↑ Back to docs](client_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_cc_docs.md)

### `count`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `create`

```
      return error::make<StatObjectResponse>(
          "Compose sources create more than allowed multipart count " +
          std::to_string(utils::...
```

[↑ Back to docs](client_cc_docs.md)

### `creds`

```

Client::Client(BaseUrl& base_url, creds::Provider* const provider)
    : BaseClient(base_url, provider) {}
```

[↑ Back to docs](client_cc_docs.md)

### `curlpp`

```

#include <curlpp/cURLpp.hpp>
#include <filesystem>
```

[↑ Back to docs](client_cc_docs.md)


## D

### `DataFunctionArgs`

```
  }
  req.datafunc = [&fout = fout](http::DataFunctionArgs args) -> bool {
    fout << args.datachunk;
```

[↑ Back to docs](client_cc_docs.md)

### `DeleteError`

```
  done_ = true;
  resp_.errors.push_back(DeleteError(err));
  itr_ = resp_.errors.begin();
```

[↑ Back to docs](client_cc_docs.md)

### `DeleteObject`

```
    for (int i = 0; i < 1000; i++) {
      DeleteObject object;
      if (!args_.func(object)) {
```

[↑ Back to docs](client_cc_docs.md)

### `Directive`

```
    if (args.metadata_directive != nullptr &&
        *args.metadata_directive == Directive::kCopy) {
      return error::make<CopyObjectResponse>(
```

[↑ Back to docs](client_cc_docs.md)

### `DirectiveToString`

```
    headers.Add("x-amz-metadata-directive",
                DirectiveToString(*args.metadata_directive));
  }
```

[↑ Back to docs](client_cc_docs.md)

### `DownloadObject`

```

DownloadObjectResponse Client::DownloadObject(DownloadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `DownloadObjectArgs`

```

DownloadObjectResponse Client::DownloadObject(DownloadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `DownloadObjectResponse`

```

DownloadObjectResponse Client::DownloadObject(DownloadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `data`

```
        return error::make<PutObjectResponse>(
            "not enough data in the stream; expected: " +
            std::to_string(part_size) + ", go...
```

[↑ Back to docs](client_cc_docs.md)

### `datachunk`

```
  req.datafunc = [&fout = fout](http::DataFunctionArgs args) -> bool {
    fout << args.datachunk;
    return true;
```

[↑ Back to docs](client_cc_docs.md)

### `datafunc`

```
  }
  req.datafunc = [&fout = fout](http::DataFunctionArgs args) -> bool {
    fout << args.datachunk;
```

[↑ Back to docs](client_cc_docs.md)

### `delimiter`

```
    if (args_.recursive) {
      args_.delimiter = "";
    } else if (args_.delimiter.empty()) {
```

[↑ Back to docs](client_cc_docs.md)

### `destination`

```
      return error::make<StatObjectResponse>(
          "destination object size must be less than " +
          std::to_string(utils::kMaxObjectSize)...
```

[↑ Back to docs](client_cc_docs.md)

### `directive`

```
      size > utils::kMaxPartSize) {
    if (args.metadata_directive != nullptr &&
        *args.metadata_directive == Directive::kCopy) {
```

[↑ Back to docs](client_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](client_cc_docs.md)

### `done_`

```
RemoveObjectsResult::RemoveObjectsResult(error::Error err) {
  done_ = true;
  resp_.errors.push_back(DeleteError(err));
```

[↑ Back to docs](client_cc_docs.md)

### `double`

```

  double uploaded_bytes = 0;  // for progress
  double upload_speed = -1;   // for progress
```

[↑ Back to docs](client_cc_docs.md)

### `dynamic_cast`

```
  if (args.sse != nullptr) {
    if (SseCustomerKey* ssec = dynamic_cast<SseCustomerKey*>(args.sse)) {
      ssecheaders = ssec->Headers();
```

[↑ Back to docs](client_cc_docs.md)


## E

### `Error`

```

ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
```

[↑ Back to docs](client_cc_docs.md)

### `Execute`

```

  Response response = Execute(req);
  if (!response) {
```

[↑ Back to docs](client_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `else`

```
    args_.version_id_marker = resp_.next_version_id_marker;
  } else if (args_.use_api_v1) {
    args_.marker = resp_.next_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `empty`

```
      args_.delimiter = "";
    } else if (args_.delimiter.empty()) {
      args_.delimiter = "/";
```

[↑ Back to docs](client_cc_docs.md)

### `end_bytes`

```
        if (length > utils::kMaxPartSize) length = utils::kMaxPartSize;
        size_t end_bytes = offset + length - 1;

```

[↑ Back to docs](client_cc_docs.md)

### `enough`

```
        return error::make<PutObjectResponse>(
            "not enough data in the stream; expected: " +
            std::to_string(part_size) + ", go...
```

[↑ Back to docs](client_cc_docs.md)

### `equals`

```

      // If bytes read is less than or equals to part size, then we have reached
      // last part.
```

[↑ Back to docs](client_cc_docs.md)

### `err`

```
#include <string>
#include <system_error>
#include <type_traits>
```

[↑ Back to docs](client_cc_docs.md)

### `error`

```
#include <string>
#include <system_error>
#include <type_traits>
```

[↑ Back to docs](client_cc_docs.md)

### `errors`

```
  done_ = true;
  resp_.errors.push_back(DeleteError(err));
  itr_ = resp_.errors.begin();
```

[↑ Back to docs](client_cc_docs.md)

### `escape`

```
  std::string temp_filename =
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | ...
```

[↑ Back to docs](client_cc_docs.md)

### `etag`

```

    std::string etag;
    size_t size;
```

[↑ Back to docs](client_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `exceptions`

```
  std::ifstream file;
  file.exceptions(std::ifstream::failbit | std::ifstream::badbit);
  try {
```

[↑ Back to docs](client_cc_docs.md)

### `expected`

```
        return error::make<PutObjectResponse>(
            "not enough data in the stream; expected: " +
            std::to_string(part_size) + ", go...
```

[↑ Back to docs](client_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `extra_headers`

```
    RemoveObjectsApiArgs args;
    args.extra_headers = args_.extra_headers;
    args.extra_query_params = args_.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `extra_query_params`

```
    args.extra_headers = args_.extra_headers;
    args.extra_query_params = args_.extra_query_params;
    args.bucket = args_.bucket;
```

[↑ Back to docs](client_cc_docs.md)


## F

### `failbit`

```
  std::ifstream file;
  file.exceptions(std::ifstream::failbit | std::ifstream::badbit);
  try {
```

[↑ Back to docs](client_cc_docs.md)

### `failed_`

```

ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
```

[↑ Back to docs](client_cc_docs.md)

### `false`

```
  std::string one_byte;
  bool stop = false;
  std::list<Part> parts;
```

[↑ Back to docs](client_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `filename`

```

  std::string temp_filename =
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
```

[↑ Back to docs](client_cc_docs.md)

### `filesystem`

```
#include <curlpp/cURLpp.hpp>
#include <filesystem>
#include <fstream>
```

[↑ Back to docs](client_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `fout`

```
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is...
```

[↑ Back to docs](client_cc_docs.md)

### `front`

```

  ComposeSource& source = args.sources.front();
  if (part_count == 1 && source.offset == nullptr && source.length == nullptr) {
```

[↑ Back to docs](client_cc_docs.md)

### `fstream`

```
#include <filesystem>
#include <fstream>
#include <list>
```

[↑ Back to docs](client_cc_docs.md)

### `func`

```
      DeleteObject object;
      if (!args_.func(object)) {
        break;
```

[↑ Back to docs](client_cc_docs.md)

### `function`

```
          return UploadPartResponse(
              error::Error("aborted by progress function"));
        }
```

[↑ Back to docs](client_cc_docs.md)


## G

### `GetFront`

```
  CopyObjectResponse resp;
  resp.etag = utils::Trim(response.headers.GetFront("etag"), '"');
  resp.version_id = response.headers.GetFront("x-amz-ver...
```

[↑ Back to docs](client_cc_docs.md)

### `GetRegion`

```
  std::string region;
  if (GetRegionResponse resp = client_->GetRegion(args_.bucket, args_.region)) {
    region = resp.region;
```

[↑ Back to docs](client_cc_docs.md)

### `GetRegionResponse`

```
  std::string region;
  if (GetRegionResponse resp = client_->GetRegion(args_.bucket, args_.region)) {
    region = resp.region;
```

[↑ Back to docs](client_cc_docs.md)

### `GiB`

```
          "COPY metadata directive is not applicable to source object size "
          "greater than 5 GiB");
    }
```

[↑ Back to docs](client_cc_docs.md)

### `get`

```
      (args.part_count > 0) ? args.part_size : args.part_size + 1);
  PutObjectResponse resp = PutObject(args, upload_id, buf.get());
  buf.reset();
```

[↑ Back to docs](client_cc_docs.md)

### `got`

```
            "not enough data in the stream; expected: " +
            std::to_string(part_size) + ", got: " + std::to_string(bytes_read) +
           ...
```

[↑ Back to docs](client_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `greater`

```
      if (!source.version_id.empty()) msg += "?versionId=" + source.version_id;
      msg += ": size " + std::to_string(size) + " must be greater than...
```

[↑ Back to docs](client_cc_docs.md)


## H

### `Headers`

```
    size = resp.size;
    if (error::Error err = source.BuildHeaders(size, etag)) {
      return StatObjectResponse(err);
```

[↑ Back to docs](client_cc_docs.md)

### `have`

```

      // If bytes read is less than or equals to part size, then we have reached
      // last part.
```

[↑ Back to docs](client_cc_docs.md)

### `headers`

```
    RemoveObjectsApiArgs args;
    args.extra_headers = args_.extra_headers;
    args.extra_query_params = args_.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `headerscopy`

```

        utils::Multimap headerscopy;
        headerscopy.AddAll(headers);
```

[↑ Back to docs](client_cc_docs.md)

### `hpp`

```

#include <curlpp/cURLpp.hpp>
#include <filesystem>
```

[↑ Back to docs](client_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)

### `https`

```
  for (auto& source : sources) {
    if (source.ssec != nullptr && !base_url_.https) {
      std::string msg = "source " + source.bucket + "/" + sourc...
```

[↑ Back to docs](client_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](client_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](client_cc_docs.md)

### `Item`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)

### `ifstream`

```

  std::ifstream file;
  file.exceptions(std::ifstream::failbit | std::ifstream::badbit);
```

[↑ Back to docs](client_cc_docs.md)

### `ignore`

```
    actual_args.userdata = args.progress_userdata;
    // ignore the return value as we completed the upload
    args.progressfunc(actual_args);
```

[↑ Back to docs](client_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `include`

```

#include "miniocpp/client.h"

```

[↑ Back to docs](client_cc_docs.md)

### `include_versions`

```
void ListObjectsResult::Populate() {
  if (args_.include_versions) {
    args_.key_marker = resp_.next_key_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `int`

```

    for (int i = 0; i < 1000; i++) {
      DeleteObject object;
```

[↑ Back to docs](client_cc_docs.md)

### `ios`

```
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is...
```

[↑ Back to docs](client_cc_docs.md)

### `is_open`

```
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is_open()) {
    return error::make<DownloadObjectResponse>("unable ...
```

[↑ Back to docs](client_cc_docs.md)

### `itr_`

```
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_.contents.begin();
}
```

[↑ Back to docs](client_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `key_marker`

```
  if (args_.include_versions) {
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
```

[↑ Back to docs](client_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectVersions`

```
    if (args_.include_versions || !args_.version_id_marker.empty()) {
      resp_ = client_->ListObjectVersions(ListObjectVersionsArgs(args_));
    } ...
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectVersionsArgs`

```
    if (args_.include_versions || !args_.version_id_marker.empty()) {
      resp_ = client_->ListObjectVersions(ListObjectVersionsArgs(args_));
    } ...
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjects`

```

ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsArgs`

```
ListObjectsResult::ListObjectsResult(Client* const client,
                                     const ListObjectsArgs& args)
    : client_(client), ar...
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsResult`

```

ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsV1`

```
    } else if (args_.use_api_v1) {
      resp_ = client_->ListObjectsV1(ListObjectsV1Args(args_));
    } else {
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsV1Args`

```
    } else if (args_.use_api_v1) {
      resp_ = client_->ListObjectsV1(ListObjectsV1Args(args_));
    } else {
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsV2`

```
    } else {
      resp_ = client_->ListObjectsV2(ListObjectsV2Args(args_));
    }
```

[↑ Back to docs](client_cc_docs.md)

### `ListObjectsV2Args`

```
    } else {
      resp_ = client_->ListObjectsV2(ListObjectsV2Args(args_));
    }
```

[↑ Back to docs](client_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `last`

```
      size_t count = size / utils::kMaxPartSize;
      size_t last_part_size = size - (count * utils::kMaxPartSize);
      if (last_part_size > 0) {
```

[↑ Back to docs](client_cc_docs.md)

### `last_part_size`

```
      size_t count = size / utils::kMaxPartSize;
      size_t last_part_size = size - (count * utils::kMaxPartSize);
      if (last_part_size > 0) {
```

[↑ Back to docs](client_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `legal_hold`

```
  po_args.retention = std::move(args.retention);
  po_args.legal_hold = std::move(args.legal_hold);
  po_args.content_type = std::move(args.content_ty...
```

[↑ Back to docs](client_cc_docs.md)

### `length`

```
    }
    if (source.length != nullptr) {
      size = *source.length;
```

[↑ Back to docs](client_cc_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](client_cc_docs.md)

### `list`

```
#include <fstream>
#include <list>
#include <memory>
```

[↑ Back to docs](client_cc_docs.md)

### `long`

```

  long object_size = args.object_size;
  size_t part_size = args.part_size;
```

[↑ Back to docs](client_cc_docs.md)


## M

### `Method`

```

  Request req(http::Method::kPut, region, base_url_, args.extra_headers,
              args.extra_query_params);
```

[↑ Back to docs](client_cc_docs.md)

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `Multimap`

```

  utils::Multimap headers = args.Headers();

```

[↑ Back to docs](client_cc_docs.md)

### `make`

```
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
    }
```

[↑ Back to docs](client_cc_docs.md)

### `make_unique`

```
  std::string upload_id;
  auto buf = std::make_unique<char[]>(
      (args.part_count > 0) ? args.part_size : args.part_size + 1);
```

[↑ Back to docs](client_cc_docs.md)

### `marker`

```
  if (args_.include_versions) {
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `match_etag`

```
    src.length = args.source.length;
    src.match_etag = args.source.match_etag;
    src.not_match_etag = args.source.not_match_etag;
```

[↑ Back to docs](client_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `memory`

```
#include <list>
#include <memory>
#include <string>
```

[↑ Back to docs](client_cc_docs.md)

### `message`

```
    return error::make<UploadObjectResponse>(
        "unable to open file " + args.filename + "; " + err.code().message());
  }
```

[↑ Back to docs](client_cc_docs.md)

### `metadata`

```
      size > utils::kMaxPartSize) {
    if (args.metadata_directive != nullptr &&
        *args.metadata_directive == Directive::kCopy) {
```

[↑ Back to docs](client_cc_docs.md)

### `metadata_directive`

```
      size > utils::kMaxPartSize) {
    if (args.metadata_directive != nullptr &&
        *args.metadata_directive == Directive::kCopy) {
```

[↑ Back to docs](client_cc_docs.md)

### `minio`

```

#include "miniocpp/client.h"

```

[↑ Back to docs](client_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/client.h"

```

[↑ Back to docs](client_cc_docs.md)

### `modified_since`

```
    src.not_match_etag = args.source.not_match_etag;
    src.modified_since = args.source.modified_since;
    src.unmodified_since = args.source.unmod...
```

[↑ Back to docs](client_cc_docs.md)

### `more`

```
      return error::make<StatObjectResponse>(
          "Compose sources create more than allowed multipart count " +
          std::to_string(utils::...
```

[↑ Back to docs](client_cc_docs.md)

### `move`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)

### `msg`

```
    if (source.ssec != nullptr && !base_url_.https) {
      std::string msg = "source " + source.bucket + "/" + source.object;
      if (!source.versi...
```

[↑ Back to docs](client_cc_docs.md)

### `multipart`

```
        msg += ": size " + std::to_string(size) +
               " for multipart split upload of " + std::to_string(size) +
               ", last par...
```

[↑ Back to docs](client_cc_docs.md)

### `must`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)


## N

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](client_cc_docs.md)

### `next_continuation_token`

```
    args_.start_after = resp_.start_after;
    args_.continuation_token = resp_.next_continuation_token;
  }
```

[↑ Back to docs](client_cc_docs.md)

### `next_key_marker`

```
  if (args_.include_versions) {
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `next_marker`

```
  } else if (args_.use_api_v1) {
    args_.marker = resp_.next_marker;
  } else {
```

[↑ Back to docs](client_cc_docs.md)

### `next_version_id_marker`

```
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
  } else if (args_.use_api_v1) {
```

[↑ Back to docs](client_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `not_match_etag`

```
    src.match_etag = args.source.match_etag;
    src.not_match_etag = args.source.not_match_etag;
    src.modified_since = args.source.modified_since;
```

[↑ Back to docs](client_cc_docs.md)

### `nullptr`

```
  for (auto& source : sources) {
    if (source.ssec != nullptr && !base_url_.https) {
      std::string msg = "source " + source.bucket + "/" + sourc...
```

[↑ Back to docs](client_cc_docs.md)


## O

### `ObjectSize`

```
    object_size += size;
    if (object_size > utils::kMaxObjectSize) {
      return error::make<StatObjectResponse>(
```

[↑ Back to docs](client_cc_docs.md)

### `object`

```
    for (int i = 0; i < 1000; i++) {
      DeleteObject object;
      if (!args_.func(object)) {
```

[↑ Back to docs](client_cc_docs.md)

### `object_name`

```
  req.bucket_name = args.bucket;
  req.object_name = args.object;
  req.headers.AddAll(headers);
```

[↑ Back to docs](client_cc_docs.md)

### `object_size`

```
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
  size_t i = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `objects`

```
      }
      args.objects.push_back(object);
    }
```

[↑ Back to docs](client_cc_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_cc_docs.md)

### `octet`

```
    if (args.content_type.empty()) {
      headers.Add("Content-Type", "application/octet-stream");
    } else {
```

[↑ Back to docs](client_cc_docs.md)

### `offset`

```
      size = *source.length;
    } else if (source.offset != nullptr) {
      size -= *source.offset;
```

[↑ Back to docs](client_cc_docs.md)

### `ofstream`

```
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is...
```

[↑ Back to docs](client_cc_docs.md)

### `one_byte`

```
  unsigned int part_number = 0;
  std::string one_byte;
  bool stop = false;
```

[↑ Back to docs](client_cc_docs.md)

### `open`

```
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is_open()) {
    return error::make<DownloadObjectResponse>("unable ...
```

[↑ Back to docs](client_cc_docs.md)

### `operation`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)

### `out`

```
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is...
```

[↑ Back to docs](client_cc_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)


## P

### `Part`

```

StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
```

[↑ Back to docs](client_cc_docs.md)

### `Populate`

```
    : client_(client), args_(args) {
  Populate();
}
```

[↑ Back to docs](client_cc_docs.md)

### `ProgressFunctionArgs`

```
           &progress_userdata = args.progress_userdata](
              http::ProgressFunctionArgs args) -> bool {
        if (args.upload_speed > 0) {
```

[↑ Back to docs](client_cc_docs.md)

### `Provider`

```

Client::Client(BaseUrl& base_url, creds::Provider* const provider)
    : BaseClient(base_url, provider) {}
```

[↑ Back to docs](client_cc_docs.md)

### `PutObject`

```

PutObjectResponse Client::PutObject(PutObjectArgs args, std::string& upload_id,
                                    char* buf) {
```

[↑ Back to docs](client_cc_docs.md)

### `PutObjectApiArgs`

```
    if (part_count == 1) {
      PutObjectApiArgs api_args;
      api_args.extra_query_params = args.extra_query_params;
```

[↑ Back to docs](client_cc_docs.md)

### `PutObjectArgs`

```

PutObjectResponse Client::PutObject(PutObjectArgs args, std::string& upload_id,
                                    char* buf) {
```

[↑ Back to docs](client_cc_docs.md)

### `PutObjectResponse`

```

PutObjectResponse Client::PutObject(PutObjectArgs args, std::string& upload_id,
                                    char* buf) {
```

[↑ Back to docs](client_cc_docs.md)

### `part`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `part_count`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `part_number`

```

  unsigned int part_number = 0;
  utils::Multimap ssecheaders;
```

[↑ Back to docs](client_cc_docs.md)

### `part_size`

```
      size_t count = size / utils::kMaxPartSize;
      size_t last_part_size = size - (count * utils::kMaxPartSize);
      if (last_part_size > 0) {
```

[↑ Back to docs](client_cc_docs.md)

### `parts`

```

  std::list<Part> parts;
  for (auto& source : args.sources) {
```

[↑ Back to docs](client_cc_docs.md)

### `performed`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `po_args`

```

  PutObjectArgs po_args(file, args.object_size, 0);
  po_args.extra_headers = std::move(args.extra_headers);
```

[↑ Back to docs](client_cc_docs.md)

### `progress`

```

  double uploaded_bytes = 0;  // for progress
  double upload_speed = -1;   // for progress
```

[↑ Back to docs](client_cc_docs.md)

### `progress_userdata`

```
      api_args.progressfunc = args.progressfunc;
      api_args.progress_userdata = args.progress_userdata;
      api_args.headers = headers;
```

[↑ Back to docs](client_cc_docs.md)

### `progressfunc`

```
      api_args.data = data;
      api_args.progressfunc = args.progressfunc;
      api_args.progress_userdata = args.progress_userdata;
```

[↑ Back to docs](client_cc_docs.md)

### `provider`

```
#include "miniocpp/http.h"
#include "miniocpp/providers.h"
#include "miniocpp/request.h"
```

[↑ Back to docs](client_cc_docs.md)

### `providers`

```
#include "miniocpp/http.h"
#include "miniocpp/providers.h"
#include "miniocpp/request.h"
```

[↑ Back to docs](client_cc_docs.md)

### `push_back`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)


## Q

### `query_params`

```
    args.extra_headers = args_.extra_headers;
    args.extra_query_params = args_.extra_query_params;
    args.bucket = args_.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `quiet`

```
    args.region = args_.region;
    args.quiet = true;
    args.bypass_governance_mode = args_.bypass_governance_mode;
```

[↑ Back to docs](client_cc_docs.md)


## R

### `ReadPart`

```
      if (error::Error err =
              utils::ReadPart(args.stream, buf, part_size, bytes_read)) {
        return PutObjectResponse(err);
```

[↑ Back to docs](client_cc_docs.md)

### `RemoveObjects`

```

RemoveObjectsResult::RemoveObjectsResult(error::Error err) {
  done_ = true;
```

[↑ Back to docs](client_cc_docs.md)

### `RemoveObjectsApiArgs`

```
  while (!done_ && resp_.errors.size() == 0) {
    RemoveObjectsApiArgs args;
    args.extra_headers = args_.extra_headers;
```

[↑ Back to docs](client_cc_docs.md)

### `RemoveObjectsArgs`

```
RemoveObjectsResult::RemoveObjectsResult(Client* const client,
                                         const RemoveObjectsArgs& args)
    : client_(c...
```

[↑ Back to docs](client_cc_docs.md)

### `RemoveObjectsResult`

```

RemoveObjectsResult::RemoveObjectsResult(error::Error err) {
  done_ = true;
```

[↑ Back to docs](client_cc_docs.md)

### `Request`

```

  Request req(http::Method::kPut, region, base_url_, args.extra_headers,
              args.extra_query_params);
```

[↑ Back to docs](client_cc_docs.md)

### `Response`

```
  std::string region;
  if (GetRegionResponse resp = client_->GetRegion(args_.bucket, args_.region)) {
    region = resp.region;
```

[↑ Back to docs](client_cc_docs.md)

### `range`

```
      if (source.length != nullptr) {
        headers.Add("x-amz-copy-source-range",
                    "bytes=" + std::to_string(offset) + "-" +
```

[↑ Back to docs](client_cc_docs.md)

### `reached`

```

      // If bytes read is less than or equals to part size, then we have reached
      // last part.
```

[↑ Back to docs](client_cc_docs.md)

### `read`

```

    size_t bytes_read = 0;
    if (part_count > 0) {
```

[↑ Back to docs](client_cc_docs.md)

### `recursive`

```
    region = resp.region;
    if (args_.recursive) {
      args_.delimiter = "";
```

[↑ Back to docs](client_cc_docs.md)

### `region`

```

  std::string region;
  if (GetRegionResponse resp = client_->GetRegion(args_.bucket, args_.region)) {
```

[↑ Back to docs](client_cc_docs.md)

### `rename`

```
  if (response) {
    std::filesystem::rename(temp_filename, args.filename);
  }
```

[↑ Back to docs](client_cc_docs.md)

### `req`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `request`

```
#include "miniocpp/providers.h"
#include "miniocpp/request.h"
#include "miniocpp/response.h"
```

[↑ Back to docs](client_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `reset`

```
  PutObjectResponse resp = PutObject(args, upload_id, buf.get());
  buf.reset();

```

[↑ Back to docs](client_cc_docs.md)

### `resp`

```
#include "miniocpp/request.h"
#include "miniocpp/response.h"
#include "miniocpp/sse.h"
```

[↑ Back to docs](client_cc_docs.md)

### `resp_`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)

### `response`

```
#include "miniocpp/request.h"
#include "miniocpp/response.h"
#include "miniocpp/sse.h"
```

[↑ Back to docs](client_cc_docs.md)

### `retention`

```
  po_args.tags = std::move(args.tags);
  po_args.retention = std::move(args.retention);
  po_args.legal_hold = std::move(args.legal_hold);
```

[↑ Back to docs](client_cc_docs.md)

### `return`

```
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
    }
```

[↑ Back to docs](client_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](client_cc_docs.md)

### `SSE`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)

### `SUCCESS`

```

  return StatObjectResponse(error::SUCCESS);
}
```

[↑ Back to docs](client_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `SseCustomerKey`

```
  if (args.sse != nullptr) {
    if (SseCustomerKey* ssec = dynamic_cast<SseCustomerKey*>(args.sse)) {
      ssecheaders = ssec->Headers();
```

[↑ Back to docs](client_cc_docs.md)

### `StatObject`

```

StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
```

[↑ Back to docs](client_cc_docs.md)

### `StatObjectArgs`

```
  {
    StatObjectArgs soargs;
    soargs.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `StatObjectResponse`

```

StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
```

[↑ Back to docs](client_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](client_cc_docs.md)

### `secure`

```
      }
      msg += ": SSE-C operation must be performed over a secure connection";
      return error::make<StatObjectResponse>(msg);
```

[↑ Back to docs](client_cc_docs.md)

### `size`

```
void RemoveObjectsResult::Populate() {
  while (!done_ && resp_.errors.size() == 0) {
    RemoveObjectsApiArgs args;
```

[↑ Back to docs](client_cc_docs.md)

### `size_t`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `soargs`

```
  {
    StatObjectArgs soargs;
    soargs.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `source`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `sources`

```
StatObjectResponse Client::CalculatePartCount(
    size_t& part_count, std::list<ComposeSource> sources) {
  size_t object_size = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](client_cc_docs.md)

### `split`

```
        msg += ": size " + std::to_string(size) +
               " for multipart split upload of " + std::to_string(size) +
               ", last par...
```

[↑ Back to docs](client_cc_docs.md)

### `src`

```

    ComposeSource src;
    src.extra_headers = args.source.extra_headers;
```

[↑ Back to docs](client_cc_docs.md)

### `sse`

```
#include "miniocpp/response.h"
#include "miniocpp/sse.h"
#include "miniocpp/types.h"
```

[↑ Back to docs](client_cc_docs.md)

### `ssec`

```
  for (auto& source : sources) {
    if (source.ssec != nullptr && !base_url_.https) {
      std::string msg = "source " + source.bucket + "/" + sourc...
```

[↑ Back to docs](client_cc_docs.md)

### `ssecheaders`

```
  unsigned int part_number = 0;
  utils::Multimap ssecheaders;
  if (args.sse != nullptr) {
```

[↑ Back to docs](client_cc_docs.md)

### `start_after`

```
  } else {
    args_.start_after = resp_.start_after;
    args_.continuation_token = resp_.next_continuation_token;
```

[↑ Back to docs](client_cc_docs.md)

### `static_cast`

```
        http::ProgressFunctionArgs actual_args;
        actual_args.upload_total_bytes = static_cast<double>(object_size);
        actual_args.uploade...
```

[↑ Back to docs](client_cc_docs.md)

### `std`

```
ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
  this->itr_ = resp_....
```

[↑ Back to docs](client_cc_docs.md)

### `stop`

```
  std::string one_byte;
  bool stop = false;
  std::list<Part> parts;
```

[↑ Back to docs](client_cc_docs.md)

### `stream`

```
#include <filesystem>
#include <fstream>
#include <list>
```

[↑ Back to docs](client_cc_docs.md)

### `string`

```
#include <memory>
#include <string>
#include <system_error>
```

[↑ Back to docs](client_cc_docs.md)

### `string_view`

```

    std::string_view data(buf, part_size);

```

[↑ Back to docs](client_cc_docs.md)

### `system_error`

```
#include <string>
#include <system_error>
#include <type_traits>
```

[↑ Back to docs](client_cc_docs.md)


## T

### `TlsRequired`

```

  if (args.sse != nullptr && args.sse->TlsRequired() && !base_url_.https) {
    return error::make<ComposeObjectResponse>(
```

[↑ Back to docs](client_cc_docs.md)

### `Trim`

```
  CopyObjectResponse resp;
  resp.etag = utils::Trim(response.headers.GetFront("etag"), '"');
  resp.version_id = response.headers.GetFront("x-amz-ver...
```

[↑ Back to docs](client_cc_docs.md)

### `Type`

```
  utils::Multimap headers = args.Headers();
  if (!headers.Contains("Content-Type")) {
    if (args.content_type.empty()) {
```

[↑ Back to docs](client_cc_docs.md)

### `tagging`

```

    if (args.tagging_directive != nullptr &&
        *args.tagging_directive == Directive::kCopy) {
```

[↑ Back to docs](client_cc_docs.md)

### `tagging_directive`

```

    if (args.tagging_directive != nullptr &&
        *args.tagging_directive == Directive::kCopy) {
```

[↑ Back to docs](client_cc_docs.md)

### `tags`

```
  po_args.sse = std::move(args.sse);
  po_args.tags = std::move(args.tags);
  po_args.retention = std::move(args.retention);
```

[↑ Back to docs](client_cc_docs.md)

### `temp_filename`

```

  std::string temp_filename =
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
```

[↑ Back to docs](client_cc_docs.md)

### `than`

```
      if (!source.version_id.empty()) msg += "?versionId=" + source.version_id;
      msg += ": size " + std::to_string(size) + " must be greater than...
```

[↑ Back to docs](client_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `then`

```

      // If bytes read is less than or equals to part size, then we have reached
      // last part.
```

[↑ Back to docs](client_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `to_string`

```
      if (!source.version_id.empty()) msg += "?versionId=" + source.version_id;
      msg += ": size " + std::to_string(size) + " must be greater than...
```

[↑ Back to docs](client_cc_docs.md)

### `true`

```

ListObjectsResult::ListObjectsResult(error::Error err) : failed_(true) {
  this->resp_.contents.push_back(Item(std::move(err)));
```

[↑ Back to docs](client_cc_docs.md)

### `trunc`

```
      args.filename + "." + curlpp::escape(etag) + ".part.minio";
  std::ofstream fout(temp_filename, std::ios::trunc | std::ios::out);
  if (!fout.is...
```

[↑ Back to docs](client_cc_docs.md)

### `try`

```
  file.exceptions(std::ifstream::failbit | std::ifstream::badbit);
  try {
    file.open(args.filename);
```

[↑ Back to docs](client_cc_docs.md)

### `type_traits`

```
#include <system_error>
#include <type_traits>

```

[↑ Back to docs](client_cc_docs.md)

### `types`

```
#include "miniocpp/sse.h"
#include "miniocpp/types.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](client_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `UploadObject`

```

UploadObjectResponse Client::UploadObject(UploadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `UploadObjectArgs`

```

UploadObjectResponse Client::UploadObject(UploadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `UploadObjectResponse`

```

UploadObjectResponse Client::UploadObject(UploadObjectArgs args) {
  if (error::Error err = args.Validate()) {
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPart`

```

      UploadPartCopyArgs upc_args;
      upc_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPartArgs`

```

    UploadPartArgs up_args;
    up_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPartCopy`

```

      UploadPartCopyArgs upc_args;
      upc_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPartCopyArgs`

```

      UploadPartCopyArgs upc_args;
      upc_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPartCopyResponse`

```
      upc_args.part_number = part_number;
      UploadPartCopyResponse resp = UploadPartCopy(upc_args);
      if (!resp) {
```

[↑ Back to docs](client_cc_docs.md)

### `UploadPartResponse`

```

    if (UploadPartResponse resp = UploadPart(up_args)) {
      if (args.progressfunc != nullptr) {
```

[↑ Back to docs](client_cc_docs.md)

### `unable`

```
  if (!fout.is_open()) {
    return error::make<DownloadObjectResponse>("unable to open file " +
                                               temp_f...
```

[↑ Back to docs](client_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `unmodified_since`

```
    src.modified_since = args.source.modified_since;
    src.unmodified_since = args.source.unmodified_since;

```

[↑ Back to docs](client_cc_docs.md)

### `unsigned`

```

  unsigned int part_number = 0;
  utils::Multimap ssecheaders;
```

[↑ Back to docs](client_cc_docs.md)

### `up_args`

```

    UploadPartArgs up_args;
    up_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `upc_args`

```

      UploadPartCopyArgs upc_args;
      upc_args.bucket = args.bucket;
```

[↑ Back to docs](client_cc_docs.md)

### `upload`

```
        msg += ": size " + std::to_string(size) +
               " for multipart split upload of " + std::to_string(size) +
               ", last par...
```

[↑ Back to docs](client_cc_docs.md)

### `upload_id`

```
ComposeObjectResponse Client::ComposeObject(ComposeObjectArgs args,
                                            std::string& upload_id) {
  size_t par...
```

[↑ Back to docs](client_cc_docs.md)

### `upload_speed`

```
  double uploaded_bytes = 0;  // for progress
  double upload_speed = -1;   // for progress

```

[↑ Back to docs](client_cc_docs.md)

### `upload_total_bytes`

```
        http::ProgressFunctionArgs actual_args;
        actual_args.upload_total_bytes = static_cast<double>(object_size);
        actual_args.uploade...
```

[↑ Back to docs](client_cc_docs.md)

### `uploaded_bytes`

```

  double uploaded_bytes = 0;  // for progress
  double upload_speed = -1;   // for progress
```

[↑ Back to docs](client_cc_docs.md)

### `uploaded_size`

```
  size_t part_size = args.part_size;
  size_t uploaded_size = 0;
  unsigned int part_number = 0;
```

[↑ Back to docs](client_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `use_api_v1`

```
    args_.version_id_marker = resp_.next_version_id_marker;
  } else if (args_.use_api_v1) {
    args_.marker = resp_.next_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `user_metadata`

```
  po_args.headers = std::move(args.headers);
  po_args.user_metadata = std::move(args.user_metadata);
  po_args.sse = std::move(args.sse);
```

[↑ Back to docs](client_cc_docs.md)

### `userdata`

```
      api_args.progressfunc = args.progressfunc;
      api_args.progress_userdata = args.progress_userdata;
      api_args.headers = headers;
```

[↑ Back to docs](client_cc_docs.md)

### `utils`

```
#include "miniocpp/types.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](client_cc_docs.md)


## V

### `Validate`

```
ComposeObjectResponse Client::ComposeObject(ComposeObjectArgs args) {
  if (error::Error err = args.Validate()) {
    return ComposeObjectResponse(err...
```

[↑ Back to docs](client_cc_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](client_cc_docs.md)

### `value`

```
    actual_args.userdata = args.progress_userdata;
    // ignore the return value as we completed the upload
    args.progressfunc(actual_args);
```

[↑ Back to docs](client_cc_docs.md)

### `version`

```
void ListObjectsResult::Populate() {
  if (args_.include_versions) {
    args_.key_marker = resp_.next_key_marker;
```

[↑ Back to docs](client_cc_docs.md)

### `version_id`

```
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
  } else if (args_.use_api_v1) {
```

[↑ Back to docs](client_cc_docs.md)

### `version_id_marker`

```
    args_.key_marker = resp_.next_key_marker;
    args_.version_id_marker = resp_.next_version_id_marker;
  } else if (args_.use_api_v1) {
```

[↑ Back to docs](client_cc_docs.md)

### `void`

```

void ListObjectsResult::Populate() {
  if (args_.include_versions) {
```

[↑ Back to docs](client_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](client_cc_docs.md)

### `while`

```
void RemoveObjectsResult::Populate() {
  while (!done_ && resp_.errors.size() == 0) {
    RemoveObjectsApiArgs args;
```

[↑ Back to docs](client_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](client_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](client_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](client_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](client_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
