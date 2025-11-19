# Keywords Index: hnsw_util.cppm

**Source:** `src/storage/knn_index/knn_hnsw/hnsw_util.cppm`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `auto`

```
        HnswOptimizeOptions options;
        for (const auto &param : opt_params) {
            if (param->param_name_ == "compress_to_rabitq") {
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `bool`

```
export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `cannot`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `compress`

```
export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `compress_to_lvq`

```
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
    bool lvq_avg = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `compress_to_rabitq`

```
export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `const`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `else`

```
                options.compress_to_rabitq = true;
            } else if (param->param_name_ == "compress_to_lvq") {
                options.compress_...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `export`

```

export module infinity_core:hnsw_util;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## F

### `false`

```
export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## H

### `HnswOptimizeOptions`

```

export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `HnswUtil`

```

export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_pa...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `hnsw_util`

```

export module infinity_core:hnsw_util;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `InitParameter`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `InvalidIndexParam`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `infinity`

```

export module infinity_core:hnsw_util;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:hnsw_util;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `lvq`

```
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
    bool lvq_avg = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `lvq_avg`

```
    bool compress_to_lvq = false;
    bool lvq_avg = false;
};
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `module`

```

export module infinity_core:hnsw_util;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `multiple`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `nullopt`

```
        if (!options.compress_to_rabitq && !options.compress_to_lvq && !options.lvq_avg) {
            return std::nullopt;
        }
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `opt_params`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `optional`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `options`

```
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_params) {
        HnswOptimi...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## P

### `ParseOptimizeOptions`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `param`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `param_name_`

```
        for (const auto &param : opt_params) {
            if (param->param_name_ == "compress_to_rabitq") {
                options.compress_to_rabit...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## R

### `RecoverableError`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `rabitq`

```
export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
    bool compress_to_lvq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `return`

```
        if (!options.compress_to_rabitq && !options.compress_to_lvq && !options.lvq_avg) {
            return std::nullopt;
        }
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `Status`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `same`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `set`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `statement_common`

```

import statement_common;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `static`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `struct`

```

export struct HnswOptimizeOptions {
    bool compress_to_rabitq = false;
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `time`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `true`

```
            if (param->param_name_ == "compress_to_rabitq") {
                options.compress_to_rabitq = true;
            } else if (param->param_n...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `type`

```
        if (options.compress_to_rabitq && (options.compress_to_lvq || options.lvq_avg)) {
            RecoverableError(Status::InvalidIndexParam("mult...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `unique_ptr`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `vector`

```
export struct HnswUtil {
    static std::optional<HnswOptimizeOptions> ParseOptimizeOptions(const std::vector<std::unique_ptr<InitParameter>> &opt_par...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_util_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_util_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
