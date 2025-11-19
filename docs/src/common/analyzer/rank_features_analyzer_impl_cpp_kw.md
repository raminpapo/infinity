# Keywords Index: rank_features_analyzer_impl.cpp

**Source:** `src/common/analyzer/rank_features_analyzer_impl.cpp`
**Total Keywords:** 109

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:rank_features_analyzer.impl;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `auto`

```
    u32 offset = 0;
    for (auto element : doc.get_array()) {
        auto item = element.value();
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `const`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## D

### `data`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    u32 offset = 0;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    u32 offset = 0;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `element`

```
    u32 offset = 0;
    for (auto element : doc.get_array()) {
        auto item = element.value();
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## F

### `Float122ToUInt16`

```
                float value = field.value().get<float>();
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data,...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `false`

```
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data, key.data(), key.size(), offset++, 0, false, weight);
    ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `field`

```
        if (item.type() == simdjson::json_type::object) {
            for (auto field : item.get_object()) {
                std::string_view key = fi...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `float`

```
import :analyzer;
import :smallfloat;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `func`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## G

### `get`

```
    u32 offset = 0;
    for (auto element : doc.get_array()) {
        auto item = element.value();
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `get_array`

```
    u32 offset = 0;
    for (auto element : doc.get_array()) {
        auto item = element.value();
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `get_object`

```
        if (item.type() == simdjson::json_type::object) {
            for (auto field : item.get_object()) {
                std::string_view key = fi...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## H

### `HookType`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `import`

```

import :rank_features_analyzer;
import :term;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:rank_features_analyzer.impl;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:rank_features_analyzer.impl;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `input`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `int`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `item`

```
    for (auto element : doc.get_array()) {
        auto item = element.value();
        if (item.type() == simdjson::json_type::object) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
    u32 offset = 0;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## J

### `json`

```
int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
    simdjson::par...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `json_type`

```
        auto item = element.value();
        if (item.type() == simdjson::json_type::object) {
            for (auto field : item.get_object()) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `key`

```
            for (auto field : item.get_object()) {
                std::string_view key = field.unescaped_key();
                float value = field.v...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `module`

```

module infinity_core:rank_features_analyzer.impl;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## O

### `object`

```
        auto item = element.value();
        if (item.type() == simdjson::json_type::object) {
            for (auto field : item.get_object()) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `offset`

```
    simdjson::document doc = parser.iterate(json);
    u32 offset = 0;
    for (auto element : doc.get_array()) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## P

### `padded_string`

```
int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
    simdjson::par...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json(input.text_);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## R

### `RankFeaturesAnalyzer`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `rank_features_analyzer`

```

module infinity_core:rank_features_analyzer.impl;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `return`

```
    }
    return 0;
}
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `SmallFloat`

```
                float value = field.value().get<float>();
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data,...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `simdjson`

```
int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
    simdjson::par...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `size`

```
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data, key.data(), key.size(), offset++, 0, false, weight);
    ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `smallfloat`

```
import :analyzer;
import :smallfloat;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `string_view`

```
            for (auto field : item.get_object()) {
                std::string_view key = field.unescaped_key();
                float value = field.v...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## T

### `Term`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `term`

```
import :rank_features_analyzer;
import :term;
import :analyzer;
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `text_`

```
int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
    simdjson::par...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `type`

```
        auto item = element.value();
        if (item.type() == simdjson::json_type::object) {
            for (auto field : item.get_object()) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `u16`

```
                float value = field.value().get<float>();
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data,...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `u32`

```
    simdjson::document doc = parser.iterate(json);
    u32 offset = 0;
    for (auto element : doc.get_array()) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `unescaped_key`

```
            for (auto field : item.get_object()) {
                std::string_view key = field.unescaped_key();
                float value = field.v...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `value`

```
    for (auto element : doc.get_array()) {
        auto item = element.value();
        if (item.type() == simdjson::json_type::object) {
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `void`

```

int RankFeaturesAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    simdjson::padded_string json(input.text_);
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `weight`

```
                float value = field.value().get<float>();
                u16 weight = SmallFloat::Float122ToUInt16(value);
                func(data,...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rank_features_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
