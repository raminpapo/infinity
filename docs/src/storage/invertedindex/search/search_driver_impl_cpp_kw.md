# Keywords Index: search_driver_impl.cpp

**Source:** `src/storage/invertedindex/search/search_driver_impl.cpp`
**Total Keywords:** 261

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Add`

```
            subquery->column_ = default_field;
            multi_query->Add(std::move(subquery));
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `AddTerm`

```
            for (const auto &term : terms) {
                result->AddTerm(term.text_);
            }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Analyze`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `AnalyzeAndBuildQueryNode`

```

std::unique_ptr<QueryNode> SearchDriver::AnalyzeAndBuildQueryNode(const std::string &field_index,
                                                   ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Analyzer`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `AnalyzerNameToInt`

```

inline static const auto keyword_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(AnalyzerPool::KEYWORD.data());

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `AnalyzerPool`

```

inline static const auto keyword_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(AnalyzerPool::KEYWORD.data());

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `AndQueryNode`

```
        } else if (operator_option_ == FulltextQueryOperatorOption::kAnd) {
            multi_query = std::make_unique<AndQueryNode>();
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `accept`

```
        const auto parser = std::make_unique<SearchParser>(*scanner, *this, *default_field_ptr, result);
        if (constexpr int accept = 0; parser-...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `alt_idx`

```
    std::string field, index;
    auto alt_idx = field_index.find('@');
    if (alt_idx == std::string::npos) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `analyze`

```
import :logger;
import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `analyzer`

```
import :logger;
import :analyzer;
import :analyzer_pool;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `analyzer_name`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `analyzer_pool`

```
import :analyzer;
import :analyzer_pool;
import :query_node;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `analyzes`

```
    if (result.empty()) {
        LOG_TRACE(std::format("{}: Analyzer {} analyzes following text as empty terms: {}", __func__, analyzer_name, query_s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `auto`

```
        if (comma_idx == std::string::npos) {
            auto field = ParseField(fields_str.substr(begin_idx));
            fields.emplace_back(std::...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `begin`

```
    }
    size_t begin_idx = 0;
    size_t len = fields_str.length();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `begin_idx`

```
    }
    size_t begin_idx = 0;
    size_t len = fields_str.length();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `bool`

```
                                                                  const std::string &text,
                                                           ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `boost`

```
        std::string field_name(field.substr(0, cap_idx));
        std::string_view field_boost = field.substr(cap_idx + 1);
        float boost = std:...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `break`

```
            fields.emplace_back(std::move(field));
            break;
        } else {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `build`

```

    // 2. build query node
    if (terms.empty()) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `c_str`

```
    const auto default_analyzer_name = GetAnalyzerName(default_field, "", field2analyzer_);
    if (const auto default_analyzer_name_int = AnalyzerPoo...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `cap_idx`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `case`

```
            switch (text[i + 1]) {
                case ' ':
                case '(':
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `characters`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `children_`

```
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(parsed_query_tree.get())->children_ = std::mov...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `clear`

```
void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
    if (fields_str.empty()) ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `column_`

```
            q->term_ = terms.front().text_;
            q->column_ = default_field;
            return q;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `comma_idx`

```
    while (begin_idx < len) {
        size_t comma_idx = fields_str.find_first_of(',', begin_idx);
        if (comma_idx == std::string::npos) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `const`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `constexpr`

```
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_OFFSET = -1;
    Term last_term;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `current`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## D

### `data`

```

inline static const auto keyword_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(AnalyzerPool::KEYWORD.data());

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default`

```
        std::vector<std::unique_ptr<QueryNode>> or_children;
        for (auto &[default_field, boost] : fields) {
            if (auto sub_result = P...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default_analyzer_name`

```
    const auto &default_field = *default_field_ptr;
    const auto default_analyzer_name = GetAnalyzerName(default_field, "", field2analyzer_);
    if...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default_analyzer_name_int`

```
    const auto default_analyzer_name = GetAnalyzerName(default_field, "", field2analyzer_);
    if (const auto default_analyzer_name_int = AnalyzerPoo...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default_field`

```
        std::vector<std::unique_ptr<QueryNode>> or_children;
        for (auto &[default_field, boost] : fields) {
            if (auto sub_result = P...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default_field_`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingle(const std::string &query, const std::string *default_field_ptr) const {
    std::istringstream i...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `default_field_ptr`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingle(const std::string &query, const std::string *default_field_ptr) const {
    std::istringstream i...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `define`

```

#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `dsl`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `duplicates`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## E

### `ESCAPEABLE`

```
// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep sy...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Empty`

```
        } else {
            oss << "Empty query tree!\n";
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `elastic`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `elasticsearch`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `else`

```
        return std::make_pair(std::string(field), 1.0F);
    } else {
        std::string field_name(field.substr(0, cap_idx));
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `emplace_back`

```
            auto field = ParseField(fields_str.substr(begin_idx));
            fields.emplace_back(std::move(field));
            break;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `empty`

```
    fields.clear();
    if (fields_str.empty()) {
        return;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `end`

```
    }
#endif
    return parsed_query_tree;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `endif`

```
    }
#endif
    return parsed_query_tree;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## F

### `FulltextQueryOperatorOption`

```
    if (const auto default_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(default_analyzer_name.c_str());
        default_analyzer_name_int != ke...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field2analyzer`

```
inline std::string
GetAnalyzerName(const std::string &field, const std::string &index, const std::map<std::string, std::map<std::string, std::string>>...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field2analyzer_`

```
    const auto &default_field = *default_field_ptr;
    const auto default_analyzer_name = GetAnalyzerName(default_field, "", field2analyzer_);
    if...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field_boost`

```
        std::string field_name(field.substr(0, cap_idx));
        std::string_view field_boost = field.substr(cap_idx + 1);
        float boost = std:...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field_index`

```

std::unique_ptr<QueryNode> SearchDriver::AnalyzeAndBuildQueryNode(const std::string &field_index,
                                                   ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `field_name`

```
    } else {
        std::string field_name(field.substr(0, cap_idx));
        std::string_view field_boost = field.substr(cap_idx + 1);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `fields`

```

void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `fields_str`

```

void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `filter`

```
        std::ostringstream oss;
        oss << "Query tree (without filter):\n";
        if (parsed_query_tree) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `find`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `find_first_of`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `first`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `float`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `following`

```
    if (result.empty()) {
        LOG_TRACE(std::format("{}: Analyzer {} analyzes following text as empty terms: {}", __func__, analyzer_name, query_s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `format`

```
    if (result.empty()) {
        LOG_TRACE(std::format("{}: Analyzer {} analyzes following text as empty terms: {}", __func__, analyzer_name, query_s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `from_quoted`

```
                                                                  const std::string &text,
                                                           ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `front`

```
            auto q = std::make_unique<TermQueryNode>();
            q->term_ = terms.front().text_;
            q->column_ = default_field;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## G

### `GetAnalyzer`

```
inline std::string
GetAnalyzerName(const std::string &field, const std::string &index, const std::map<std::string, std::map<std::string, std::string>>...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `GetAnalyzerName`

```
inline std::string
GetAnalyzerName(const std::string &field, const std::string &index, const std::map<std::string, std::map<std::string, std::string>>...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `GetTermListFromAnalyzer`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `get`

```
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(parsed_query_tree.get())->children_ = std::mov...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `good`

```
    std::istringstream iss(query);
    if (!iss.good()) {
        return nullptr;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `guide`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## H

### `html`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    }
#ifdef INFINITY_DEBUG
    {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `INVALID_TERM_OFFSET`

```
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_OFFSET = -1;
    Term last_term;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `InfinitySyntax`

```

#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `ifdef`

```
    }
#ifdef INFINITY_DEBUG
    {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `import`

```

import :search_driver;
import :term;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `index`

```
inline std::string
GetAnalyzerName(const std::string &field, const std::string &index, const std::map<std::string, std::map<std::string, std::string>>...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `index2analyzer`

```
        if (const auto it = field2analyzer.find(field); it != field2analyzer.end()) {
            const auto &index2analyzer = it->second;
           ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `index_`

```
            subquery->column_ = field;
            subquery->index_ = index;
            result->Add(std::move(subquery));
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:search_driver.impl;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:search_driver.impl;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `infinity_exception`

```
import :term;
import :infinity_exception;
import :status;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `infinity_type`

```
import :query_node;
import :infinity_type;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `inline`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `input_term`

```
    TermList result;
    Term input_term;
    input_term.text_ = query_str;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `instance`

```
        // use analyzer for the whole query string
        auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(default_analyzer_name);
    ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `int`

```
        if (parsed_query_tree) {
            parsed_query_tree->PrintTree(oss);
        } else {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `istringstream`

```
std::unique_ptr<QueryNode> SearchDriver::ParseSingle(const std::string &query, const std::string *default_field_ptr) const {
    std::istringstream is...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `it2`

```
            }
            const auto it2 = index2analyzer.find(index);
            if (it2 != index2analyzer.end()) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## K

### `KEYWORD`

```

inline static const auto keyword_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(AnalyzerPool::KEYWORD.data());

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `KeywordQueryNode`

```
        if (default_analyzer_name_int == keyword_analyzer_name_int) {
            multi_query = std::make_unique<KeywordQueryNode>();
        } else i...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `keep`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `keyword_analyzer_name_int`

```

inline static const auto keyword_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(AnalyzerPool::KEYWORD.data());

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        }
        LOG_DEBUG(std::move(oss).str());
    }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (result.empty()) {
        LOG_TRACE(std::format("{}: Analyzer {} analyzes following text as empty terms: {}", __func__, analyzer_name, query_s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `last_term`

```
    constexpr u32 INVALID_TERM_OFFSET = -1;
    Term last_term;
    last_term.word_offset_ = INVALID_TERM_OFFSET;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `len`

```
    size_t begin_idx = 0;
    size_t len = fields_str.length();
    while (begin_idx < len) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `length`

```
    size_t begin_idx = 0;
    size_t len = fields_str.length();
    while (begin_idx < len) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :analyzer;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `long`

```
                                                                  const bool from_quoted,
                                                            ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## M

### `MultiQueryNode`

```
        }
        std::unique_ptr<MultiQueryNode> multi_query;
        if (default_analyzer_name_int == keyword_analyzer_name_int) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `MultiplyWeight`

```
        if (parsed_query_tree) {
            parsed_query_tree->MultiplyWeight(fields[0].second);
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `make_pair`

```
    if (cap_idx == std::string::npos) {
        return std::make_pair(std::string(field), 1.0F);
    } else {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `make_unique`

```
        } else if (!or_children.empty()) {
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(par...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `map`

```
inline std::string
GetAnalyzerName(const std::string &field, const std::string &index, const std::map<std::string, std::map<std::string, std::string>>...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `move`

```
        float boost = std::stof(std::string(field_boost));
        return std::make_pair(std::move(field_name), boost);
    }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `multi_query`

```
        }
        std::unique_ptr<MultiQueryNode> multi_query;
        if (default_analyzer_name_int == keyword_analyzer_name_int) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `node`

```
import :analyzer_pool;
import :query_node;
import :infinity_type;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `npos`

```
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::string::npos) {
        return std::make_pair(std::string(field), 1.0F);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `nullptr`

```
    if (!iss.good()) {
        return nullptr;
    }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## O

### `OrQueryNode`

```
        } else if (!or_children.empty()) {
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(par...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `only`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `operator_option_`

```
    if (const auto default_analyzer_name_int = AnalyzerPool::AnalyzerNameToInt(default_analyzer_name.c_str());
        default_analyzer_name_int != ke...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `or_children`

```
    } else {
        std::vector<std::unique_ptr<QueryNode>> or_children;
        for (auto &[default_field, boost] : fields) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `oss`

```
    {
        std::ostringstream oss;
        oss << "Query tree (without filter):\n";
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `ostringstream`

```
    {
        std::ostringstream oss;
        oss << "Query tree (without filter):\n";
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## P

### `ParseField`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `ParseFields`

```

void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `ParseSingle`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `ParseSingleWithFields`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `PhraseQueryNode`

```
        if (from_quoted) {
            auto result = std::make_unique<PhraseQueryNode>();
            for (const auto &term : terms) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `PrintTree`

```
        if (parsed_query_tree) {
            parsed_query_tree->PrintTree(oss);
        } else {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `pair`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `parse`

```
std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Qu...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `parsed_query_tree`

```
std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Qu...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `parser`

```
        default_analyzer_name_int != keyword_analyzer_name_int && operator_option_ == FulltextQueryOperatorOption::kInfinitySyntax) {
        // use p...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `push_back`

```
                case '\\':
                    result.push_back(text[i + 1]);
                    ++i;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## Q

### `Query`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `QueryNode`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `query`

```
import :analyzer_pool;
import :query_node;
import :infinity_type;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `query_node`

```
import :analyzer_pool;
import :query_node;
import :infinity_type;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `query_str`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (!status.ok()) {
            RecoverableError(std::move(status));
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `reference`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `remove`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `result`

```
        for (auto &[default_field, boost] : fields) {
            if (auto sub_result = ParseSingle(query, &default_field)) {
                sub_resu...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `return`

```
    if (cap_idx == std::string::npos) {
        return std::make_pair(std::string(field), 1.0F);
    } else {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `root`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## S

### `SearchDriver`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `SearchParser`

```
        const auto scanner = std::make_unique<SearchScannerInfinitySyntax>(&iss);
        const auto parser = std::make_unique<SearchParser>(*scanner,...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `SearchScannerInfinitySyntax`

```
        std::unique_ptr<QueryNode> result;
        const auto scanner = std::make_unique<SearchScannerInfinitySyntax>(&iss);
        const auto parser...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `SearchScannerSuffix`

```

#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Shall`

```
// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep sy...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `scanner`

```
#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
#undef SearchScannerSuffix
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `search_driver`

```

module infinity_core:search_driver.impl;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `search_lexer`

```
// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep sy...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `search_scanner`

```
#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
#undef SearchScannerSuffix
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `search_scanner_derived_helper`

```
#define SearchScannerSuffix InfinitySyntax
#include "search_scanner_derived_helper.h"
#undef SearchScannerSuffix
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `second`

```
        if (parsed_query_tree) {
            parsed_query_tree->MultiplyWeight(fields[0].second);
        }
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `size`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `size_t`

```
std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
    if (cap_idx == std::st...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `slop`

```
                                                                  const bool from_quoted,
                                                            ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `slop_`

```
            result->index_ = index;
            result->slop_ = slop;
            return result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `standard`

```
            if (index2analyzer.empty())
                return "standard";
            if (index.length() == 0) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `static`

```
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(parsed_query_tree.get())->children_ = std::mov...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `static_cast`

```
            parsed_query_tree = std::make_unique<OrQueryNode>();
            static_cast<OrQueryNode *>(parsed_query_tree.get())->children_ = std::mov...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `stof`

```
        std::string_view field_boost = field.substr(cap_idx + 1);
        float boost = std::stof(std::string(field_boost));
        return std::make_...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `string`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `string_view`

```

std::pair<std::string, float> ParseField(const std::string_view &field) {
    size_t cap_idx = field.find_first_of('^', 0);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `sub_result`

```
        for (auto &[default_field, boost] : fields) {
            if (auto sub_result = ParseSingle(query, &default_field)) {
                sub_resu...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `subquery`

```
        for (const auto &term : terms) {
            auto subquery = std::make_unique<TermQueryNode>();
            subquery->term_ = term.text_;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `substr`

```
    } else {
        std::string field_name(field.substr(0, cap_idx));
        std::string_view field_boost = field.substr(cap_idx + 1);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `switch`

```
        if (text[i] == '\\' && i + 1 < text.size()) {
            switch (text[i + 1]) {
                case ' ':
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `sync`

```
// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep sy...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## T

### `Term`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `TermList`

```

inline TermList GetTermListFromAnalyzer(const std::string &analyzer_name, Analyzer *analyzer, const std::string &query_str) {
    TermList result;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `TermQueryNode`

```
        if (terms.size() == 1 && default_analyzer_name_int != keyword_analyzer_name_int) {
            auto q = std::make_unique<TermQueryNode>();
   ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `temp_output_terms`

```
    input_term.text_ = query_str;
    TermList temp_output_terms;
    analyzer->Analyze(input_term, temp_output_terms);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `term`

```
import :search_driver;
import :term;
import :infinity_exception;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `term_`

```
            auto q = std::make_unique<TermQueryNode>();
            q->term_ = terms.front().text_;
            q->column_ = default_field;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `terms`

```
    input_term.text_ = query_str;
    TermList temp_output_terms;
    analyzer->Analyze(input_term, temp_output_terms);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `text`

```
    Term input_term;
    input_term.text_ = query_str;
    TermList temp_output_terms;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `text_`

```
    Term input_term;
    input_term.text_ = query_str;
    TermList temp_output_terms;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `tree`

```
std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Qu...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## U

### `Unescape`

```

// Unescape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
// Shall keep s...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `u32`

```
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_OFFSET = -1;
    Term last_term;
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `undef`

```
#include "search_scanner_derived_helper.h"
#undef SearchScannerSuffix

```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<QueryNode> SearchDriver::ParseSingleWithFields(const std::string &fields_str, const std::string &query) const {
    std::unique_ptr<Q...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `unsigned`

```
                                                                  const bool from_quoted,
                                                            ...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `vector`

```

void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `void`

```

void ParseFields(const std::string &fields_str, std::vector<std::pair<std::string, float>> &fields) {
    fields.clear();
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `while`

```
    size_t len = fields_str.length();
    while (begin_idx < len) {
        size_t comma_idx = fields_str.find_first_of(',', begin_idx);
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `whole`

```
    } else {
        // use analyzer for the whole query string
        auto [analyzer, status] = AnalyzerPool::instance().GetAnalyzer(default_analyze...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `without`

```
        std::ostringstream oss;
        oss << "Query tree (without filter):\n";
        if (parsed_query_tree) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `word_offset_`

```
    Term last_term;
    last_term.word_offset_ = INVALID_TERM_OFFSET;
    for (const Term &term : temp_output_terms) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `words`

```
    analyzer->Analyze(input_term, temp_output_terms);
    // remove duplicates and only keep the root words for query
    constexpr u32 INVALID_TERM_O...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## X

### `x20`

```
// Shall keep sync with ESCAPEABLE in search_lexer.l
// [\x20()^"'~*?:\\]
std::string SearchDriver::Unescape(const std::string &text) {
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
