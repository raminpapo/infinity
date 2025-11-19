# Keywords Index: rag_analyzer_impl.cpp

**Source:** `src/common/analyzer/rag_analyzer_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Add`

```
                PCRE2_SIZE end = ovector[2 * i + 1];
                tokens.Add(input.c_str() + start, end - start, start, end);
            }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `AddBestTokenCandidateTopN`

```

    void AddBestTokenCandidateTopN(const BestTokenCandidate &add_candidate) {
        const auto [it_b, it_e] =
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int RAGAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    std::vector<std::string> tokens;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ApplyRegex`

```
        for (const auto &[pattern, substitution] : STARTING_QUOTES) {
            result = ApplyRegex(result, pattern, substitution);
        }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `adapted`

```
public:
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `add_candidate`

```

    void AddBestTokenCandidateTopN(const BestTokenCandidate &add_candidate) {
        const auto [it_b, it_e] =
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `add_l`

```
    }
    BestTokenCandidate update(const std::string_view new_token_sv, const i32 key_f, const u32 add_l) const {
        return {{&tl, new_token_sv}...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `alpha_num`

```
    std::vector<std::string> res;
    std::size_t alpha_num = 0;
    int len = UTF8Length(strline);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `also`

```
                if (j == 1) {
                    // also give a score: -12
                    dp_f(-12, 0);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:rag_analyzer.impl;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `append`

```
                } else {
                    growing_key.append(next_one_utf8);
                }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `arr`

```

    std::vector<std::string> arr;
    Split(strline, regex_split_pattern_, arr, true);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <openccxx.h>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `auto`

```

        for (const auto &[pattern, substitution] : STARTING_QUOTES) {
            result = ApplyRegex(result, pattern, substitution);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `BestTokenCandidate`

```

struct BestTokenCandidate {
    static constexpr i64 B = 30;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Build`

```
    } else {
        // Build trie
        try {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `b_score_eq`

```
    std::ostringstream oss;
    const auto b_score_eq = dp_score == dfs_score;
    oss << fmt::format("\n{} {} DFS and DP score {}:\nDFS: {}\nDP : {}\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `back`

```
        if (!token.empty()) {
            result.push_back(std::string(token.data(), token.size()));
        }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `backward_same_len`

```
                std::size_t end = tks.size() - 1;
                std::size_t backward_same_len = 0;
                while (end >= 0 && diff[end] == 0...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `begin`

```
    }
    std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.second > b.second; });
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `best_tokens`

```
                     std::vector<std::vector<std::pair<std::string, int>>> &token_list,
                     std::vector<std::string> &best_tokens,
  ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `blank_pattern_`

```
    std::vector<std::string> tokens;
    Split(tks, blank_pattern_, tokens);
    std::vector<std::string> res;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `bool`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `break`

```
                if (res == PCRE2_ERROR_NOMATCH) {
                    break; // No more matches
                } else {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `buffer`

```
        size_t outlength = text.length() * 2 < 1024 ? 1024 : text.length() * 2;
        auto buffer = std::make_unique<PCRE2_UCHAR[]>(outlength);
    ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CONTRACTIONS2`

```
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\b)",
   ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CONTRACTIONS3`

```
                                              R"((?i)\b(wan)(?#X)(na)(?=\s))"};
    std::vector<std::string> CONTRACTIONS3 = {R"((?i) ('t)(?#X)(is)\b)...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CONTRACTIONS4`

```
    std::vector<std::string> CONTRACTIONS3 = {R"((?i) ('t)(?#X)(is)\b)", R"((?i) ('t)(?#X)(was)\b)"};
    std::vector<std::string> CONTRACTIONS4 = {R"...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CONVERT_PARENTHESES`

```

    std::vector<std::pair<std::string, std::string>> CONVERT_PARENTHESES = {{std::string(R"(\()"), std::string("-LRB-")},
                           ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Check`

```

        // Check Chinese
        if (c >= 0xE4 && c <= 0xE9) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CheckDP`

```

inline void CheckDP(const RAGAnalyzer *this_ptr,
                    const std::string_view input_str,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `CheckDP2`

```

inline void CheckDP2(const RAGAnalyzer *this_ptr, const std::string_view input_str, auto get_dfs_sorted_tokens, const auto t0, const auto t1) {
    c...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Chinese`

```

bool IsChinese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `c_str`

```

        re_ = pcre2_compile((PCRE2_SPTR)(NLTK_TOKENIZE_PATTERN.c_str()),
                            PCRE2_ZERO_TERMINATED,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `can`

```
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\b)",
   ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `candidates`

```
    i32 top_n{};
    std::vector<BestTokenCandidate> candidates{};

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `case`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <openccxx.h>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `catch`

```
            trie_->Build();
        } catch (const std::exception &e) {
            return Status::InvalidAnalyzerFile("Failed to load RAGAnalyzer ana...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `cerr`

```
                } else {
                    std::cerr << "Matching error code: " << res << std::endl;
                    break; // Other error
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `cha`

```
    for (std::size_t i = 0; i < str.length(); ++i) {
        unsigned char c = str[i];
        if (c >= 0xE4 && c <= 0xE9) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `char`

```
    for (std::size_t i = 0; i < str.length(); ++i) {
        unsigned char c = str[i];
        if (c >= 0xE4 && c <= 0xE9) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `chars`

```

int RAGAnalyzer::DFS(const std::string &chars,
                     const int s,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `chrono`

```
    const auto dp_result = this_ptr->GetBestTokensTopN(input_str, 1);
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto df...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `class`

```

class RegexTokenizer {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `clear`

```
        const u32 left_utf8_cnt = utf8_len - i;
        growing_key.clear();
        const char *lookup_until = current_utf8_ptr;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `cnt`

```
        bool do_replace = false;
        if (const auto match_cnt = std::distance(it_b, it_e); match_cnt >= top_n) {
            assert(match_cnt == t...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `code`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `codepoint`

```

        uint32_t codepoint = 0;
        if (c < 0x80) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `compare_score_and_tokens`

```

void compare_score_and_tokens(const std::vector<std::string> &dfs_tokens,
                              const double dfs_score,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `compilation`

```
        pcre2_get_error_message(error_code, buffer, sizeof(buffer));
        std::cerr << "PCRE2 compilation failed at offset " << error_offset << ": ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `const`

```

static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `constexpr`

```

static constexpr std::size_t MAX_SENTENCE_LEN = 100;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `continue`

```
                if (line.empty())
                    continue;
                line = Replace(re_pattern, "", line);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `contractions`

```
public:
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `contractions_`

```
class NLTKWordTokenizer {
    MacIntyreContractions contractions_;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `convert`

```

    void Tokenize(const std::string &text, std::vector<std::string> &tokens, bool convert_parentheses = false) {
        std::string result = text;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `convert_parentheses`

```

    void Tokenize(const std::string &text, std::vector<std::string> &tokens, bool convert_parentheses = false) {
        std::string result = text;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `current_chars`

```
    for (u32 i = 0; i < utf8_len; ++i) {
        const std::string_view current_chars{current_utf8_ptr, current_left_chars};
        const u32 left_ut...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `current_left_chars`

```
    const char *current_utf8_ptr = chars.data();
    u32 current_left_chars = chars.size();
    std::string growing_key; // in lower case
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `current_score`

```
            token_list.push_back(pre_tokens);
        } else if (auto [vec_str, current_score] = Score(pre_tokens); current_score > max_score) {
     ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `current_utf8_ptr`

```
    dp_vec[0].candidates.resize(1);
    const char *current_utf8_ptr = chars.data();
    u32 current_left_chars = chars.size();
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## D

### `DENOMINATOR`

```
                i32 freq = std::stoi(results[1]);
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx =...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DFS`

```

int RAGAnalyzer::DFS(const std::string &chars,
                     const int s,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DICT_PATH`

```

static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DIVIDE_F_BY_N`

```

#define DIVIDE_F_BY_N 1

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DOUBLE_DASHES`

```

    std::pair<std::string, std::string> DOUBLE_DASHES = {std::string(R"(--)"), std::string(R"( -- )")};

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DartsTrie`

```
    own_dict_ = true;
    trie_ = new DartsTrie();
    pos_table_ = new POSTable(pos_def_path.string());
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `DecodeFreq`

```

static inline i32 DecodeFreq(i32 value) {
    u32 v1 = static_cast<u32>(value) & 0xFFFFFF;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `darts_trie`

```
import :analyzer;
import :darts_trie;
import :lemmatizer;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dash`

```

        // Handles double dash.
        result = ApplyRegex(result, DOUBLE_DASHES.first, DOUBLE_DASHES.second);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `data`

```
    re2::RE2 pattern(split_pattern);
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `def`

```

#define PCRE2_CODE_UNIT_WIDTH 8

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `define`

```

#define PCRE2_CODE_UNIT_WIDTH 8

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `definition`

```
    if (!pos_table_->Load().ok()) {
        return Status::InvalidAnalyzerFile("Failed to load RAGAnalyzer POS definition");
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `delete`

```
    if (own_dict_) {
        delete trie_;
        delete pos_table_;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `delim`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dfs_duration`

```
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto dfs_duration = std::chrono::duration_cast<std::chrono::duration<float, s...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dfs_score`

```
void compare_score_and_tokens(const std::vector<std::string> &dfs_tokens,
                              const double dfs_score,
                      ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dfs_sorted_tokens`

```

inline void CheckDP2(const RAGAnalyzer *this_ptr, const std::string_view input_str, auto get_dfs_sorted_tokens, const auto t0, const auto t1) {
    c...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dfs_tokens`

```

void compare_score_and_tokens(const std::vector<std::string> &dfs_tokens,
                              const double dfs_score,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dict_path`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dict_path_`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dictionary`

```
                if (results.size() != 3)
                    throw std::runtime_error("Invalid dictionary format");
                i32 freq = std::st...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `diff`

```
#else
    std::vector<int> diff(std::max(tks.size(), tks1.size()), 0);
    for (std::size_t i = 0; i < std::min(tks.size(), tks1.size()); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `distance`

```
        bool do_replace = false;
        if (const auto match_cnt = std::distance(it_b, it_e); match_cnt >= top_n) {
            assert(match_cnt == t...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `do_replace`

```
        auto target_it = it_b;
        bool do_replace = false;
        if (const auto match_cnt = std::distance(it_b, it_e); match_cnt >= top_n) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `double`

```

        // Handles double dash.
        result = ApplyRegex(result, DOUBLE_DASHES.first, DOUBLE_DASHES.second);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_debug`

```
#ifdef INFINITY_DEBUG
namespace dp_debug {
template <typename T>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_duration`

```
    const auto dfs_duration = std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(t1 - t0);
    const auto dp_duration = std::chrono:...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_f`

```
            }
            auto dp_f = [&dp_vec, i, j, original_sv = std::string_view{current_utf8_ptr, growing_key.size()}](const i32 key_f, const u32...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_faster`

```
    const auto dp_duration = std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(t2 - t1);
    const auto dp_faster = dp_duration < d...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_result`

```
                    const auto t1) {
    const auto dp_result = this_ptr->GetBestTokensTopN(input_str, 1);
    const auto t2 = std::chrono::high_resol...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_score`

```
                              const std::vector<std::string_view> &dp_tokens,
                              const double dp_score,
                   ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_tokens`

```
                              const double dfs_score,
                              const std::vector<std::string_view> &dp_tokens,
                  ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `dp_vec`

```
    const auto utf8_len = UTF8Length(chars);
    std::vector<GrowingBestTokenCandidatesTopN> dp_vec(utf8_len + 1, GrowingBestTokenCandidatesTopN(n));
...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `duration`

```
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto dfs_duration = std::chrono::duration_cast<std::chrono::duration<float, s...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `duration_cast`

```
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto dfs_duration = std::chrono::duration_cast<std::chrono::duration<float, s...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## E

### `ENDING_QUOTES`

```
    // Ending quotes.
    std::vector<std::pair<std::string, std::string>> ENDING_QUOTES = {
        {std::string(R"(([»”’]))"), std::string(R"( $1 )"...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Encode`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Ending`

```

    // Ending quotes.
    std::vector<std::pair<std::string, std::string>> ENDING_QUOTES = {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `EnglishNormalize`

```

void RAGAnalyzer::EnglishNormalize(const std::vector<std::string> &tokens, std::vector<std::string> &res) {
    for (auto &t : tokens) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Extract`

```

            // Extract matched substring
            PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `easier`

```

        // Add extra space to make things easier
        result = " " + result + " ";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `else`

```
        encoded_value |= (1U << 23);
    } else {
        encoded_value = static_cast<u32>(freq & 0x7FFFFF);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `emplace_back`

```
        if (v != -1) {
            res.emplace_back(std::move(t), v);
        } else {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `empty`

```
        std::string_view token(last_end.data(), extracted_delim_token.data() - last_end.data());
        if (!token.empty()) {
            result.push...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `encoded_value`

```
static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
    if (freq < 0) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `end`

```
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `endif`

```
    const auto score = F + (B + L) / static_cast<double>(tokens.size());
#endif
    return {std::move(tokens), score};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `endl`

```
                } else {
                    std::cerr << "Matching error code: " << res << std::endl;
                    break; // Other error
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `equal`

```
        const auto [it_b, it_e] =
            std::equal_range(candidates.begin(), candidates.end(), add_candidate, [](const auto &a, const auto &b) {...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `equal_range`

```
        const auto [it_b, it_e] =
            std::equal_range(candidates.begin(), candidates.end(), add_candidate, [](const auto &a, const auto &b) {...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `erroffset`

```
        int errorcode = 0;
        PCRE2_SIZE erroffset = 0;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `error`

```
    RegexTokenizer() {
        int errorcode = 0;
        PCRE2_SIZE erroffset = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `error_code`

```
void SentenceSplitter(const std::string &text, std::vector<std::string> &result) {
    int error_code;
    PCRE2_SIZE error_offset;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `error_offset`

```
    int error_code;
    PCRE2_SIZE error_offset;
    const char *pattern = R"( *[\.\?!]['"\)\]]* *)";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `errorcode`

```
    RegexTokenizer() {
        int errorcode = 0;
        PCRE2_SIZE erroffset = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `erroroffset`

```
        int errorcode;
        PCRE2_SIZE erroroffset;
        re = pcre2_compile(pcre2_pattern, PCRE2_ZERO_TERMINATED, PCRE2_MULTILINE | PCRE2_UTF, &...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `exception`

```
            trie_->Build();
        } catch (const std::exception &e) {
            return Status::InvalidAnalyzerFile("Failed to load RAGAnalyzer ana...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `exists`

```

    if (!fs::exists(dict_path)) {
        return Status::InvalidAnalyzerFile(dict_path);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `exp`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `explicit`

```

    explicit GrowingBestTokenCandidatesTopN(const i32 top_n) : top_n(top_n) {}

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `extra`

```
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `extracted_delim_token`

```
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## F

### `Failed`

```
    if (!pos_table_->Load().ok()) {
        return Status::InvalidAnalyzerFile("Failed to load RAGAnalyzer POS definition");
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `FindAndConsume`

```

    while (re2::RE2::FindAndConsume(&leftover, pattern, &extracted_delim_token)) {
        std::string_view token(last_end.data(), extracted_delim_to...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `FineGrainedTokenize`

```

void RAGAnalyzer::FineGrainedTokenize(const std::string &tokens, std::vector<std::string> &result) {
    std::vector<std::string> tks;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Free`

```

        // Free memory
        pcre2_match_data_free(match_data);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Freq`

```

static inline i32 DecodeFreq(i32 value) {
    u32 v1 = static_cast<u32>(value) & 0xFFFFFF;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `failed`

```
        pcre2_get_error_message(error_code, buffer, sizeof(buffer));
        std::cerr << "PCRE2 compilation failed at offset " << error_offset << ": ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `false`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `find`

```
        size_t start = 0;
        size_t end = result.find(' ');
        while (end != std::string::npos) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `fine_grained_`

```
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), stemmer_(std::make_unique<Stemmer>()),
      opencc_(o...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `first`

```
        // Handles parentheses.
        result = ApplyRegex(result, PARENS_BRACKETS.first, PARENS_BRACKETS.second);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `float`

```
                i32 freq = std::stoi(results[1]);
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx =...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `fmt`

```
    const auto b_score_eq = dp_score == dfs_score;
    oss << fmt::format("\n{} {} DFS and DP score {}:\nDFS: {}\nDP : {}\n", print_1(b_score_eq), pre...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `format`

```
                if (results.size() != 3)
                    throw std::runtime_error("Invalid dictionary format");
                i32 freq = std::st...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `forward_cnt`

```
        // update current_utf8_ptr and current_left_chars
        const auto forward_cnt = UTF8Substrview(current_chars, 0, 1).size();
        current...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `forward_same_len`

```
            std::size_t start = 0;
            std::size_t forward_same_len = 0;
            while (start < tks.size() && diff[start] == 0) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `freq`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `freq_tag`

```
    tokens.reserve(token_freqs.size());
    for (const auto &[token, freq_tag] : token_freqs) {
        F += DecodeFreq(freq_tag);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `from`

```
public:
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `func`

```

int RAGAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    std::vector<std::string> tokens;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## G

### `Get`

```
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx = pos_table_->GetPOSIndex(results[2]);
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GetBestTokensTopN`

```

std::vector<std::pair<std::vector<std::string_view>, double>> RAGAnalyzer::GetBestTokensTopN(const std::string_view chars, const u32 n) const {
    c...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GetPOSIndex`

```
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx = pos_table_->GetPOSIndex(results[2]);
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GetTokens`

```
        std::vector<std::string_view> result{};
        void GetTokensInner(const TokensList *tl) {
            if (!tl->prev) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GetTokensInner`

```
        std::vector<std::string_view> result{};
        void GetTokensInner(const TokensList *tl) {
            if (!tl->prev) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GlobalReplace`

```
    std::string output = input;
    re2::RE2::GlobalReplace(&output, re, replacement);
    return output;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `GrowingBestTokenCandidatesTopN`

```

struct GrowingBestTokenCandidatesTopN {
    i32 top_n{};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `get`

```
            // Extract matched substring
            PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
            for (int i = 0; i < res;...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `get_dfs_sorted_tokens`

```

inline void CheckDP2(const RAGAnalyzer *this_ptr, const std::string_view input_str, auto get_dfs_sorted_tokens, const auto t0, const auto t1) {
    c...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `getline`

```

            while (getline(from, line)) {
                line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `gim`

```
                                              R"((?i)\b(d)(?#X)('ye)\b)",
                                              R"((?i)\b(gim)(?#X)(me)\b)",
 ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `give`

```
                if (j == 1) {
                    // also give a score: -12
                    dp_f(-12, 0);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `gon`

```
                                              R"((?i)\b(gim)(?#X)(me)\b)",
                                              R"((?i)\b(gon)(?#X)(na)\b)",
...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `got`

```
                                              R"((?i)\b(gon)(?#X)(na)\b)",
                                              R"((?i)\b(got)(?#X)(ta)\b)",
...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `growing_key`

```
    u32 current_left_chars = chars.size();
    std::string growing_key; // in lower case
    for (u32 i = 0; i < utf8_len; ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## H

### `Handles`

```

        // Handles parentheses.
        result = ApplyRegex(result, PARENS_BRACKETS.first, PARENS_BRACKETS.second);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `HasKeysWithPrefix`

```

        while (e < len && trie_->HasKeysWithPrefix(Key(t))) {
            e += 1;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `HelperFunc`

```
    }
    class HelperFunc {
        u32 cnt = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `HookType`

```

int RAGAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    std::vector<std::string> tokens;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `handle`

```
            {
                // handle growing_key
                const auto next_one_utf8 = UTF8Substrview({lookup_until, lookup_left_chars}, 0, 1)...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `high_resolution_clock`

```
    const auto dp_result = this_ptr->GetBestTokensTopN(input_str, 1);
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto df...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `huqie`

```

static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
// TODO: for test
// #ifndef INFINITY_DEBUG
// #define INFINITY_DEBUG 1
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `InitStemmer`

```
      nltk_tokenizer_(std::make_unique<NLTKWordTokenizer>()) {
    InitStemmer(STEM_LANG_ENGLISH);
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Invalid`

```
    if (!fs::exists(dict_path)) {
        return Status::InvalidAnalyzerFile(dict_path);
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    if (!fs::exists(dict_path)) {
        return Status::InvalidAnalyzerFile(dict_path);
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `IsAlphabet`

```

bool IsAlphabet(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `IsCJK`

```

bool IsCJK(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `IsChinese`

```

bool IsChinese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `IsJapanese`

```

bool IsJapanese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `IsKorean`

```

bool IsKorean(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `i32`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `i64`

```
std::pair<std::vector<std::string>, double> RAGAnalyzer::Score(const std::vector<std::pair<std::string, int>> &token_freqs) {
    constexpr i64 B = 30...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `idx`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ifdef`

```
    }
#ifdef DIVIDE_F_BY_N
    const auto score = (B + L + F) / static_cast<double>(tokens.size());
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ifndef`

```
// TODO: for test
// #ifndef INFINITY_DEBUG
// #define INFINITY_DEBUG 1
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ifstream`

```
        try {
            std::ifstream from(dict_path.string());
            std::string line;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `import`

```

import :rag_analyzer;
import :term;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <openccxx.h>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:rag_analyzer.impl;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:rag_analyzer.impl;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `inline`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `input`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `input_str`

```
inline void CheckDP(const RAGAnalyzer *this_ptr,
                    const std::string_view input_str,
                    const std::vector<std::stri...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `insert`

```
        } else {
            candidates.insert(target_it, add_candidate);
        }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `insert_pos`

```
                mid_result.pop_back();
                const auto insert_pos = std::lower_bound(mid_result.begin(), mid_result.end(), new_pair, [](con...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `int`

```
template <typename T>
std::string Join(const std::vector<T> &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `into`

```

        // Split the result into tokens
        size_t start = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `istringstream`

```
        for (auto &token : tks) {
            std::istringstream iss(token);
            std::string sub_token;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `it_b`

```
    void AddBestTokenCandidateTopN(const BestTokenCandidate &add_candidate) {
        const auto [it_b, it_e] =
            std::equal_range(candidate...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `it_e`

```
    void AddBestTokenCandidateTopN(const BestTokenCandidate &add_candidate) {
        const auto [it_b, it_e] =
            std::equal_range(candidate...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## J

### `Japanese`

```

bool IsJapanese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Join`

```
template <typename T>
std::string Join(const std::vector<T> &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Key`

```
                trie_->Add(results[0], value);
                std::string rkey = RKey(results[0]);
                trie_->Add(rkey, Encode(1, 0));
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Korean`

```

bool IsKorean(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `keep_delim`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `key`

```
                trie_->Add(results[0], value);
                std::string rkey = RKey(results[0]);
                trie_->Add(rkey, Encode(1, 0));
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `key_f`

```
    }
    BestTokenCandidate update(const std::string_view new_token_sv, const i32 key_f, const u32 add_l) const {
        return {{&tl, new_token_sv}...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## L

### `LCB`

```
                                                                            {std::string(R"(\])"), std::string("-RSB-")},
                            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `LRB`

```

    std::vector<std::pair<std::string, std::string>> CONVERT_PARENTHESES = {{std::string(R"(\()"), std::string("-LRB-")},
                           ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `LSB`

```
                                                                            {std::string(R"(\))"), std::string("-RRB-")},
                            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Lemmatize`

```
    }
    lemma_ = new Lemmatizer(lemma_path.string());

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Lemmatizer`

```
    }
    lemma_ = new Lemmatizer(lemma_path.string());

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `List`

```

std::string Join(const TermList &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Load`

```

Status RAGAnalyzer::Load() {
    fs::path root(dict_path_);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `last`

```
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `last_end`

```
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `last_sentence_start`

```
    sublines.reserve(slice_count);
    std::size_t last_sentence_start = 0;
    std::size_t next_sentence_start = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `left_utf8_cnt`

```
        const std::string_view current_chars{current_utf8_ptr, current_left_chars};
        const u32 left_utf8_cnt = utf8_len - i;
        growing_ke...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `leftover`

```
    re2::RE2 pattern(split_pattern);
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lem`

```
import :darts_trie;
import :lemmatizer;
import :stemmer;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lemma_`

```
RAGAnalyzer::RAGAnalyzer(const RAGAnalyzer &other)
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), ste...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lemma_path`

```

    fs::path lemma_path(root / WORDNET_PATH);
    if (!fs::exists(lemma_path)) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lemma_term`

```
        if (re2::RE2::PartialMatch(t, pattern1_)) { //"[a-zA-Z_-]+$"
            std::string lemma_term = lemma_->Lemmatize(t);
            char *lowe...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lemmatizer`

```
import :darts_trie;
import :lemmatizer;
import :stemmer;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `len`

```
bool IsChinese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
        unsigned char c = str[i];
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `length`

```
bool IsChinese(const std::string &str) {
    for (std::size_t i = 0; i < str.length(); ++i) {
        unsigned char c = str[i];
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `line`

```

static inline i32 Encode(i32 freq, i32 idx) {
    u32 encoded_value = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `load`

```
    if (!pos_table_->Load().ok()) {
        return Status::InvalidAnalyzerFile("Failed to load RAGAnalyzer POS definition");
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `log`

```
                i32 freq = std::stoi(results[1]);
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx =...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lookup_left_chars`

```
        const char *lookup_until = current_utf8_ptr;
        u32 lookup_left_chars = current_left_chars;
        std::size_t reuse_node_pos = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lookup_until`

```
        growing_key.clear();
        const char *lookup_until = current_utf8_ptr;
        u32 lookup_left_chars = current_left_chars;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lower`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lower_bound`

```
                mid_result.pop_back();
                const auto insert_pos = std::lower_bound(mid_result.begin(), mid_result.end(), new_pair, [](con...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lowercase_string_buffer_`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lowercase_term`

```
            std::string lemma_term = lemma_->Lemmatize(t);
            char *lowercase_term = lowercase_string_buffer_.data();
            ToLower(lem...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `lowest`

```
        std::vector<std::string> best_tokens;
        double max_score = std::numeric_limits<double>::lowest();
        const auto str_for_dfs = Join(...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## M

### `MAX_SENTENCE_LEN`

```

static constexpr std::size_t MAX_SENTENCE_LEN = 100;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `MacIntyre`

```

class MacIntyreContractions {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `MacIntyreContractions`

```

class MacIntyreContractions {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Matching`

```
                } else {
                    std::cerr << "Matching error code: " << res << std::endl;
                    break; // Other error
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `MaxBackward`

```

std::pair<std::vector<std::string>, double> RAGAnalyzer::MaxBackward(const std::string &line) const {
    std::vector<std::pair<std::string, int>> re...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `MaxForward`

```

std::pair<std::vector<std::string>, double> RAGAnalyzer::MaxForward(const std::string &line) const {
    std::vector<std::pair<std::string, int>> res...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Merge`

```

std::string RAGAnalyzer::Merge(const std::string &tks_str) const {
    std::string tks = tks_str;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Move`

```
            // Update the start offset for the next search
            start_offset = ovector[1]; // Move to the end of the last match
        }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `make`

```

        // Add extra space to make things easier
        result = " " + result + " ";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `make_pair`

```
#else
        return std::make_pair(N, L);
#endif
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `make_unique`

```
        size_t outlength = text.length() * 2 < 1024 ? 1024 : text.length() * 2;
        auto buffer = std::make_unique<PCRE2_UCHAR[]>(outlength);
    ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `match`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `match_cnt`

```
        bool do_replace = false;
        if (const auto match_cnt = std::distance(it_b, it_e); match_cnt >= top_n) {
            assert(match_cnt == t...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `match_data`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `match_end`

```
        PCRE2_SIZE match_start = ovector[0];
        PCRE2_SIZE match_end = ovector[1];

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `match_start`

```
        PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
        PCRE2_SIZE match_start = ovector[0];
        PCRE2_SIZE match_end = ovect...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `matched`

```

            // Extract matched substring
            PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `matches`

```
                if (res == PCRE2_ERROR_NOMATCH) {
                    break; // No more matches
                } else {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `max`

```
                     std::vector<std::string> &best_tokens,
                     double &max_score,
                     const bool memo_all) const {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `max_score`

```
                     std::vector<std::string> &best_tokens,
                     double &max_score,
                     const bool memo_all) const {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `memo_all`

```
                     double &max_score,
                     const bool memo_all) const {
    int res = s;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `memory`

```

        // Free memory
        pcre2_match_data_free(match_data);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `mid_result`

```
    }
    std::vector<std::pair<const TokensList *, double>> mid_result;
    mid_result.reserve(n);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `milli`

```
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto dfs_duration = std::chrono::duration_cast<std::chrono::duration<float, s...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `min`

```
            assert(match_cnt == top_n);
            const auto it = std::min_element(it_b, it_e, [](const auto &a, const auto &b) { return a.v() < b.v...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `min_element`

```
            assert(match_cnt == top_n);
            const auto it = std::min_element(it_b, it_e, [](const auto &a, const auto &b) { return a.v() < b.v...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `more`

```
                if (res == PCRE2_ERROR_NOMATCH) {
                    break; // No more matches
                } else {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `move`

```
    }
    return std::move(oss).str();
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## N

### `NLTKWordTokenizer`

```

class NLTKWordTokenizer {
    MacIntyreContractions contractions_;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `NLTK_TOKENIZE_PATTERN`

```

static const std::string NLTK_TOKENIZE_PATTERN =
    R"((?:\-{2,}|\.{2,}|(?:\.\s){2,}\.)|(?=[^\(\"\`{\[:;&\#\*@\)}\]\-,])\S+?(?=\s|$|(?:[)\";}\]\*:@\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `need_append_stk`

```
        } else if (re2::RE2::PartialMatch(token, pattern5_)) { // [a-z\\.-]+
            bool need_append_stk = true;
            for (auto &t : stk) ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `new`

```
    own_dict_ = true;
    trie_ = new DartsTrie();
    pos_table_ = new POSTable(pos_def_path.string());
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `new_pair`

```
    for (const auto &c : dp_vec.back().candidates) {
        const auto new_pair = std::make_pair(&(c.tl), c.score());
        if (mid_result.size() <...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `new_token_sv`

```
    }
    BestTokenCandidate update(const std::string_view new_token_sv, const i32 key_f, const u32 add_l) const {
        return {{&tl, new_token_sv}...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `next`

```

            // Update the start offset for the next search
            start_offset = ovector[1]; // Move to the end of the last match
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `next_one_utf8`

```
                // handle growing_key
                const auto next_one_utf8 = UTF8Substrview({lookup_until, lookup_left_chars}, 0, 1);
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `next_sentence_start`

```
    std::size_t last_sentence_start = 0;
    std::size_t next_sentence_start = 0;
    for (unsigned i = 0; i < slice_count; ++i) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `nltk_tokenizer_`

```
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_buffer_limit_),
      nltk_tokenizer_(std::make_un...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `normalize_res`

```
    }
    std::vector<std::string> normalize_res;
    EnglishNormalize(res, normalize_res);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `now`

```
    const auto dp_result = this_ptr->GetBestTokensTopN(input_str, 1);
    const auto t2 = std::chrono::high_resolution_clock::now();
    const auto df...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `npos`

```
        size_t end = result.find(' ');
        while (end != std::string::npos) {
            if (end != start) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `nullptr`

```
                            &erroffset,
                            nullptr);
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `num`

```
    TokensList tl{};
    // N: token num
    // L: num of tokens with length >= 2
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `numeric_limits`

```
        std::vector<std::string> best_tokens;
        double max_score = std::numeric_limits<double>::lowest();
        const auto str_for_dfs = Join(...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## O

### `OPENCC_PATH`

```

static const std::string OPENCC_PATH = "opencc";

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `OpenCC`

```
    try {
        opencc_ = new ::OpenCC(opencc_path.string());
    } catch (const std::exception &e) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Optionally`

```

        // Optionally convert parentheses
        if (convert_parentheses) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Other`

```
                    std::cerr << "Matching error code: " << res << std::endl;
                    break; // Other error
                }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `offset`

```
        int errorcode = 0;
        PCRE2_SIZE erroffset = 0;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `opencc`

```
#include <cassert>
#include <openccxx.h>
#include <pcre2.h>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `opencc_`

```
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), stemmer_(std::make_unique<Stemmer>()),
      opencc_(o...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `opencc_path`

```

    fs::path opencc_path(root / OPENCC_PATH);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `openccxx`

```
#include <cassert>
#include <openccxx.h>
#include <pcre2.h>
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `original_sv`

```
            }
            auto dp_f = [&dp_vec, i, j, original_sv = std::string_view{current_utf8_ptr, growing_key.size()}](const i32 key_f, const u32...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `oss`

```
std::string Join(const std::vector<T> &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
    for (int i = star...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ostringstream`

```
std::string Join(const std::vector<T> &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
    for (int i = star...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `other`

```

RAGAnalyzer::RAGAnalyzer(const RAGAnalyzer &other)
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), st...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `outlength`

```

        size_t outlength = text.length() * 2 < 1024 ? 1024 : text.length() * 2;
        auto buffer = std::make_unique<PCRE2_UCHAR[]>(outlength);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `output`

```
std::string Replace(const re2::RE2 &re, const std::string &replacement, const std::string &input) {
    std::string output = input;
    re2::RE2::Glob...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ovector`

```
            // Extract matched substring
            PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
            for (int i = 0; i < res;...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `own_dict_`

```
RAGAnalyzer::RAGAnalyzer(const RAGAnalyzer &other)
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), ste...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## P

### `PARENS_BRACKETS`

```
    // Pads parentheses
    std::pair<std::string, std::string> PARENS_BRACKETS = {std::string(R"([\]\[\(\)\{\}\<\>])"), std::string(R"( $0 )")};

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2`

```

#define PCRE2_CODE_UNIT_WIDTH 8

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_CODE_UNIT_WIDTH`

```

#define PCRE2_CODE_UNIT_WIDTH 8

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_ERROR_NOMATCH`

```
            if (res < 0) {
                if (res == PCRE2_ERROR_NOMATCH) {
                    break; // No more matches
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_MULTILINE`

```
                            PCRE2_ZERO_TERMINATED,
                            PCRE2_MULTILINE | PCRE2_UTF,
                            &errorcode,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_SIZE`

```
        int errorcode = 0;
        PCRE2_SIZE erroffset = 0;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_SPTR`

```

        re_ = pcre2_compile((PCRE2_SPTR)(NLTK_TOKENIZE_PATTERN.c_str()),
                            PCRE2_ZERO_TERMINATED,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_SUBSTITUTE_GLOBAL`

```
                         0,
                         PCRE2_SUBSTITUTE_GLOBAL,
                         match_data,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_UCHAR`

```
        size_t outlength = text.length() * 2 < 1024 ? 1024 : text.length() * 2;
        auto buffer = std::make_unique<PCRE2_UCHAR[]>(outlength);
    ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_UTF`

```
                            PCRE2_ZERO_TERMINATED,
                            PCRE2_MULTILINE | PCRE2_UTF,
                            &errorcode,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PCRE2_ZERO_TERMINATED`

```
        re_ = pcre2_compile((PCRE2_SPTR)(NLTK_TOKENIZE_PATTERN.c_str()),
                            PCRE2_ZERO_TERMINATED,
                          ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `POS`

```
static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
static const std::string TRIE_PATH = "...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `POSTable`

```
    trie_ = new DartsTrie();
    pos_table_ = new POSTable(pos_def_path.string());
    if (!pos_table_->Load().ok()) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `POS_DEF_PATH`

```
static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
static const std::string TRIE_PATH = "...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PUNCTUATION`

```
    // Punctuation.
    std::vector<std::pair<std::string, std::string>> PUNCTUATION = {
        {std::string(R"(([^\.])(\.)([\]\)}>"\'»”’ ]*)\s*$)"),...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Pads`

```

    // Pads parentheses
    std::pair<std::string, std::string> PARENS_BRACKETS = {std::string(R"([\]\[\(\)\{\}\<\>])"), std::string(R"( $0 )")};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `PartialMatch`

```
            std::string tk = Join(tokens, s, e, "");
            if (re2::RE2::PartialMatch(tk, regex_split_pattern_)) {
                if (Freq(tk) ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Punctuation`

```

    // Punctuation.
    std::vector<std::pair<std::string, std::string>> PUNCTUATION = {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pair`

```
    // Starting quotes.
    std::vector<std::pair<std::string, std::string>> STARTING_QUOTES = {
        {std::string(R"(([«“‘„]|[`]+))"), std::string...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `parentheses`

```

    // Pads parentheses
    std::pair<std::string, std::string> PARENS_BRACKETS = {std::string(R"([\]\[\(\)\{\}\<\>])"), std::string(R"( $0 )")};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `path`

```

RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern1_`

```
    for (auto &t : tokens) {
        if (re2::RE2::PartialMatch(t, pattern1_)) { //"[a-zA-Z_-]+$"
            std::string lemma_term = lemma_->Lemmati...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern2_`

```
        auto length = UTF8Length(L);
        if (length < 2 || re2::RE2::PartialMatch(L, pattern2_) || re2::RE2::PartialMatch(L, pattern3_)) { //[a-z\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern3_`

```
        auto length = UTF8Length(L);
        if (length < 2 || re2::RE2::PartialMatch(L, pattern2_) || re2::RE2::PartialMatch(L, pattern3_)) { //[a-z\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern4_`

```
        const auto token_len = UTF8Length(token);
        if (token_len < 3 || re2::RE2::PartialMatch(token, pattern4_)) { //[0-9,\\.-]+$
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pattern5_`

```
            res.push_back(token);
        } else if (re2::RE2::PartialMatch(token, pattern5_)) { // [a-z\\.-]+
            bool need_append_stk = true...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2`

```
#include <openccxx.h>
#include <pcre2.h>

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_code`

```

    ~RegexTokenizer() { pcre2_code_free(re_); }

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_code_8`

```
private:
    pcre2_code_8 *re_{nullptr};
};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_code_free`

```

    ~RegexTokenizer() { pcre2_code_free(re_); }

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_compile`

```

        re_ = pcre2_compile((PCRE2_SPTR)(NLTK_TOKENIZE_PATTERN.c_str()),
                            PCRE2_ZERO_TERMINATED,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_get_error_message`

```
        PCRE2_UCHAR buffer[256];
        pcre2_get_error_message(error_code, buffer, sizeof(buffer));
        std::cerr << "PCRE2 compilation failed a...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_get_ovector_pointer`

```
            // Extract matched substring
            PCRE2_SIZE *ovector = pcre2_get_ovector_pointer(match_data);
            for (int i = 0; i < res;...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match_data`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match_data_8`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match_data_create_8`

```

        pcre2_match_data_8 *match_data = pcre2_match_data_create_8(1024, nullptr);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match_data_create_from_pattern`

```

        pcre2_match_data *match_data = pcre2_match_data_create_from_pattern(re, nullptr);
        int rc = pcre2_match(re, pcre2_subject, text.length...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_match_data_free`

```
        // Free memory
        pcre2_match_data_free(match_data);
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_pattern`

```
        pcre2_code *re;
        PCRE2_SPTR pcre2_pattern = reinterpret_cast<PCRE2_SPTR>(pattern.c_str());
        PCRE2_SPTR pcre2_subject = reinterpr...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_replacement`

```
        PCRE2_SPTR pcre2_subject = reinterpret_cast<PCRE2_SPTR>(text.c_str());
        PCRE2_SPTR pcre2_replacement = reinterpret_cast<PCRE2_SPTR>(sub...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_subject`

```
        PCRE2_SPTR pcre2_pattern = reinterpret_cast<PCRE2_SPTR>(pattern.c_str());
        PCRE2_SPTR pcre2_subject = reinterpret_cast<PCRE2_SPTR>(text...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pcre2_substitute`

```
        auto buffer = std::make_unique<PCRE2_UCHAR[]>(outlength);
        pcre2_substitute(re,
                         pcre2_subject,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pop_back`

```
            if (new_pair.second > mid_result.back().second) {
                mid_result.pop_back();
                const auto insert_pos = std::lowe...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pos`

```
static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
static const std::string TRIE_PATH = "...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pos_def_path`

```

    fs::path pos_def_path(root / POS_DEF_PATH);
    if (!fs::exists(pos_def_path)) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pos_idx`

```
                freq = i32(std::log(float(freq) / DENOMINATOR) + 0.5);
                i32 pos_idx = pos_table_->GetPOSIndex(results[2]);
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pos_table_`

```
RAGAnalyzer::RAGAnalyzer(const RAGAnalyzer &other)
    : own_dict_(false), trie_(other.trie_), pos_table_(other.pos_table_), lemma_(other.lemma_), ste...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pre_tokens`

```
                     const int s,
                     std::vector<std::pair<std::string, int>> &pre_tokens,
                     std::vector<std::vec...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `prefix`

```
                              const double dp_score,
                              const std::string &prefix) {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pretks`

```
        if (const int v = trie_->Get(k); v != -1) {
            auto pretks = pre_tokens;
            pretks.emplace_back(std::move(t), v);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `prev`

```
struct TokensList {
    const TokensList *prev = nullptr;
    std::string_view token = {};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `print_1`

```

auto print_1 = [](const bool b) { return b ? "✅" : "❌"; };
auto print_2 = [](const bool b) { return b ? "equal" : "not equal"; };
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `print_2`

```
auto print_1 = [](const bool b) { return b ? "✅" : "❌"; };
auto print_2 = [](const bool b) { return b ? "equal" : "not equal"; };

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `private`

```

private:
    pcre2_code_8 *re_{nullptr};
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `pruning`

```
    }
    // pruning
    int S = s + 1;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `public`

```
class RegexTokenizer {
public:
    RegexTokenizer() {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `push_back`

```
        if (!token.empty()) {
            result.push_back(std::string(token.data(), token.size()));
        }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## Q

### `quotes`

```
public:
    // Starting quotes.
    std::vector<std::pair<std::string, std::string>> STARTING_QUOTES = {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## R

### `RAGAnalyzer`

```

RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RCB`

```
                                                                            {std::string(R"(\{)"), std::string("-LCB-")},
                            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RE2`

```

#define PCRE2_CODE_UNIT_WIDTH 8

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `REGEX_SPLIT_CHAR`

```

static const std::string REGEX_SPLIT_CHAR =
    R"#(([ ,\.<>/?;'\[\]\`!@#$%^&*$$\{\}\|_+=《》，。？、；‘’：“”【】~！￥%……（）——-]+|[a-zA-Z\.-]+|[0-9,\.-]+))#";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RKey`

```
                trie_->Add(results[0], value);
                std::string rkey = RKey(results[0]);
                trie_->Add(rkey, Encode(1, 0));
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RRB`

```
    std::vector<std::pair<std::string, std::string>> CONVERT_PARENTHESES = {{std::string(R"(\()"), std::string("-LRB-")},
                            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RSB`

```
                                                                            {std::string(R"(\[)"), std::string("-LSB-")},
                            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RegexTokenize`

```

class RegexTokenizer {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `RegexTokenizer`

```

class RegexTokenizer {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Replace`

```

std::string Replace(const re2::RE2 &re, const std::string &replacement, const std::string &input) {
    std::string output = input;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Robert`

```
public:
    // List of contractions adapted from Robert MacIntyre's tokenizer.
    std::vector<std::string> CONTRACTIONS2 = {R"((?i)\b(can)(?#X)(not)\...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `rag`

```

module infinity_core:rag_analyzer.impl;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `rag_analyzer`

```

module infinity_core:rag_analyzer.impl;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `re2`

```
#include <openccxx.h>
#include <pcre2.h>

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `re_`

```

        re_ = pcre2_compile((PCRE2_SPTR)(NLTK_TOKENIZE_PATTERN.c_str()),
                            PCRE2_ZERO_TERMINATED,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `re_pattern`

```
            std::string line;
            re2::RE2 re_pattern(R"([\r\n]+)");
            std::string split_pattern("([ \t])");
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `regex_split_pattern_`

```
            std::string tk = Join(tokens, s, e, "");
            if (re2::RE2::PartialMatch(tk, regex_split_pattern_)) {
                if (Freq(tk) ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reinterpret_cast`

```
        pcre2_code *re;
        PCRE2_SPTR pcre2_pattern = reinterpret_cast<PCRE2_SPTR>(pattern.c_str());
        PCRE2_SPTR pcre2_subject = reinterpr...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `replace_space_pattern_`

```

    tks = Replace(replace_space_pattern_, " ", tks);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `replacement`

```

std::string Replace(const re2::RE2 &re, const std::string &replacement, const std::string &input) {
    std::string output = input;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `resize`

```
    std::vector<GrowingBestTokenCandidatesTopN> dp_vec(utf8_len + 1, GrowingBestTokenCandidatesTopN(n));
    dp_vec[0].candidates.resize(1);
    const...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `result`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `results`

```
                line = Replace(re_pattern, "", line);
                std::vector<std::string> results;
                Split(line, split_pattern, res...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ret`

```
    encoded_value |= static_cast<u32>(idx) << 24;
    return static_cast<i32>(encoded_value);
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `return`

```
    encoded_value |= static_cast<u32>(idx) << 24;
    return static_cast<i32>(encoded_value);
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reuse_key_pos`

```
        std::size_t reuse_node_pos = 0;
        std::size_t reuse_key_pos = 0;
        for (u32 j = 1; j <= left_utf8_cnt; ++j) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reuse_node_pos`

```
        u32 lookup_left_chars = current_left_chars;
        std::size_t reuse_node_pos = 0;
        std::size_t reuse_key_pos = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reverse`

```
std::string RAGAnalyzer::RKey(const std::string_view line) {
    std::string reversed;
    reversed.reserve(line.size() + 2);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `reversed`

```
std::string RAGAnalyzer::RKey(const std::string_view line) {
    std::string reversed;
    reversed.reserve(line.size() + 2);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `rkey`

```
                trie_->Add(results[0], value);
                std::string rkey = RKey(results[0]);
                trie_->Add(rkey, Encode(1, 0));
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `root`

```
Status RAGAnalyzer::Load() {
    fs::path root(dict_path_);
    fs::path dict_path(root / DICT_PATH);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `runtime_error`

```
                if (results.size() != 3)
                    throw std::runtime_error("Invalid dictionary format");
                i32 freq = std::st...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## S

### `STARTING_QUOTES`

```
    // Starting quotes.
    std::vector<std::pair<std::string, std::string>> STARTING_QUOTES = {
        {std::string(R"(([«“‘„]|[`]+))"), std::string...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `STEM_LANG_ENGLISH`

```
      nltk_tokenizer_(std::make_unique<NLTKWordTokenizer>()) {
    InitStemmer(STEM_LANG_ENGLISH);
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Save`

```
        }
        trie_->Save(trie_path.string());
    }
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Score`

```

std::pair<std::vector<std::string>, double> RAGAnalyzer::Score(const std::vector<std::pair<std::string, int>> &token_freqs) {
    constexpr i64 B = 3...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `SentenceSplitter`

```

void SentenceSplitter(const std::string &text, std::vector<std::string> &result) {
    int error_code;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `SortTokens`

```

void RAGAnalyzer::SortTokens(const std::vector<std::vector<std::pair<std::string, int>>> &token_list,
                             std::vector<std::p...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Split`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `SplitLongText`

```

void RAGAnalyzer::SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const {
    u32 slice_count = length / MAX_SENT...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Starting`

```
public:
    // Starting quotes.
    std::vector<std::pair<std::string, std::string>> STARTING_QUOTES = {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Status`

```

Status RAGAnalyzer::Load() {
    fs::path root(dict_path_);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Stem`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Stemmer`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `StrQ2B`

```

std::string RAGAnalyzer::StrQ2B(const std::string &input) {
    std::string output;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `same`

```
#if 0
    std::size_t i = 0, j = 0, _i = 0, _j = 0, same = 0;
    while ((i + same < tks1.size()) && (j + same < tks.size()) && tks1[i + same] == tks[...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `score`

```
#ifdef DIVIDE_F_BY_N
    const auto score = (B + L + F) / static_cast<double>(tokens.size());
#else
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `search`

```

            // Update the start offset for the next search
            start_offset = ovector[1]; // Move to the end of the last match
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `second`

```
        // Handles parentheses.
        result = ApplyRegex(result, PARENS_BRACKETS.first, PARENS_BRACKETS.second);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sentence`

```
    sublines.reserve(slice_count);
    std::size_t last_sentence_start = 0;
    std::size_t next_sentence_start = 0;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sentence_length`

```
        if (next_sentence_start + 5 < length) {
            std::size_t sentence_length = MAX_SENTENCE_LEN * (i + 1) + 5 > length ? length - next_sent...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sentences`

```
        std::vector<std::string> term_list;
        std::vector<std::string> sentences;
        SentenceSplitter(line, sentences);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `size`

```

static constexpr std::size_t MAX_SENTENCE_LEN = 100;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `size_t`

```

static constexpr std::size_t MAX_SENTENCE_LEN = 100;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sizeof`

```
        PCRE2_UCHAR buffer[256];
        pcre2_get_error_message(error_code, buffer, sizeof(buffer));
        std::cerr << "PCRE2 compilation failed a...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `slice_count`

```
void RAGAnalyzer::SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const {
    u32 slice_count = length / MAX_SENTE...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sort`

```
    }
    std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.second > b.second; });
}
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `sorted_tokens`

```

inline void CheckDP2(const RAGAnalyzer *this_ptr, const std::string_view input_str, auto get_dfs_sorted_tokens, const auto t0, const auto t1) {
    c...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `space`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `split_pattern`

```

void Split(const std::string &input, const std::string &split_pattern, std::vector<std::string> &result, bool keep_delim = false) {
    re2::RE2 patt...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `start`

```
template <typename T>
std::string Join(const std::vector<T> &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `start_offset`

```

        PCRE2_SIZE start_offset = 0;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `static`

```

static const std::string DICT_PATH = "rag/huqie.txt";
static const std::string POS_DEF_PATH = "rag/pos-id.def";
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `static_cast`

```
    if (freq < 0) {
        encoded_value |= static_cast<u32>(-freq);
        encoded_value |= (1U << 23);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `stem_term`

```
            ToLower(lemma_term.c_str(), lemma_term.size(), lowercase_term, term_string_buffer_limit_);
            std::string stem_term;
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `stemmer`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `stemmer_`

```
RAGAnalyzer::RAGAnalyzer(const std::string &path)
    : dict_path_(path), stemmer_(std::make_unique<Stemmer>()), lowercase_string_buffer_(term_string_...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `stk`

```
        SortTokens(token_list, sorted_tokens);
        const auto &stk = sorted_tokens[1].first;
        if (stk.size() == token_len) {
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `stoi`

```
                    throw std::runtime_error("Invalid dictionary format");
                i32 freq = std::stoi(results[1]);
                freq = i3...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `str1`

```
std::string RAGAnalyzer::Tokenize(const std::string &line) {
    std::string str1 = StrQ2B(line);
    std::string strline;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `str_for_dfs`

```
        double max_score = std::numeric_limits<double>::lowest();
        const auto str_for_dfs = Join(tks, _j, j, "");
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `string`

```

#include "string_utils.h"

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `string_utils`

```

#include "string_utils.h"

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `string_view`

```
    re2::RE2 pattern(split_pattern);
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: for test
// #ifndef INFINITY_DEBUG
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `TRIE_PATH`

```
static const std::string POS_DEF_PATH = "rag/pos-id.def";
static const std::string TRIE_PATH = "rag/huqie.trie";
static const std::string WORDNET_PATH...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Term`

```

std::string Join(const TermList &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `TermList`

```

std::string Join(const TermList &tokens, int start, int end, const std::string &delim = " ") {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `TestPrintTokens`

```
template <typename T>
std::string TestPrintTokens(const std::vector<T> &tokens) {
    std::ostringstream oss;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ToLower`

```

std::string RAGAnalyzer::Key(const std::string_view line) { return ToLowerString(line); }

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `ToLowerString`

```

std::string RAGAnalyzer::Key(const std::string_view line) { return ToLowerString(line); }

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Tokenize`

```

class RegexTokenizer {
public:
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `TokenizeInner`

```

void RAGAnalyzer::TokenizeInner(std::vector<std::string> &res, const std::string &L) const {
    auto [tks, s] = MaxForward(L);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `TokensList`

```

struct TokensList {
    const TokensList *prev = nullptr;
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Traverse`

```
            };
            if (const auto traverse_result = trie_->Traverse(growing_key.data(), reuse_node_pos, reuse_key_pos, growing_key.size());
  ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## U

### `UTF8Length`

```
        F += DecodeFreq(freq_tag);
        L += (UTF8Length(token) < 2) ? 0 : 1;
        tokens.push_back(token);
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `UTF8Substr`

```
        std::size_t e = s + 1;
        std::string t = UTF8Substr(line, s, e - s);

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `UTF8Substrview`

```
                // handle growing_key
                const auto next_one_utf8 = UTF8Substrview({lookup_until, lookup_left_chars}, 0, 1);
            ...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `Update`

```

            // Update the start offset for the next search
            start_offset = ovector[1]; // Move to the end of the last match
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)

### `WORDNET_PATH`

```
static const std::string TRIE_PATH = "rag/huqie.trie";
static const std::string WORDNET_PATH = "wordnet";

```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
