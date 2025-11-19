# Keywords Index: local_file_handle.cppm

**Source:** `src/storage/io/local_file_handle.cppm`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Append`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `access_mode_`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `buffer`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Close`

```
private:
    Status Close();

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `char`

```
    i64 FileSize();
    std::tuple<char *, size_t, Status> MmapRead(const std::string &name);
    Status Unmmap(const std::string &name);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `class`

```

export enum class FileAccessMode { kWrite, kRead, kMmapRead, kInvalid };

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `compat`

```

import std.compat;
import global_resource_usage;
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `const`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("LocalFileHandle");
#endif
    }
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `enum`

```

export enum class FileAccessMode { kWrite, kRead, kMmapRead, kInvalid };

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `export`

```

export module infinity_core:local_file_handle;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## F

### `FileAccessMode`

```

export enum class FileAccessMode { kWrite, kRead, kMmapRead, kInvalid };

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `FileDescriptor`

```
public:
    i32 FileDescriptor() const { return fd_; }

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `FileSize`

```
    Status Seek(u64 nbytes);
    i64 FileSize();
    std::tuple<char *, size_t, Status> MmapRead(const std::string &name);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `fd_`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `file_access_mode`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LocalFileHandle");
#endif
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `global_resource_usage`

```
import std.compat;
import global_resource_usage;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {
#ifdef ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("LocalFileHandle");
#endif
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `i32`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `i64`

```
    Status Seek(u64 nbytes);
    i64 FileSize();
    std::tuple<char *, size_t, Status> MmapRead(const std::string &name);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `ifdef`

```
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {
#ifdef ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `infinity`

```

export module infinity_core:local_file_handle;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:local_file_handle;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `LocalFileHandle`

```

export class LocalFileHandle {
public:
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `local_file_handle`

```

export module infinity_core:local_file_handle;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## M

### `MmapRead`

```

export enum class FileAccessMode { kWrite, kRead, kMmapRead, kInvalid };

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `module`

```

export module infinity_core:local_file_handle;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `nbytes`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## P

### `Path`

```

    std::string Path() const { return path_; }

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `path`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `path_`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `private`

```

private:
    Status Close();
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `public`

```
export class LocalFileHandle {
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), a...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## R

### `Read`

```

export enum class FileAccessMode { kWrite, kRead, kMmapRead, kInvalid };

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `return`

```
public:
    i32 FileDescriptor() const { return fd_; }

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Seek`

```
    std::tuple<size_t, Status> Read(std::string &buffer, u64 nbytes);
    Status Seek(u64 nbytes);
    i64 FileSize();
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Status`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Sync`

```
    Status Unmmap(const std::string &name);
    Status Sync();

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `size_t`

```
    Status Append(const std::string &buffer, u64 nbytes);
    std::tuple<size_t, Status> Read(void *buffer, u64 nbytes);
    std::tuple<size_t, Status...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `std`

```

import std.compat;
import global_resource_usage;
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `string`

```
public:
    LocalFileHandle(i32 fd, const std::string &path, FileAccessMode file_access_mode) : fd_(fd), path_(path), access_mode_(file_access_mode) {...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `tuple`

```
    Status Append(const std::string &buffer, u64 nbytes);
    std::tuple<size_t, Status> Read(void *buffer, u64 nbytes);
    std::tuple<size_t, Status...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `Unmmap`

```
    std::tuple<char *, size_t, Status> MmapRead(const std::string &name);
    Status Unmmap(const std::string &name);
    Status Sync();
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `u64`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `void`

```

    Status Append(const void *buffer, u64 nbytes);
    Status Append(const std::string &buffer, u64 nbytes);
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](local_file_handle_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](local_file_handle_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
