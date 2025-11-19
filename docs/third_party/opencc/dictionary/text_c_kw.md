# Keywords Index: text.c

**Source:** `third_party/opencc/dictionary/text.c`
**Total Keywords:** 126

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](text_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)

### `brs`

```
        text_dictionary->word_buff[len] = L'\0';
        entry *brs =
            (entry *)bsearch(&buff, text_dictionary->lexicon, text_dictionary->e...
```

[↑ Back to docs](text_c_docs.md)

### `bsearch`

```
        entry *brs =
            (entry *)bsearch(&buff, text_dictionary->lexicon, text_dictionary->entry_count, sizeof(text_dictionary->lexicon[0]), ...
```

[↑ Back to docs](text_c_docs.md)

### `buff`

```
    entry *lexicon;
    ucs4_t *word_buff;
};
```

[↑ Back to docs](text_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](text_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](text_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)

### `char`

```

int parse_entry(const char *buff, entry *entry_i) {
    size_t length;
```

[↑ Back to docs](text_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `const`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](text_c_docs.md)


## D

### `define`

```

#define INITIAL_DICTIONARY_SIZE 1024
#define ENTRY_BUFF_SIZE 128
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_t`

```

dictionary_t dictionary_text_open(const char *filename) {
    text_dictionary_desc *text_dictionary;
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_text_close`

```
    if (fp == NULL) {
        dictionary_text_close((dictionary_t)text_dictionary);
        return (dictionary_t)-1;
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_text_get_all_match_lengths`

```

size_t dictionary_text_get_all_match_lengths(dictionary_t t_dictionary, const ucs4_t *word, size_t *match_length) {
    text_dictionary_desc *text_di...
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_text_get_lexicon`

```

size_t dictionary_text_get_lexicon(dictionary_t t_dictionary, entry *lexicon) {
    text_dictionary_desc *text_dictionary = (text_dictionary_desc *)t...
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_text_match_longest`

```

const ucs4_t *const *dictionary_text_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    text_dic...
```

[↑ Back to docs](text_c_docs.md)

### `dictionary_text_open`

```

dictionary_t dictionary_text_open(const char *filename) {
    text_dictionary_desc *text_dictionary;
```

[↑ Back to docs](text_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](text_c_docs.md)


## E

### `ENTRY_BUFF_SIZE`

```
#define INITIAL_DICTIONARY_SIZE 1024
#define ENTRY_BUFF_SIZE 128
#define ENTRY_WBUFF_SIZE ENTRY_BUFF_SIZE / sizeof(size_t)
```

[↑ Back to docs](text_c_docs.md)

### `ENTRY_WBUFF_SIZE`

```
#define ENTRY_BUFF_SIZE 128
#define ENTRY_WBUFF_SIZE ENTRY_BUFF_SIZE / sizeof(size_t)

```

[↑ Back to docs](text_c_docs.md)

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `encoding`

```
#include "text.h"
#include "../encoding.h"

```

[↑ Back to docs](text_c_docs.md)

### `entry`

```
struct _text_dictionary {
    size_t entry_count;
    size_t max_length;
```

[↑ Back to docs](text_c_docs.md)

### `entry_count`

```
struct _text_dictionary {
    size_t entry_count;
    size_t max_length;
```

[↑ Back to docs](text_c_docs.md)

### `entry_i`

```

int parse_entry(const char *buff, entry *entry_i) {
    size_t length;
```

[↑ Back to docs](text_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)


## F

### `FILE`

```

    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) {
```

[↑ Back to docs](text_c_docs.md)

### `fclose`

```

    fclose(fp);

```

[↑ Back to docs](text_c_docs.md)

### `fgets`

```
    size_t i = 0;
    while (fgets(buff, ENTRY_BUFF_SIZE, fp)) {
        if (i >= text_dictionary->entry_count) {
```

[↑ Back to docs](text_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `filename`

```

dictionary_t dictionary_text_open(const char *filename) {
    text_dictionary_desc *text_dictionary;
```

[↑ Back to docs](text_c_docs.md)

### `fopen`

```

    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) {
```

[↑ Back to docs](text_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)

### `free`

```
    ucs4cpy(entry_i->key, ucs4_buff);
    free(ucs4_buff);

```

[↑ Back to docs](text_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)


## H

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)


## I

### `INITIAL_DICTIONARY_SIZE`

```

#define INITIAL_DICTIONARY_SIZE 1024
#define ENTRY_BUFF_SIZE 128
```

[↑ Back to docs](text_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `include`

```

#include "text.h"
#include "../encoding.h"
```

[↑ Back to docs](text_c_docs.md)

### `int`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)

### `key`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `len`

```
    size_t entry_count;
    size_t max_length;
    entry *lexicon;
```

[↑ Back to docs](text_c_docs.md)

### `length`

```
    size_t entry_count;
    size_t max_length;
    entry *lexicon;
```

[↑ Back to docs](text_c_docs.md)

### `lexicon`

```
    size_t max_length;
    entry *lexicon;
    ucs4_t *word_buff;
```

[↑ Back to docs](text_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](text_c_docs.md)


## M

### `malloc`

```
        return -1;
    entry_i->key = (ucs4_t *)malloc((length + 1) * sizeof(ucs4_t));
    ucs4cpy(entry_i->key, ucs4_buff);
```

[↑ Back to docs](text_c_docs.md)

### `match_length`

```

const ucs4_t *const *dictionary_text_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    text_dic...
```

[↑ Back to docs](text_c_docs.md)

### `max_length`

```
    size_t entry_count;
    size_t max_length;
    entry *lexicon;
```

[↑ Back to docs](text_c_docs.md)

### `maxlen`

```

const ucs4_t *const *dictionary_text_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    text_dic...
```

[↑ Back to docs](text_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)


## N

### `NULL`

```
    entry_i->value = (ucs4_t **)realloc(entry_i->value, value_count * sizeof(ucs4_t *));
    entry_i->value[value_i] = NULL;

```

[↑ Back to docs](text_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)


## O

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](text_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](text_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)


## P

### `parse_entry`

```

int parse_entry(const char *buff, entry *entry_i) {
    size_t length;
```

[↑ Back to docs](text_c_docs.md)

### `pbuff`

```
    size_t length;
    const char *pbuff;

```

[↑ Back to docs](text_c_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)


## Q

### `qsort`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)

### `qsort_entry_cmp`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)


## R

### `realloc`

```
            value_count += value_count;
            entry_i->value = (ucs4_t **)realloc(entry_i->value, value_count * sizeof(ucs4_t *));
        }
```

[↑ Back to docs](text_c_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `return`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)

### `rscnt`

```

    size_t rscnt = 0;

```

[↑ Back to docs](text_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)

### `size_t`

```
#define ENTRY_BUFF_SIZE 128
#define ENTRY_WBUFF_SIZE ENTRY_BUFF_SIZE / sizeof(size_t)

```

[↑ Back to docs](text_c_docs.md)

### `sizeof`

```
#define ENTRY_BUFF_SIZE 128
#define ENTRY_WBUFF_SIZE ENTRY_BUFF_SIZE / sizeof(size_t)

```

[↑ Back to docs](text_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](text_c_docs.md)

### `ssize_t`

```
            /* 發生錯誤 回退內存申請 */
            ssize_t i;
            for (i = value_i - 1; i >= 0; --i)
```

[↑ Back to docs](text_c_docs.md)

### `static`

```

    static char buff[ENTRY_BUFF_SIZE];

```

[↑ Back to docs](text_c_docs.md)

### `struct`

```

struct _text_dictionary {
    size_t entry_count;
```

[↑ Back to docs](text_c_docs.md)


## T

### `t_dictionary`

```

struct _text_dictionary {
    size_t entry_count;
```

[↑ Back to docs](text_c_docs.md)

### `text`

```

#include "text.h"
#include "../encoding.h"
```

[↑ Back to docs](text_c_docs.md)

### `text_dictionary`

```

struct _text_dictionary {
    size_t entry_count;
```

[↑ Back to docs](text_c_docs.md)

### `text_dictionary_desc`

```
};
typedef struct _text_dictionary text_dictionary_desc;

```

[↑ Back to docs](text_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `typedef`

```
};
typedef struct _text_dictionary text_dictionary_desc;

```

[↑ Back to docs](text_c_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `ucs4_buff`

```

    ucs4_t *ucs4_buff;
    ucs4_buff = utf8_to_ucs4(buff, length);
```

[↑ Back to docs](text_c_docs.md)

### `ucs4_t`

```
    entry *lexicon;
    ucs4_t *word_buff;
};
```

[↑ Back to docs](text_c_docs.md)

### `ucs4cmp`

```

int qsort_entry_cmp(const void *a, const void *b) { return ucs4cmp(((entry *)a)->key, ((entry *)b)->key); }

```

[↑ Back to docs](text_c_docs.md)

### `ucs4cpy`

```
    entry_i->key = (ucs4_t *)malloc((length + 1) * sizeof(ucs4_t));
    ucs4cpy(entry_i->key, ucs4_buff);
    free(ucs4_buff);
```

[↑ Back to docs](text_c_docs.md)

### `ucs4len`

```

        size_t length = ucs4len(text_dictionary->lexicon[i].key);
        if (length > text_dictionary->max_length)
```

[↑ Back to docs](text_c_docs.md)

### `ucs4ncpy`

```

    ucs4ncpy(text_dictionary->word_buff, word, len);
    text_dictionary->word_buff[len] = L'\0';
```

[↑ Back to docs](text_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `utf8_to_ucs4`

```
    ucs4_t *ucs4_buff;
    ucs4_buff = utf8_to_ucs4(buff, length);
    if (ucs4_buff == (ucs4_t *)-1)
```

[↑ Back to docs](text_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](text_c_docs.md)

### `value`

```
    /* 解析值 */
    size_t value_i, value_count = INITIAL_DICTIONARY_SIZE;
    entry_i->value = (ucs4_t **)malloc(value_count * sizeof(ucs4_t *));
```

[↑ Back to docs](text_c_docs.md)

### `value_count`

```
    /* 解析值 */
    size_t value_i, value_count = INITIAL_DICTIONARY_SIZE;
    entry_i->value = (ucs4_t **)malloc(value_count * sizeof(ucs4_t *));
```

[↑ Back to docs](text_c_docs.md)

### `value_i`

```
    /* 解析值 */
    size_t value_i, value_count = INITIAL_DICTIONARY_SIZE;
    entry_i->value = (ucs4_t **)malloc(value_count * sizeof(ucs4_t *));
```

[↑ Back to docs](text_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](text_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](text_c_docs.md)

### `while`

```
    size_t i = 0;
    while (fgets(buff, ENTRY_BUFF_SIZE, fp)) {
        if (i >= text_dictionary->entry_count) {
```

[↑ Back to docs](text_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)

### `word`

```
    entry *lexicon;
    ucs4_t *word_buff;
};
```

[↑ Back to docs](text_c_docs.md)

### `word_buff`

```
    entry *lexicon;
    ucs4_t *word_buff;
};
```

[↑ Back to docs](text_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](text_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](text_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](text_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](text_c_docs.md)


## _

### `_text_dictionary`

```

struct _text_dictionary {
    size_t entry_count;
```

[↑ Back to docs](text_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
