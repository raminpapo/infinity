# Keywords Index: opencc.c

**Source:** `third_party/opencc/opencc.c`
**Total Keywords:** 159

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](opencc_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `break`

```
        case OPENCC_ERROR_VOID:
            break;
        case OPENCC_ERROR_DICTLOAD:
```

[↑ Back to docs](opencc_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `Configuration`

```
        case OPENCC_ERROR_CONFIG:
            config_perror(_("Configuration error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `Converter`

```
        case OPENCC_ERROR_CONVERTER:
            converter_perror(_("Converter error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `case`

```
    switch (errnum) {
        case OPENCC_ERROR_VOID:
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `char`

```

char *opencc_convert_utf8(opencc_t t_opencc, const char *inbuf, size_t length) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `config`

```
#include "opencc.h"
#include "config_reader.h"
#include "converter.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `config_close`

```

        config_close(config);
    }
```

[↑ Back to docs](opencc_c_docs.md)

### `config_file`

```

opencc_t opencc_open(const char *config_file, const char *home_path) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `config_get_dictionary_set`

```

        opencc->dictionary_set = config_get_dictionary_set(config);
        converter_assign_dictionary(opencc->converter, opencc->dictionary_set);
```

[↑ Back to docs](opencc_c_docs.md)

### `config_open`

```
    else {
        config_t config = config_open(config_file, home_path);

```

[↑ Back to docs](opencc_c_docs.md)

### `config_perror`

```
        case OPENCC_ERROR_CONFIG:
            config_perror(_("Configuration error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `config_reader`

```
#include "opencc.h"
#include "config_reader.h"
#include "converter.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `config_t`

```
    else {
        config_t config = config_open(config_file, home_path);

```

[↑ Back to docs](opencc_c_docs.md)

### `const`

```

char *opencc_convert_utf8(opencc_t t_opencc, const char *inbuf, size_t length) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `conversion_mode`

```
    opencc->converter = converter_open();
    converter_set_conversion_mode(opencc->converter, OPENCC_CONVERSION_FAST);

```

[↑ Back to docs](opencc_c_docs.md)

### `converter`

```
#include "config_reader.h"
#include "converter.h"
#include "dictionary_set.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `converter_assign_dictionary`

```
        opencc->dictionary_set = config_get_dictionary_set(config);
        converter_assign_dictionary(opencc->converter, opencc->dictionary_set);

```

[↑ Back to docs](opencc_c_docs.md)

### `converter_close`

```

    converter_close(opencc->converter);
    if (opencc->dictionary_set != NULL)
```

[↑ Back to docs](opencc_c_docs.md)

### `converter_convert`

```

    size_t retval = converter_convert(opencc->converter, inbuf, inbuf_left, outbuf, outbuf_left);

```

[↑ Back to docs](opencc_c_docs.md)

### `converter_open`

```
    opencc->dictionary_set = NULL;
    opencc->converter = converter_open();
    converter_set_conversion_mode(opencc->converter, OPENCC_CONVERSION_FA...
```

[↑ Back to docs](opencc_c_docs.md)

### `converter_perror`

```
        case OPENCC_ERROR_CONVERTER:
            converter_perror(_("Converter error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `converter_set_conversion_mode`

```
    opencc->converter = converter_open();
    converter_set_conversion_mode(opencc->converter, OPENCC_CONVERSION_FAST);

```

[↑ Back to docs](opencc_c_docs.md)

### `converter_t`

```
    dictionary_set_t dictionary_set;
    converter_t converter;
} opencc_desc;
```

[↑ Back to docs](opencc_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](opencc_c_docs.md)


## D

### `Dictionary`

```
        case OPENCC_ERROR_DICTLOAD:
            dictionary_perror(_("Dictionary loading error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `default`

```
            break;
        default:
            perr(_("Unknown"));
```

[↑ Back to docs](opencc_c_docs.md)

### `dictionary_perror`

```
        case OPENCC_ERROR_DICTLOAD:
            dictionary_perror(_("Dictionary loading error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `dictionary_set`

```
#include "converter.h"
#include "dictionary_set.h"
#include "encoding.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `dictionary_set_close`

```
    if (opencc->dictionary_set != NULL)
        dictionary_set_close(opencc->dictionary_set);
    free(opencc);
```

[↑ Back to docs](opencc_c_docs.md)

### `dictionary_set_t`

```
typedef struct {
    dictionary_set_t dictionary_set;
    converter_t converter;
```

[↑ Back to docs](opencc_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](opencc_c_docs.md)


## E

### `Encoding`

```
        case OPENCC_ERROR_ENCODIND:
            perr(_("Encoding error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `else`

```
        retval = 0;
    else {
        config_t config = config_open(config_file, home_path);
```

[↑ Back to docs](opencc_c_docs.md)

### `encoding`

```
#include "dictionary_set.h"
#include "encoding.h"
#include "utils.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `errnum`

```

static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;
```

[↑ Back to docs](opencc_c_docs.md)

### `error`

```

static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;
```

[↑ Back to docs](opencc_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)


## F

### `FALSE`

```
static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;

```

[↑ Back to docs](opencc_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `free`

```
        if (retval == (size_t)-1) {
            free(outbuf);
            free(winbuf);
```

[↑ Back to docs](opencc_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)


## H

### `home_path`

```

opencc_t opencc_open(const char *config_file, const char *home_path) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)


## I

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `inbuf`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `inbuf_left`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `include`

```

#include "opencc.h"
#include "config_reader.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `int`

```
static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;

```

[↑ Back to docs](opencc_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `length`

```

char *opencc_convert_utf8(opencc_t t_opencc, const char *inbuf, size_t length) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `lib_initialize`

```
static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;

```

[↑ Back to docs](opencc_c_docs.md)

### `lib_initialized`

```
static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;

```

[↑ Back to docs](opencc_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](opencc_c_docs.md)

### `loading`

```
        case OPENCC_ERROR_DICTLOAD:
            dictionary_perror(_("Dictionary loading error"));
            break;
```

[↑ Back to docs](opencc_c_docs.md)


## M

### `malloc`

```
    size_t outsize = outbuf_len;
    char *original_outbuf = (char *)malloc(sizeof(char) * (outbuf_len + 1));
    char *outbuf = original_outbuf;
```

[↑ Back to docs](opencc_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)


## N

### `NULL`

```

    opencc->dictionary_set = NULL;
    opencc->converter = converter_open();
```

[↑ Back to docs](opencc_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)


## O

### `OPENCC_CONVERSION_FAST`

```
    opencc->converter = converter_open();
    converter_set_conversion_mode(opencc->converter, OPENCC_CONVERSION_FAST);

```

[↑ Back to docs](opencc_c_docs.md)

### `OPENCC_ERROR_CONFIG`

```
        if (config == (config_t)-1) {
            errnum = OPENCC_ERROR_CONFIG;
            return (opencc_t)-1;
```

[↑ Back to docs](opencc_c_docs.md)

### `OPENCC_ERROR_CONVERTER`

```
    if (retval == (size_t)-1)
        errnum = OPENCC_ERROR_CONVERTER;

```

[↑ Back to docs](opencc_c_docs.md)

### `OPENCC_ERROR_DICTLOAD`

```
            break;
        case OPENCC_ERROR_DICTLOAD:
            dictionary_perror(_("Dictionary loading error"));
```

[↑ Back to docs](opencc_c_docs.md)

### `OPENCC_ERROR_ENCODIND`

```
        /* 輸入數據轉換失敗 */
        errnum = OPENCC_ERROR_ENCODIND;
        return (char *)-1;
```

[↑ Back to docs](opencc_c_docs.md)

### `OPENCC_ERROR_VOID`

```

static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;
```

[↑ Back to docs](opencc_c_docs.md)

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc`

```

#include "opencc.h"
#include "config_reader.h"
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_close`

```

int opencc_close(opencc_t t_opencc) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_conversion_mode`

```

void opencc_set_conversion_mode(opencc_t t_opencc, opencc_conversion_mode conversion_mode) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_convert`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_convert_utf8`

```

char *opencc_convert_utf8(opencc_t t_opencc, const char *inbuf, size_t length) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_desc`

```
    converter_t converter;
} opencc_desc;

```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_errno`

```

opencc_error opencc_errno(void) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_error`

```

static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_open`

```

opencc_t opencc_open(const char *config_file, const char *home_path) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_perror`

```

void opencc_perror(const char *spec) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_set_conversion_mode`

```

void opencc_set_conversion_mode(opencc_t t_opencc, opencc_conversion_mode conversion_mode) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `opencc_t`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `original_outbuf`

```
    size_t outsize = outbuf_len;
    char *original_outbuf = (char *)malloc(sizeof(char) * (outbuf_len + 1));
    char *outbuf = original_outbuf;
```

[↑ Back to docs](opencc_c_docs.md)

### `outbuf`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `outbuf_left`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `outbuf_len`

```
    /* 設置輸出UTF8文本緩衝區空間 */
    size_t outbuf_len = length;
    size_t outsize = outbuf_len;
```

[↑ Back to docs](opencc_c_docs.md)

### `outbuf_offset`

```
        while (ubuff_len > outsize) {
            size_t outbuf_offset = outbuf - original_outbuf;
            outsize += outbuf_len;
```

[↑ Back to docs](opencc_c_docs.md)

### `outsize`

```
    size_t outbuf_len = length;
    size_t outsize = outbuf_len;
    char *original_outbuf = (char *)malloc(sizeof(char) * (outbuf_len + 1));
```

[↑ Back to docs](opencc_c_docs.md)


## P

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `perr`

```

void opencc_perror(const char *spec) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `pinbuf`

```

    ucs4_t *pinbuf = winbuf;
    ucs4_t *poutbuf = woutbuf;
```

[↑ Back to docs](opencc_c_docs.md)

### `poutbuf`

```
    ucs4_t *pinbuf = winbuf;
    ucs4_t *poutbuf = woutbuf;
    size_t inbuf_left, outbuf_left;
```

[↑ Back to docs](opencc_c_docs.md)


## R

### `realloc`

```
            outbuf_len += outbuf_len;
            original_outbuf = (char *)realloc(original_outbuf, sizeof(char) * outbuf_len);
            outbuf = ...
```

[↑ Back to docs](opencc_c_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `return`

```

    return retval;
}
```

[↑ Back to docs](opencc_c_docs.md)

### `retval`

```

    size_t retval = converter_convert(opencc->converter, inbuf, inbuf_left, outbuf, outbuf_left);

```

[↑ Back to docs](opencc_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `size_t`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `sizeof`

```
    size_t outsize = outbuf_len;
    char *original_outbuf = (char *)malloc(sizeof(char) * (outbuf_len + 1));
    char *outbuf = original_outbuf;
```

[↑ Back to docs](opencc_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `spec`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](opencc_c_docs.md)

### `static`

```

static opencc_error errnum = OPENCC_ERROR_VOID;
static int lib_initialized = FALSE;
```

[↑ Back to docs](opencc_c_docs.md)

### `strlen`

```

    if (length == (size_t)-1 || length > strlen(inbuf))
        length = strlen(inbuf);
```

[↑ Back to docs](opencc_c_docs.md)

### `strncpy`

```

        strncpy(outbuf, ubuff, ubuff_len);
        free(ubuff);
```

[↑ Back to docs](opencc_c_docs.md)

### `struct`

```

typedef struct {
    dictionary_set_t dictionary_set;
```

[↑ Back to docs](opencc_c_docs.md)

### `switch`

```
    perr("\n");
    switch (errnum) {
        case OPENCC_ERROR_VOID:
```

[↑ Back to docs](opencc_c_docs.md)


## T

### `TRUE`

```

static void lib_initialize(void) { lib_initialized = TRUE; }

```

[↑ Back to docs](opencc_c_docs.md)

### `t_opencc`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `typedef`

```

typedef struct {
    dictionary_set_t dictionary_set;
```

[↑ Back to docs](opencc_c_docs.md)


## U

### `Unknown`

```
        default:
            perr(_("Unknown"));
    }
```

[↑ Back to docs](opencc_c_docs.md)

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `ubuff`

```

        char *ubuff = ucs4_to_utf8(woutbuf, (size_t)-1);

```

[↑ Back to docs](opencc_c_docs.md)

### `ubuff_len`

```

        size_t ubuff_len = strlen(ubuff);

```

[↑ Back to docs](opencc_c_docs.md)

### `ucs4_t`

```

size_t opencc_convert(opencc_t t_opencc, ucs4_t **inbuf, size_t *inbuf_left, ucs4_t **outbuf, size_t *outbuf_left) {
    if (!lib_initialized)
```

[↑ Back to docs](opencc_c_docs.md)

### `ucs4_to_utf8`

```

        char *ubuff = ucs4_to_utf8(woutbuf, (size_t)-1);

```

[↑ Back to docs](opencc_c_docs.md)

### `ucs4len`

```

    inbuf_left = ucs4len(winbuf);
    outbuf_left = wbufsize;
```

[↑ Back to docs](opencc_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `utf8_to_ucs4`

```
    /* 將輸入數據轉換爲ucs4_t字符串 */
    ucs4_t *winbuf = utf8_to_ucs4(inbuf, length);
    if (winbuf == (ucs4_t *)-1) {
```

[↑ Back to docs](opencc_c_docs.md)

### `utils`

```
#include "encoding.h"
#include "utils.h"

```

[↑ Back to docs](opencc_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](opencc_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](opencc_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](opencc_c_docs.md)

### `wbufsize`

```
    /* 設置轉換緩衝區空間 */
    size_t wbufsize = length + 64;
    ucs4_t *woutbuf = (ucs4_t *)malloc(sizeof(ucs4_t) * (wbufsize + 1));
```

[↑ Back to docs](opencc_c_docs.md)

### `while`

```

    while (inbuf_left > 0) {
        size_t retval = opencc_convert(t_opencc, &pinbuf, &inbuf_left, &poutbuf, &outbuf_left);
```

[↑ Back to docs](opencc_c_docs.md)

### `winbuf`

```
    /* 將輸入數據轉換爲ucs4_t字符串 */
    ucs4_t *winbuf = utf8_to_ucs4(inbuf, length);
    if (winbuf == (ucs4_t *)-1) {
```

[↑ Back to docs](opencc_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)

### `woutbuf`

```
    size_t wbufsize = length + 64;
    ucs4_t *woutbuf = (ucs4_t *)malloc(sizeof(ucs4_t) * (wbufsize + 1));

```

[↑ Back to docs](opencc_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](opencc_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](opencc_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](opencc_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](opencc_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
