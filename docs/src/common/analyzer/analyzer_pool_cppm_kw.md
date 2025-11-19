# Keywords Index: analyzer_pool.cppm

**Source:** `src/common/analyzer/analyzer_pool.cppm`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Analyzer`

```

export class AnalyzerPool : public Singleton<AnalyzerPool> {
public:
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `AnalyzerNameToInt`

```

    static u64 AnalyzerNameToInt(const char *str);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `AnalyzerPool`

```

export class AnalyzerPool : public Singleton<AnalyzerPool> {
public:
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `analyzer`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `analyzer_pool`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## C

### `CHINESE`

```
public:
    static constexpr std::string_view CHINESE = "chinese";
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `CacheType`

```
public:
    using CacheType = FlatHashMap<std::string_view, std::unique_ptr<Analyzer>>;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `cache_`

```
private:
    CacheType cache_{};
};
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `char`

```

    static u64 AnalyzerNameToInt(const char *str);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `chinese`

```
public:
    static constexpr std::string_view CHINESE = "chinese";
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `class`

```

export class AnalyzerPool : public Singleton<AnalyzerPool> {
public:
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `const`

```

    std::tuple<std::unique_ptr<Analyzer>, Status> GetAnalyzer(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `constexpr`

```
public:
    static constexpr std::string_view CHINESE = "chinese";
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `export`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## F

### `FlatHashMap`

```
public:
    using CacheType = FlatHashMap<std::string_view, std::unique_ptr<Analyzer>>;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## G

### `GetAnalyzer`

```

    std::tuple<std::unique_ptr<Analyzer>, Status> GetAnalyzer(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `import`

```

import :singleton;
import :analyzer;
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `infinity`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## J

### `JAPANESE`

```
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
    static constexpr std::string_view JAPANESE = "japanese";
    static cons...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `japanese`

```
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
    static constexpr std::string_view JAPANESE = "japanese";
    static cons...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## K

### `KEYWORD`

```
    static constexpr std::string_view IK = "ik";
    static constexpr std::string_view KEYWORD = "keyword";
    static constexpr std::string_view WHIT...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `KOREAN`

```
    static constexpr std::string_view JAPANESE = "japanese";
    static constexpr std::string_view KOREAN = "korean";
    static constexpr std::string...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `keyword`

```
    static constexpr std::string_view IK = "ik";
    static constexpr std::string_view KEYWORD = "keyword";
    static constexpr std::string_view WHIT...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `korean`

```
    static constexpr std::string_view JAPANESE = "japanese";
    static constexpr std::string_view KOREAN = "korean";
    static constexpr std::string...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `module`

```

export module infinity_core:analyzer_pool;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## N

### `NGRAM`

```
    static constexpr std::string_view STANDARD = "standard";
    static constexpr std::string_view NGRAM = "ngram";
    static constexpr std::string_v...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `ngram`

```
    static constexpr std::string_view STANDARD = "standard";
    static constexpr std::string_view NGRAM = "ngram";
    static constexpr std::string_v...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `private`

```

private:
    CacheType cache_{};
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `public`

```

export class AnalyzerPool : public Singleton<AnalyzerPool> {
public:
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## R

### `RAG`

```
    static constexpr std::string_view NGRAM = "ngram";
    static constexpr std::string_view RAG = "rag";
    static constexpr std::string_view IK = "...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `RANKFEATURES`

```
    static constexpr std::string_view WHITESPACE = "whitespace";
    static constexpr std::string_view RANKFEATURES = "rankfeatures";

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `rag`

```
    static constexpr std::string_view NGRAM = "ngram";
    static constexpr std::string_view RAG = "rag";
    static constexpr std::string_view IK = "...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `rankfeatures`

```
    static constexpr std::string_view WHITESPACE = "whitespace";
    static constexpr std::string_view RANKFEATURES = "rankfeatures";

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## S

### `STANDARD`

```
    static constexpr std::string_view KOREAN = "korean";
    static constexpr std::string_view STANDARD = "standard";
    static constexpr std::string...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Set`

```

    void Set(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Singleton`

```

export class AnalyzerPool : public Singleton<AnalyzerPool> {
public:
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `Status`

```

    std::tuple<std::unique_ptr<Analyzer>, Status> GetAnalyzer(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `singleton`

```

import :singleton;
import :analyzer;
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `standard`

```
    static constexpr std::string_view KOREAN = "korean";
    static constexpr std::string_view STANDARD = "standard";
    static constexpr std::string...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `static`

```

    static u64 AnalyzerNameToInt(const char *str);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `status`

```
import :analyzer;
import :status;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `string_view`

```
public:
    using CacheType = FlatHashMap<std::string_view, std::unique_ptr<Analyzer>>;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## T

### `TRADITIONALCHINESE`

```
    static constexpr std::string_view CHINESE = "chinese";
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
    static conste...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `traditional`

```
    static constexpr std::string_view CHINESE = "chinese";
    static constexpr std::string_view TRADITIONALCHINESE = "traditional";
    static conste...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `tuple`

```

    std::tuple<std::unique_ptr<Analyzer>, Status> GetAnalyzer(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `u64`

```

    static u64 AnalyzerNameToInt(const char *str);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `unique_ptr`

```
public:
    using CacheType = FlatHashMap<std::string_view, std::unique_ptr<Analyzer>>;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `using`

```
public:
    using CacheType = FlatHashMap<std::string_view, std::unique_ptr<Analyzer>>;

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `void`

```

    void Set(const std::string_view &name);

```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `WHITESPACE`

```
    static constexpr std::string_view KEYWORD = "keyword";
    static constexpr std::string_view WHITESPACE = "whitespace";
    static constexpr std::...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `whitespace`

```
    static constexpr std::string_view KEYWORD = "keyword";
    static constexpr std::string_view WHITESPACE = "whitespace";
    static constexpr std::...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
