# Keywords Index: stemmer_impl.cpp

**Source:** `src/common/analyzer/stemmer/stemmer_impl.cpp`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `api`

```

#include "api.h"
#include "stem_UTF_8_danish.h"
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `bool`

```

bool Stemmer::Init(Language language) {
    // create stemming function structure
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `bra`

```
    int lb;
    int bra;
    int ket;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `c_str`

```
    // set environment
    if (SN_set_current(static_cast<StemFunc *>(stem_function_)->env, term.length(), (const symbol *)term.c_str())) {
        st...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `char`

```
    int *I;
    unsigned char *B;
};
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `close`

```
    struct SN_env *(*create)(void);
    void (*close)(struct SN_env *);
    int (*stem)(struct SN_env *);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `const`

```

bool Stemmer::Stem(const std::string &term, std::string &resultWord) {
    if (!stem_function_) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `create`

```

    struct SN_env *(*create)(void);
    void (*close)(struct SN_env *);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## D

### `DeInit`

```

Stemmer::~Stemmer() { DeInit(); }

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `delete`

```
    } else {
        delete static_cast<StemFunc *>(stem_function_);
        stem_function_ = 0;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `else`

```
        static_cast<StemFunc *>(stem_function_)->env = STEM_FUNCTION[language].env;
    } else {
        delete static_cast<StemFunc *>(stem_function_...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `endif`

```
extern "C" {
#endif
struct StemFunc {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `env`

```

    struct SN_env *(*create)(void);
    void (*close)(struct SN_env *);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `environment`

```

    // set environment
    if (SN_set_current(static_cast<StemFunc *>(stem_function_)->env, term.length(), (const symbol *)term.c_str())) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `extern`

```

extern "C" {
#endif
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## F

### `false`

```
    if (stem_function_ == 0) {
        return false;
    }
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `function`

```
    // stemLang_ = STEM_LANG_UNKNOWN;
    stem_function_ = 0;
}
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `functions`

```

    // set stemming functions
    if (language > 0 && language < STEM_LANG_EOS) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Init`

```

Stemmer::~Stemmer() { DeInit(); }

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `ifdef`

```

#ifdef __cplusplus

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `import`

```

import :stemmer;

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `include`

```

#include "api.h"
#include "stem_UTF_8_danish.h"
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:stemmer.impl;

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:stemmer.impl;

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `int`

```
    void (*close)(struct SN_env *);
    int (*stem)(struct SN_env *);

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `ket`

```
    int bra;
    int ket;
    symbol **S;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Language`

```

bool Stemmer::Init(Language language) {
    // create stemming function structure
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `length`

```
    // set environment
    if (SN_set_current(static_cast<StemFunc *>(stem_function_)->env, term.length(), (const symbol *)term.c_str())) {
        st...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `new`

```
    // create stemming function structure
    stem_function_ = static_cast<void *>(new StemFunc);
    if (stem_function_ == 0) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `return`

```
    if (stem_function_ == 0) {
        return false;
    }
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## S

### `SN_env`

```

    struct SN_env *(*create)(void);
    void (*close)(struct SN_env *);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `SN_set_current`

```
    // set environment
    if (SN_set_current(static_cast<StemFunc *>(stem_function_)->env, term.length(), (const symbol *)term.c_str())) {
        st...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `STEM_FUNCTION`

```

StemFunc STEM_FUNCTION[STEM_LANG_EOS] = {
    {0, 0, 0, 0},
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `STEM_LANG_EOS`

```

StemFunc STEM_FUNCTION[STEM_LANG_EOS] = {
    {0, 0, 0, 0},
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `STEM_LANG_UNKNOWN`

```
Stemmer::Stemmer() {
    // stemLang_ = STEM_LANG_UNKNOWN;
    stem_function_ = 0;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Stem`

```
#endif
struct StemFunc {

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `StemFunc`

```
#endif
struct StemFunc {

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `Stemmer`

```

Stemmer::Stemmer() {
    // stemLang_ = STEM_LANG_UNKNOWN;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `set`

```

    // set stemming functions
    if (language > 0 && language < STEM_LANG_EOS) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `static_cast`

```
    // create stemming function structure
    stem_function_ = static_cast<void *>(new StemFunc);
    if (stem_function_ == 0) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `std`

```

bool Stemmer::Stem(const std::string &term, std::string &resultWord) {
    if (!stem_function_) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `stem`

```
#include "api.h"
#include "stem_UTF_8_danish.h"
#include "stem_UTF_8_dutch.h"
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `stem_function_`

```
    // stemLang_ = STEM_LANG_UNKNOWN;
    stem_function_ = 0;
}
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `stemmer`

```

module infinity_core:stemmer.impl;

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `stemming`

```
bool Stemmer::Init(Language language) {
    // create stemming function structure
    stem_function_ = static_cast<void *>(new StemFunc);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `string`

```

bool Stemmer::Stem(const std::string &term, std::string &resultWord) {
    if (!stem_function_) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `struct`

```
#endif
struct StemFunc {

```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `structure`

```
bool Stemmer::Init(Language language) {
    // create stemming function structure
    stem_function_ = static_cast<void *>(new StemFunc);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `symbol`

```
struct SN_env {
    symbol *p;
    int c;
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## T

### `term`

```

bool Stemmer::Stem(const std::string &term, std::string &resultWord) {
    if (!stem_function_) {
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `true`

```

    return true;
}
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `unsigned`

```
    int *I;
    unsigned char *B;
};
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `void`

```

    struct SN_env *(*create)(void);
    void (*close)(struct SN_env *);
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](stemmer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
