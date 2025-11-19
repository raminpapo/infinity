# Keywords Index: ngram_analyzer_impl.cpp

**Source:** `src/common/analyzer/ngram_analyzer_impl.cpp`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:ngram_analyzer.impl;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `bool`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `c_str`

```
    size_t offset = input.word_offset_;
    while (cur < len && NextInString(input.text_.c_str(), len, &cur, &token_start, &token_length)) {
        i...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `char`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `code_points`

```
    *token_length = 0;
    size_t code_points = 0;
    for (; code_points < ngram_ && *token_start + *token_length < length; ++code_points) {
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `const`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `continue`

```
        if (token_length == 0)
            continue;
        func(data, input.text_.c_str() + token_start, token_length, offset, offset + token_length...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `cur`

```

    size_t cur = 0;
    size_t token_start = 0;
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## D

### `data`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## F

### `false`

```
            continue;
        func(data, input.text_.c_str() + token_start, token_length, offset, offset + token_length, false, 0);
        offset++;
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `func`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## H

### `HookType`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `import`

```

import :ngram_analyzer;
import :term;
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `include`

```

#include "string_utils.h"

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ngram_analyzer.impl;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ngram_analyzer.impl;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `input`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `int`

```
    *token_length = 0;
    size_t code_points = 0;
    for (; code_points < ngram_ && *token_start + *token_length < length; ++code_points) {
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `isspace`

```
    for (; code_points < ngram_ && *token_start + *token_length < length; ++code_points) {
        if (std::isspace(data[*token_start + *token_length]...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `len`

```
bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
                                 size_t *__restrict...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `length`

```
bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
                                 size_t *__restrict...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## N

### `NGramAnalyzer`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `NextInString`

```

bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `ngram_`

```

module infinity_core:ngram_analyzer.impl;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `ngram_analyzer`

```

module infinity_core:ngram_analyzer.impl;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `offset`

```
    size_t token_length = 0;
    size_t offset = input.word_offset_;
    while (cur < len && NextInString(input.text_.c_str(), len, &cur, &token_start...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `pos`

```
                                 size_t length,
                                 size_t *__restrict pos,
                                 size_t *__re...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `return`

```
            *token_length = 0;
            return true;
        }
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `size_t`

```
bool NGramAnalyzer::NextInString(const char *data,
                                 size_t length,
                                 size_t *__restrict...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `static_cast`

```
        if (std::isspace(data[*token_start + *token_length])) {
            *pos += UTF8SeqLength(static_cast<u8>(data[*pos]));
            *token_sta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `std`

```
    for (; code_points < ngram_ && *token_start + *token_length < length; ++code_points) {
        if (std::isspace(data[*token_start + *token_length]...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `stemmer`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `string_utils`

```

#include "string_utils.h"

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## T

### `Term`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `term`

```
import :ngram_analyzer;
import :term;
import :stemmer;
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `text_`

```
int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
    if (len == 0)
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `token_length`

```
                                 size_t *__restrict token_start,
                                 size_t *__restrict token_length) {
    *token_start ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `token_start`

```
                                 size_t *__restrict pos,
                                 size_t *__restrict token_start,
                            ...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `tokenizer`

```
import :analyzer;
import :tokenizer;

```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `true`

```
            *token_length = 0;
            return true;
        }
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## U

### `UTF8SeqLength`

```
        if (std::isspace(data[*token_start + *token_length])) {
            *pos += UTF8SeqLength(static_cast<u8>(data[*pos]));
            *token_sta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `void`

```

int NGramAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    size_t len = input.text_.length();
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `while`

```
    size_t offset = input.word_offset_;
    while (cur < len && NextInString(input.text_.c_str(), len, &cur, &token_start, &token_length)) {
        i...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `word_offset_`

```
    size_t token_length = 0;
    size_t offset = input.word_offset_;
    while (cur < len && NextInString(input.text_.c_str(), len, &cur, &token_start...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ngram_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
