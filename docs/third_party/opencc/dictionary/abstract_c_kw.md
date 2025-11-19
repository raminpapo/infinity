# Keywords Index: abstract.c

**Source:** `third_party/opencc/dictionary/abstract.c`
**Total Keywords:** 106

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `abstract`

```

#include "abstract.h"
#include "datrie.h"
```

[↑ Back to docs](abstract_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](abstract_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `break`

```
            dictionary->dict = dictionary_text_open(filename);
            break;
        case OPENCC_DICTIONARY_TYPE_DATRIE:
```

[↑ Back to docs](abstract_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `case`

```
    switch (type) {
        case OPENCC_DICTIONARY_TYPE_TEXT:
            dictionary->dict = dictionary_text_open(filename);
```

[↑ Back to docs](abstract_c_docs.md)

### `char`

```

dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(...
```

[↑ Back to docs](abstract_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)

### `const`

```

dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(...
```

[↑ Back to docs](abstract_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](abstract_c_docs.md)


## D

### `datrie`

```
#include "abstract.h"
#include "datrie.h"
#include "text.h"
```

[↑ Back to docs](abstract_c_docs.md)

### `debug_should_not_be_here`

```
        default:
            debug_should_not_be_here();
    }
```

[↑ Back to docs](abstract_c_docs.md)

### `default`

```
            break;
        default:
            free(dictionary);
```

[↑ Back to docs](abstract_c_docs.md)

### `dict`

```

struct _dictionary {
    opencc_dictionary_type type;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary`

```

struct _dictionary {
    opencc_dictionary_type type;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_close`

```

void dictionary_close(dictionary_t t_dictionary) {
    dictionary_desc *dictionary = (dictionary_desc *)t_dictionary;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_datrie_close`

```
        case OPENCC_DICTIONARY_TYPE_DATRIE:
            dictionary_datrie_close(dictionary->dict);
            break;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_datrie_get_all_match_lengths`

```
        case OPENCC_DICTIONARY_TYPE_DATRIE:
            return dictionary_datrie_get_all_match_lengths(dictionary->dict, word, match_length);
        ...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_datrie_match_longest`

```
        case OPENCC_DICTIONARY_TYPE_DATRIE:
            return dictionary_datrie_match_longest(dictionary->dict, word, maxlen, match_length);
        ...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_datrie_open`

```
        case OPENCC_DICTIONARY_TYPE_DATRIE:
            dictionary->dict = dictionary_datrie_open(filename);
            break;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_desc`

```
};
typedef struct _dictionary dictionary_desc;

```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_get`

```

dictionary_t dictionary_get(dictionary_t t_dictionary) {
    dictionary_desc *dictionary = (dictionary_desc *)t_dictionary;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_get_all_match_lengths`

```

size_t dictionary_get_all_match_lengths(dictionary_t t_dictionary, const ucs4_t *word, size_t *match_length) {
    dictionary_desc *dictionary = (dic...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_match_longest`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_open`

```

dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_t`

```
struct _dictionary {
    opencc_dictionary_type type;
    dictionary_t dict;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_text_close`

```
        case OPENCC_DICTIONARY_TYPE_TEXT:
            dictionary_text_close(dictionary->dict);
            break;
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_text_get_all_match_lengths`

```
        case OPENCC_DICTIONARY_TYPE_TEXT:
            return dictionary_text_get_all_match_lengths(dictionary->dict, word, match_length);
            ...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_text_match_longest`

```
        case OPENCC_DICTIONARY_TYPE_TEXT:
            return dictionary_text_match_longest(dictionary->dict, word, maxlen, match_length);
            ...
```

[↑ Back to docs](abstract_c_docs.md)

### `dictionary_text_open`

```
        case OPENCC_DICTIONARY_TYPE_TEXT:
            dictionary->dict = dictionary_text_open(filename);
            break;
```

[↑ Back to docs](abstract_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](abstract_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)


## F

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)

### `filename`

```

dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(...
```

[↑ Back to docs](abstract_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)

### `free`

```
        default:
            free(dictionary);
            dictionary = (dictionary_t)-1; /* TODO:辭典格式不支持 */
```

[↑ Back to docs](abstract_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)


## H

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)


## I

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `include`

```

#include "abstract.h"
#include "datrie.h"
```

[↑ Back to docs](abstract_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](abstract_c_docs.md)


## M

### `malloc`

```
dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(d...
```

[↑ Back to docs](abstract_c_docs.md)

### `match_length`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `maxlen`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)


## N

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)


## O

### `OPENCC_DICTIONARY_TYPE_DATRIE`

```
            break;
        case OPENCC_DICTIONARY_TYPE_DATRIE:
            dictionary->dict = dictionary_datrie_open(filename);
```

[↑ Back to docs](abstract_c_docs.md)

### `OPENCC_DICTIONARY_TYPE_TEXT`

```
    switch (type) {
        case OPENCC_DICTIONARY_TYPE_TEXT:
            dictionary->dict = dictionary_text_open(filename);
```

[↑ Back to docs](abstract_c_docs.md)

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `opencc_dictionary_type`

```
struct _dictionary {
    opencc_dictionary_type type;
    dictionary_t dict;
```

[↑ Back to docs](abstract_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)


## R

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `return`

```
    }
    return dictionary;
}
```

[↑ Back to docs](abstract_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)

### `size_t`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `sizeof`

```
dictionary_t dictionary_open(const char *filename, opencc_dictionary_type type) {
    dictionary_desc *dictionary = (dictionary_desc *)malloc(sizeof(d...
```

[↑ Back to docs](abstract_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](abstract_c_docs.md)

### `struct`

```

struct _dictionary {
    opencc_dictionary_type type;
```

[↑ Back to docs](abstract_c_docs.md)

### `switch`

```
    dictionary->type = type;
    switch (type) {
        case OPENCC_DICTIONARY_TYPE_TEXT:
```

[↑ Back to docs](abstract_c_docs.md)


## T

### `TODO`

```
            free(dictionary);
            dictionary = (dictionary_t)-1; /* TODO:辭典格式不支持 */
    }
```

[↑ Back to docs](abstract_c_docs.md)

### `t_dictionary`

```

dictionary_t dictionary_get(dictionary_t t_dictionary) {
    dictionary_desc *dictionary = (dictionary_desc *)t_dictionary;
```

[↑ Back to docs](abstract_c_docs.md)

### `text`

```
#include "datrie.h"
#include "text.h"

```

[↑ Back to docs](abstract_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)

### `type`

```
struct _dictionary {
    opencc_dictionary_type type;
    dictionary_t dict;
```

[↑ Back to docs](abstract_c_docs.md)

### `typedef`

```
};
typedef struct _dictionary dictionary_desc;

```

[↑ Back to docs](abstract_c_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `ucs4_t`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](abstract_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](abstract_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](abstract_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)

### `word`

```

const ucs4_t *const *dictionary_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    dictionary_de...
```

[↑ Back to docs](abstract_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abstract_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](abstract_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](abstract_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](abstract_c_docs.md)


## _

### `_dictionary`

```

struct _dictionary {
    opencc_dictionary_type type;
```

[↑ Back to docs](abstract_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
