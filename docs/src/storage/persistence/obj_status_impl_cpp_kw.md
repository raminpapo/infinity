# Keywords Index: obj_status_impl.cpp

**Source:** `src/storage/persistence/obj_status_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `array`

```
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `auto`

```
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
//         nlohmann::json range_obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `begin`

```
    if (deleted_ranges.size() >= 2) {
        auto it1 = deleted_ranges.begin();
        auto it2 = std::next(it1);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `buf`

```
//
// void ObjStat::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_size_);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `CheckValid`

```

void ObjStat::CheckValid(const std::string &obj_key, size_t current_object_size) const {
    const std::set<Range> &deleted_ranges = deleted_ranges_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `char`

```
//
// void ObjStat::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_size_);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `const`

```

// nlohmann::json ObjStat::Serialize() const {
//     nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `current_object_size`

```

void ObjStat::CheckValid(const std::string &obj_key, size_t current_object_size) const {
    const std::set<Range> &deleted_ranges = deleted_ranges_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## D

### `Deserialize`

```

void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `deleted`

```
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `deleted_ranges`

```
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `deleted_ranges_`

```
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
//         nlohmann::json range_obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    ref_count_ = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    ref_count_ = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `dump`

```
    }
    return obj.dump();
}
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `else`

```
        }
    } else if (deleted_ranges.size() == 1) {
        auto it1 = deleted_ranges.begin();
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `emplace`

```
//         range_obj["end"] = range.end_;
//         obj["deleted_ranges"].emplace_back(range_obj);
//     }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `emplace_back`

```
//         range_obj["end"] = range.end_;
//         obj["deleted_ranges"].emplace_back(range_obj);
//     }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `end`

```
//         range_obj["start"] = range.start_;
//         range_obj["end"] = range.end_;
//         obj["deleted_ranges"].emplace_back(range_obj);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `end_`

```
//         range_obj["start"] = range.start_;
//         range_obj["end"] = range.end_;
//         obj["deleted_ranges"].emplace_back(range_obj);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `error`

```
        for (auto range_obj : array) {
            if (auto item = range_obj["start"]; item.error() == simdjson::SUCCESS) {
                start = it...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `error_msg`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `fmt`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `format`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `fully`

```
        if (it1->start_ == 0 && it1->end_ == current_object_size) {
            std::string error_msg = fmt::format("CurrentObjFinalize Object {} is f...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

// size_t ObjStat::GetSizeInBytes() const {
//     size_t size = sizeof(size_t) + sizeof(size_t) + sizeof(size_t);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `get`

```
    parts_ = doc["parts"];
    if (simdjson::array array; doc["deleted_ranges"].get(array) == simdjson::SUCCESS) {
        size_t start = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `import`

```

import :obj_status;
import :status;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:obj_status.impl;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:obj_status.impl;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `intersect`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `it1`

```
    if (deleted_ranges.size() >= 2) {
        auto it1 = deleted_ranges.begin();
        auto it2 = std::next(it1);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `it2`

```
        auto it1 = deleted_ranges.begin();
        auto it2 = std::next(it1);
        while (it2 != deleted_ranges.end()) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `item`

```
        for (auto range_obj : array) {
            if (auto item = range_obj["start"]; item.error() == simdjson::SUCCESS) {
                start = it...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    ref_count_ = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## J

### `json`

```

// nlohmann::json ObjStat::Serialize() const {
//     nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `LOG_ERROR`

```
                                                    it2->end_);
                LOG_ERROR(error_msg);
            }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `len`

```
//     size_t start, end;
//     size_t len = ::infinity::ReadBufAdv<size_t>(buf);
//     for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `next`

```
        auto it1 = deleted_ranges.begin();
        auto it2 = std::next(it1);
        while (it2 != deleted_ranges.end()) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `nlohmann`

```

// nlohmann::json ObjStat::Serialize() const {
//     nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## O

### `ObjStat`

```

// nlohmann::json ObjStat::Serialize() const {
//     nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `Object`

```
            if (it1->end_ >= it2->start_) {
                std::string error_msg = fmt::format("CurrentObjFinalize Object {} deleted ranges intersect...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj`

```

module infinity_core:obj_status.impl;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj_json`

```
void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
    simdjson::parser parser;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj_key`

```

void ObjStat::CheckValid(const std::string &obj_key, size_t current_object_size) const {
    const std::set<Range> &deleted_ranges = deleted_ranges_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj_size`

```
//     nlohmann::json obj;
//     obj["obj_size"] = obj_size_;
//     obj["parts"] = parts_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj_size_`

```
//     nlohmann::json obj;
//     obj["obj_size"] = obj_size_;
//     obj["parts"] = parts_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obj_status`

```

module infinity_core:obj_status.impl;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## P

### `padded_string`

```
void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
    simdjson::parser parser;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string obj_json(str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `parts`

```
//     obj["obj_size"] = obj_size_;
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `parts_`

```
//     obj["obj_size"] = obj_size_;
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## R

### `Range`

```
            }
            deleted_ranges_.emplace(Range{.start_ = start, .end_ = end});
        }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `ReadBufAdv`

```
//
// ObjStat ObjStat::ReadBufAdv(const char *&buf) {
//     ObjStat ret;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `range`

```
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `range_obj`

```
//     for (auto &range : deleted_ranges_) {
//         nlohmann::json range_obj;
//         range_obj["start"] = range.start_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `ranges`

```
//     obj["parts"] = parts_;
//     obj["deleted_ranges"] = nlohmann::json::array();
//     for (auto &range : deleted_ranges_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `ref_count_`

```
    simdjson::document doc = parser.iterate(obj_json);
    ref_count_ = 0;
    obj_size_ = doc["obj_size"];
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `ret`

```
//     }
//     return obj;
// }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `return`

```
//     }
//     return obj;
// }
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    parts_ = doc["parts"];
    if (simdjson::array array; doc["deleted_ranges"].get(array) == simdjson::SUCCESS) {
        size_t start = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `Serialize`

```

// nlohmann::json ObjStat::Serialize() const {
//     nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `set`

```
void ObjStat::CheckValid(const std::string &obj_key, size_t current_object_size) const {
    const std::set<Range> &deleted_ranges = deleted_ranges_;
...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `simdjson`

```
void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
    simdjson::parser parser;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `size`

```
//     nlohmann::json obj;
//     obj["obj_size"] = obj_size_;
//     obj["parts"] = parts_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `size_t`

```
    if (simdjson::array array; doc["deleted_ranges"].get(array) == simdjson::SUCCESS) {
        size_t start = 0;
        size_t end = 0;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `sizeof`

```
// size_t ObjStat::GetSizeInBytes() const {
//     size_t size = sizeof(size_t) + sizeof(size_t) + sizeof(size_t);
//     size += (sizeof(size_t) + si...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `start`

```
//         nlohmann::json range_obj;
//         range_obj["start"] = range.start_;
//         range_obj["end"] = range.end_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `start_`

```
//         nlohmann::json range_obj;
//         range_obj["start"] = range.start_;
//         range_obj["end"] = range.end_;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `status`

```

module infinity_core:obj_status.impl;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `string`

```

std::string ObjStat::ToString() const {
    nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `string_view`

```

void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## T

### `ToString`

```

std::string ObjStat::ToString() const {
    nlohmann::json obj;
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `void`

```

void ObjStat::Deserialize(std::string_view str) {
    simdjson::padded_string obj_json(str);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `WriteBufAdv`

```
//
// void ObjStat::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_size_);
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `while`

```
        auto it2 = std::next(it1);
        while (it2 != deleted_ranges.end()) {
            if (it1->end_ >= it2->start_) {
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_status_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
