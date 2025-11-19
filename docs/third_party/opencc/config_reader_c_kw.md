# Keywords Index: config_reader.c

**Source:** `third_party/opencc/config_reader.c`
**Total Keywords:** 180

---


## A

### `ANY`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `Apache`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `access`

```
        case CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE:
            perror(_("Can not access configuration file"));
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `agreed`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `and`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `apache`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `applicable`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `assert`

```

    assert(*line == '=');

```

[↑ Back to docs](config_reader_c_docs.md)


## B

### `BASIS`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](config_reader_c_docs.md)

### `BUFFER_SIZE`

```

#define BUFFER_SIZE 8192
#define DICTIONARY_MAX_COUNT 1024
```

[↑ Back to docs](config_reader_c_docs.md)

### `BYVoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `break`

```
        case CONFIG_ERROR_VOID:
            break;
        case CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE:
```

[↑ Back to docs](config_reader_c_docs.md)

### `buff`

```
    size_t stamp;
} dictionary_buffer;

```

[↑ Back to docs](config_reader_c_docs.md)

### `byvoid`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## C

### `CONDITIONS`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_DICT_TYPE_OCD`

```
#define DICTIONARY_MAX_COUNT 1024
#define CONFIG_DICT_TYPE_OCD "OCD"
#define CONFIG_DICT_TYPE_TEXT "TEXT"
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_DICT_TYPE_TEXT`

```
#define CONFIG_DICT_TYPE_OCD "OCD"
#define CONFIG_DICT_TYPE_TEXT "TEXT"

```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE`

```
            free(pkg_filename);
            errnum = CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE;
            return -1;
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_ERROR_INVALID_DICT_TYPE`

```
    else {
        errnum = CONFIG_ERROR_INVALID_DICT_TYPE;
        return -1;
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_ERROR_NO_PROPERTY`

```

    errnum = CONFIG_ERROR_NO_PROPERTY;
    return -1;
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_ERROR_PARSE`

```
            fclose(fp);
            errnum = CONFIG_ERROR_PARSE;
            return -1;
```

[↑ Back to docs](config_reader_c_docs.md)

### `CONFIG_ERROR_VOID`

```

static config_error errnum = CONFIG_ERROR_VOID;

```

[↑ Back to docs](config_reader_c_docs.md)

### `Can`

```
        case CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE:
            perror(_("Can not access configuration file"));
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `Chinese`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `Comment`

```
        if (*trimed_buff == ';' || *trimed_buff == '#' || *trimed_buff == '\0') {
            /* Comment Line or empty line */
            continue;
```

[↑ Back to docs](config_reader_c_docs.md)

### `Configuration`

```
        case CONFIG_ERROR_PARSE:
            perr(_("Configuration file parse error"));
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `Convert`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `Copyright`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `case`

```
    switch (errnum) {
        case CONFIG_ERROR_VOID:
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `char`

```
    opencc_dictionary_type dict_type;
    char *file_name;
    size_t index;
```

[↑ Back to docs](config_reader_c_docs.md)

### `com`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `compliance`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `config`

```

#include "config_reader.h"
#include "dictionary_set.h"
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_close`

```
    if (parse(config, filename, home_path) == -1) {
        config_close((config_t)config);
        return (config_t)-1;
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_desc`

```

struct _config_desc {
    char *title;
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_errno`

```

config_error config_errno(void) { return errnum; }

```

[↑ Back to docs](config_reader_c_docs.md)

### `config_error`

```

static config_error errnum = CONFIG_ERROR_VOID;

```

[↑ Back to docs](config_reader_c_docs.md)

### `config_get_dictionary_set`

```

dictionary_set_t config_get_dictionary_set(config_t t_config) {
    config_desc *config = (config_desc *)t_config;
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_open`

```

config_t config_open(const char *filename, const char *home_path) {
    config_desc *config = (config_desc *)malloc(sizeof(config_desc));
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_perror`

```

void config_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_reader`

```

#include "config_reader.h"
#include "dictionary_set.h"
```

[↑ Back to docs](config_reader_c_docs.md)

### `config_t`

```

dictionary_set_t config_get_dictionary_set(config_t t_config) {
    config_desc *config = (config_desc *)t_config;
```

[↑ Back to docs](config_reader_c_docs.md)

### `configuration`

```
        case CONFIG_ERROR_CANNOT_ACCESS_CONFIG_FILE:
            perror(_("Can not access configuration file"));
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `const`

```

static int qsort_dictionary_buffer_cmp(const void *a, const void *b) {
    if (((dictionary_buffer *)a)->index < ((dictionary_buffer *)b)->index)
```

[↑ Back to docs](config_reader_c_docs.md)

### `continue`

```
            /* Comment Line or empty line */
            continue;
        }
```

[↑ Back to docs](config_reader_c_docs.md)

### `copy`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## D

### `DICTIONARY_MAX_COUNT`

```
#define BUFFER_SIZE 8192
#define DICTIONARY_MAX_COUNT 1024
#define CONFIG_DICT_TYPE_OCD "OCD"
```

[↑ Back to docs](config_reader_c_docs.md)

### `default`

```
            break;
        default:
            perr(_("Unknown"));
```

[↑ Back to docs](config_reader_c_docs.md)

### `define`

```

#define BUFFER_SIZE 8192
#define DICTIONARY_MAX_COUNT 1024
```

[↑ Back to docs](config_reader_c_docs.md)

### `description`

```
    char *title;
    char *description;
    dictionary_set_t dictionary_set;
```

[↑ Back to docs](config_reader_c_docs.md)

### `dict`

```
#include "config_reader.h"
#include "dictionary_set.h"

```

[↑ Back to docs](config_reader_c_docs.md)

### `dict_type`

```
typedef struct {
    opencc_dictionary_type dict_type;
    char *file_name;
```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary`

```
#include "config_reader.h"
#include "dictionary_set.h"

```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_buffer`

```
    size_t stamp;
} dictionary_buffer;

```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_group_load`

```
        }
        dictionary_group_load(group, config->dicts[i].file_name, config->home_dir, config->dicts[i].dict_type);
    }
```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_group_t`

```
    size_t i, last_index = 0;
    dictionary_group_t group = dictionary_set_new_group(config->dictionary_set);

```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_set`

```
#include "config_reader.h"
#include "dictionary_set.h"

```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_set_close`

```
    if (config->dictionary_set != NULL) {
        dictionary_set_close(config->dictionary_set);
    }
```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_set_new_group`

```
    size_t i, last_index = 0;
    dictionary_group_t group = dictionary_set_new_group(config->dictionary_set);

```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_set_open`

```

    config->dictionary_set = dictionary_set_open();
    load_dictionary(config);
```

[↑ Back to docs](config_reader_c_docs.md)

### `dictionary_set_t`

```
    char *description;
    dictionary_set_t dictionary_set;
    char *home_dir;
```

[↑ Back to docs](config_reader_c_docs.md)

### `dicts`

```
    char *home_dir;
    dictionary_buffer dicts[DICTIONARY_MAX_COUNT];
    size_t dicts_count;
```

[↑ Back to docs](config_reader_c_docs.md)

### `dicts_count`

```
    dictionary_buffer dicts[DICTIONARY_MAX_COUNT];
    size_t dicts_count;
    size_t stamp;
```

[↑ Back to docs](config_reader_c_docs.md)

### `dictstr`

```

static int parse_add_dict(config_desc *config, size_t index, const char *dictstr) {
    const char *pstr = dictstr;
```

[↑ Back to docs](config_reader_c_docs.md)

### `distributed`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](config_reader_c_docs.md)


## E

### `either`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `else`

```
        dict_type = OPENCC_DICTIONARY_TYPE_DATRIE;
    else if (strncmp(dictstr, CONFIG_DICT_TYPE_TEXT, sizeof(CONFIG_DICT_TYPE_OCD) - 1) == 0)
      ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `empty`

```
        if (*trimed_buff == ';' || *trimed_buff == '#' || *trimed_buff == '\0') {
            /* Comment Line or empty line */
            continue;
```

[↑ Back to docs](config_reader_c_docs.md)

### `errnum`

```

static config_error errnum = CONFIG_ERROR_VOID;

```

[↑ Back to docs](config_reader_c_docs.md)

### `error`

```

static config_error errnum = CONFIG_ERROR_VOID;

```

[↑ Back to docs](config_reader_c_docs.md)

### `except`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `express`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)


## F

### `FILE`

```
static int parse(config_desc *config, const char *filename, const char *home_path) {
    FILE *fp = fopen(filename, "rb");
    if (!fp) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `fclose`

```
            free(value);
            fclose(fp);
            errnum = CONFIG_ERROR_PARSE;
```

[↑ Back to docs](config_reader_c_docs.md)

### `fgets`

```

    while (fgets(buff, BUFFER_SIZE, fp) != NULL) {
        char *trimed_buff = parse_trim(buff);
```

[↑ Back to docs](config_reader_c_docs.md)

### `file`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `file_name`

```
    opencc_dictionary_type dict_type;
    char *file_name;
    size_t index;
```

[↑ Back to docs](config_reader_c_docs.md)

### `filename`

```

static int parse(config_desc *config, const char *filename, const char *home_path) {
    FILE *fp = fopen(filename, "rb");
```

[↑ Back to docs](config_reader_c_docs.md)

### `fopen`

```
static int parse(config_desc *config, const char *filename, const char *home_path) {
    FILE *fp = fopen(filename, "rb");
    if (!fp) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `for`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `free`

```
    } else if (strcmp(key, "title") == 0) {
        free(config->title);
        config->title = mstrcpy(value);
```

[↑ Back to docs](config_reader_c_docs.md)


## G

### `gmail`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `governing`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `group`

```
    size_t i, last_index = 0;
    dictionary_group_t group = dictionary_set_new_group(config->dictionary_set);

```

[↑ Back to docs](config_reader_c_docs.md)


## H

### `home_dir`

```
    dictionary_set_t dictionary_set;
    char *home_dir;
    dictionary_buffer dicts[DICTIONARY_MAX_COUNT];
```

[↑ Back to docs](config_reader_c_docs.md)

### `home_path`

```

static int parse(config_desc *config, const char *filename, const char *home_path) {
    FILE *fp = fopen(filename, "rb");
```

[↑ Back to docs](config_reader_c_docs.md)

### `http`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## I

### `Invalid`

```
        case CONFIG_ERROR_NO_PROPERTY:
            perr(_("Invalid property"));
            break;
```

[↑ Back to docs](config_reader_c_docs.md)

### `implied`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `include`

```

#include "config_reader.h"
#include "dictionary_set.h"
```

[↑ Back to docs](config_reader_c_docs.md)

### `index`

```
    char *file_name;
    size_t index;
    size_t stamp;
```

[↑ Back to docs](config_reader_c_docs.md)

### `int`

```

static int qsort_dictionary_buffer_cmp(const void *a, const void *b) {
    if (((dictionary_buffer *)a)->index < ((dictionary_buffer *)b)->index)
```

[↑ Back to docs](config_reader_c_docs.md)


## K

### `KIND`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `kcp`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `key`

```

static int parse_property(config_desc *config, const char *key, const char *value) {
    if (strncmp(key, "dict", 4) == 0) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `key_len`

```

    size_t key_len = line - line_begin;

```

[↑ Back to docs](config_reader_c_docs.md)


## L

### `LICENSE`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `License`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `Licensed`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `Line`

```
        if (*trimed_buff == ';' || *trimed_buff == '#' || *trimed_buff == '\0') {
            /* Comment Line or empty line */
            continue;
```

[↑ Back to docs](config_reader_c_docs.md)

### `language`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `last_index`

```

    size_t i, last_index = 0;
    dictionary_group_t group = dictionary_set_new_group(config->dictionary_set);
```

[↑ Back to docs](config_reader_c_docs.md)

### `law`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `licenses`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `limitations`

```
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

[↑ Back to docs](config_reader_c_docs.md)

### `line`

```

static int parse_line(const char *line, char **key, char **value) {
    const char *line_begin = line;
```

[↑ Back to docs](config_reader_c_docs.md)

### `line_begin`

```
static int parse_line(const char *line, char **key, char **value) {
    const char *line_begin = line;

```

[↑ Back to docs](config_reader_c_docs.md)

### `load_dictionary`

```

static int load_dictionary(config_desc *config) {
    if (config->dicts_count == 0)
```

[↑ Back to docs](config_reader_c_docs.md)


## M

### `malloc`

```
    if (!fp) {
        char *pkg_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(pkg_filename, "...
```

[↑ Back to docs](config_reader_c_docs.md)

### `may`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `mstrcpy`

```
    config->dicts[i].dict_type = dict_type;
    config->dicts[i].file_name = mstrcpy(pstr);
    config->dicts[i].index = index;
```

[↑ Back to docs](config_reader_c_docs.md)

### `mstrncpy`

```

    *key = mstrncpy(line_begin, key_len);

```

[↑ Back to docs](config_reader_c_docs.md)


## N

### `NULL`

```

    while (fgets(buff, BUFFER_SIZE, fp) != NULL) {
        char *trimed_buff = parse_trim(buff);
```

[↑ Back to docs](config_reader_c_docs.md)

### `not`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)


## O

### `OCD`

```
#define DICTIONARY_MAX_COUNT 1024
#define CONFIG_DICT_TYPE_OCD "OCD"
#define CONFIG_DICT_TYPE_TEXT "TEXT"
```

[↑ Back to docs](config_reader_c_docs.md)

### `OPENCC_DICTIONARY_TYPE_DATRIE`

```
    if (strncmp(dictstr, CONFIG_DICT_TYPE_OCD, sizeof(CONFIG_DICT_TYPE_OCD) - 1) == 0)
        dict_type = OPENCC_DICTIONARY_TYPE_DATRIE;
    else if ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `OPENCC_DICTIONARY_TYPE_TEXT`

```
    else if (strncmp(dictstr, CONFIG_DICT_TYPE_TEXT, sizeof(CONFIG_DICT_TYPE_OCD) - 1) == 0)
        dict_type = OPENCC_DICTIONARY_TYPE_TEXT;
    else...
```

[↑ Back to docs](config_reader_c_docs.md)

### `Open`

```
/*
 * Open Chinese Convert
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `obtain`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `opencc_dictionary_type`

```
typedef struct {
    opencc_dictionary_type dict_type;
    char *file_name;
```

[↑ Back to docs](config_reader_c_docs.md)

### `org`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## P

### `parse`

```

static int parse_add_dict(config_desc *config, size_t index, const char *dictstr) {
    const char *pstr = dictstr;
```

[↑ Back to docs](config_reader_c_docs.md)

### `parse_add_dict`

```

static int parse_add_dict(config_desc *config, size_t index, const char *dictstr) {
    const char *pstr = dictstr;
```

[↑ Back to docs](config_reader_c_docs.md)

### `parse_line`

```

static int parse_line(const char *line, char **key, char **value) {
    const char *line_begin = line;
```

[↑ Back to docs](config_reader_c_docs.md)

### `parse_property`

```

static int parse_property(config_desc *config, const char *key, const char *value) {
    if (strncmp(key, "dict", 4) == 0) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `parse_trim`

```

static char *parse_trim(char *str) {
    for (; *str != '\0' && (*str == ' ' || *str == '\t'); str++)
```

[↑ Back to docs](config_reader_c_docs.md)

### `permissions`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `perr`

```

void config_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](config_reader_c_docs.md)

### `perror`

```

void config_perror(const char *spec) {
    perr(spec);
```

[↑ Back to docs](config_reader_c_docs.md)

### `pkg_filename`

```
    if (!fp) {
        char *pkg_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(pkg_filename, "...
```

[↑ Back to docs](config_reader_c_docs.md)

### `printf`

```
        char *pkg_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(pkg_filename, "%s/%s", home_pa...
```

[↑ Back to docs](config_reader_c_docs.md)

### `property`

```

static int parse_property(config_desc *config, const char *key, const char *value) {
    if (strncmp(key, "dict", 4) == 0) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `prs`

```
        ;
    register char *prs = str;
    for (; *prs != '\0' && *prs != '\n' && *prs != '\r'; prs++)
```

[↑ Back to docs](config_reader_c_docs.md)

### `pstr`

```
static int parse_add_dict(config_desc *config, size_t index, const char *dictstr) {
    const char *pstr = dictstr;

```

[↑ Back to docs](config_reader_c_docs.md)


## Q

### `qsort`

```

static int qsort_dictionary_buffer_cmp(const void *a, const void *b) {
    if (((dictionary_buffer *)a)->index < ((dictionary_buffer *)b)->index)
```

[↑ Back to docs](config_reader_c_docs.md)

### `qsort_dictionary_buffer_cmp`

```

static int qsort_dictionary_buffer_cmp(const void *a, const void *b) {
    if (((dictionary_buffer *)a)->index < ((dictionary_buffer *)b)->index)
```

[↑ Back to docs](config_reader_c_docs.md)


## R

### `register`

```
        ;
    register char *prs = str;
    for (; *prs != '\0' && *prs != '\n' && *prs != '\r'; prs++)
```

[↑ Back to docs](config_reader_c_docs.md)

### `required`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `return`

```
    if (((dictionary_buffer *)a)->index < ((dictionary_buffer *)b)->index)
        return -1;
    if (((dictionary_buffer *)a)->index > ((dictionary_b...
```

[↑ Back to docs](config_reader_c_docs.md)


## S

### `See`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `size_t`

```
    char *file_name;
    size_t index;
    size_t stamp;
```

[↑ Back to docs](config_reader_c_docs.md)

### `sizeof`

```

    qsort(config->dicts, config->dicts_count, sizeof(config->dicts[0]), qsort_dictionary_buffer_cmp);

```

[↑ Back to docs](config_reader_c_docs.md)

### `software`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `spec`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `specific`

```
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * ...
```

[↑ Back to docs](config_reader_c_docs.md)

### `sprintf`

```
        char *pkg_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(pkg_filename, "%s/%s", home_pa...
```

[↑ Back to docs](config_reader_c_docs.md)

### `sscanf`

```
        int index = 0;
        sscanf(key + 4, "%d", &index);
        return parse_add_dict(config, index, value);
```

[↑ Back to docs](config_reader_c_docs.md)

### `stamp`

```
    size_t index;
    size_t stamp;
} dictionary_buffer;
```

[↑ Back to docs](config_reader_c_docs.md)

### `static`

```

static config_error errnum = CONFIG_ERROR_VOID;

```

[↑ Back to docs](config_reader_c_docs.md)

### `stdio`

```

#include <stdio.h>

```

[↑ Back to docs](config_reader_c_docs.md)

### `str`

```
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT...
```

[↑ Back to docs](config_reader_c_docs.md)

### `strcmp`

```
        return parse_add_dict(config, index, value);
    } else if (strcmp(key, "title") == 0) {
        free(config->title);
```

[↑ Back to docs](config_reader_c_docs.md)

### `strlen`

```
    if (!fp) {
        char *pkg_filename = (char *)malloc(sizeof(char) * (strlen(filename) + strlen(home_path) + 2));
        sprintf(pkg_filename, "...
```

[↑ Back to docs](config_reader_c_docs.md)

### `strncmp`

```

    if (strncmp(dictstr, CONFIG_DICT_TYPE_OCD, sizeof(CONFIG_DICT_TYPE_OCD) - 1) == 0)
        dict_type = OPENCC_DICTIONARY_TYPE_DATRIE;
```

[↑ Back to docs](config_reader_c_docs.md)

### `struct`

```

typedef struct {
    opencc_dictionary_type dict_type;
```

[↑ Back to docs](config_reader_c_docs.md)

### `switch`

```
    perr("\n");
    switch (errnum) {
        case CONFIG_ERROR_VOID:
```

[↑ Back to docs](config_reader_c_docs.md)


## T

### `TEXT`

```
#define CONFIG_DICT_TYPE_OCD "OCD"
#define CONFIG_DICT_TYPE_TEXT "TEXT"

```

[↑ Back to docs](config_reader_c_docs.md)

### `t_config`

```

dictionary_set_t config_get_dictionary_set(config_t t_config) {
    config_desc *config = (config_desc *)t_config;
```

[↑ Back to docs](config_reader_c_docs.md)

### `the`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `this`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `title`

```
struct _config_desc {
    char *title;
    char *description;
```

[↑ Back to docs](config_reader_c_docs.md)

### `trimed_buff`

```
    while (fgets(buff, BUFFER_SIZE, fp) != NULL) {
        char *trimed_buff = parse_trim(buff);
        if (*trimed_buff == ';' || *trimed_buff == '#...
```

[↑ Back to docs](config_reader_c_docs.md)

### `type`

```

typedef struct {
    opencc_dictionary_type dict_type;
```

[↑ Back to docs](config_reader_c_docs.md)

### `typedef`

```

typedef struct {
    opencc_dictionary_type dict_type;
```

[↑ Back to docs](config_reader_c_docs.md)


## U

### `Unknown`

```
        default:
            perr(_("Unknown"));
    }
```

[↑ Back to docs](config_reader_c_docs.md)

### `Unless`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `under`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `use`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)


## V

### `Version`

```
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
```

[↑ Back to docs](config_reader_c_docs.md)

### `value`

```

static int parse_property(config_desc *config, const char *key, const char *value) {
    if (strncmp(key, "dict", 4) == 0) {
```

[↑ Back to docs](config_reader_c_docs.md)

### `void`

```
 *
 * Copyright 2010 BYVoid <byvoid.kcp@gmail.com>
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## W

### `WARRANTIES`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `WITHOUT`

```
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * Se...
```

[↑ Back to docs](config_reader_c_docs.md)

### `while`

```

    while (*pstr != '\0' && *pstr != ' ')
        pstr++;
```

[↑ Back to docs](config_reader_c_docs.md)

### `with`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)

### `writing`

```
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](config_reader_c_docs.md)

### `www`

```
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
```

[↑ Back to docs](config_reader_c_docs.md)


## Y

### `You`

```
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
```

[↑ Back to docs](config_reader_c_docs.md)

### `you`

```
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obta...
```

[↑ Back to docs](config_reader_c_docs.md)


## _

### `_config_desc`

```

struct _config_desc {
    char *title;
```

[↑ Back to docs](config_reader_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
