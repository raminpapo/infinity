# Keywords Index: options.h

**Source:** `third_party/curl/include/curl/options.h`
**Total Keywords:** 137

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](options_h_docs.md)

### `alias`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `another`

```
/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
#define CURLOT_FLAG_ALIAS (1<<0)
```

[↑ Back to docs](options_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](options_h_docs.md)

### `bitmask`

```
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of v...
```

[↑ Back to docs](options_h_docs.md)

### `bits`

```

/* Flag bits */

```

[↑ Back to docs](options_h_docs.md)

### `blob`

```
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (struct curl_blob *) */
  CURLOT_FUNCTION /* function po...
```

[↑ Back to docs](options_h_docs.md)

### `buffer`

```
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_...
```

[↑ Back to docs](options_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `CURLINC_OPTIONS_H`

```
#ifndef CURLINC_OPTIONS_H
#define CURLINC_OPTIONS_H
```

[↑ Back to docs](options_h_docs.md)

### `CURLOPTTYPE_`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_BLOB`

```
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (struct curl_blob *) */
  CURLOT_FUNCTION /* function po...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_CBPTR`

```
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (s...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_FLAG_ALIAS`

```
   we prefer another name */
#define CURLOT_FLAG_ALIAS (1<<0)

```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_FUNCTION`

```
  CURLOT_BLOB,    /* blob (struct curl_blob *) */
  CURLOT_FUNCTION /* function pointer */
} curl_easytype;
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_LONG`

```
typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_OBJECT`

```
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminate...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_OFF_T`

```
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) *...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_SLIST`

```
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         ...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_STRING`

```
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_...
```

[↑ Back to docs](options_h_docs.md)

### `CURLOT_VALUES`

```
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of v...
```

[↑ Back to docs](options_h_docs.md)

### `CURL_EXTERN`

```

CURL_EXTERN const struct curl_easyoption *
curl_easy_option_by_name(const char *name);
```

[↑ Back to docs](options_h_docs.md)

### `CURLoption`

```
  const char *name;
  CURLoption id;
  curl_easytype type;
```

[↑ Back to docs](options_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](options_h_docs.md)

### `callback`

```
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (s...
```

[↑ Back to docs](options_h_docs.md)

### `can`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `char`

```
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_...
```

[↑ Back to docs](options_h_docs.md)

### `const`

```
struct curl_easyoption {
  const char *name;
  CURLoption id;
```

[↑ Back to docs](options_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](options_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)

### `curl_blob`

```
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (struct curl_blob *) */
  CURLOT_FUNCTION /* function po...
```

[↑ Back to docs](options_h_docs.md)

### `curl_easy_option_by_id`

```
CURL_EXTERN const struct curl_easyoption *
curl_easy_option_by_id(CURLoption id);

```

[↑ Back to docs](options_h_docs.md)

### `curl_easy_option_by_name`

```
CURL_EXTERN const struct curl_easyoption *
curl_easy_option_by_name(const char *name);

```

[↑ Back to docs](options_h_docs.md)

### `curl_easy_option_next`

```
CURL_EXTERN const struct curl_easyoption *
curl_easy_option_next(const struct curl_easyoption *prev);

```

[↑ Back to docs](options_h_docs.md)

### `curl_easy_setopt`

```
/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
struct curl_easyopt...
```

[↑ Back to docs](options_h_docs.md)

### `curl_easyoption`

```
   to use for curl_easy_setopt() for the given id */
struct curl_easyoption {
  const char *name;
```

[↑ Back to docs](options_h_docs.md)

### `curl_easytype`

```
  CURLOT_FUNCTION /* function pointer */
} curl_easytype;

```

[↑ Back to docs](options_h_docs.md)

### `curl_off_t`

```
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) *...
```

[↑ Back to docs](options_h_docs.md)

### `curl_slist`

```
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         ...
```

[↑ Back to docs](options_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](options_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](options_h_docs.md)

### `define`

```
#ifndef CURLINC_OPTIONS_H
#define CURLINC_OPTIONS_H
/***************************************************************************
```

[↑ Back to docs](options_h_docs.md)

### `defined`

```
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of v...
```

[↑ Back to docs](options_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](options_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](options_h_docs.md)

### `end`

```
extern "C" {
#endif

```

[↑ Back to docs](options_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](options_h_docs.md)

### `enum`

```

typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
```

[↑ Back to docs](options_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](options_h_docs.md)

### `extern`

```
#ifdef  __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](options_h_docs.md)


## F

### `Flag`

```

/* Flag bits */

```

[↑ Back to docs](options_h_docs.md)

### `figure`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `flags`

```
  curl_easytype type;
  unsigned int flags;
};
```

[↑ Back to docs](options_h_docs.md)

### `for`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `function`

```
  CURLOT_BLOB,    /* blob (struct curl_blob *) */
  CURLOT_FUNCTION /* function pointer */
} curl_easytype;
```

[↑ Back to docs](options_h_docs.md)

### `functional`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](options_h_docs.md)


## G

### `given`

```
/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
struct curl_easyopt...
```

[↑ Back to docs](options_h_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](options_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](options_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](options_h_docs.md)

### `ifdef`

```

#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](options_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_OPTIONS_H
#define CURLINC_OPTIONS_H
```

[↑ Back to docs](options_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](options_h_docs.md)

### `int`

```
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminate...
```

[↑ Back to docs](options_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](options_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](options_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `long`

```
typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
```

[↑ Back to docs](options_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `means`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)


## N

### `name`

```
/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
#define CURLOT_FLAG_ALIAS (1<<0)
```

[↑ Back to docs](options_h_docs.md)

### `null`

```
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_...
```

[↑ Back to docs](options_h_docs.md)


## O

### `old`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `out`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](options_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `passed`

```
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         (void * passed as-is to a callback) */
  CURLOT_BLOB,    /* blob (s...
```

[↑ Back to docs](options_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](options_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](options_h_docs.md)

### `pointer`

```
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminate...
```

[↑ Back to docs](options_h_docs.md)

### `prefer`

```
/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
#define CURLOT_FLAG_ALIAS (1<<0)
```

[↑ Back to docs](options_h_docs.md)

### `prev`

```
CURL_EXTERN const struct curl_easyoption *
curl_easy_option_next(const struct curl_easyoption *prev);

```

[↑ Back to docs](options_h_docs.md)

### `programs`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `provided`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)


## R

### `range`

```
typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
```

[↑ Back to docs](options_h_docs.md)

### `ranges`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `remain`

```

/* "alias" means it is provided for old programs to remain functional,
   we prefer another name */
```

[↑ Back to docs](options_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](options_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](options_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](options_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `set`

```
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
  CURLOT_OFF_T,   /* curl_off_t (a range of v...
```

[↑ Back to docs](options_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `size`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `still`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `struct`

```
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_slist *) */
  CURLOT_CBPTR,   /*         ...
```

[↑ Back to docs](options_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `terminated`

```
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminated buffer) */
  CURLOT_SLIST,   /*         (struct curl_...
```

[↑ Back to docs](options_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)

### `type`

```

typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
```

[↑ Back to docs](options_h_docs.md)

### `typedef`

```

typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
```

[↑ Back to docs](options_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](options_h_docs.md)

### `unsigned`

```
  curl_easytype type;
  unsigned int flags;
};
```

[↑ Back to docs](options_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `used`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)


## V

### `values`

```
typedef enum {
  CURLOT_LONG,    /* long (a range of values) */
  CURLOT_VALUES,  /*      (a defined set or bitmask) */
```

[↑ Back to docs](options_h_docs.md)

### `void`

```
  CURLOT_OFF_T,   /* curl_off_t (a range of values) */
  CURLOT_OBJECT,  /* pointer (void *) */
  CURLOT_STRING,  /*         (char * to null-terminate...
```

[↑ Back to docs](options_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](options_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](options_h_docs.md)

### `what`

```

/* The CURLOPTTYPE_* id ranges can still be used to figure out what type/size
   to use for curl_easy_setopt() for the given id */
```

[↑ Back to docs](options_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](options_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](options_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](options_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](options_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
