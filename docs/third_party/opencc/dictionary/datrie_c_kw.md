# Keywords Index: datrie.c

**Source:** `third_party/opencc/dictionary/datrie.c`
**Total Keywords:** 154

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](datrie_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `base`

```
    size_t i, p;
    for (i = 0, p = 0; word[p] && (limit == 0 || p < limit) && datrie_dictionary->dat[i].base != DATRIE_UNUSED; p++) {
        int k ...
```

[↑ Back to docs](datrie_c_docs.md)

### `break`

```
            if (lexicon_index[j] == (uint32_t)-1)
                break;
        }
```

[↑ Back to docs](datrie_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `char`

```

    if (strncmp((const char *)datrie_dictionary->dic_memory, "OPENCCDATRIE", header_len) != 0) {
        return -1;
```

[↑ Back to docs](datrie_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `const`

```
struct _datrie_dictionary {
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
```

[↑ Back to docs](datrie_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `count`

```
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
    ucs4_t *lexicon;
```

[↑ Back to docs](datrie_c_docs.md)


## D

### `DATRIE_UNUSED`

```
    size_t i, p;
    for (i = 0, p = 0; word[p] && (limit == 0 || p < limit) && datrie_dictionary->dat[i].base != DATRIE_UNUSED; p++) {
        int k ...
```

[↑ Back to docs](datrie_c_docs.md)

### `DoubleArrayTrieItem`

```
struct _datrie_dictionary {
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
```

[↑ Back to docs](datrie_c_docs.md)

### `dat`

```

#include "datrie.h"
#include <fcntl.h>
```

[↑ Back to docs](datrie_c_docs.md)

### `dat_item_count`

```
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
    ucs4_t *lexicon;
```

[↑ Back to docs](datrie_c_docs.md)

### `datrie`

```

#include "datrie.h"
#include <fcntl.h>
```

[↑ Back to docs](datrie_c_docs.md)

### `datrie_dictionary`

```

struct _datrie_dictionary {
    const DoubleArrayTrieItem *dat;
```

[↑ Back to docs](datrie_c_docs.md)

### `datrie_dictionary_desc`

```
};
typedef struct _datrie_dictionary datrie_dictionary_desc;

```

[↑ Back to docs](datrie_c_docs.md)

### `datrie_match`

```

void datrie_match(const datrie_dictionary_desc *datrie_dictionary, const ucs4_t *word, size_t *match_pos, size_t *id, size_t limit) {
    size_t i, p...
```

[↑ Back to docs](datrie_c_docs.md)

### `debug_should_not_be_here`

```
#else
            debug_should_not_be_here();
#endif
```

[↑ Back to docs](datrie_c_docs.md)

### `define`

```
#include <sys/mman.h>
#define MMAP_ENABLED
#endif
```

[↑ Back to docs](datrie_c_docs.md)

### `dic_memory`

```
    ucs4_t ***lexicon_set;
    void *dic_memory;
    size_t dic_size;
```

[↑ Back to docs](datrie_c_docs.md)

### `dic_memory_type`

```
    size_t dic_size;
    memory_type dic_memory_type;
};
```

[↑ Back to docs](datrie_c_docs.md)

### `dic_size`

```
    void *dic_memory;
    size_t dic_size;
    memory_type dic_memory_type;
```

[↑ Back to docs](datrie_c_docs.md)

### `dictionary_datrie_close`

```
    if (load_dict(datrie_dictionary, fp) == -1) {
        dictionary_datrie_close((dictionary_t)datrie_dictionary);
        return (dictionary_t)-1;
```

[↑ Back to docs](datrie_c_docs.md)

### `dictionary_datrie_get_all_match_lengths`

```

size_t dictionary_datrie_get_all_match_lengths(dictionary_t t_dictionary, const ucs4_t *word, size_t *match_length) {
    datrie_dictionary_desc *dat...
```

[↑ Back to docs](datrie_c_docs.md)

### `dictionary_datrie_match_longest`

```

const ucs4_t *const *dictionary_datrie_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    datrie...
```

[↑ Back to docs](datrie_c_docs.md)

### `dictionary_datrie_open`

```

dictionary_t dictionary_datrie_open(const char *filename) {
    datrie_dictionary_desc *datrie_dictionary = (datrie_dictionary_desc *)malloc(sizeof(d...
```

[↑ Back to docs](datrie_c_docs.md)

### `dictionary_t`

```

dictionary_t dictionary_datrie_open(const char *filename) {
    datrie_dictionary_desc *datrie_dictionary = (datrie_dictionary_desc *)malloc(sizeof(d...
```

[↑ Back to docs](datrie_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](datrie_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `else`

```
/* Todo: Win32 mmap*/
#else
#include <sys/mman.h>
```

[↑ Back to docs](datrie_c_docs.md)

### `encode_char`

```

int encode_char(ucs4_t ch) { return (int)ch; }

```

[↑ Back to docs](datrie_c_docs.md)

### `endif`

```
#define MMAP_ENABLED
#endif

```

[↑ Back to docs](datrie_c_docs.md)

### `enum`

```

typedef enum { MEMORY_TYPE_MMAP, MEMORY_TYPE_ALLOCATE } memory_type;

```

[↑ Back to docs](datrie_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)


## F

### `FILE`

```

static int load_dict(datrie_dictionary_desc *datrie_dictionary, FILE *fp) {
    int fd = fileno(fp);
```

[↑ Back to docs](datrie_c_docs.md)

### `fclose`

```

    fclose(fp);

```

[↑ Back to docs](datrie_c_docs.md)

### `fcntl`

```
#include "datrie.h"
#include <fcntl.h>
#include <unistd.h>
```

[↑ Back to docs](datrie_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `filename`

```

dictionary_t dictionary_datrie_open(const char *filename) {
    datrie_dictionary_desc *datrie_dictionary = (datrie_dictionary_desc *)malloc(sizeof(d...
```

[↑ Back to docs](datrie_c_docs.md)

### `fileno`

```
static int load_dict(datrie_dictionary_desc *datrie_dictionary, FILE *fp) {
    int fd = fileno(fp);

```

[↑ Back to docs](datrie_c_docs.md)

### `fopen`

```

    FILE *fp = fopen(filename, "rb");

```

[↑ Back to docs](datrie_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `free`

```
        for (i = 0; i < datrie_dictionary->lexicon_count; i++) {
            free(datrie_dictionary->lexicon_set[i]);
        }
```

[↑ Back to docs](datrie_c_docs.md)

### `fseek`

```

    fseek(fp, 0, SEEK_END);
    datrie_dictionary->dic_size = ftell(fp);
```

[↑ Back to docs](datrie_c_docs.md)

### `ftell`

```
    fseek(fp, 0, SEEK_END);
    datrie_dictionary->dic_size = ftell(fp);

```

[↑ Back to docs](datrie_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)


## H

### `header_len`

```

    size_t header_len = strlen("OPENCCDATRIE");

```

[↑ Back to docs](datrie_c_docs.md)

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)


## I

### `ifdef`

```

#ifdef __WIN32
/* Todo: Win32 mmap*/
```

[↑ Back to docs](datrie_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `include`

```

#include "datrie.h"
#include <fcntl.h>
```

[↑ Back to docs](datrie_c_docs.md)

### `int`

```
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
    ucs4_t *lexicon;
```

[↑ Back to docs](datrie_c_docs.md)

### `item`

```
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
    ucs4_t *lexicon;
```

[↑ Back to docs](datrie_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `last`

```
    datrie_dictionary->lexicon_set = (ucs4_t ***)malloc(datrie_dictionary->lexicon_count * sizeof(ucs4_t **));
    size_t i, last = 0;
    for (i = 0;...
```

[↑ Back to docs](datrie_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon`

```
    uint32_t dat_item_count;
    ucs4_t *lexicon;
    uint32_t lexicon_count;
```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon_count`

```
    ucs4_t *lexicon;
    uint32_t lexicon_count;

```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon_index`

```
    /* 詞彙索引表 */
    uint32_t lexicon_index_length = *((uint32_t *)(datrie_dictionary->dic_memory + offset));
    offset += sizeof(uint32_t);
```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon_index_length`

```
    /* 詞彙索引表 */
    uint32_t lexicon_index_length = *((uint32_t *)(datrie_dictionary->dic_memory + offset));
    offset += sizeof(uint32_t);
```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon_length`

```
    /* 詞彙表 */
    uint32_t lexicon_length = *((uint32_t *)(datrie_dictionary->dic_memory + offset));
    offset += sizeof(uint32_t);
```

[↑ Back to docs](datrie_c_docs.md)

### `lexicon_set`

```

    ucs4_t ***lexicon_set;
    void *dic_memory;
```

[↑ Back to docs](datrie_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `limit`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](datrie_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](datrie_c_docs.md)

### `load_allocate`

```

static int load_allocate(datrie_dictionary_desc *datrie_dictionary, int fd) {
    datrie_dictionary->dic_memory_type = MEMORY_TYPE_ALLOCATE;
```

[↑ Back to docs](datrie_c_docs.md)

### `load_dict`

```

static int load_dict(datrie_dictionary_desc *datrie_dictionary, FILE *fp) {
    int fd = fileno(fp);
```

[↑ Back to docs](datrie_c_docs.md)

### `load_mmap`

```

static int load_mmap(datrie_dictionary_desc *datrie_dictionary, int fd) {
#ifdef MMAP_ENABLED
```

[↑ Back to docs](datrie_c_docs.md)

### `lseek`

```
    }
    lseek(fd, 0, SEEK_SET);
    if (read(fd, datrie_dictionary->dic_memory, datrie_dictionary->dic_size) == -1) {
```

[↑ Back to docs](datrie_c_docs.md)


## M

### `MAP_FAILED`

```
    datrie_dictionary->dic_memory = mmap(NULL, datrie_dictionary->dic_size, PROT_READ, MAP_PRIVATE, fd, 0);
    if (datrie_dictionary->dic_memory == M...
```

[↑ Back to docs](datrie_c_docs.md)

### `MAP_PRIVATE`

```
    datrie_dictionary->dic_memory_type = MEMORY_TYPE_MMAP;
    datrie_dictionary->dic_memory = mmap(NULL, datrie_dictionary->dic_size, PROT_READ, MAP_...
```

[↑ Back to docs](datrie_c_docs.md)

### `MEMORY_TYPE_ALLOCATE`

```

typedef enum { MEMORY_TYPE_MMAP, MEMORY_TYPE_ALLOCATE } memory_type;

```

[↑ Back to docs](datrie_c_docs.md)

### `MEMORY_TYPE_MMAP`

```

typedef enum { MEMORY_TYPE_MMAP, MEMORY_TYPE_ALLOCATE } memory_type;

```

[↑ Back to docs](datrie_c_docs.md)

### `MMAP_ENABLED`

```
#include <sys/mman.h>
#define MMAP_ENABLED
#endif
```

[↑ Back to docs](datrie_c_docs.md)

### `malloc`

```
    datrie_dictionary->dic_memory_type = MEMORY_TYPE_ALLOCATE;
    datrie_dictionary->dic_memory = malloc(datrie_dictionary->dic_size);
    if (datrie...
```

[↑ Back to docs](datrie_c_docs.md)

### `match_length`

```

const ucs4_t *const *dictionary_datrie_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    datrie...
```

[↑ Back to docs](datrie_c_docs.md)

### `match_pos`

```

void datrie_match(const datrie_dictionary_desc *datrie_dictionary, const ucs4_t *word, size_t *match_pos, size_t *id, size_t limit) {
    size_t i, p...
```

[↑ Back to docs](datrie_c_docs.md)

### `maxlen`

```

const ucs4_t *const *dictionary_datrie_match_longest(dictionary_t t_dictionary, const ucs4_t *word, size_t maxlen, size_t *match_length) {
    datrie...
```

[↑ Back to docs](datrie_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `memory_type`

```

typedef enum { MEMORY_TYPE_MMAP, MEMORY_TYPE_ALLOCATE } memory_type;

```

[↑ Back to docs](datrie_c_docs.md)

### `mman`

```
#else
#include <sys/mman.h>
#define MMAP_ENABLED
```

[↑ Back to docs](datrie_c_docs.md)

### `mmap`

```
#ifdef __WIN32
/* Todo: Win32 mmap*/
#else
```

[↑ Back to docs](datrie_c_docs.md)

### `munmap`

```
#ifdef MMAP_ENABLED
            return munmap(datrie_dictionary->dic_memory, datrie_dictionary->dic_size);
#else
```

[↑ Back to docs](datrie_c_docs.md)


## N

### `NULL`

```
    datrie_dictionary->dic_memory = malloc(datrie_dictionary->dic_size);
    if (datrie_dictionary->dic_memory == NULL) {
        /* 內存申請失敗 */
```

[↑ Back to docs](datrie_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)


## O

### `OPENCCDATRIE`

```

    size_t header_len = strlen("OPENCCDATRIE");

```

[↑ Back to docs](datrie_c_docs.md)

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `offset`

```

    size_t offset = 0;

```

[↑ Back to docs](datrie_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)


## P

### `PROT_READ`

```
    datrie_dictionary->dic_memory_type = MEMORY_TYPE_MMAP;
    datrie_dictionary->dic_memory = mmap(NULL, datrie_dictionary->dic_size, PROT_READ, MAP_...
```

[↑ Back to docs](datrie_c_docs.md)

### `parent`

```
        int j = datrie_dictionary->dat[i].base + k;
        if (j < 0 || j >= datrie_dictionary->dat_item_count || datrie_dictionary->dat[j].parent !=...
```

[↑ Back to docs](datrie_c_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `pos`

```

void datrie_match(const datrie_dictionary_desc *datrie_dictionary, const ucs4_t *word, size_t *match_pos, size_t *id, size_t limit) {
    size_t i, p...
```

[↑ Back to docs](datrie_c_docs.md)


## R

### `read`

```
    lseek(fd, 0, SEEK_SET);
    if (read(fd, datrie_dictionary->dic_memory, datrie_dictionary->dic_size) == -1) {
        /* 讀取失敗 */
```

[↑ Back to docs](datrie_c_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `return`

```
        /* 內存申請失敗 */
        return -1;
    }
```

[↑ Back to docs](datrie_c_docs.md)

### `rscnt`

```

    size_t rscnt = 0;

```

[↑ Back to docs](datrie_c_docs.md)


## S

### `SEEK_END`

```

    fseek(fp, 0, SEEK_END);
    datrie_dictionary->dic_size = ftell(fp);
```

[↑ Back to docs](datrie_c_docs.md)

### `SEEK_SET`

```
    }
    lseek(fd, 0, SEEK_SET);
    if (read(fd, datrie_dictionary->dic_memory, datrie_dictionary->dic_size) == -1) {
```

[↑ Back to docs](datrie_c_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `size_t`

```
    void *dic_memory;
    size_t dic_size;
    memory_type dic_memory_type;
```

[↑ Back to docs](datrie_c_docs.md)

### `sizeof`

```

    offset += header_len * sizeof(char);

```

[↑ Back to docs](datrie_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](datrie_c_docs.md)

### `static`

```

static int load_allocate(datrie_dictionary_desc *datrie_dictionary, int fd) {
    datrie_dictionary->dic_memory_type = MEMORY_TYPE_ALLOCATE;
```

[↑ Back to docs](datrie_c_docs.md)

### `strlen`

```

    size_t header_len = strlen("OPENCCDATRIE");

```

[↑ Back to docs](datrie_c_docs.md)

### `strncmp`

```

    if (strncmp((const char *)datrie_dictionary->dic_memory, "OPENCCDATRIE", header_len) != 0) {
        return -1;
```

[↑ Back to docs](datrie_c_docs.md)

### `struct`

```

struct _datrie_dictionary {
    const DoubleArrayTrieItem *dat;
```

[↑ Back to docs](datrie_c_docs.md)

### `sys`

```
#else
#include <sys/mman.h>
#define MMAP_ENABLED
```

[↑ Back to docs](datrie_c_docs.md)


## T

### `Todo`

```
#ifdef __WIN32
/* Todo: Win32 mmap*/
#else
```

[↑ Back to docs](datrie_c_docs.md)

### `t_dictionary`

```

int dictionary_datrie_close(dictionary_t t_dictionary) {
    datrie_dictionary_desc *datrie_dictionary = (datrie_dictionary_desc *)t_dictionary;
```

[↑ Back to docs](datrie_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `typedef`

```

typedef enum { MEMORY_TYPE_MMAP, MEMORY_TYPE_ALLOCATE } memory_type;

```

[↑ Back to docs](datrie_c_docs.md)


## U

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `ucs4_t`

```
    uint32_t dat_item_count;
    ucs4_t *lexicon;
    uint32_t lexicon_count;
```

[↑ Back to docs](datrie_c_docs.md)

### `uint32_t`

```
    const DoubleArrayTrieItem *dat;
    uint32_t dat_item_count;
    ucs4_t *lexicon;
```

[↑ Back to docs](datrie_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `unistd`

```
#include <fcntl.h>
#include <unistd.h>

```

[↑ Back to docs](datrie_c_docs.md)

### `unload_dict`

```

static int unload_dict(datrie_dictionary_desc *datrie_dictionary) {
    if (datrie_dictionary->dic_memory != NULL) {
```

[↑ Back to docs](datrie_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](datrie_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](datrie_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](datrie_c_docs.md)

### `Win32`

```
#ifdef __WIN32
/* Todo: Win32 mmap*/
#else
```

[↑ Back to docs](datrie_c_docs.md)

### `while`

```

    while (datrie_dictionary->dat[item].word == -1 && pos > 1)
        datrie_match(datrie_dictionary, word, &pos, &item, pos - 1);
```

[↑ Back to docs](datrie_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)

### `word`

```

void datrie_match(const datrie_dictionary_desc *datrie_dictionary, const ucs4_t *word, size_t *match_pos, size_t *id, size_t limit) {
    size_t i, p...
```

[↑ Back to docs](datrie_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datrie_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](datrie_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](datrie_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](datrie_c_docs.md)


## _

### `_datrie_dictionary`

```

struct _datrie_dictionary {
    const DoubleArrayTrieItem *dat;
```

[↑ Back to docs](datrie_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
