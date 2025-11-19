# Keywords Index: japanese_analyzer_impl.cpp

**Source:** `src/common/analyzer/japanese_analyzer_impl.cpp`
**Total Keywords:** 158

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Analyzer`

```

JapaneseAnalyzer::JapaneseAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:japanese_analyzer.impl;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `analyzer_`

```
    jma::JMA_Factory *factory = jma::JMA_Factory::instance();
    analyzer_ = factory->createAnalyzer();
    fs::path root(base_path);
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `append`

```
                std::string msg = "Failed to load JMA knowledge from path: ";
                msg.append(knowledge_path);
                throw std::l...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `base_path`

```

JapaneseAnalyzer::JapaneseAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `c_str`

```
    try {
        knowledge_ = JMAKnowledge::instance(knowledge_path_.c_str()).knowledge_;
    } catch (std::logic_error) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `catch`

```
        knowledge_ = JMAKnowledge::instance(knowledge_path_.c_str()).knowledge_;
    } catch (std::logic_error) {
        return Status::InvalidAnalyz...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `char`

```
// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `character`

```

// Special character is Japanese POS
static constexpr const char *JAPANESE_SC = "S-G";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `cjk_`

```
JapaneseAnalyzer::JapaneseAnalyzer(const std::string &base_path) {
    cjk_ = true;
    jma::JMA_Factory *factory = jma::JMA_Factory::instance();
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `class`

```

class JMAKnowledge {
private:
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `common_analyzer`

```
import :analyzer;
import :common_analyzer;
import :status;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `const`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `constexpr`

```
// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## D

### `default`

```
    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `delete`

```
    }
    ~JMAKnowledge() { delete knowledge_; }

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `dictioanry`

```
            knowledge_ = jma::JMA_Factory::instance()->createKnowledge();
            // load system dictioanry files
            knowledge_->setSyste...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## F

### `Failed`

```
            if (knowledge_->loadDict() == 0) {
                std::string msg = "Failed to load JMA knowledge from path: ";
                msg.appen...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Foreign`

```

// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `factory`

```
    cjk_ = true;
    jma::JMA_Factory *factory = jma::JMA_Factory::instance();
    analyzer_ = factory->createAnalyzer();
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `false`

```

    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `files`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `fl_morp_`

```
    sentence_ = new jma::Sentence();
    fl_morp_ = analyzer_->getCodeFromStr(JAPANESE_FL);
    sc_morp_ = analyzer_->getCodeFromStr(JAPANESE_SC);
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `from`

```
            if (knowledge_->loadDict() == 0) {
                std::string msg = "Failed to load JMA knowledge from path: ";
                msg.appen...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Index`

```
    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    } catch (std::logic_error) {
        return Status::InvalidAnalyzerFile("Failed to load JMA analyzer");
    }
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `ijma`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <ijma.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `import`

```

import :japanese_analyzer;
import :term;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `include`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <ijma.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:japanese_analyzer.impl;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:japanese_analyzer.impl;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `instance`

```
        if (knowledge_path != nullptr) {
            knowledge_ = jma::JMA_Factory::instance()->createKnowledge();
            // load system dictioan...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `ipadic`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## J

### `JAPANESE_FL`

```
// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `JAPANESE_SC`

```
// Special character is Japanese POS
static constexpr const char *JAPANESE_SC = "S-G";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `JMA`

```

class JMAKnowledge {
private:
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `JMAKnowledge`

```

class JMAKnowledge {
private:
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `JMA_Factory`

```
        if (knowledge_path != nullptr) {
            knowledge_ = jma::JMA_Factory::instance()->createKnowledge();
            // load system dictioan...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Japanese`

```

// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `JapaneseAnalyzer`

```

JapaneseAnalyzer::JapaneseAnalyzer(const std::string &base_path) {
    cjk_ = true;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `japanese_analyzer`

```

module infinity_core:japanese_analyzer.impl;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `jma`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <ijma.h>
#pragma clang diagnostic pop
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `KNOWLEDGE_PATH`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Knowledge`

```

class JMAKnowledge {
private:
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `knowledge`

```
private:
    JMAKnowledge(const char *knowledge_path) {
        if (knowledge_path != nullptr) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `knowledge_`

```
private:
    JMAKnowledge(const char *knowledge_path) {
        if (knowledge_path != nullptr) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `knowledge_path`

```
private:
    JMAKnowledge(const char *knowledge_path) {
        if (knowledge_path != nullptr) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `knowledge_path_`

```
    fs::path knowledge_path(root / KNOWLEDGE_PATH);
    knowledge_path_ = knowledge_path.string();
    sentence_ = new jma::Sentence();
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Language`

```

// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Load`

```

Status JapaneseAnalyzer::Load() {
    try {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `load`

```
            knowledge_ = jma::JMA_Factory::instance()->createKnowledge();
            // load system dictioanry files
            knowledge_->setSyste...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `logic_error`

```
                msg.append(knowledge_path);
                throw std::logic_error(msg);
            }
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `mecab`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `mode`

```
    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `msg`

```
            if (knowledge_->loadDict() == 0) {
                std::string msg = "Failed to load JMA knowledge from path: ";
                msg.appen...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `new`

```
    knowledge_path_ = knowledge_path.string();
    sentence_ = new jma::Sentence();
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `nullptr`

```
    JMAKnowledge(const char *knowledge_path) {
        if (knowledge_path != nullptr) {
            knowledge_ = jma::JMA_Factory::instance()->createK...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## O

### `OPTION_TYPE_COMPOUND_MORPHOLOGY`

```
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_DECOMPOSE_USER_NOUN, 0);
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_COMPOUND_MORPHOLOGY, ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_HALF_WIDTH`

```
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_COMPOUND_MORPHOLOGY, 0);
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_CONVERT_TO_HALF_WIDTH...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_LOWER_CASE`

```
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_CONVERT_TO_HALF_WIDTH, 1);
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_CONVERT_TO_LOWER_CA...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `OPTION_TYPE_DECOMPOSE_USER_NOUN`

```
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, 1);
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_DECOMPOSE_USER_NOUN, 0);
    analyz...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `OPTION_TYPE_NBEST`

```
void JapaneseAnalyzer::SetIndexMode() {
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, 1);
    analyzer_->setOption(jma::Analyzer::OPTION_...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `OPTION_TYPE_POS_FORMAT_ALPHABET`

```
    sc_morp_ = analyzer_->getCodeFromStr(JAPANESE_SC);
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_POS_FORMAT_ALPHABET, 1);

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `other`

```

JapaneseAnalyzer::JapaneseAnalyzer(const JapaneseAnalyzer &other) : knowledge_(other.knowledge_) {
    cjk_ = true;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## P

### `POS`

```

// Foreign Language is Japanese POS
static constexpr const char *JAPANESE_FL = "S-A";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `path`

```
private:
    JMAKnowledge(const char *knowledge_path) {
        if (knowledge_path != nullptr) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `pop`

```
#include <ijma.h>
#pragma clang diagnostic pop

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `private`

```
class JMAKnowledge {
private:
    JMAKnowledge(const char *knowledge_path) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `public`

```

public:
    static JMAKnowledge &instance(const char *knowledge_path) {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `return`

```
        static JMAKnowledge instance(knowledge_path);
        return instance;
    }
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `root`

```
    analyzer_ = factory->createAnalyzer();
    fs::path root(base_path);
    fs::path knowledge_path(root / KNOWLEDGE_PATH);
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Sentence`

```
    knowledge_path_ = knowledge_path.string();
    sentence_ = new jma::Sentence();
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `SetCaseSensitive`

```

    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `SetIndexMode`

```
    SetCaseSensitive(false);
    SetIndexMode(); // Index mode is set by default
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `SetLabelMode`

```

void JapaneseAnalyzer::SetLabelMode() {
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, 1);
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Special`

```

// Special character is Japanese POS
static constexpr const char *JAPANESE_SC = "S-G";
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Status`

```

Status JapaneseAnalyzer::Load() {
    try {
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `sc_morp_`

```
    fl_morp_ = analyzer_->getCodeFromStr(JAPANESE_FL);
    sc_morp_ = analyzer_->getCodeFromStr(JAPANESE_SC);
    analyzer_->setOption(jma::Analyzer::...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `sentence_`

```
    knowledge_path_ = knowledge_path.string();
    sentence_ = new jma::Sentence();
}
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `set`

```
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <ijma.h>
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `static`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `status`

```
import :common_analyzer;
import :status;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `string`

```
namespace infinity {
static const std::string KNOWLEDGE_PATH = "mecab/ipadic";

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `system`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## T

### `term`

```
import :japanese_analyzer;
import :term;
import :analyzer;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `throw`

```
                msg.append(knowledge_path);
                throw std::logic_error(msg);
            }
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `true`

```
JapaneseAnalyzer::JapaneseAnalyzer(const std::string &base_path) {
    cjk_ = true;
    jma::JMA_Factory *factory = jma::JMA_Factory::instance();
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `try`

```
Status JapaneseAnalyzer::Load() {
    try {
        knowledge_ = JMAKnowledge::instance(knowledge_path_.c_str()).knowledge_;
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `void`

```

void JapaneseAnalyzer::SetIndexMode() {
    analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, 1);
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
