# Keywords Index: analyzer_pool_impl.cpp

**Source:** `src/common/analyzer/analyzer_pool_impl.cpp`
**Total Keywords:** 255

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AddAllows`

```
            // Unite: 2012/02/14 => 20120214
            // token_config.AddAllows(allow_str);
            token_config.AddDivides(divide_str);
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AddDivides`

```
            // token_config.AddAllows(allow_str);
            token_config.AddDivides(divide_str);
            token_config.AddUnites(unite_str);
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AddUnites`

```
            token_config.AddDivides(divide_str);
            token_config.AddUnites(unite_str);
            analyzer->SetTokenizerConfig(token_config)...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Allow`

```
            std::string unite_str("/");
            // Allow("-"): 2012-02-14 => 2012-02-14
            // Divide: delimiters
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Analyzer`

```

u64 AnalyzerPool::AnalyzerNameToInt(const char *str) { return Str2Int(str); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AnalyzerNameToInt`

```

u64 AnalyzerPool::AnalyzerNameToInt(const char *str) { return Str2Int(str); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AnalyzerNotFound`

```
            }
            return {nullptr, Status::AnalyzerNotFound(name.data())};
        }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `AnalyzerPool`

```

u64 AnalyzerPool::AnalyzerNameToInt(const char *str) { return Str2Int(str); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `allow_str`

```
            TokenizeConfig token_config;
            // std::string allow_str("-");
            std::string divide_str("@#$");
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:analyzer_pool.impl;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `analyzer_pool`

```

module infinity_core:analyzer_pool.impl;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `auto`

```
                std::unique_ptr<TraditionalChineseAnalyzer> analyzer = std::make_unique<TraditionalChineseAnalyzer>(std::move(path));
                ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `basis`

```

constexpr u64 basis = 0xCBF29CE484222325ull;
constexpr u64 prime = 0x100000001B3ull;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `been`

```
                if (config == nullptr) {
                    // InfinityContext has not been initialized.
                    // For unit test only
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `bool`

```

bool IcharEquals(char a, char b) { return std::tolower(static_cast<int>(a)) == std::tolower(static_cast<int>(b)); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## C

### `CHINESE`

```
    switch (Str2Int(name.data())) {
        case Str2Int(CHINESE.data()): {
            // chinese-{coarse|fine}
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ChineseAnalyzer`

```
                }
                std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(std::move(path));
                Stat...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Config`

```
                std::string path;
                Config *config = InfinityContext::instance().config();
                if (config == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `CutGrain`

```
            }
            CutGrain cut_grain = CutGrain::kCoarse;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `cache_`

```
            // chinese-{coarse|fine}
            Analyzer *prototype = cache_[CHINESE].get();
            if (prototype == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `case`

```
    switch (Str2Int(name.data())) {
        case Str2Int(CHINESE.data()): {
            // chinese-{coarse|fine}
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `char`

```

constexpr u64 Str2Int(const char *str, u64 last_value = basis) {
    return (*str != '\0' && *str != '-') ? Str2Int(str + 1, (*str ^ last_value) * pr...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `chinese`

```
import :stemmer;
import :chinese_analyzer;
import :traditional_chinese_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `chinese_analyzer`

```
import :stemmer;
import :chinese_analyzer;
import :traditional_chinese_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `coarse`

```
        case Str2Int(CHINESE.data()): {
            // chinese-{coarse|fine}
            Analyzer *prototype = cache_[CHINESE].get();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `config`

```
import :analyzer_pool;
import :config;
import :infinity_context;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `const`

```

constexpr u64 basis = 0xCBF29CE484222325ull;
constexpr u64 prime = 0x100000001B3ull;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `constexpr`

```

constexpr u64 basis = 0xCBF29CE484222325ull;
constexpr u64 prime = 0x100000001B3ull;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `customized`

```
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `cut_grain`

```
            }
            CutGrain cut_grain = CutGrain::kCoarse;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## D

### `DANISH`

```

constexpr std::string_view DANISH = "-danish";
constexpr std::string_view DUTCH = "-dutch";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `DUTCH`

```
constexpr std::string_view DANISH = "-danish";
constexpr std::string_view DUTCH = "-dutch";
constexpr std::string_view ENGLISH = "-english";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Divide`

```
            // Allow("-"): 2012-02-14 => 2012-02-14
            // Divide: delimiters
            // Unite: 2012/02/14 => 20120214
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `danish`

```

constexpr std::string_view DANISH = "-danish";
constexpr std::string_view DUTCH = "-dutch";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `data`

```
std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
        ca...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            if (std::filesystem::is_regular_file(name)) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `delimiters`

```
            // Allow("-"): 2012-02-14 => 2012-02-14
            // Divide: delimiters
            // Unite: 2012/02/14 => 20120214
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `divide_str`

```
            // std::string allow_str("-");
            std::string divide_str("@#$");
            std::string unite_str("/");
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `dutch`

```
constexpr std::string_view DANISH = "-danish";
constexpr std::string_view DUTCH = "-dutch";
constexpr std::string_view ENGLISH = "-english";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## E

### `ENGLISH`

```
constexpr std::string_view DUTCH = "-dutch";
constexpr std::string_view ENGLISH = "-english";
constexpr std::string_view FINNISH = "-finnish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `else`

```
                    path = "/var/infinity/resource";
                } else {
                    path = config->ResourcePath();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `english`

```
constexpr std::string_view DUTCH = "-dutch";
constexpr std::string_view ENGLISH = "-english";
constexpr std::string_view FINNISH = "-finnish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `equal`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## F

### `FINNISH`

```
constexpr std::string_view ENGLISH = "-english";
constexpr std::string_view FINNISH = "-finnish";
constexpr std::string_view FRENCH = "-french";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `FRENCH`

```
constexpr std::string_view FINNISH = "-finnish";
constexpr std::string_view FRENCH = "-french";
constexpr std::string_view GERMAN = "-german";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `For`

```
                    // InfinityContext has not been initialized.
                    // For unit test only
                    path = "/var/infinity/r...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `false`

```
            }
            bool fine_grained = false;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `filesystem`

```
        default: {
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `find_first_of`

```
        case Str2Int(WHITESPACE.data()): {
            const auto suffix_pos = name.find_first_of('-');
            if (suffix_pos == std::string_view...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `fine`

```
        case Str2Int(CHINESE.data()): {
            // chinese-{coarse|fine}
            Analyzer *prototype = cache_[CHINESE].get();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `fine_grained`

```
            }
            bool fine_grained = false;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `finnish`

```
constexpr std::string_view ENGLISH = "-english";
constexpr std::string_view FINNISH = "-finnish";
constexpr std::string_view FRENCH = "-french";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `fmt`

```
            } else {
                return {nullptr, Status::InvalidAnalyzerName(fmt::format("NGRAM-number, but it is {}.", name))};
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `format`

```
            } else {
                return {nullptr, Status::InvalidAnalyzerName(fmt::format("NGRAM-number, but it is {}.", name))};
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `french`

```
constexpr std::string_view FINNISH = "-finnish";
constexpr std::string_view FRENCH = "-french";
constexpr std::string_view GERMAN = "-german";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## G

### `GERMAN`

```
constexpr std::string_view FRENCH = "-french";
constexpr std::string_view GERMAN = "-german";
constexpr std::string_view HUNGARIAN = "-hungarian";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `GetAnalyzer`

```

std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `german`

```
constexpr std::string_view FRENCH = "-french";
constexpr std::string_view GERMAN = "-german";
constexpr std::string_view HUNGARIAN = "-hungarian";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `get`

```
            // chinese-{coarse|fine}
            Analyzer *prototype = cache_[CHINESE].get();
            if (prototype == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## H

### `HUNGARIAN`

```
constexpr std::string_view GERMAN = "-german";
constexpr std::string_view HUNGARIAN = "-hungarian";
constexpr std::string_view ITALIAN = "-italian";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `has`

```
                if (config == nullptr) {
                    // InfinityContext has not been initialized.
                    // For unit test only
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `hungarian`

```
constexpr std::string_view GERMAN = "-german";
constexpr std::string_view HUNGARIAN = "-hungarian";
constexpr std::string_view ITALIAN = "-italian";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## I

### `IEquals`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `IKAnalyzer`

```
                }
                std::unique_ptr<IKAnalyzer> analyzer = std::make_unique<IKAnalyzer>(std::move(path));
                Status load_st...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ITALIAN`

```
constexpr std::string_view HUNGARIAN = "-hungarian";
constexpr std::string_view ITALIAN = "-italian";
constexpr std::string_view NORWEGIAN = "-norwegi...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `IcharEquals`

```

bool IcharEquals(char a, char b) { return std::tolower(static_cast<int>(a)) == std::tolower(static_cast<int>(b)); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `InfinityContext`

```
                std::string path;
                Config *config = InfinityContext::instance().config();
                if (config == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `InitStemmer`

```
            }
            analyzer->InitStemmer(lang);
            return {std::move(analyzer), Status::OK()};
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `InvalidAnalyzerName`

```
            } else {
                return {nullptr, Status::InvalidAnalyzerName(fmt::format("NGRAM-number, but it is {}.", name))};
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ik_analyzer`

```
import :whitespace_analyzer;
import :ik_analyzer;
import :rank_features_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `import`

```

import :analyzer_pool;
import :config;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:analyzer_pool.impl;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `infinity_context`

```
import :config;
import :infinity_context;
import :analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:analyzer_pool.impl;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `initialized`

```
                if (config == nullptr) {
                    // InfinityContext has not been initialized.
                    // For unit test only
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `instance`

```
                std::string path;
                Config *config = InfinityContext::instance().config();
                if (config == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `int`

```

bool IcharEquals(char a, char b) { return std::tolower(static_cast<int>(a)) == std::tolower(static_cast<int>(b)); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `is_regular_file`

```
        default: {
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `italian`

```
constexpr std::string_view HUNGARIAN = "-hungarian";
constexpr std::string_view ITALIAN = "-italian";
constexpr std::string_view NORWEGIAN = "-norwegi...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## J

### `JAPANESE`

```
        }
        case Str2Int(JAPANESE.data()): {
            Analyzer *prototype = cache_[JAPANESE].get();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `JapaneseAnalyzer`

```
                }
                std::unique_ptr<JapaneseAnalyzer> analyzer = std::make_unique<JapaneseAnalyzer>(std::move(path));
                St...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `japanese_analyzer`

```
import :traditional_chinese_analyzer;
import :japanese_analyzer;
import :korean_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## K

### `KEYWORD`

```
        }
        case Str2Int(KEYWORD.data()):
        case Str2Int(WHITESPACE.data()): {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `KOREAN`

```
        }
        case Str2Int(KOREAN.data()): {
            Analyzer *prototype = cache_[KOREAN].get();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `KoreanAnalyzer`

```
                }
                std::unique_ptr<KoreanAnalyzer> analyzer = std::make_unique<KoreanAnalyzer>(std::move(path));
                Status...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `korean_analyzer`

```
import :japanese_analyzer;
import :korean_analyzer;
import :standard_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Language`

```

            Language lang = STEM_LANG_ENGLISH;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Load`

```
                std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(std::move(path));
                Status load_status = a...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `lang`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `last_value`

```

constexpr u64 Str2Int(const char *str, u64 last_value = basis) {
    return (*str != '\0' && *str != '-') ? Str2Int(str + 1, (*str ^ last_value) * pr...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `lhs`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `load_status`

```
                std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(std::move(path));
                Status load_status = a...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## M

### `make_unique`

```
                }
                std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(std::move(path));
                Stat...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `move`

```
                }
                std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(std::move(path));
                Stat...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## N

### `NGRAM`

```
        }
        case Str2Int(NGRAM.data()): {
            // ngram-{number}
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `NGramAnalyzer`

```
            }
            return {std::make_unique<NGramAnalyzer>(ngram), Status::OK()};
        }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `NORWEGIAN`

```
constexpr std::string_view ITALIAN = "-italian";
constexpr std::string_view NORWEGIAN = "-norwegian";
constexpr std::string_view PORTER = "-porter";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ngram`

```
import :standard_analyzer;
import :ngram_analyzer;
import :rag_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ngram_analyzer`

```
import :standard_analyzer;
import :ngram_analyzer;
import :rag_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `norwegian`

```
constexpr std::string_view ITALIAN = "-italian";
constexpr std::string_view NORWEGIAN = "-norwegian";
constexpr std::string_view PORTER = "-porter";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `npos`

```
            const auto suffix_pos = name.find_first_of('-');
            if (suffix_pos == std::string_view::npos || suffix_pos + 1 == name.size()) {
...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `nullptr`

```
            Analyzer *prototype = cache_[CHINESE].get();
            if (prototype == nullptr) {
                std::string path;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `number`

```
        case Str2Int(NGRAM.data()): {
            // ngram-{number}
            u32 ngram = 0;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `only`

```
                    // InfinityContext has not been initialized.
                    // For unit test only
                    path = "/var/infinity/r...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## P

### `PORTER`

```
constexpr std::string_view NORWEGIAN = "-norwegian";
constexpr std::string_view PORTER = "-porter";
constexpr std::string_view PORTUGUESE = "-portugue...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `PORTUGUESE`

```
constexpr std::string_view PORTER = "-porter";
constexpr std::string_view PORTUGUESE = "-portuguese";
constexpr std::string_view ROMANIAN = "-romanian...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Python`

```
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `path`

```
            if (prototype == nullptr) {
                std::string path;
                Config *config = InfinityContext::instance().config();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `porter`

```
constexpr std::string_view NORWEGIAN = "-norwegian";
constexpr std::string_view PORTER = "-porter";
constexpr std::string_view PORTUGUESE = "-portugue...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `portuguese`

```
constexpr std::string_view PORTER = "-porter";
constexpr std::string_view PORTUGUESE = "-portuguese";
constexpr std::string_view ROMANIAN = "-romanian...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `prime`

```
constexpr u64 basis = 0xCBF29CE484222325ull;
constexpr u64 prime = 0x100000001B3ull;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `prototype`

```
            // chinese-{coarse|fine}
            Analyzer *prototype = cache_[CHINESE].get();
            if (prototype == nullptr) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## R

### `RAG`

```
        }
        case Str2Int(RAG.data()): {
            // rag-{coarse|fine}
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `RAGAnalyzer`

```
                }
                std::unique_ptr<RAGAnalyzer> analyzer = std::make_unique<RAGAnalyzer>(std::move(path));
                if (auto loa...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `RANKFEATURES`

```
        }
        case Str2Int(RANKFEATURES.data()): {
            return {std::make_unique<RankFeaturesAnalyzer>(), Status::OK()};
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ROMANIAN`

```
constexpr std::string_view PORTUGUESE = "-portuguese";
constexpr std::string_view ROMANIAN = "-romanian";
constexpr std::string_view RUSSIAN = "-russi...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `RUSSIAN`

```
constexpr std::string_view ROMANIAN = "-romanian";
constexpr std::string_view RUSSIAN = "-russian";
constexpr std::string_view SPANISH = "-spanish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `RankFeaturesAnalyzer`

```
        case Str2Int(RANKFEATURES.data()): {
            return {std::make_unique<RankFeaturesAnalyzer>(), Status::OK()};
        }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ResourcePath`

```
                } else {
                    path = config->ResourcePath();
                }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `rag`

```
import :ngram_analyzer;
import :rag_analyzer;
import :whitespace_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `rag_analyzer`

```
import :ngram_analyzer;
import :rag_analyzer;
import :whitespace_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `ranges`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `rank_features_analyzer`

```
import :ik_analyzer;
import :rank_features_analyzer;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `reinterpret_cast`

```
            }
            std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(*reinterpret_cast<ChineseAnalyzer *>(prototype...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `resource`

```
                    // For unit test only
                    path = "/var/infinity/resource";
                } else {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `return`

```
constexpr u64 Str2Int(const char *str, u64 last_value = basis) {
    return (*str != '\0' && *str != '-') ? Str2Int(str + 1, (*str ^ last_value) * pri...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `rhs`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `romanian`

```
constexpr std::string_view PORTUGUESE = "-portuguese";
constexpr std::string_view ROMANIAN = "-romanian";
constexpr std::string_view RUSSIAN = "-russi...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `russian`

```
constexpr std::string_view ROMANIAN = "-romanian";
constexpr std::string_view RUSSIAN = "-russian";
constexpr std::string_view SPANISH = "-spanish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## S

### `SPANISH`

```
constexpr std::string_view RUSSIAN = "-russian";
constexpr std::string_view SPANISH = "-spanish";
constexpr std::string_view SWEDISH = "-swedish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STANDARD`

```
        }
        case Str2Int(STANDARD.data()): {
            std::unique_ptr<StandardAnalyzer> analyzer = std::make_unique<StandardAnalyzer>();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_DANISH`

```
            if (IEquals(std::string_view(str), DANISH)) {
                lang = STEM_LANG_DANISH;
            } else if (IEquals(std::string_view(str...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_DUTCH`

```
            } else if (IEquals(std::string_view(str), DUTCH)) {
                lang = STEM_LANG_DUTCH;
            } else if (IEquals(std::string_vie...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_ENGLISH`

```

            Language lang = STEM_LANG_ENGLISH;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_FINNISH`

```
            } else if (IEquals(std::string_view(str), FINNISH)) {
                lang = STEM_LANG_FINNISH;
            } else if (IEquals(std::string...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_FRENCH`

```
            } else if (IEquals(std::string_view(str), FRENCH)) {
                lang = STEM_LANG_FRENCH;
            } else if (IEquals(std::string_v...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_GERMAN`

```
            } else if (IEquals(std::string_view(str), GERMAN)) {
                lang = STEM_LANG_GERMAN;
            } else if (IEquals(std::string_v...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_HUNGARIAN`

```
            } else if (IEquals(std::string_view(str), HUNGARIAN)) {
                lang = STEM_LANG_HUNGARIAN;
            } else if (IEquals(std::st...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_ITALIAN`

```
            } else if (IEquals(std::string_view(str), ITALIAN)) {
                lang = STEM_LANG_ITALIAN;
            } else if (IEquals(std::string...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_NORWEGIAN`

```
            } else if (IEquals(std::string_view(str), NORWEGIAN)) {
                lang = STEM_LANG_NORWEGIAN;
            } else if (IEquals(std::st...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_PORT`

```
            } else if (IEquals(std::string_view(str), PORTER)) {
                lang = STEM_LANG_PORT;
            } else if (IEquals(std::string_vie...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_PORTUGUESE`

```
            } else if (IEquals(std::string_view(str), PORTUGUESE)) {
                lang = STEM_LANG_PORTUGUESE;
            } else if (IEquals(std::...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_ROMANIAN`

```
            } else if (IEquals(std::string_view(str), ROMANIAN)) {
                lang = STEM_LANG_ROMANIAN;
            } else if (IEquals(std::stri...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_RUSSIAN`

```
            } else if (IEquals(std::string_view(str), RUSSIAN)) {
                lang = STEM_LANG_RUSSIAN;
            } else if (IEquals(std::string...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_SPANISH`

```
            } else if (IEquals(std::string_view(str), SPANISH)) {
                lang = STEM_LANG_SPANISH;
            } else if (IEquals(std::string...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_SWEDISH`

```
            } else if (IEquals(std::string_view(str), SWEDISH)) {
                lang = STEM_LANG_SWEDISH;
            } else if (IEquals(std::string...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `STEM_LANG_TURKISH`

```
            } else if (IEquals(std::string_view(str), TURKISH)) {
                lang = STEM_LANG_TURKISH;
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `SWEDISH`

```
constexpr std::string_view SPANISH = "-spanish";
constexpr std::string_view SWEDISH = "-swedish";
constexpr std::string_view TURKISH = "-turkish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `SetCutGrain`

```
            std::unique_ptr<ChineseAnalyzer> analyzer = std::make_unique<ChineseAnalyzer>(*reinterpret_cast<ChineseAnalyzer *>(prototype));
          ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `SetFineGrained`

```
            std::unique_ptr<RAGAnalyzer> analyzer = std::make_unique<RAGAnalyzer>(*reinterpret_cast<RAGAnalyzer *>(prototype));
            analyzer->...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `SetTokenizerConfig`

```
            token_config.AddUnites(unite_str);
            analyzer->SetTokenizerConfig(token_config);

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `StandardAnalyzer`

```
        case Str2Int(STANDARD.data()): {
            std::unique_ptr<StandardAnalyzer> analyzer = std::make_unique<StandardAnalyzer>();

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Status`

```

std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Str2Int`

```

constexpr u64 Str2Int(const char *str, u64 last_value = basis) {
    return (*str != '\0' && *str != '-') ? Str2Int(str + 1, (*str ^ last_value) * pr...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Suppose`

```
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `script`

```
            if (std::filesystem::is_regular_file(name)) {
                // Suppose it is a customized Python script analyzer
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `size`

```
            const auto suffix_pos = name.find_first_of('-');
            if (suffix_pos == std::string_view::npos || suffix_pos + 1 == name.size()) {
...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `spanish`

```
constexpr std::string_view RUSSIAN = "-russian";
constexpr std::string_view SPANISH = "-spanish";
constexpr std::string_view SWEDISH = "-swedish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `standard_analyzer`

```
import :korean_analyzer;
import :standard_analyzer;
import :ngram_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `static_cast`

```

bool IcharEquals(char a, char b) { return std::tolower(static_cast<int>(a)) == std::tolower(static_cast<int>(b)); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `stemmer`

```
import :tokenizer;
import :stemmer;
import :chinese_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `strcmp`

```
            }
            if (strcmp(str, "-fine") == 0) {
                cut_grain = CutGrain::kFine;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `string`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `string_view`

```

bool IEquals(std::string_view lhs, std::string_view rhs) { return std::ranges::equal(lhs, rhs, IcharEquals); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `strtol`

```
                str++;
                ngram = std::strtol(str, nullptr, 10);
            } else {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `substr`

```
            }
            return {std::make_unique<WhitespaceAnalyzer>(name.substr(suffix_pos + 1)), Status::OK()};
        }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `suffix_pos`

```
        case Str2Int(WHITESPACE.data()): {
            const auto suffix_pos = name.find_first_of('-');
            if (suffix_pos == std::string_view...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `swedish`

```
constexpr std::string_view SPANISH = "-spanish";
constexpr std::string_view SWEDISH = "-swedish";
constexpr std::string_view TURKISH = "-turkish";
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `switch`

```
std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
        ca...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## T

### `TRADITIONALCHINESE`

```
        }
        case Str2Int(TRADITIONALCHINESE.data()): {
            // chinese-{coarse|fine}
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `TURKISH`

```
constexpr std::string_view SWEDISH = "-swedish";
constexpr std::string_view TURKISH = "-turkish";

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `TokenizeConfig`

```

            TokenizeConfig token_config;
            // std::string allow_str("-");
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `TraditionalChineseAnalyzer`

```
                }
                std::unique_ptr<TraditionalChineseAnalyzer> analyzer = std::make_unique<TraditionalChineseAnalyzer>(std::move(path))...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `test`

```
                    // InfinityContext has not been initialized.
                    // For unit test only
                    path = "/var/infinity/r...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `token_config`

```

            TokenizeConfig token_config;
            // std::string allow_str("-");
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `tokenizer`

```
import :analyzer;
import :tokenizer;
import :stemmer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `tolower`

```

bool IcharEquals(char a, char b) { return std::tolower(static_cast<int>(a)) == std::tolower(static_cast<int>(b)); }

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `traditional_chinese_analyzer`

```
import :chinese_analyzer;
import :traditional_chinese_analyzer;
import :japanese_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `true`

```
            if (strcmp(str, "-fine") == 0) {
                fine_grained = true;
            }
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `turkish`

```
constexpr std::string_view SWEDISH = "-swedish";
constexpr std::string_view TURKISH = "-turkish";

```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## U

### `Unite`

```
            // Divide: delimiters
            // Unite: 2012/02/14 => 20120214
            // token_config.AddAllows(allow_str);
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `u32`

```
            // ngram-{number}
            u32 ngram = 0;
            const char *str = name.data();
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `u64`

```

constexpr u64 basis = 0xCBF29CE484222325ull;
constexpr u64 prime = 0x100000001B3ull;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `unique_ptr`

```

std::tuple<std::unique_ptr<Analyzer>, Status> AnalyzerPool::GetAnalyzer(const std::string_view &name) {
    switch (Str2Int(name.data())) {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `unit`

```
                    // InfinityContext has not been initialized.
                    // For unit test only
                    path = "/var/infinity/r...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `unite_str`

```
            std::string divide_str("@#$");
            std::string unite_str("/");
            // Allow("-"): 2012-02-14 => 2012-02-14
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `var`

```
                    // For unit test only
                    path = "/var/infinity/resource";
                } else {
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `WHITESPACE`

```
        case Str2Int(KEYWORD.data()):
        case Str2Int(WHITESPACE.data()): {
            const auto suffix_pos = name.find_first_of('-');
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `WhitespaceAnalyzer`

```
            if (suffix_pos == std::string_view::npos || suffix_pos + 1 == name.size()) {
                return {std::make_unique<WhitespaceAnalyzer>(...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `while`

```
            const char *str = name.data();
            while (*str != '\0' && *str != '-') {
                str++;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `whitespace_analyzer`

```
import :rag_analyzer;
import :whitespace_analyzer;
import :ik_analyzer;
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_pool_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
