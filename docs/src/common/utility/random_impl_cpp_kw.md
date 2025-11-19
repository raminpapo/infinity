# Keywords Index: random_impl.cpp

**Source:** `src/common/utility/random_impl.cpp`
**Total Keywords:** 127

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `auto`

```
        if (!use_persistence_manager) {
            if (auto status = VirtualStore::MakeDirectory(temp); status.ok()) {
                created = true...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `available_chars`

```
namespace {
std::string available_chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
}
```

[↑ Back to docs](random_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `bool`

```
    std::string rand, result;
    static bool initialized = false;
    if (!initialized) {
```

[↑ Back to docs](random_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `ConcatenatePath`

```
        result = fmt::format("{}_{}", rand, name);
        temp = VirtualStore::ConcatenatePath(parent_dir, result);
        ++cnt;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `Created`

```
    } while (!created);
    LOG_DEBUG(fmt::format("Created directory {} in {} times", temp, cnt));
    return std::make_shared<std::string>(std::move(...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `cnt`

```
    std::string rand, temp, result;
    int cnt = 0;
    static bool initialized = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<std::string> DetermineRandomPath(const std::string &name) {
    std::string rand, result;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `created`

```
    bool use_persistence_manager = InfinityContext::instance().persistence_manager();
    bool created = false;
    do {
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `cstdlib`

```
#include <cassert>
#include <cstdlib>

```

[↑ Back to docs](random_impl_cpp_docs.md)


## D

### `DEFAULT_RANDOM_NAME_LEN`

```
    }
    rand = RandomString(DEFAULT_RANDOM_NAME_LEN);
    result = fmt::format("{}_{}", rand, name);
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `DetermineRandomPath`

```

std::shared_ptr<std::string> DetermineRandomPath(const std::string &name) {
    std::string rand, result;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `DetermineRandomString`

```

std::shared_ptr<std::string> DetermineRandomString(const std::string &parent_dir, const std::string &name) {
    assert(std::filesystem::path(parent_...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `default_values`

```
import :virtual_store;
import :default_values;
import :infinity_context;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `directory`

```
    } while (!created);
    LOG_DEBUG(fmt::format("Created directory {} in {} times", temp, cnt));
    return std::make_shared<std::string>(std::move(...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](random_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `else`

```
                created = true;
            } else {
                created = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)


## F

### `false`

```
    std::string rand, result;
    static bool initialized = false;
    if (!initialized) {
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `filesystem`

```
std::shared_ptr<std::string> DetermineRandomString(const std::string &parent_dir, const std::string &name) {
    assert(std::filesystem::path(parent_d...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `fmt`

```
std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `format`

```
std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
```

[↑ Back to docs](random_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `InfinityContext`

```

    bool use_persistence_manager = InfinityContext::instance().persistence_manager();
    bool created = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `import`

```

import :random;
import :logger;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:random.impl;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `infinity_context`

```
import :default_values;
import :infinity_context;
import :status;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:random.impl;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `initialized`

```
    std::string rand, result;
    static bool initialized = false;
    if (!initialized) {
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `instance`

```

    bool use_persistence_manager = InfinityContext::instance().persistence_manager();
    bool created = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `int`

```
    std::string rand, temp, result;
    int cnt = 0;
    static bool initialized = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `is_absolute`

```
std::shared_ptr<std::string> DetermineRandomString(const std::string &parent_dir, const std::string &name) {
    assert(std::filesystem::path(parent_d...
```

[↑ Back to docs](random_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    } while (!created);
    LOG_DEBUG(fmt::format("Created directory {} in {} times", temp, cnt));
    return std::make_shared<std::string>(std::move(...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `LOG_WARN`

```
std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `len`

```

std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `logger`

```
import :random;
import :logger;
import :virtual_store;
```

[↑ Back to docs](random_impl_cpp_docs.md)


## M

### `MakeDirectory`

```
        if (!use_persistence_manager) {
            if (auto status = VirtualStore::MakeDirectory(temp); status.ok()) {
                created = true...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `make_shared`

```
    result = fmt::format("{}_{}", rand, name);
    return std::make_shared<std::string>(std::move(result));
}
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `move`

```
    result = fmt::format("{}_{}", rand, name);
    return std::make_shared<std::string>(std::move(result));
}
```

[↑ Back to docs](random_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `nullptr`

```
        initialized = true;
        srand(std::time(nullptr));
    }
```

[↑ Back to docs](random_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)


## P

### `parent_dir`

```

std::shared_ptr<std::string> DetermineRandomString(const std::string &parent_dir, const std::string &name) {
    assert(std::filesystem::path(parent_...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `path`

```
std::shared_ptr<std::string> DetermineRandomString(const std::string &parent_dir, const std::string &name) {
    assert(std::filesystem::path(parent_d...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `persistence_manager`

```

    bool use_persistence_manager = InfinityContext::instance().persistence_manager();
    bool created = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)


## R

### `RandomString`

```

std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `rand`

```

module infinity_core:random.impl;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `rand_i`

```
    for (size_t i = 0; i < len; i++) {
        size_t rand_i = random() % available_chars.size();
        ret[i] = available_chars[rand_i];
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `random`

```

module infinity_core:random.impl;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::string> DetermineRandomPath(const std::string &name) {
    std::string rand, result;
    static bool initialized = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `ret`

```
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
    for (size_t i = 0; i < len; i++) {
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `return`

```
    }
    return ret;
}
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](random_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `Set`

```
std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `seed`

```
std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
    std::string ret(len, '\0');
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::string> DetermineRandomPath(const std::string &name) {
    std::string rand, result;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `size`

```

std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `size_t`

```

std::string RandomString(size_t len) {
    // LOG_WARN(fmt::format("Set seed: {}", seed));
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `srand`

```
        initialized = true;
        srand(std::time(nullptr));
    }
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `static`

```
    std::string rand, result;
    static bool initialized = false;
    if (!initialized) {
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `std`

```
#include <cassert>
#include <cstdlib>

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `string`

```
namespace {
std::string available_chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
}
```

[↑ Back to docs](random_impl_cpp_docs.md)


## T

### `temp`

```
    assert(std::filesystem::path(parent_dir).is_absolute());
    std::string rand, temp, result;
    int cnt = 0;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](random_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `time`

```
        initialized = true;
        srand(std::time(nullptr));
    }
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `times`

```
    } while (!created);
    LOG_DEBUG(fmt::format("Created directory {} in {} times", temp, cnt));
    return std::make_shared<std::string>(std::move(...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `true`

```
    if (!initialized) {
        initialized = true;
        srand(std::time(nullptr));
```

[↑ Back to docs](random_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `use_persistence_manager`

```

    bool use_persistence_manager = InfinityContext::instance().persistence_manager();
    bool created = false;
```

[↑ Back to docs](random_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `VirtualStore`

```
        result = fmt::format("{}_{}", rand, name);
        temp = VirtualStore::ConcatenatePath(parent_dir, result);
        ++cnt;
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `virtual_store`

```
import :logger;
import :virtual_store;
import :default_values;
```

[↑ Back to docs](random_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `while`

```
        }
    } while (!created);
    LOG_DEBUG(fmt::format("Created directory {} in {} times", temp, cnt));
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](random_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](random_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](random_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
