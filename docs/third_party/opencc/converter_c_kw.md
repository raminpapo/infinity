# Keywords Index: converter.c

**Source:** `third_party/opencc/converter.c`
**Total Keywords:** 174

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](converter_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)

### `begin`

```
    size_t inbuf_left_start = *inbuf_left;
    size_t begin, end;

```

[↑ Back to docs](converter_c_docs.md)

### `bound`

```
    /* 歧義分割最短路徑分詞 */
    size_t i, start, bound;
    const ucs4_t *inbuf_start = *inbuf;
```

[↑ Back to docs](converter_c_docs.md)

### `break`

```
                        if (inbuf_left_start - *inbuf_left > 0)
                            break;
                        errnum = CONVERTER_ERROR_OU...
```

[↑ Back to docs](converter_c_docs.md)

### `buffer`

```
    int initialized;
    size_t buffer_size;
    size_t *match_length;
```

[↑ Back to docs](converter_c_docs.md)

### `buffer_size`

```
    int initialized;
    size_t buffer_size;
    size_t *match_length;
```

[↑ Back to docs](converter_c_docs.md)

### `buffer_size_need`

```
    spseg_buffer_desc *ossb = &(converter->spseg_buffer);
    size_t buffer_size_need = length + 1;
    if (ossb->initialized == FALSE || ossb->buffer...
```

[↑ Back to docs](converter_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `CONVERTER_ERROR_NODICT`

```
    if (converter->dictionary_set == NULL) {
        errnum = CONVERTER_ERROR_NODICT;
        return (size_t)-1;
```

[↑ Back to docs](converter_c_docs.md)

### `CONVERTER_ERROR_OUTBUF`

```
                if (ucs4len(result) > *outbuf_left) {
                    errnum = CONVERTER_ERROR_OUTBUF;
                    return (size_t)-1;
```

[↑ Back to docs](converter_c_docs.md)

### `CONVERTER_ERROR_VOID`

```
} converter_desc;
static converter_error errnum = CONVERTER_ERROR_VOID;

```

[↑ Back to docs](converter_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](converter_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](converter_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)

### `case`

```
    switch (errnum) {
        case CONVERTER_ERROR_VOID:
            break;
```

[↑ Back to docs](converter_c_docs.md)

### `char`

```

void converter_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](converter_c_docs.md)

### `cinbuf`

```
    size_t retval = (size_t)-1;
    size_t cinbuf_left, coutbuf_left;
    size_t coutbuf_delta = 0;
```

[↑ Back to docs](converter_c_docs.md)

### `cinbuf_left`

```
    size_t retval = (size_t)-1;
    size_t cinbuf_left, coutbuf_left;
    size_t coutbuf_delta = 0;
```

[↑ Back to docs](converter_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `const`

```
    if (length == 1) {
        const ucs4_t *const *match_rs = dictionary_group_match_longest(converter->current_dictionary_group, *inbuf, 1, NULL);

```

[↑ Back to docs](converter_c_docs.md)

### `conversion_mode`

```
    dictionary_group_t current_dictionary_group;
    opencc_conversion_mode conversion_mode;
} converter_desc;
```

[↑ Back to docs](converter_c_docs.md)

### `converter`

```

#include "converter.h"
#include "dictionary_set.h"
```

[↑ Back to docs](converter_c_docs.md)

### `converter_assign_dictionary`

```

void converter_assign_dictionary(converter_t t_converter, dictionary_set_t dictionary_set) {
    converter_desc *converter = (converter_desc *)t_conv...
```

[↑ Back to docs](converter_c_docs.md)

### `converter_close`

```

void converter_close(converter_t t_converter) {
    converter_desc *converter = (converter_desc *)t_converter;
```

[↑ Back to docs](converter_c_docs.md)

### `converter_convert`

```

size_t converter_convert(converter_t t_converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    converter_desc *con...
```

[↑ Back to docs](converter_c_docs.md)

### `converter_desc`

```
    opencc_conversion_mode conversion_mode;
} converter_desc;
static converter_error errnum = CONVERTER_ERROR_VOID;
```

[↑ Back to docs](converter_c_docs.md)

### `converter_errno`

```

converter_error converter_errno(void) { return errnum; }

```

[↑ Back to docs](converter_c_docs.md)

### `converter_error`

```
} converter_desc;
static converter_error errnum = CONVERTER_ERROR_VOID;

```

[↑ Back to docs](converter_c_docs.md)

### `converter_open`

```

converter_t converter_open(void) {
    converter_desc *converter = (converter_desc *)malloc(sizeof(converter_desc));
```

[↑ Back to docs](converter_c_docs.md)

### `converter_perror`

```

void converter_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](converter_c_docs.md)

### `converter_set_conversion_mode`

```

void converter_set_conversion_mode(converter_t t_converter, opencc_conversion_mode conversion_mode) {
    converter_desc *converter = (converter_desc...
```

[↑ Back to docs](converter_c_docs.md)

### `converter_t`

```

size_t converter_convert(converter_t t_converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    converter_desc *con...
```

[↑ Back to docs](converter_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](converter_c_docs.md)

### `coutbuf`

```
    size_t retval = (size_t)-1;
    size_t cinbuf_left, coutbuf_left;
    size_t coutbuf_delta = 0;
```

[↑ Back to docs](converter_c_docs.md)

### `coutbuf_delta`

```
    size_t cinbuf_left, coutbuf_left;
    size_t coutbuf_delta = 0;
    size_t i, cur;
```

[↑ Back to docs](converter_c_docs.md)

### `coutbuf_left`

```
    size_t retval = (size_t)-1;
    size_t cinbuf_left, coutbuf_left;
    size_t coutbuf_delta = 0;
```

[↑ Back to docs](converter_c_docs.md)

### `cur`

```
    dictionary_set_t dictionary_set;
    dictionary_group_t current_dictionary_group;
    opencc_conversion_mode conversion_mode;
```

[↑ Back to docs](converter_c_docs.md)

### `current_dictionary_group`

```
    dictionary_set_t dictionary_set;
    dictionary_group_t current_dictionary_group;
    opencc_conversion_mode conversion_mode;
```

[↑ Back to docs](converter_c_docs.md)


## D

### `DELIMITER`

```

#define DELIMITER ' '
#define SEGMENT_MAXIMUM_LENGTH 0
```

[↑ Back to docs](converter_c_docs.md)

### `debug_should_not_be_here`

```
        } else
            debug_should_not_be_here();
        /* 必須保證有一個字符空間 */
```

[↑ Back to docs](converter_c_docs.md)

### `default`

```
            break;
        default:
            perr(_("Unknown"));
```

[↑ Back to docs](converter_c_docs.md)

### `define`

```

#define DELIMITER ' '
#define SEGMENT_MAXIMUM_LENGTH 0
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary`

```
#include "converter.h"
#include "dictionary_set.h"
#include "encoding.h"
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_group_get_all_match_lengths`

```
        /* 獲取所有匹配長度 */
        size_t match_count = dictionary_group_get_all_match_lengths(converter->current_dictionary_group, (*inbuf) + i, ossb->ma...
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_group_match_longest`

```
    if (length == 1) {
        const ucs4_t *const *match_rs = dictionary_group_match_longest(converter->current_dictionary_group, *inbuf, 1, NULL);

```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_group_t`

```
    dictionary_set_t dictionary_set;
    dictionary_group_t current_dictionary_group;
    opencc_conversion_mode conversion_mode;
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_set`

```
#include "converter.h"
#include "dictionary_set.h"
#include "encoding.h"
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_set_count_group`

```

    if (dictionary_set_count_group(converter->dictionary_set) == 1) {
        /* 只有一個辭典，直接輸出 */
```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_set_get_group`

```

        converter->current_dictionary_group = dictionary_set_get_group(converter->dictionary_set, i);

```

[↑ Back to docs](converter_c_docs.md)

### `dictionary_set_t`

```
#endif
    dictionary_set_t dictionary_set;
    dictionary_group_t current_dictionary_group;
```

[↑ Back to docs](converter_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](converter_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `else`

```
                (*inbuf)++, (*inbuf_left)--;
            } else {
                const ucs4_t *result = match_rs[0];
```

[↑ Back to docs](converter_c_docs.md)

### `encoding`

```
#include "dictionary_set.h"
#include "encoding.h"
#include "utils.h"
```

[↑ Back to docs](converter_c_docs.md)

### `end`

```

#endif

```

[↑ Back to docs](converter_c_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](converter_c_docs.md)

### `enough`

```
        case CONVERTER_ERROR_OUTBUF:
            perr(_("Output buffer not enough for one segment"));
            break;
```

[↑ Back to docs](converter_c_docs.md)

### `errnum`

```
} converter_desc;
static converter_error errnum = CONVERTER_ERROR_VOID;

```

[↑ Back to docs](converter_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)


## F

### `FALSE`

```
    size_t buffer_size_need = length + 1;
    if (ossb->initialized == FALSE || ossb->buffer_size < buffer_size_need)
        sp_seg_set_buffer_size(&...
```

[↑ Back to docs](converter_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `free`

```
#if SEGMENT_METHOD == SEGMENT_SHORTEST_PATH
static void sp_seg_buffer_free(spseg_buffer_desc *ossb) {
    free(ossb->match_length);
```

[↑ Back to docs](converter_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)


## H

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)


## I

### `INFINITY_INT`

```
    for (i = 0; i <= length; i++)
        ossb->min_len[i] = INFINITY_INT;

```

[↑ Back to docs](converter_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `inbuf`

```

static size_t sp_seg(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left, size_t length) {
    /* 最短路...
```

[↑ Back to docs](converter_c_docs.md)

### `inbuf_left`

```

static size_t sp_seg(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left, size_t length) {
    /* 最短路...
```

[↑ Back to docs](converter_c_docs.md)

### `inbuf_left_start`

```

    size_t inbuf_left_start = *inbuf_left;
    size_t begin, end;
```

[↑ Back to docs](converter_c_docs.md)

### `inbuf_size`

```
    // 啓用辭典轉換鏈
    size_t inbuf_size = *inbuf_left;
    size_t outbuf_size = *outbuf_left;
```

[↑ Back to docs](converter_c_docs.md)

### `inbuf_start`

```
    size_t i, start, bound;
    const ucs4_t *inbuf_start = *inbuf;
    size_t inbuf_left_start = *inbuf_left;
```

[↑ Back to docs](converter_c_docs.md)

### `include`

```

#include "converter.h"
#include "dictionary_set.h"
```

[↑ Back to docs](converter_c_docs.md)

### `initialized`

```
typedef struct {
    int initialized;
    size_t buffer_size;
```

[↑ Back to docs](converter_c_docs.md)

### `int`

```
typedef struct {
    int initialized;
    size_t buffer_size;
```

[↑ Back to docs](converter_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `length`

```
    size_t buffer_size;
    size_t *match_length;
    size_t *min_len;
```

[↑ Back to docs](converter_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](converter_c_docs.md)

### `loaded`

```
        case CONVERTER_ERROR_NODICT:
            perr(_("No dictionary loaded"));
            break;
```

[↑ Back to docs](converter_c_docs.md)


## M

### `malloc`

```
    ossb->buffer_size = buffer_size;
    ossb->match_length = (size_t *)malloc((buffer_size + 1) * sizeof(size_t));
    ossb->min_len = (size_t *)mall...
```

[↑ Back to docs](converter_c_docs.md)

### `match_count`

```
        /* 獲取所有匹配長度 */
        size_t match_count = dictionary_group_get_all_match_lengths(converter->current_dictionary_group, (*inbuf) + i, ossb->ma...
```

[↑ Back to docs](converter_c_docs.md)

### `match_len`

```
    size_t buffer_size;
    size_t *match_length;
    size_t *min_len;
```

[↑ Back to docs](converter_c_docs.md)

### `match_length`

```
    size_t buffer_size;
    size_t *match_length;
    size_t *min_len;
```

[↑ Back to docs](converter_c_docs.md)

### `match_rs`

```
    if (length == 1) {
        const ucs4_t *const *match_rs = dictionary_group_match_longest(converter->current_dictionary_group, *inbuf, 1, NULL);

```

[↑ Back to docs](converter_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `memcpy`

```
        // 結果在緩衝區
        memcpy(*outbuf, tmpbuf, coutbuf_delta * sizeof(ucs4_t));
    }
```

[↑ Back to docs](converter_c_docs.md)

### `min_len`

```
    size_t *match_length;
    size_t *min_len;
    size_t *parent;
```

[↑ Back to docs](converter_c_docs.md)


## N

### `NULL`

```
    if (length == 1) {
        const ucs4_t *const *match_rs = dictionary_group_match_longest(converter->current_dictionary_group, *inbuf, 1, NULL);

```

[↑ Back to docs](converter_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)


## O

### `OPENCC_CONVERSION_FAST`

```
        size_t match_len = 1;
        if (converter->conversion_mode == OPENCC_CONVERSION_FAST) {
            if (match_rs == NULL) {
```

[↑ Back to docs](converter_c_docs.md)

### `OPENCC_CONVERSION_LIST_CANDIDATES`

```
            }
        } else if (converter->conversion_mode == OPENCC_CONVERSION_LIST_CANDIDATES) {
            if (match_rs == NULL) {
```

[↑ Back to docs](converter_c_docs.md)

### `OPENCC_CONVERSION_SEGMENT_ONLY`

```
            }
        } else if (converter->conversion_mode == OPENCC_CONVERSION_SEGMENT_ONLY) {
            if (match_rs == NULL) {
```

[↑ Back to docs](converter_c_docs.md)

### `OPENCC_SP_SEG_DEFAULT_BUFFER_SIZE`

```

#define OPENCC_SP_SEG_DEFAULT_BUFFER_SIZE 1024

```

[↑ Back to docs](converter_c_docs.md)

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](converter_c_docs.md)

### `Output`

```
        case CONVERTER_ERROR_OUTBUF:
            perr(_("Output buffer not enough for one segment"));
            break;
```

[↑ Back to docs](converter_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](converter_c_docs.md)

### `one`

```
        case CONVERTER_ERROR_OUTBUF:
            perr(_("Output buffer not enough for one segment"));
            break;
```

[↑ Back to docs](converter_c_docs.md)

### `opencc_conversion_mode`

```
    dictionary_group_t current_dictionary_group;
    opencc_conversion_mode conversion_mode;
} converter_desc;
```

[↑ Back to docs](converter_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)

### `orig_outbuf`

```
    ucs4_t *tmpbuf = (ucs4_t *)malloc(sizeof(ucs4_t) * outbuf_size);
    ucs4_t *orig_outbuf = *outbuf;
    ucs4_t *cinbuf, *coutbuf;
```

[↑ Back to docs](converter_c_docs.md)

### `ossb`

```
#if SEGMENT_METHOD == SEGMENT_SHORTEST_PATH
static void sp_seg_buffer_free(spseg_buffer_desc *ossb) {
    free(ossb->match_length);
```

[↑ Back to docs](converter_c_docs.md)

### `outbuf`

```

static size_t sp_seg(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left, size_t length) {
    /* 最短路...
```

[↑ Back to docs](converter_c_docs.md)

### `outbuf_left`

```

static size_t sp_seg(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left, size_t length) {
    /* 最短路...
```

[↑ Back to docs](converter_c_docs.md)

### `outbuf_size`

```
    size_t inbuf_size = *inbuf_left;
    size_t outbuf_size = *outbuf_left;
    size_t retval = (size_t)-1;
```

[↑ Back to docs](converter_c_docs.md)


## P

### `parent`

```
    size_t *min_len;
    size_t *parent;
    size_t *path;
```

[↑ Back to docs](converter_c_docs.md)

### `path`

```
    size_t *parent;
    size_t *path;
} spseg_buffer_desc;
```

[↑ Back to docs](converter_c_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `perr`

```

void converter_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](converter_c_docs.md)


## R

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `result`

```
            } else {
                const ucs4_t *result = match_rs[0];

```

[↑ Back to docs](converter_c_docs.md)

### `ret`

```
                    errnum = CONVERTER_ERROR_OUTBUF;
                    return (size_t)-1;
                }
```

[↑ Back to docs](converter_c_docs.md)

### `return`

```
                    errnum = CONVERTER_ERROR_OUTBUF;
                    return (size_t)-1;
                }
```

[↑ Back to docs](converter_c_docs.md)

### `retval`

```
    size_t outbuf_size = *outbuf_left;
    size_t retval = (size_t)-1;
    size_t cinbuf_left, coutbuf_left;
```

[↑ Back to docs](converter_c_docs.md)


## S

### `SEGMENT_MAXIMUM_LENGTH`

```
#define DELIMITER ' '
#define SEGMENT_MAXIMUM_LENGTH 0
#define SEGMENT_SHORTEST_PATH 1
```

[↑ Back to docs](converter_c_docs.md)

### `SEGMENT_METHOD`

```
#define SEGMENT_SHORTEST_PATH 1
#define SEGMENT_METHOD SEGMENT_SHORTEST_PATH

```

[↑ Back to docs](converter_c_docs.md)

### `SEGMENT_SHORTEST_PATH`

```
#define SEGMENT_MAXIMUM_LENGTH 0
#define SEGMENT_SHORTEST_PATH 1
#define SEGMENT_METHOD SEGMENT_SHORTEST_PATH
```

[↑ Back to docs](converter_c_docs.md)

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `segment`

```

static size_t segment(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    /* 歧義分割最短路徑分詞 */
```

[↑ Back to docs](converter_c_docs.md)

### `show_delimiter`

```
                    const ucs4_t *result = match_rs[i];
                    int show_delimiter = match_rs[i + 1] != NULL ? 1 : 0;

```

[↑ Back to docs](converter_c_docs.md)

### `size_t`

```
    int initialized;
    size_t buffer_size;
    size_t *match_length;
```

[↑ Back to docs](converter_c_docs.md)

### `sizeof`

```
    ossb->buffer_size = buffer_size;
    ossb->match_length = (size_t *)malloc((buffer_size + 1) * sizeof(size_t));
    ossb->min_len = (size_t *)mall...
```

[↑ Back to docs](converter_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `sp_seg`

```
#if SEGMENT_METHOD == SEGMENT_SHORTEST_PATH
static void sp_seg_buffer_free(spseg_buffer_desc *ossb) {
    free(ossb->match_length);
```

[↑ Back to docs](converter_c_docs.md)

### `sp_seg_buffer_free`

```
#if SEGMENT_METHOD == SEGMENT_SHORTEST_PATH
static void sp_seg_buffer_free(spseg_buffer_desc *ossb) {
    free(ossb->match_length);
```

[↑ Back to docs](converter_c_docs.md)

### `sp_seg_length`

```
    size_t inbuf_left_start = *inbuf_left;
    size_t sp_seg_length;

```

[↑ Back to docs](converter_c_docs.md)

### `sp_seg_set_buffer_size`

```

static void sp_seg_set_buffer_size(spseg_buffer_desc *ossb, size_t buffer_size) {
    if (ossb->initialized == TRUE)
```

[↑ Back to docs](converter_c_docs.md)

### `spec`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](converter_c_docs.md)

### `spseg_buffer`

```
    size_t *path;
} spseg_buffer_desc;

```

[↑ Back to docs](converter_c_docs.md)

### `spseg_buffer_desc`

```
    size_t *path;
} spseg_buffer_desc;

```

[↑ Back to docs](converter_c_docs.md)

### `start`

```

    size_t inbuf_left_start = *inbuf_left;
    size_t begin, end;
```

[↑ Back to docs](converter_c_docs.md)

### `static`

```
} converter_desc;
static converter_error errnum = CONVERTER_ERROR_VOID;

```

[↑ Back to docs](converter_c_docs.md)

### `struct`

```

typedef struct {
    int initialized;
```

[↑ Back to docs](converter_c_docs.md)

### `switch`

```
    perr("\n");
    switch (errnum) {
        case CONVERTER_ERROR_VOID:
```

[↑ Back to docs](converter_c_docs.md)


## T

### `TRUE`

```
static void sp_seg_set_buffer_size(spseg_buffer_desc *ossb, size_t buffer_size) {
    if (ossb->initialized == TRUE)
        sp_seg_buffer_free(ossb);
```

[↑ Back to docs](converter_c_docs.md)

### `t_converter`

```

size_t converter_convert(converter_t t_converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    converter_desc *con...
```

[↑ Back to docs](converter_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `tmpbuf`

```

    ucs4_t *tmpbuf = (ucs4_t *)malloc(sizeof(ucs4_t) * outbuf_size);
    ucs4_t *orig_outbuf = *outbuf;
```

[↑ Back to docs](converter_c_docs.md)

### `typedef`

```

typedef struct {
    int initialized;
```

[↑ Back to docs](converter_c_docs.md)


## U

### `Unknown`

```
        default:
            perr(_("Unknown"));
    }
```

[↑ Back to docs](converter_c_docs.md)

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `ucs4_t`

```

static size_t sp_seg(converter_desc *converter, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left, size_t length) {
    /* 最短路...
```

[↑ Back to docs](converter_c_docs.md)

### `ucs4len`

```
                /* 輸出緩衝區剩餘空間小於分詞長度 */
                if (ucs4len(result) > *outbuf_left) {
                    errnum = CONVERTER_ERROR_OUTBUF;
```

[↑ Back to docs](converter_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `utils`

```
#include "encoding.h"
#include "utils.h"

```

[↑ Back to docs](converter_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](converter_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](converter_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](converter_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](converter_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](converter_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](converter_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](converter_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
