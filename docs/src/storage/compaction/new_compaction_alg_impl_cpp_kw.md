# Keywords Index: new_compaction_alg_impl.cpp

**Source:** `src/storage/compaction/new_compaction_alg_impl.cpp`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `AddSegment`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `auto`

```
        for (int layer = 0; layer < cur_layer_n; ++layer) {
            auto &segment_layer = segment_layers_[layer];
            if (segment_layer.si...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `begin`

```

            segment_layer.erase(segment_layer.begin(), segment_layer.begin() + config_.m_);
            return ret;
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `CalculateLayer`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `capacity`

```
private:
    const size_t c_; // the exponent of capacity in one layer
    const size_t s_; // the size of the first layer
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `class`

```

class DBTConfig {
public:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `cnt`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `compaction`

```

module infinity_core:new_compaction_alg.impl;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `config_`

```
public:
    DBTCompactionAlg(int m, int c, int s, size_t segment_capacity) : config_(m, c, s), segment_capacity_(segment_capacity) {}

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `const`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `continue`

```
            if (segment_layer.size() < config_.m_) {
                continue;
            }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `cur_layer_n`

```
    std::vector<SegmentID> GetCompactableSegments() override {
        int cur_layer_n = segment_layers_.size();
        for (int layer = 0; layer < c...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## D

### `DBTCompactionAlg`

```

class DBTCompactionAlg : public NewCompactionAlg {
public:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `DBTConfig`

```

class DBTConfig {
public:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `DBT_COMPACTION_C`

```
std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C, ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `DBT_COMPACTION_M`

```
std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C, ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `DBT_COMPACTION_S`

```
std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C, ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `DEFAULT_SEGMENT_CAPACITY`

```
std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C, ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `default_values`

```
import :new_compaction_alg;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `emplace_back`

```
        }
        segment_layers_[layer].emplace_back(segment_id, segment_row_cnt);
    }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `erase`

```

            segment_layer.erase(segment_layer.begin(), segment_layer.begin() + config_.m_);
            return ret;
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `exponent`

```
private:
    const size_t c_; // the exponent of capacity in one layer
    const size_t s_; // the size of the first layer
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `first`

```
    const size_t c_; // the exponent of capacity in one layer
    const size_t s_; // the size of the first layer
    // layer i has capacity: c^i * s...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## G

### `GetCompactableSegments`

```

    std::vector<SegmentID> GetCompactableSegments() override {
        int cur_layer_n = segment_layers_.size();
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `GetInstance`

```

std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C,...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## H

### `has`

```
    const size_t s_; // the size of the first layer
    // layer i has capacity: c^i * s, (i >= 0)
};
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `Invalid`

```
        if (m <= 0 || c < m || s <= 0) {
            UnrecoverableError("Invalid compaction parameters");
        }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `import`

```

import :new_compaction_alg;
import :default_values;
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:new_compaction_alg.impl;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:new_compaction_alg.impl;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `int`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `LowerBound`

```

    // size_t LowerBound(int layer) const { return layer >= 1 ? s_ * std::pow(c_, layer - 1) : 0; }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `layer`

```

    size_t Upperbound(int layer) const { return s_ * std::pow(c_, layer) - 1; }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `log`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## M

### `make_unique`

```
std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C, ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `max`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## N

### `NewCompactionAlg`

```

class DBTCompactionAlg : public NewCompactionAlg {
public:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `new_compaction_alg`

```

module infinity_core:new_compaction_alg.impl;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `node`

```

    const size_t m_; // the max node cnt in one layer
private:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `one`

```

    const size_t m_; // the max node cnt in one layer
private:
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `override`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## P

### `pair`

```

    std::vector<std::vector<std::pair<SegmentID, size_t>>> segment_layers_;
};
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `parameters`

```
        if (m <= 0 || c < m || s <= 0) {
            UnrecoverableError("Invalid compaction parameters");
        }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `pow`

```

    size_t Upperbound(int layer) const { return s_ * std::pow(c_, layer) - 1; }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `private`

```
    const size_t m_; // the max node cnt in one layer
private:
    const size_t c_; // the exponent of capacity in one layer
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `public`

```
class DBTConfig {
public:
    DBTConfig(size_t m, size_t c, size_t s) : m_(m), c_(c), s_(s) {
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `push_back`

```
            for (size_t i = 0; i < config_.m_; ++i) {
                ret.push_back(segment_layer[i].first);
                total_row_cnt += segment_...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `resize`

```
        if (layer >= static_cast<int>(segment_layers_.size())) {
            segment_layers_.resize(layer + 1);
        }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `ret`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `return`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `row_cnt`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `SegmentID`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `second`

```
                ret.push_back(segment_layer[i].first);
                total_row_cnt += segment_layer[i].second;
            }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_capacity`

```
public:
    DBTCompactionAlg(int m, int c, int s, size_t segment_capacity) : config_(m, c, s), segment_capacity_(segment_capacity) {}

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_capacity_`

```
public:
    DBTCompactionAlg(int m, int c, int s, size_t segment_capacity) : config_(m, c, s), segment_capacity_(segment_capacity) {}

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_id`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_layer`

```
        int layer = config_.CalculateLayer(segment_row_cnt);
        if (layer >= static_cast<int>(segment_layers_.size())) {
            segment_laye...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_layers_`

```
        int layer = config_.CalculateLayer(segment_row_cnt);
        if (layer >= static_cast<int>(segment_layers_.size())) {
            segment_laye...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `segment_row_cnt`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `size`

```
public:
    DBTConfig(size_t m, size_t c, size_t s) : m_(m), c_(c), s_(s) {
        if (m <= 0 || c < m || s <= 0) {
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `size_t`

```
public:
    DBTConfig(size_t m, size_t c, size_t s) : m_(m), c_(c), s_(s) {
        if (m <= 0 || c < m || s <= 0) {
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `static_cast`

```

    int CalculateLayer(size_t row_cnt) const { return std::max(0, static_cast<int>(std::log(row_cnt / s_) / std::log(c_))); }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `total_row_cnt`

```
            std::vector<SegmentID> ret;
            size_t total_row_cnt = 0;
            for (size_t i = 0; i < config_.m_; ++i) {
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (m <= 0 || c < m || s <= 0) {
            UnrecoverableError("Invalid compaction parameters");
        }
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `Upperbound`

```

    size_t Upperbound(int layer) const { return s_ * std::pow(c_, layer) - 1; }

```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<NewCompactionAlg> NewCompactionAlg::GetInstance() {
    return std::make_unique<DBTCompactionAlg>(DBT_COMPACTION_M, DBT_COMPACTION_C,...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `vector`

```

    std::vector<SegmentID> GetCompactableSegments() override {
        int cur_layer_n = segment_layers_.size();
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `void`

```

    void AddSegment(SegmentID segment_id, size_t segment_row_cnt) override {
        int layer = config_.CalculateLayer(segment_row_cnt);
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_compaction_alg_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
