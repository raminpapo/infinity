# Keywords Index: dictionary_group.c

**Source:** `third_party/opencc/dictionary_group.c`
**Total Keywords:** 138

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `break`

```
        case DICTIONARY_ERROR_VOID:
            break;
        case DICTIONARY_ERROR_NODICT:
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Can`

```
        case DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE:
            perror(_("Can not open dictionary file"));
            break;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `case`

```
    switch (errnum) {
        case DICTIONARY_ERROR_VOID:
            break;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `char`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `const`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `count`

```
struct _dictionary_group {
    size_t count;
    dictionary_t dicts[DICTIONARY_MAX_COUNT];
```

[↑ Back to docs](dictionary_group_c_docs.md)


## D

### `DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE`

```
            free(new_filename);
            errnum = DICTIONARY_ERROR_CANNOT_ACCESS_DICTFILE;
            return -1;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `DICTIONARY_ERROR_INVALID_DICT`

```
    if (dictionary == (dictionary_t)-1) {
        errnum = DICTIONARY_ERROR_INVALID_DICT;
        return -1;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `DICTIONARY_ERROR_INVALID_INDEX`

```
    if (index < 0 || index >= dictionary_group->count) {
        errnum = DICTIONARY_ERROR_INVALID_INDEX;
        return (dictionary_t)-1;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `DICTIONARY_ERROR_NODICT`

```
    if (dictionary_group->count == 0) {
        errnum = DICTIONARY_ERROR_NODICT;
        return (const ucs4_t *const *)-1;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `DICTIONARY_ERROR_VOID`

```

static dictionary_error errnum = DICTIONARY_ERROR_VOID;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `DICTIONARY_MAX_COUNT`

```

#define DICTIONARY_MAX_COUNT 128

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `default`

```
            break;
        default:
            perr(_("Unknown"));
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `define`

```

#define DICTIONARY_MAX_COUNT 128

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary`

```

#include "dictionary_group.h"

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_close`

```
    for (i = 0; i < dictionary_group->count; i++)
        dictionary_close(dictionary_group->dicts[i]);

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_errno`

```

dictionary_error dictionary_errno(void) { return errnum; }

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_error`

```

static dictionary_error errnum = DICTIONARY_ERROR_VOID;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_get_all_match_lengths`

```
        size_t retval;
        retval = dictionary_get_all_match_lengths(dictionary_group->dicts[i], word, match_length + rscnt);
        rscnt += ret...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group`

```

#include "dictionary_group.h"

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_close`

```

void dictionary_group_close(dictionary_group_t t_dictionary) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_count`

```

size_t dictionary_group_count(dictionary_group_t t_dictionary) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_desc`

```
};
typedef struct _dictionary_group dictionary_group_desc;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_get_all_match_lengths`

```

size_t dictionary_group_get_all_match_lengths(dictionary_group_t t_dictionary, const ucs4_t *word, size_t *match_length) {
    dictionary_group_desc ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_get_dictionary`

```

dictionary_t dictionary_group_get_dictionary(dictionary_group_t t_dictionary, size_t index) {
    dictionary_group_desc *dictionary_group = (dictiona...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_load`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_match_longest`

```

const ucs4_t *const *dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    d...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_open`

```

dictionary_group_t dictionary_group_open(void) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)malloc(sizeof(dictionary_grou...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_group_t`

```

dictionary_group_t dictionary_group_open(void) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)malloc(sizeof(dictionary_grou...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_match_longest`

```
        /* 依次查找每個辭典，取得最長匹配長度 */
        const ucs4_t *const *t_retval = dictionary_match_longest(dictionary_group->dicts[i], word, maxlen, &t_match_le...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_open`

```
        }
        dictionary = dictionary_open(new_filename, type);
        free(new_filename);
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_perror`

```

void dictionary_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dictionary_t`

```
    size_t count;
    dictionary_t dicts[DICTIONARY_MAX_COUNT];
};
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `dicts`

```
    size_t count;
    dictionary_t dicts[DICTIONARY_MAX_COUNT];
};
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `else`

```
        free(new_filename);
    } else {
        dictionary = dictionary_open(filename, type);
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `errnum`

```

static dictionary_error errnum = DICTIONARY_ERROR_VOID;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## F

### `FILE`

```

    FILE *fp = fopen(filename, "rb");
    if (!fp) {
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `fclose`

```
    }
    fclose(fp);

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `filename`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `fopen`

```

    FILE *fp = fopen(filename, "rb");
    if (!fp) {
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `free`

```

    free(dictionary_group);
}
```

[↑ Back to docs](dictionary_group_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## H

### `home_path`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## I

### `Invalid`

```
        case DICTIONARY_ERROR_INVALID_DICT:
            perror(_("Invalid dictionary file"));
            break;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `include`

```

#include "dictionary_group.h"

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `index`

```

dictionary_t dictionary_group_get_dictionary(dictionary_group_t t_dictionary, size_t index) {
    dictionary_group_desc *dictionary_group = (dictiona...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `int`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `loaded`

```
        case DICTIONARY_ERROR_NODICT:
            perr(_("No dictionary loaded"));
            break;
```

[↑ Back to docs](dictionary_group_c_docs.md)


## M

### `malloc`

```
dictionary_group_t dictionary_group_open(void) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)malloc(sizeof(dictionary_group...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `match_length`

```

const ucs4_t *const *dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    d...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `max_length`

```
    const ucs4_t *const *retval = NULL;
    size_t t_match_length, max_length = 0;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `maxlen`

```

const ucs4_t *const *dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    d...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## N

### `NULL`

```

    const ucs4_t *const *retval = NULL;
    size_t t_match_length, max_length = 0;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `new_filename`

```
    if (!fp) {
        char *new_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(new_filename, "...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## O

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `open`

```

dictionary_group_t dictionary_group_open(void) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)malloc(sizeof(dictionary_grou...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `opencc_dictionary_type`

```

int dictionary_group_load(dictionary_group_t t_dictionary, const char *filename, const char *home_path, opencc_dictionary_type type) {
    dictionary...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `perr`

```

void dictionary_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `perror`

```

void dictionary_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](dictionary_group_c_docs.md)


## Q

### `qsort`

```
        if (i > 0 && rscnt > 1) {
            qsort(match_length, rscnt, sizeof(match_length[0]), qsort_int_cmp);
            int j, k;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `qsort_int_cmp`

```
        if (i > 0 && rscnt > 1) {
            qsort(match_length, rscnt, sizeof(match_length[0]), qsort_int_cmp);
            int j, k;
```

[↑ Back to docs](dictionary_group_c_docs.md)


## R

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `return`

```

    return dictionary_group;
}
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `retval`

```

    const ucs4_t *const *retval = NULL;
    size_t t_match_length, max_length = 0;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `rscnt`

```

    size_t rscnt = 0;
    size_t i;
```

[↑ Back to docs](dictionary_group_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `size_t`

```
struct _dictionary_group {
    size_t count;
    dictionary_t dicts[DICTIONARY_MAX_COUNT];
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `sizeof`

```
dictionary_group_t dictionary_group_open(void) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)malloc(sizeof(dictionary_group...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `spec`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `sprintf`

```
        char *new_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(new_filename, "%s/%s", home_pa...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `static`

```

static dictionary_error errnum = DICTIONARY_ERROR_VOID;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `strlen`

```
    if (!fp) {
        char *new_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(new_filename, "...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `struct`

```

struct _dictionary_group {
    size_t count;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `switch`

```
    perr("\n");
    switch (errnum) {
        case DICTIONARY_ERROR_VOID:
```

[↑ Back to docs](dictionary_group_c_docs.md)


## T

### `t_dictionary`

```

void dictionary_group_close(dictionary_group_t t_dictionary) {
    dictionary_group_desc *dictionary_group = (dictionary_group_desc *)t_dictionary;
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `t_match_length`

```
    const ucs4_t *const *retval = NULL;
    size_t t_match_length, max_length = 0;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `t_retval`

```
        /* 依次查找每個辭典，取得最長匹配長度 */
        const ucs4_t *const *t_retval = dictionary_match_longest(dictionary_group->dicts[i], word, maxlen, &t_match_le...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `type`

```
};
typedef struct _dictionary_group dictionary_group_desc;

```

[↑ Back to docs](dictionary_group_c_docs.md)

### `typedef`

```
};
typedef struct _dictionary_group dictionary_group_desc;

```

[↑ Back to docs](dictionary_group_c_docs.md)


## U

### `Unknown`

```
        default:
            perr(_("Unknown"));
    }
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `ucs4_t`

```

const ucs4_t *const *dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    d...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `word`

```

const ucs4_t *const *dictionary_group_match_longest(dictionary_group_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    d...
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](dictionary_group_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](dictionary_group_c_docs.md)


## _

### `_dictionary_group`

```

struct _dictionary_group {
    size_t count;
```

[↑ Back to docs](dictionary_group_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
