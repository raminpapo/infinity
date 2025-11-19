# Keywords Index: traditional_chinese_analyzer_impl.cpp

**Source:** `src/common/analyzer/traditional_chinese_analyzer_impl.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:traditional_chinese_analyzer.impl;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `ChineseAnalyzer`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const std::string &path) : ChineseAnalyzer(path) {}

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `catch`

```
        ChineseAnalyzer::Load();
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `chinese_analyzer`

```

module infinity_core:traditional_chinese_analyzer.impl;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `const`

```
namespace infinity {
static const std::string OPENCC_PATH = "opencc";

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `convert`

```
    std::string out;
    opencc_->convert(input, out);
    ChineseAnalyzer::Parse(out);
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## D

### `delete`

```
    if (own_opencc_) {
        delete opencc_;
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `dict_path_`

```
    }
    fs::path root(dict_path_);
    fs::path opencc_path(root / OPENCC_PATH);
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `exception`

```
        ChineseAnalyzer::Load();
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `exists`

```

    if (!fs::exists(opencc_path)) {
        return Status::InvalidAnalyzerFile(opencc_path);
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## F

### `Failed`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `false`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const TraditionalChineseAnalyzer &other) : ChineseAnalyzer(other) { own_opencc_ = false; }

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `import`

```

import :traditional_chinese_analyzer;
import :chinese_analyzer;
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `include`

```

#include <openccxx.h>

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:traditional_chinese_analyzer.impl;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:traditional_chinese_analyzer.impl;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `input`

```

void TraditionalChineseAnalyzer::Parse(const std::string &input) {
    std::string out;
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## J

### `jieba`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `Load`

```

Status TraditionalChineseAnalyzer::Load() {
    try {
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `load`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `new`

```
    try {
        opencc_ = new ::OpenCC(opencc_path.string());
    } catch (const std::exception &e) {
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## O

### `OPENCC_PATH`

```
namespace infinity {
static const std::string OPENCC_PATH = "opencc";

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `OpenCC`

```
    try {
        opencc_ = new ::OpenCC(opencc_path.string());
    } catch (const std::exception &e) {
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `opencc`

```

#include <openccxx.h>

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `opencc_`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const TraditionalChineseAnalyzer &other) : ChineseAnalyzer(other) { own_opencc_ = false; }

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `opencc_path`

```
    fs::path root(dict_path_);
    fs::path opencc_path(root / OPENCC_PATH);

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `openccxx`

```

#include <openccxx.h>

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `other`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const TraditionalChineseAnalyzer &other) : ChineseAnalyzer(other) { own_opencc_ = false; }

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `out`

```
void TraditionalChineseAnalyzer::Parse(const std::string &input) {
    std::string out;
    opencc_->convert(input, out);
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `own_opencc_`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const TraditionalChineseAnalyzer &other) : ChineseAnalyzer(other) { own_opencc_ = false; }

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## P

### `Parse`

```

void TraditionalChineseAnalyzer::Parse(const std::string &input) {
    std::string out;
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `path`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const std::string &path) : ChineseAnalyzer(path) {}

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `return`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load jieba analyzer");
    }
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `root`

```
    }
    fs::path root(dict_path_);
    fs::path opencc_path(root / OPENCC_PATH);
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `Status`

```

Status TraditionalChineseAnalyzer::Load() {
    try {
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `static`

```
namespace infinity {
static const std::string OPENCC_PATH = "opencc";

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `string`

```
namespace infinity {
static const std::string OPENCC_PATH = "opencc";

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## T

### `TraditionalChineseAnalyzer`

```

TraditionalChineseAnalyzer::TraditionalChineseAnalyzer(const std::string &path) : ChineseAnalyzer(path) {}

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `traditional_chinese_analyzer`

```

module infinity_core:traditional_chinese_analyzer.impl;

```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `true`

```
    }
    own_opencc_ = true;
    return Status::OK();
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `try`

```
Status TraditionalChineseAnalyzer::Load() {
    try {
        ChineseAnalyzer::Load();
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `void`

```

void TraditionalChineseAnalyzer::Parse(const std::string &input) {
    std::string out;
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](traditional_chinese_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
