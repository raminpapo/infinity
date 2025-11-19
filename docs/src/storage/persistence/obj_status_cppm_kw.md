# Keywords Index: obj_status.cppm

**Source:** `src/storage/persistence/obj_status.cppm`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `atomic`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `attribute`

```
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of ...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `bool`

```
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
    bool operator==(const Range &rhs) con...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `buf`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjStat ReadBufAdv(const char *&buf);
```

[↑ Back to docs](obj_status_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `CheckValid`

```

    void CheckValid(const std::string &obj_key, size_t current_object_size) const;
};
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Cover`

```
    bool operator==(const Range &rhs) const { return start_ == rhs.start_ && end_ == rhs.end_; }
    bool Cover(const Range &rhs) const { return start...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `cache`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `cached`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `cached_`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `char`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjStat ReadBufAdv(const char *&buf);
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `class`

```

export enum class ObjCached {
    kNotCached,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `const`

```
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
    bool operator==(const Range &rhs) con...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `current_object_size`

```

    void CheckValid(const std::string &obj_key, size_t current_object_size) const;
};
```

[↑ Back to docs](obj_status_cppm_docs.md)


## D

### `Deserialize`

```

    void Deserialize(std::string_view str);

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `default`

```

    ObjStat() = default;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `deleted_ranges_`

```
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Range> deleted_ranges_{};

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `end_`

```
    size_t start_{}; // inclusive
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `enum`

```

export enum class ObjCached {
    kNotCached,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `excluded`

```
export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `exclusive`

```
    size_t start_{}; // inclusive
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `export`

```

export module infinity_core:obj_status;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `footer`

```
export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## G

### `GetSizeInBytes`

```

    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Intersect`

```
    bool Cover(const Range &rhs) const { return start_ <= rhs.start_ && rhs.end_ <= end_; }
    bool Intersect(const Range &rhs) const { return start_...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `inclusive`

```
export struct Range {
    size_t start_{}; // inclusive
    size_t end_{};   // exclusive
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `infinity`

```

export module infinity_core:obj_status;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:obj_status;

```

[↑ Back to docs](obj_status_cppm_docs.md)


## J

### `json`

```

    // nlohmann::json Serialize() const;

```

[↑ Back to docs](obj_status_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `load`

```
    kNotCached,
    kDownloading,
    kCached,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `localdisk`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `move`

```
    ObjStat(ObjStat &&other)
        : obj_size_(other.obj_size_), parts_(other.parts_), ref_count_(other.ref_count_), deleted_ranges_(std::move(other...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `nlohmann`

```

    // nlohmann::json Serialize() const;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `number`

```
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Rang...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## O

### `ObjCached`

```

export enum class ObjCached {
    kNotCached,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `ObjStat`

```

export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `obj_key`

```

    void CheckValid(const std::string &obj_key, size_t current_object_size) const;
};
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `obj_size`

```
export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `obj_size_`

```
export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `obj_status`

```

export module infinity_core:obj_status;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `object`

```
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `operator`

```
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
    bool operator==(const Range &rhs) con...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `other`

```

    ObjStat(const ObjStat &other)
        : obj_size_(other.obj_size_), parts_(other.parts_), ref_count_(other.ref_count_), deleted_ranges_(other.del...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## P

### `part`

```
import std.compat;
import third_party;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `parts`

```
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `parts_`

```
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `present`

```
export struct ObjStat {
    size_t obj_size_{};  // footer (if present) is excluded
    size_t parts_{};     // an object attribute
```

[↑ Back to docs](obj_status_cppm_docs.md)


## R

### `Range`

```

export struct Range {
    size_t start_{}; // inclusive
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `ReadBufAdv`

```
    // void WriteBufAdv(char *&buf) const;
    // static ObjStat ReadBufAdv(const char *&buf);

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `ref_count`

```
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Rang...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `ref_count_`

```
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Rang...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `return`

```
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
    bool operator==(const Range &rhs) con...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `rhs`

```
    size_t end_{};   // exclusive
    bool operator<(const Range &rhs) const { return start_ < rhs.start_; }
    bool operator==(const Range &rhs) con...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `Serialize`

```

    // nlohmann::json Serialize() const;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `set`

```
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Range> deleted_ranges_{};

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `size_t`

```
export struct Range {
    size_t start_{}; // inclusive
    size_t end_{};   // exclusive
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `some`

```
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Rang...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `start_`

```
export struct Range {
    size_t start_{}; // inclusive
    size_t end_{};   // exclusive
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `static`

```
    // void WriteBufAdv(char *&buf) const;
    // static ObjStat ReadBufAdv(const char *&buf);

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `status`

```

export module infinity_core:obj_status;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `store`

```
            deleted_ranges_ = other.deleted_ranges_;
            cached_.store(other.cached_.load());
        }
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `string`

```

    std::string ToString() const;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `string_view`

```

    void Deserialize(std::string_view str);

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `struct`

```

export struct Range {
    size_t start_{}; // inclusive
```

[↑ Back to docs](obj_status_cppm_docs.md)


## T

### `ToString`

```

    std::string ToString() const;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `user`

```
    size_t parts_{};     // an object attribute
    size_t ref_count_{}; // the number of user (R and W) of some part of this object
    std::set<Rang...
```

[↑ Back to docs](obj_status_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `void`

```

    void Deserialize(std::string_view str);

```

[↑ Back to docs](obj_status_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `WriteBufAdv`

```
    // size_t GetSizeInBytes() const;
    // void WriteBufAdv(char *&buf) const;
    // static ObjStat ReadBufAdv(const char *&buf);
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `whether`

```

    std::atomic<ObjCached> cached_ = ObjCached::kCached; // whether the object is in localdisk cache

```

[↑ Back to docs](obj_status_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
