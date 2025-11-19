# Keywords Index: select.cc

**Source:** `third_party/minio-cpp/src/select.cc`
**Total Keywords:** 174

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `Amazon`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)

### `apache`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `args`

```

bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
```

[↑ Back to docs](select_cc_docs.md)

### `auto`

```
    xpath = "/" + headers[":event-type"];
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
```

[↑ Back to docs](select_cc_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_cc_docs.md)

### `BytesProcessed`

```

    text = root.node().select_node("BytesProcessed/text()");
    value = text.node().value();
```

[↑ Back to docs](select_cc_docs.md)

### `BytesReturned`

```

    text = root.node().select_node("BytesReturned/text()");
    value = text.node().value();
```

[↑ Back to docs](select_cc_docs.md)

### `BytesScanned`

```

    text = root.node().select_node("BytesScanned/text()");
    value = text.node().value();
```

[↑ Back to docs](select_cc_docs.md)

### `bool`

```

bool SelectHandler::ReadPrelude() {
  if (response_.length() < 8) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `break`

```
    data.erase(0, 1);
    if (!length) break;

```

[↑ Back to docs](select_cc_docs.md)

### `bytes_processed`

```
    long int bytes_scanned = -1;
    long int bytes_processed = -1;
    long int bytes_returned = -1;
```

[↑ Back to docs](select_cc_docs.md)

### `bytes_returned`

```
    long int bytes_processed = -1;
    long int bytes_returned = -1;

```

[↑ Back to docs](select_cc_docs.md)

### `bytes_scanned`

```
    std::string value;
    long int bytes_scanned = -1;
    long int bytes_processed = -1;
```

[↑ Back to docs](select_cc_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `CRC`

```

    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
```

[↑ Back to docs](select_cc_docs.md)

### `CRC32`

```

    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
```

[↑ Back to docs](select_cc_docs.md)

### `Cloud`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `Compatible`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `Cont`

```

  if (headers[":event-type"] == "Cont" || total_length_ <= header_length ||
      total_length_ - header_length <= 16) {
```

[↑ Back to docs](select_cc_docs.md)

### `Copyright`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](select_cc_docs.md)

### `c_str`

```
    xpath = "/" + headers[":event-type"];
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
```

[↑ Back to docs](select_cc_docs.md)

### `char`

```
  while (true) {
    size_t length = static_cast<unsigned char>(data[0]);
    data.erase(0, 1);
```

[↑ Back to docs](select_cc_docs.md)

### `clear`

```
void SelectHandler::Reset() {
  prelude_.clear();
  prelude_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `code`

```

error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
```

[↑ Back to docs](select_cc_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `const`

```

bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
```

[↑ Back to docs](select_cc_docs.md)

### `cont`

```
bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
  if (!prelude_read_ && !ReadPrelude()...
```

[↑ Back to docs](select_cc_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_cc_docs.md)


## D

### `DataFunction`

```

bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
```

[↑ Back to docs](select_cc_docs.md)

### `DataFunctionArgs`

```

bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
```

[↑ Back to docs](select_cc_docs.md)

### `DecodeHeader`

```

error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
```

[↑ Back to docs](select_cc_docs.md)

### `data`

```

  data_.clear();
  data_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `data_`

```

  data_.clear();
  data_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `data_length`

```
bool SelectHandler::ReadData() {
  size_t data_length = total_length_ - 8 - 4 - 4;
  if (response_.length() < data_length) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `data_read_`

```
  data_.clear();
  data_read_ = false;

```

[↑ Back to docs](select_cc_docs.md)

### `datachunk`

```

  response_ += args.datachunk;

```

[↑ Back to docs](select_cc_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](select_cc_docs.md)

### `done_`

```
    if (got != expected) {
      done_ = true;
      std::string msg("prelude CRC mismatch; expected: ");
```

[↑ Back to docs](select_cc_docs.md)


## E

### `End`

```

  if (headers[":event-type"] == "End") {
    done_ = true;
```

[↑ Back to docs](select_cc_docs.md)

### `Error`

```

error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
```

[↑ Back to docs](select_cc_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `empty`

```
    value = text.node().value();
    if (!value.empty()) bytes_scanned = std::stol(value);

```

[↑ Back to docs](select_cc_docs.md)

### `erase`

```
  prelude_ = response_.substr(0, 8);
  response_.erase(0, 8);

```

[↑ Back to docs](select_cc_docs.md)

### `err`

```

#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](select_cc_docs.md)

### `error`

```

#include "miniocpp/error.h"
#include "miniocpp/http.h"
```

[↑ Back to docs](select_cc_docs.md)

### `event`

```

  if (headers[":event-type"] == "End") {
    done_ = true;
```

[↑ Back to docs](select_cc_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `expected`

```
    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
    if (got != expected) {
```

[↑ Back to docs](select_cc_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)


## F

### `false`

```
  prelude_.clear();
  prelude_read_ = false;

```

[↑ Back to docs](select_cc_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `for`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)


## G

### `got`

```

    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
```

[↑ Back to docs](select_cc_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)


## H

### `header`

```
error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
  while (true) {
```

[↑ Back to docs](select_cc_docs.md)

### `header_length`

```

  size_t header_length = utils::Int(prelude_.substr(4));
  std::string headerdata = data_.substr(0, header_length);
```

[↑ Back to docs](select_cc_docs.md)

### `headerdata`

```
  size_t header_length = utils::Int(prelude_.substr(4));
  std::string headerdata = data_.substr(0, header_length);
  data_.erase(0, header_length);
```

[↑ Back to docs](select_cc_docs.md)

### `headers`

```
error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
  while (true) {
```

[↑ Back to docs](select_cc_docs.md)

### `hpp`

```
#include <map>
#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](select_cc_docs.md)

### `http`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)


## I

### `Identifier`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](select_cc_docs.md)

### `Inc`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
//
```

[↑ Back to docs](select_cc_docs.md)

### `Int`

```
    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
    if (got != expected) {
```

[↑ Back to docs](select_cc_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `include`

```

#include "miniocpp/select.h"

```

[↑ Back to docs](select_cc_docs.md)

### `int`

```
    std::string value;
    long int bytes_scanned = -1;
    long int bytes_processed = -1;
```

[↑ Back to docs](select_cc_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)


## L

### `LICENSE`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)

### `Library`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `length`

```
bool SelectHandler::ReadPrelude() {
  if (response_.length() < 8) return false;

```

[↑ Back to docs](select_cc_docs.md)

### `licenses`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
//
```

[↑ Back to docs](select_cc_docs.md)

### `load_string`

```
    pugi::xml_document xdoc;
    pugi::xml_parse_result result = xdoc.load_string(payload.data());
    if (!result) {
```

[↑ Back to docs](select_cc_docs.md)

### `long`

```

    unsigned long got = utils::CRC32(prelude_);
    unsigned long expected = utils::Int(prelude_crc_);
```

[↑ Back to docs](select_cc_docs.md)


## M

### `MinIO`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `make`

```
      msg += std::to_string(expected) + ", got: " + std::to_string(got);
      result_func_(error::make<SelectResult>(msg));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `map`

```

#include <map>
#include <pugixml.hpp>
```

[↑ Back to docs](select_cc_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `message`

```

  message_crc_.clear();
  message_crc_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `message_crc_`

```

  message_crc_.clear();
  message_crc_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `message_crc_read_`

```
  message_crc_.clear();
  message_crc_read_ = false;
}
```

[↑ Back to docs](select_cc_docs.md)

### `minio`

```

#include "miniocpp/select.h"

```

[↑ Back to docs](select_cc_docs.md)

### `miniocpp`

```

#include "miniocpp/select.h"

```

[↑ Back to docs](select_cc_docs.md)

### `mismatch`

```
      done_ = true;
      std::string msg("prelude CRC mismatch; expected: ");
      msg += std::to_string(expected) + ", got: " + std::to_string(got)...
```

[↑ Back to docs](select_cc_docs.md)

### `msg`

```
      done_ = true;
      std::string msg("prelude CRC mismatch; expected: ");
      msg += std::to_string(expected) + ", got: " + std::to_string(got)...
```

[↑ Back to docs](select_cc_docs.md)


## N

### `name`

```

namespace minio::s3 {

```

[↑ Back to docs](select_cc_docs.md)

### `namespace`

```

namespace minio::s3 {

```

[↑ Back to docs](select_cc_docs.md)

### `node`

```
    xpath = "/" + headers[":event-type"];
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
```

[↑ Back to docs](select_cc_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_cc_docs.md)

### `org`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)


## P

### `Progress`

```

  if (headers[":event-type"] == "Progress" ||
      headers[":event-type"] == "Stats") {
```

[↑ Back to docs](select_cc_docs.md)

### `parse`

```
    pugi::xml_document xdoc;
    pugi::xml_parse_result result = xdoc.load_string(payload.data());
    if (!result) {
```

[↑ Back to docs](select_cc_docs.md)

### `payload`

```

  size_t payload_length = (total_length_ - header_length) - 16;
  std::string payload = data_.substr(0, payload_length);
```

[↑ Back to docs](select_cc_docs.md)

### `payload_length`

```

  size_t payload_length = (total_length_ - header_length) - 16;
  std::string payload = data_.substr(0, payload_length);
```

[↑ Back to docs](select_cc_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)

### `prelude`

```
void SelectHandler::Reset() {
  prelude_.clear();
  prelude_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `prelude_`

```
void SelectHandler::Reset() {
  prelude_.clear();
  prelude_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `prelude_crc_`

```

  prelude_crc_.clear();
  prelude_crc_read_ = false;
```

[↑ Back to docs](select_cc_docs.md)

### `prelude_crc_read_`

```
  prelude_crc_.clear();
  prelude_crc_read_ = false;

```

[↑ Back to docs](select_cc_docs.md)

### `prelude_read_`

```
  prelude_.clear();
  prelude_read_ = false;

```

[↑ Back to docs](select_cc_docs.md)

### `process`

```

bool SelectHandler::process(const http::DataFunctionArgs& /* args */,
                            bool& cont) {
```

[↑ Back to docs](select_cc_docs.md)

### `pugi`

```
#include <map>
#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](select_cc_docs.md)

### `pugixml`

```
#include <map>
#include <pugixml.hpp>
#include <string>
```

[↑ Back to docs](select_cc_docs.md)


## R

### `ReadData`

```

bool SelectHandler::ReadData() {
  size_t data_length = total_length_ - 8 - 4 - 4;
```

[↑ Back to docs](select_cc_docs.md)

### `ReadMessageCrc`

```

bool SelectHandler::ReadMessageCrc() {
  if (response_.length() < 4) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `ReadPrelude`

```

bool SelectHandler::ReadPrelude() {
  if (response_.length() < 8) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `ReadPreludeCrc`

```

bool SelectHandler::ReadPreludeCrc() {
  if (response_.length() < 4) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `Records`

```

  if (headers[":event-type"] == "Records") {
    cont = result_func_(SelectResult(payload));
```

[↑ Back to docs](select_cc_docs.md)

### `Reset`

```

void SelectHandler::Reset() {
  prelude_.clear();
```

[↑ Back to docs](select_cc_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `response_`

```
bool SelectHandler::ReadPrelude() {
  if (response_.length() < 8) return false;

```

[↑ Back to docs](select_cc_docs.md)

### `result`

```
      msg += std::to_string(expected) + ", got: " + std::to_string(got);
      result_func_(error::make<SelectResult>(msg));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `result_func_`

```
      msg += std::to_string(expected) + ", got: " + std::to_string(got);
      result_func_(error::make<SelectResult>(msg));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `return`

```
bool SelectHandler::ReadPrelude() {
  if (response_.length() < 8) return false;

```

[↑ Back to docs](select_cc_docs.md)

### `root`

```
    xpath = "/" + headers[":event-type"];
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
```

[↑ Back to docs](select_cc_docs.md)


## S

### `SPDX`

```
//
// SPDX-License-Identifier: Apache-2.0

```

[↑ Back to docs](select_cc_docs.md)

### `SUCCESS`

```

  return error::SUCCESS;
}
```

[↑ Back to docs](select_cc_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)

### `SelectHandler`

```

void SelectHandler::Reset() {
  prelude_.clear();
```

[↑ Back to docs](select_cc_docs.md)

### `SelectResult`

```
      msg += std::to_string(expected) + ", got: " + std::to_string(got);
      result_func_(error::make<SelectResult>(msg));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `Stats`

```
  if (headers[":event-type"] == "Progress" ||
      headers[":event-type"] == "Stats") {
    pugi::xml_document xdoc;
```

[↑ Back to docs](select_cc_docs.md)

### `Storage`

```
// MinIO C++ Library for Amazon S3 Compatible Cloud Storage
// Copyright 2022-2024 MinIO, Inc.
```

[↑ Back to docs](select_cc_docs.md)

### `select`

```

#include "miniocpp/select.h"

```

[↑ Back to docs](select_cc_docs.md)

### `select_node`

```
    xpath = "/" + headers[":event-type"];
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
```

[↑ Back to docs](select_cc_docs.md)

### `size_t`

```
bool SelectHandler::ReadData() {
  size_t data_length = total_length_ - 8 - 4 - 4;
  if (response_.length() < data_length) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](select_cc_docs.md)

### `static_cast`

```
  while (true) {
    size_t length = static_cast<unsigned char>(data[0]);
    data.erase(0, 1);
```

[↑ Back to docs](select_cc_docs.md)

### `std`

```
error::Error SelectHandler::DecodeHeader(
    std::map<std::string, std::string>& headers, std::string data) {
  while (true) {
```

[↑ Back to docs](select_cc_docs.md)

### `stol`

```
    value = text.node().value();
    if (!value.empty()) bytes_scanned = std::stol(value);

```

[↑ Back to docs](select_cc_docs.md)

### `string`

```
#include <pugixml.hpp>
#include <string>

```

[↑ Back to docs](select_cc_docs.md)

### `substr`

```
  prelude_read_ = true;
  prelude_ = response_.substr(0, 8);
  response_.erase(0, 8);
```

[↑ Back to docs](select_cc_docs.md)


## T

### `text`

```
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
    std::string value;
```

[↑ Back to docs](select_cc_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `to_string`

```
      std::string msg("prelude CRC mismatch; expected: ");
      msg += std::to_string(expected) + ", got: " + std::to_string(got);
      result_func_...
```

[↑ Back to docs](select_cc_docs.md)

### `total_length_`

```
bool SelectHandler::ReadData() {
  size_t data_length = total_length_ - 8 - 4 - 4;
  if (response_.length() < data_length) return false;
```

[↑ Back to docs](select_cc_docs.md)

### `true`

```

  prelude_read_ = true;
  prelude_ = response_.substr(0, 8);
```

[↑ Back to docs](select_cc_docs.md)

### `type`

```
#include "miniocpp/http.h"
#include "miniocpp/types.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](select_cc_docs.md)

### `types`

```
#include "miniocpp/http.h"
#include "miniocpp/types.h"
#include "miniocpp/utils.h"
```

[↑ Back to docs](select_cc_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `unable`

```
      result_func_(
          error::make<SelectResult>("unable to parse XML; " + payload));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `unknown`

```
  done_ = true;
  result_func_(error::make<SelectResult>(std::string("unknown event-type ") +
                                         headers[":event...
```

[↑ Back to docs](select_cc_docs.md)

### `unsigned`

```
  while (true) {
    size_t length = static_cast<unsigned char>(data[0]);
    data.erase(0, 1);
```

[↑ Back to docs](select_cc_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `utils`

```
#include "miniocpp/types.h"
#include "miniocpp/utils.h"

```

[↑ Back to docs](select_cc_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](select_cc_docs.md)

### `value`

```
    if (data[0] != 7) {
      return error::Error("header value type is not 7");
    }
```

[↑ Back to docs](select_cc_docs.md)

### `void`

```

void SelectHandler::Reset() {
  prelude_.clear();
```

[↑ Back to docs](select_cc_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](select_cc_docs.md)

### `while`

```
    std::map<std::string, std::string>& headers, std::string data) {
  while (true) {
    size_t length = static_cast<unsigned char>(data[0]);
```

[↑ Back to docs](select_cc_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](select_cc_docs.md)

### `www`

```
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](select_cc_docs.md)


## X

### `XML`

```
      result_func_(
          error::make<SelectResult>("unable to parse XML; " + payload));
      return false;
```

[↑ Back to docs](select_cc_docs.md)

### `xdoc`

```
      headers[":event-type"] == "Stats") {
    pugi::xml_document xdoc;
    pugi::xml_parse_result result = xdoc.load_string(payload.data());
```

[↑ Back to docs](select_cc_docs.md)

### `xml_document`

```
      headers[":event-type"] == "Stats") {
    pugi::xml_document xdoc;
    pugi::xml_parse_result result = xdoc.load_string(payload.data());
```

[↑ Back to docs](select_cc_docs.md)

### `xml_parse_result`

```
    pugi::xml_document xdoc;
    pugi::xml_parse_result result = xdoc.load_string(payload.data());
    if (!result) {
```

[↑ Back to docs](select_cc_docs.md)

### `xpath`

```

    std::string xpath;
    xpath = "/" + headers[":event-type"];
```

[↑ Back to docs](select_cc_docs.md)

### `xpath_node`

```
    auto root = xdoc.select_node(xpath.c_str());
    pugi::xpath_node text;
    std::string value;
```

[↑ Back to docs](select_cc_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](select_cc_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](select_cc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
