# Keywords Index: stream_reader_impl.cpp

**Source:** `src/storage/io/stream_reader_impl.cpp`
**Total Keywords:** 90

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `bool`

```

bool StreamReader::ReadLine(std::string &line) {
    if (getline(file_, line)) {
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Close`

```

StreamReader::~StreamReader() { Close(); }

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `can`

```
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `close`

```

void StreamReader::Close() { file_.close(); }

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `const`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `else`

```
        return true;
    } else {
        return false;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## F

### `false`

```
    } else {
        return false;
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `file_`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `file_name`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `fmt`

```
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `format`

```
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## G

### `getline`

```
bool StreamReader::ReadLine(std::string &line) {
    if (getline(file_, line)) {
        return true;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## I

### `IOError`

```
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Init`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `import`

```

import :stream_reader;
import :status;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:stream_reader.impl;

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:stream_reader.impl;

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :stream_reader;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `is_open`

```
    file_.open(file_name);
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `line`

```

bool StreamReader::ReadLine(std::string &line) {
    if (getline(file_, line)) {
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `module`

```

module infinity_core:stream_reader.impl;

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `open`

```
Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
    if (!file_.is_open()) {
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## R

### `ReadLine`

```

bool StreamReader::ReadLine(std::string &line) {
    if (getline(file_, line)) {
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `return`

```
    if (!file_.is_open()) {
        return Status::IOError(fmt::format("{} can't open", file_name));
    }
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `Status`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `StreamReader`

```

StreamReader::~StreamReader() { Close(); }

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `status`

```
import :stream_reader;
import :status;
import :infinity_exception;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `stream_reader`

```

module infinity_core:stream_reader.impl;

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `string`

```

Status StreamReader::Init(const std::string &file_name) {
    file_.open(file_name);
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `true`

```
    if (getline(file_, line)) {
        return true;
    } else {
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `void`

```

void StreamReader::Close() { file_.close(); }

```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stream_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
