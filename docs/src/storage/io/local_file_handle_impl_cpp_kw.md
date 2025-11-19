# Keywords Index: local_file_handle_impl.cpp

**Source:** `src/storage/io/local_file_handle_impl.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Append`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `access_mode_`

```
    path_.clear();
    access_mode_ = FileAccessMode::kInvalid;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `before`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `break`

```
        if (read_count == 0) {
            break;
        }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `buffer`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Can`

```
        if (write_count == -1) {
            UnrecoverableError(fmt::format("Can't write file: {}: {}. fd: {}", path_, strerror(errno), fd_));
       ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Close`

```
    if (ret == -1) {
        UnrecoverableError(fmt::format("Close file: {}, error: {}", path_, strerror(errno)));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `cerrno`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `char`

```
    while (written < (i64)nbytes) {
        i64 write_count = write(fd_, (char *)buffer + written, nbytes - written);
        if (write_count == -1) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `clear`

```
    fd_ = -1;
    path_.clear();
    access_mode_ = FileAccessMode::kInvalid;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `close`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `closed`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `const`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("LocalFileHandle");
#endif
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `data`

```

Status LocalFileHandle::Append(const std::string &buffer, u64 nbytes) { return Append(buffer.data(), nbytes); }

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::DecrObjectCount("LocalFileHandle");
#endif
}
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `errno`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `error`

```
    if (ret == -1) {
        UnrecoverableError(fmt::format("Close file: {}, error: {}", path_, strerror(errno)));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## F

### `File`

```

LocalFileHandle::~LocalFileHandle() {
    Status status = Sync();
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `FileAccessMode`

```
    path_.clear();
    access_mode_ = FileAccessMode::kInvalid;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `FileSize`

```

i64 LocalFileHandle::FileSize() {
    struct stat s{};
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `fcntl`

```
#include <cerrno>
#include <fcntl.h>
#include <sys/stat.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `fd_`

```

    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `fmt`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `format`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `fstat`

```
    struct stat s{};
    if (fstat(fd_, &s) == -1) {
        return -1;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `fsync`

```

    fsync(fd_);
    return Status::OK();
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("LocalFileHandle");
#endif
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("LocalFileHandle");
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `i32`

```

    i32 ret = close(fd_);
    if (ret == -1) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `i64`

```
    }
    i64 written = 0;
    while (written < (i64)nbytes) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("LocalFileHandle");
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `import`

```

import :local_file_handle;
import :status;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `include`

```

#include <cerrno>
#include <fcntl.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:local_file_handle.impl;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:local_file_handle.impl;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `infinity_exception`

```
import :virtual_store;
import :infinity_exception;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `isn`

```
    if (access_mode_ != FileAccessMode::kWrite) {
        UnrecoverableError(fmt::format("File: {} isn't open.", path_));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `LocalFileHandle`

```

LocalFileHandle::~LocalFileHandle() {
    Status status = Sync();
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `local_file_handle`

```

module infinity_core:local_file_handle.impl;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `lseek`

```
Status LocalFileHandle::Seek(u64 nbytes) {
    if ((off_t)-1 == lseek(fd_, nbytes, SEEK_SET)) {
        UnrecoverableError(fmt::format("Can't seek fil...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## M

### `MmapRead`

```

std::tuple<char *, size_t, Status> LocalFileHandle::MmapRead(const std::string &name) { return {nullptr, 0, Status::OK()}; }

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `nbytes`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `nullptr`

```

std::tuple<char *, size_t, Status> LocalFileHandle::MmapRead(const std::string &name) { return {nullptr, 0, Status::OK()}; }

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `off_t`

```
Status LocalFileHandle::Seek(u64 nbytes) {
    if ((off_t)-1 == lseek(fd_, nbytes, SEEK_SET)) {
        UnrecoverableError(fmt::format("Can't seek fil...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `open`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## P

### `path_`

```
    if (ret == -1) {
        UnrecoverableError(fmt::format("Close file: {}, error: {}", path_, strerror(errno)));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## R

### `Read`

```

std::tuple<size_t, Status> LocalFileHandle::Read(void *buffer, u64 nbytes) {
    i64 read_n = 0;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `read`

```
std::tuple<size_t, Status> LocalFileHandle::Read(void *buffer, u64 nbytes) {
    i64 read_n = 0;
    while (read_n < (i64)nbytes) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `read_count`

```
        size_t a = nbytes - read_n;
        i64 read_count = read(fd_, (char *)buffer + read_n, a);
        if (read_count == 0) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `read_n`

```
std::tuple<size_t, Status> LocalFileHandle::Read(void *buffer, u64 nbytes) {
    i64 read_n = 0;
    while (read_n < (i64)nbytes) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `ret`

```
    if (!status.ok()) {
        return;
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `return`

```
    if (!status.ok()) {
        return;
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## S

### `SEEK_SET`

```
Status LocalFileHandle::Seek(u64 nbytes) {
    if ((off_t)-1 == lseek(fd_, nbytes, SEEK_SET)) {
        UnrecoverableError(fmt::format("Can't seek fil...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Seek`

```

Status LocalFileHandle::Seek(u64 nbytes) {
    if ((off_t)-1 == lseek(fd_, nbytes, SEEK_SET)) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Status`

```
LocalFileHandle::~LocalFileHandle() {
    Status status = Sync();
    if (!status.ok()) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Sync`

```
LocalFileHandle::~LocalFileHandle() {
    Status status = Sync();
    if (!status.ok()) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `seek`

```
Status LocalFileHandle::Seek(u64 nbytes) {
    if ((off_t)-1 == lseek(fd_, nbytes, SEEK_SET)) {
        UnrecoverableError(fmt::format("Can't seek fil...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `size_t`

```

std::tuple<size_t, Status> LocalFileHandle::Read(void *buffer, u64 nbytes) {
    i64 read_n = 0;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `st_size`

```
    }
    return s.st_size;
}
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `stat`

```
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `status`

```
import :local_file_handle;
import :status;
import :virtual_store;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `std`

```
#include <sys/stat.h>
#include <unistd.h>

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `strerror`

```
    if (ret == -1) {
        UnrecoverableError(fmt::format("Close file: {}, error: {}", path_, strerror(errno)));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `string`

```

Status LocalFileHandle::Append(const std::string &buffer, u64 nbytes) { return Append(buffer.data(), nbytes); }

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `struct`

```
i64 LocalFileHandle::FileSize() {
    struct stat s{};
    if (fstat(fd_, &s) == -1) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `sys`

```
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `tuple`

```

std::tuple<size_t, Status> LocalFileHandle::Read(void *buffer, u64 nbytes) {
    i64 read_n = 0;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `Unmmap`

```

Status LocalFileHandle::Unmmap(const std::string &name) { return Status::OK(); }

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `u64`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `unistd`

```
#include <sys/stat.h>
#include <unistd.h>

```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `virtual_store`

```
import :status;
import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `void`

```

Status LocalFileHandle::Append(const void *buffer, u64 nbytes) {
    if (access_mode_ != FileAccessMode::kWrite) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `was`

```
    if (fd_ == -1) {
        UnrecoverableError(fmt::format("File was closed before or not open"));
    }
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `while`

```
    i64 written = 0;
    while (written < (i64)nbytes) {
        i64 write_count = write(fd_, (char *)buffer + written, nbytes - written);
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `write`

```
    while (written < (i64)nbytes) {
        i64 write_count = write(fd_, (char *)buffer + written, nbytes - written);
        if (write_count == -1) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `write_count`

```
    while (written < (i64)nbytes) {
        i64 write_count = write(fd_, (char *)buffer + written, nbytes - written);
        if (write_count == -1) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `written`

```
    }
    i64 written = 0;
    while (written < (i64)nbytes) {
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
