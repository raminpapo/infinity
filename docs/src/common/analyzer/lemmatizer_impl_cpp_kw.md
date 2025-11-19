# Keywords Index: lemmatizer_impl.cpp

**Source:** `src/common/analyzer/lemmatizer_impl.cpp`
**Total Keywords:** 210

---


## A

### `ADJ`

```

static const std::string ADJ = "a";
static const std::string ADJ_SAT = "s";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ADJ_SAT`

```
static const std::string ADJ = "a";
static const std::string ADJ_SAT = "s";
static const std::string ADV = "r";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ADV`

```
static const std::string ADJ_SAT = "s";
static const std::string ADV = "r";
static const std::string NOUN = "n";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ApplyRules`

```

std::vector<std::string> Lemmatizer::ApplyRules(const std::vector<std::string> &forms, const std::string &pos) {
    const auto &substitutions = MORP...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `adj`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `adjectives`

```
                if (pos == ADJ) {
                    // Duplicate all adjectives indiscriminately
                    lemma_pos_offset_map_[lemma][AD...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `adv`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `all`

```
                if (pos == ADJ) {
                    // Duplicate all adjectives indiscriminately
                    lemma_pos_offset_map_[lemma][AD...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `analyses`

```
    for (const auto &part : parts_of_speech) {
        auto analyses = Morphy(form, part);
        if (!analyses.empty()) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `analysis`

```
        if (!analyses.empty()) {
            // Return the first successful analysis
            return analyses[0];
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `auto`

```
        std::unordered_map<int, std::string> names;
        for (const auto &pair : pos_numbers_) {
            names[pair.second] = pair.first;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `bool`

```

std::vector<std::string> Lemmatizer::Morphy(const std::string &form, const std::string &pos, bool check_exceptions) {
    const auto &exceptions = ex...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Check`

```
    for (const auto &form : forms) {
        // Check if form exists in lemma_pos_offset_map_
        if (lemma_pos_offset_map_.find(form) != lemma_po...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `catch`

```

            } catch (const std::exception &) {
                return Status::InvalidAnalyzerFile("Failed to load wordnet lemmatizer");
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `check_exceptions`

```

std::vector<std::string> Lemmatizer::Morphy(const std::string &form, const std::string &pos, bool check_exceptions) {
    const auto &exceptions = ex...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ches`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `comment`

```
            if (line.empty() || line[0] == ' ') {
                continue; // Skip comment lines or empty lines
            }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `compare`

```
        for (const auto &[old, new_suffix] : substitutions) {
            if (form.size() >= old.size() && form.compare(form.size() - old.size(), old....
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `const`

```

static const std::string ADJ = "a";
static const std::string ADJ_SAT = "s";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `continue`

```
            if (line.empty() || line[0] == ' ') {
                continue; // Skip comment lines or empty lines
            }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `create`

```
std::string Lemmatizer::Lemmatize(const std::string &form, const std::string &pos) {
    // If pos is specified, create a vector with that pos, otherw...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## D

### `Dummy`

```
                    std::string pointer_symbol;
                    stream >> pointer_symbol; // Dummy read
                }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Duplicate`

```
                if (pos == ADJ) {
                    // Duplicate all adjectives indiscriminately
                    lemma_pos_offset_map_[lemma][AD...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `dict_path`

```
        const std::string &pos = pair.second;
        fs::path dict_path(root / ("index." + pos));

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `else`

```
        forms = exceptions.at(form);
    } else {
        forms = ApplyRules({form}, pos);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `empty`

```
        while (std::getline(file, line)) {
            if (line.empty() || line[0] == ' ') {
                continue; // Skip comment lines or empty ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `end`

```
        // Check if form exists in lemma_pos_offset_map_
        if (lemma_pos_offset_map_.find(form) != lemma_pos_offset_map_.end()) {
            if...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `est`

```
        {VERB, {{"s", ""}, {"ies", "y"}, {"es", "e"}, {"es", ""}, {"ed", "e"}, {"ed", ""}, {"ing", "e"}, {"ing", ""}}},
        {ADJ, {{"er", ""}, {"e...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `exc`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `exception`

```

            } catch (const std::exception &) {
                return Status::InvalidAnalyzerFile("Failed to load wordnet lemmatizer");
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `exception_map_`

```
        std::ifstream file(dict_path.string());
        exception_map_[pos] = {};

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `exceptions`

```
            stream >> term;
            std::vector<std::string> exceptions{std::istream_iterator<std::string>{stream}, std::istream_iterator<std::str...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `exists`

```
    for (const auto &form : forms) {
        // Check if form exists in lemma_pos_offset_map_
        if (lemma_pos_offset_map_.find(form) != lemma_po...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## F

### `Failed`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `FilterForms`

```

std::vector<std::string> Lemmatizer::FilterForms(const std::vector<std::string> &forms, const std::string &pos) {
    std::vector<std::string> result...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `file_map_`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `find`

```
        // Check if form exists in lemma_pos_offset_map_
        if (lemma_pos_offset_map_.find(form) != lemma_pos_offset_map_.end()) {
            if...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `first`

```
        for (const auto &pair : pos_numbers_) {
            names[pair.second] = pair.first;
        }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `fmt`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `form`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `format`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `forms`

```

std::vector<std::string> Lemmatizer::ApplyRules(const std::vector<std::string> &forms, const std::string &pos) {
    const auto &substitutions = MORP...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `frequency`

```

                // Ignore the number of senses ranked by frequency
                int n_ranked_senses;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## G

### `Get`

```

                // Get synset offsets
                std::vector<int> synset_offsets(n_synsets);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `getline`

```

        while (std::getline(file, line)) {
            if (line.empty() || line[0] == ' ') {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## I

### `Ignore`

```
                stream >> n_pointers;
                // Ignore pointer symbols
                for (int i = 0; i < n_pointers; ++i) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Include`

```

    forms.push_back(form); // Include original form
    return FilterForms(forms, pos);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ies`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ifstream`

```

        std::ifstream file(dict_path.string());
        if (!file.is_open()) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `import`

```

import :lemmatizer;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `index`

```
        const std::string &pos = pair.second;
        fs::path dict_path(root / ("index." + pos));

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `indiscriminately`

```
                if (pos == ADJ) {
                    // Duplicate all adjectives indiscriminately
                    lemma_pos_offset_map_[lemma][AD...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:lemmatizer.impl;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:lemmatizer.impl;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `insert`

```
                    result.push_back(form);
                    seen.insert(form);
                }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `int`

```
    pos_names_ = [this] {
        std::unordered_map<int, std::string> names;
        for (const auto &pair : pos_numbers_) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `is_open`

```
        std::ifstream file(dict_path.string());
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to l...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `istream_iterator`

```
            stream >> term;
            std::vector<std::string> exceptions{std::istream_iterator<std::string>{stream}, std::istream_iterator<std::str...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `istringstream`

```

            std::istringstream stream(line);
            try {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Lemmatize`

```

Lemmatizer::Lemmatizer(const std::string &path) : path_(path) {}

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Lemmatizer`

```

Lemmatizer::Lemmatizer(const std::string &path) : path_(path) {}

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Load`

```

Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `LoadExceptionMap`

```
    LoadLemmaPosOffsetMap();
    LoadExceptionMap();

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `LoadLemmaPosOffsetMap`

```

    LoadLemmaPosOffsetMap();
    LoadExceptionMap();
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `lemma`

```

module infinity_core:lemmatizer.impl;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `lemma_pos_offset_map_`

```
                // std::map lemmas and parts of speech to synsets
                lemma_pos_offset_map_[lemma][pos] = synset_offsets;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `lemmas`

```

                // std::map lemmas and parts of speech to synsets
                lemma_pos_offset_map_[lemma][pos] = synset_offsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `lemmatizer`

```

module infinity_core:lemmatizer.impl;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `line`

```

        std::string line;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `lines`

```
            if (line.empty() || line[0] == ' ') {
                continue; // Skip comment lines or empty lines
            }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `load`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## M

### `MORPHOLOGICAL_SUBSTITUTIONS`

```
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {ADJ, 3}, {ADV, 4}, {ADJ_SAT, 5}};
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Morphy`

```

std::vector<std::string> Lemmatizer::Morphy(const std::string &form, const std::string &pos, bool check_exceptions) {
    const auto &exceptions = ex...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `man`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `map`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `men`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## N

### `NOUN`

```
static const std::string ADV = "r";
static const std::string NOUN = "n";
static const std::string VERB = "v";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `n_pointers`

```

                int n_pointers;
                stream >> n_pointers;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `n_ranked_senses`

```
                // Ignore the number of senses ranked by frequency
                int n_ranked_senses;
                stream >> n_ranked_senses;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `n_senses`

```

                int n_senses;
                stream >> n_senses;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `n_synsets`

```

                int n_synsets;
                stream >> n_synsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `names`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `new_suffix`

```
    for (const auto &form : forms) {
        for (const auto &[old, new_suffix] : substitutions) {
            if (form.size() >= old.size() && form.c...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `noun`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `number`

```
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {ADJ, 3}, {ADV, 4}, {ADJ_SAT, ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `offsets`

```

                // Get synset offsets
                std::vector<int> synset_offsets(n_synsets);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `old`

```
    for (const auto &form : forms) {
        for (const auto &[old, new_suffix] : substitutions) {
            if (form.size() >= old.size() && form.c...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `original`

```

    forms.push_back(form); // Include original form
    return FilterForms(forms, pos);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `otherwise`

```
std::string Lemmatizer::Lemmatize(const std::string &form, const std::string &pos) {
    // If pos is specified, create a vector with that pos, otherw...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## P

### `POS_LIST`

```

    POS_LIST = {NOUN, VERB, ADJ, ADV};

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pair`

```
        std::unordered_map<int, std::string> names;
        for (const auto &pair : pos_numbers_) {
            names[pair.second] = pair.first;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `part`

```

                // std::map lemmas and parts of speech to synsets
                lemma_pos_offset_map_[lemma][pos] = synset_offsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `parts`

```

                // std::map lemmas and parts of speech to synsets
                lemma_pos_offset_map_[lemma][pos] = synset_offsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `parts_of_speech`

```
    // If pos is specified, create a vector with that pos, otherwise use all POS_LIST
    std::vector<std::string> parts_of_speech;
    if (!pos.empty...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `path`

```

Lemmatizer::Lemmatizer(const std::string &path) : path_(path) {}

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `path_`

```

Lemmatizer::Lemmatizer(const std::string &path) : path_(path) {}

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pointer`

```

                int n_pointers;
                stream >> n_pointers;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pointer_symbol`

```
                for (int i = 0; i < n_pointers; ++i) {
                    std::string pointer_symbol;
                    stream >> pointer_symbol; /...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pos`

```
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {ADJ, 3}, {ADV, 4}, {ADJ_SAT, ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pos_names_`

```

    pos_names_ = [this] {
        std::unordered_map<int, std::string> names;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `pos_numbers_`

```
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {ADJ, 3}, {ADV, 4}, {ADJ_SAT, ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `push_back`

```
            if (form.size() >= old.size() && form.compare(form.size() - old.size(), old.size(), old) == 0) {
                results.push_back(form.su...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## R

### `Return`

```
        if (!analyses.empty()) {
            // Return the first successful analysis
            return analyses[0];
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ranked`

```

                // Ignore the number of senses ranked by frequency
                int n_ranked_senses;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `read`

```
                    std::string pointer_symbol;
                    stream >> pointer_symbol; // Dummy read
                }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `result`

```
    const auto &substitutions = MORPHOLOGICAL_SUBSTITUTIONS.at(pos);
    std::vector<std::string> results;
    for (const auto &form : forms) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `results`

```
    const auto &substitutions = MORPHOLOGICAL_SUBSTITUTIONS.at(pos);
    std::vector<std::string> results;
    for (const auto &form : forms) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `return`

```
        }
        return names;
    }();
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `root`

```
Status Lemmatizer::LoadLemmaPosOffsetMap() {
    fs::path root(path_);
    for (const auto &pair : file_map_) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Skip`

```
            if (line.empty() || line[0] == ' ') {
                continue; // Skip comment lines or empty lines
            }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Status`

```

Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `second`

```
        for (const auto &pair : pos_numbers_) {
            names[pair.second] = pair.first;
        }
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `seen`

```
    std::vector<std::string> result;
    std::set<std::string> seen;
    for (const auto &form : forms) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `senses`

```

                int n_senses;
                stream >> n_senses;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `set`

```

    LoadLemmaPosOffsetMap();
    LoadExceptionMap();
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `shes`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `size`

```
        for (const auto &[old, new_suffix] : substitutions) {
            if (form.size() >= old.size() && form.compare(form.size() - old.size(), old....
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `specified`

```
std::string Lemmatizer::Lemmatize(const std::string &form, const std::string &pos) {
    // If pos is specified, create a vector with that pos, otherw...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `speech`

```

                // std::map lemmas and parts of speech to synsets
                lemma_pos_offset_map_[lemma][pos] = synset_offsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `static`

```

static const std::string ADJ = "a";
static const std::string ADJ_SAT = "s";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `stream`

```

        std::ifstream file(dict_path.string());
        if (!file.is_open()) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `string`

```

static const std::string ADJ = "a";
static const std::string ADJ_SAT = "s";
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `substitutions`

```
std::vector<std::string> Lemmatizer::ApplyRules(const std::vector<std::string> &forms, const std::string &pos) {
    const auto &substitutions = MORPH...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `substr`

```
            if (form.size() >= old.size() && form.compare(form.size() - old.size(), old.size(), old) == 0) {
                results.push_back(form.su...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `successful`

```
        if (!analyses.empty()) {
            // Return the first successful analysis
            return analyses[0];
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `suffix`

```
        const auto &pos = pair.first;
        const auto &suffix = pair.second;
        fs::path dict_path(root / (suffix + ".exc"));
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `symbols`

```
                stream >> n_pointers;
                // Ignore pointer symbols
                for (int i = 0; i < n_pointers; ++i) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `synset`

```

                int n_synsets;
                stream >> n_synsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `synset_offsets`

```
                // Get synset offsets
                std::vector<int> synset_offsets(n_synsets);
                for (int i = 0; i < n_synsets; ++i) ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `synsets`

```

                int n_synsets;
                stream >> n_synsets;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## T

### `term`

```
            std::istringstream stream(line);
            std::string term;
            stream >> term;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `that`

```
std::string Lemmatizer::Lemmatize(const std::string &form, const std::string &pos) {
    // If pos is specified, create a vector with that pos, otherw...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `try`

```
            std::istringstream stream(line);
            try {
                std::string lemma;
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `unordered_map`

```
    pos_names_ = [this] {
        std::unordered_map<int, std::string> names;
        for (const auto &pair : pos_numbers_) {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## V

### `VERB`

```
static const std::string NOUN = "n";
static const std::string VERB = "v";

```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `vector`

```
                // Get synset offsets
                std::vector<int> synset_offsets(n_synsets);
                for (int i = 0; i < n_synsets; ++i) ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `verb`

```
Status Lemmatizer::Load() {
    file_map_ = {{ADJ, "adj"}, {ADV, "adv"}, {NOUN, "noun"}, {VERB, "verb"}};
    pos_numbers_ = {{NOUN, 1}, {VERB, 2}, {A...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `ves`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `void`

```

void Lemmatizer::LoadExceptionMap() {
    fs::path root(path_);
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `while`

```

        while (std::getline(file, line)) {
            if (line.empty() || line[0] == ' ') {
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `wordnet`

```
        if (!file.is_open()) {
            return Status::InvalidAnalyzerFile(fmt::format("Failed to load wordnet lemmatizer, index.{}", pos));
      ...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## X

### `xes`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


## Z

### `zes`

```
    MORPHOLOGICAL_SUBSTITUTIONS = {
        {NOUN, {{"s", ""}, {"ses", "s"}, {"ves", "f"}, {"xes", "x"}, {"zes", "z"}, {"ches", "ch"}, {"shes", "sh"},...
```

[↑ Back to docs](lemmatizer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
