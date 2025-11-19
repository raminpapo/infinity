# Keywords Index: korean_analyzer_impl.cpp

**Source:** `src/common/analyzer/korean_analyzer_impl.cpp`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:korean_analyzer.impl;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `base_path`

```

KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `catch`

```
        mecab_ = new jma::MeCab(knowledge_path_);
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean a...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `cjk_`

```
KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
    own_mecab_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `common_analyzer`

```
import :analyzer;
import :common_analyzer;
import :status;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `const`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ko-dic";

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## D

### `delete`

```
    if (own_mecab_)
        delete mecab_;
}
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `dic`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ko-dic";

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## F

### `Failed`

```
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean analyzer");
    }
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `false`

```
    knowledge_path_ = other.knowledge_path_;
    own_mecab_ = false;
    SetCaseSensitive(false);
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean analyzer");
    }
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `ijma`

```
import :status;
import :ijma;
import :korean_analyzer;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `import`

```

import :term;
import :analyzer;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `include`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <mecab_wrapper.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:korean_analyzer.impl;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:korean_analyzer.impl;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## J

### `jma`

```
import :status;
import :ijma;
import :korean_analyzer;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `KNOWLEDGE_PATH`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ko-dic";

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Korean`

```

KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `KoreanAnalyzer`

```

KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `knowledge_path`

```
    fs::path root(base_path);
    fs::path knowledge_path(root / KNOWLEDGE_PATH);
    knowledge_path_ = "-d " + knowledge_path.string();
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `knowledge_path_`

```
    fs::path knowledge_path(root / KNOWLEDGE_PATH);
    knowledge_path_ = "-d " + knowledge_path.string();
}
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `korean_analyzer`

```

module infinity_core:korean_analyzer.impl;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Load`

```

Status KoreanAnalyzer::Load() {
    try {
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `load`

```
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean analyzer");
    }
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `logic_error`

```
        mecab_ = new jma::MeCab(knowledge_path_);
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean a...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## M

### `MeCab`

```
    try {
        mecab_ = new jma::MeCab(knowledge_path_);
    } catch (std::logic_error) {
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `mecab`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <mecab_wrapper.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `mecab_`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <mecab_wrapper.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `mecab_wrapper`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <mecab_wrapper.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `new`

```
    try {
        mecab_ = new jma::MeCab(knowledge_path_);
    } catch (std::logic_error) {
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `other`

```

KoreanAnalyzer::KoreanAnalyzer(const KoreanAnalyzer &other) {
    cjk_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `own_mecab_`

```
    cjk_ = true;
    own_mecab_ = true;
    fs::path root(base_path);
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## P

### `path`

```

KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `pop`

```
#include <mecab_wrapper.h>
#pragma clang diagnostic pop

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `return`

```
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load Korean analyzer");
    }
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `root`

```
    own_mecab_ = true;
    fs::path root(base_path);
    fs::path knowledge_path(root / KNOWLEDGE_PATH);
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `SetCaseSensitive`

```
    own_mecab_ = false;
    SetCaseSensitive(false);
}
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Status`

```

Status KoreanAnalyzer::Load() {
    try {
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `set`

```
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <mecab_wrapper.h>
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `static`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ko-dic";

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `status`

```
import :common_analyzer;
import :status;
import :ijma;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `string`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ko-dic";

```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## T

### `term`

```

import :term;
import :analyzer;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `true`

```
KoreanAnalyzer::KoreanAnalyzer(const std::string &base_path) {
    cjk_ = true;
    own_mecab_ = true;
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `try`

```
Status KoreanAnalyzer::Load() {
    try {
        mecab_ = new jma::MeCab(knowledge_path_);
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
