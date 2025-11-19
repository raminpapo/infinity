# Keywords Index: ftplistparser.h

**Source:** `third_party/curl/lib/ftplistparser.h`
**Total Keywords:** 155

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `about`

```

/* struct keeping information about wildcard download process */
struct WildcardData {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `addresses`

```
  CURLWC_INIT = 1,
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `buffer`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_CLEAN`

```
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_CLEAR`

```
typedef enum {
  CURLWC_CLEAR = 0,
  CURLWC_INIT = 1,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_DONE`

```
  CURLWC_ERROR, /* error cases */
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
                   will end */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_DOWNLOADING`

```
                      downloading */
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_ERROR`

```
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_INIT`

```
  CURLWC_CLEAR = 0,
  CURLWC_INIT = 1,
  CURLWC_MATCHING, /* library is trying to get list of addresses for
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_MATCHING`

```
  CURLWC_INIT = 1,
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLWC_SKIP`

```
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `CURLcode`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_fileinfo`

```
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP ...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_ftp_parselist`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_ftp_parselist_data_alloc`

```

struct ftp_parselist_data *Curl_ftp_parselist_data_alloc(void);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_ftp_parselist_data_free`

```

void Curl_ftp_parselist_data_free(struct ftp_parselist_data **pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_ftp_parselist_geterror`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_llist`

```
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP ...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_wildcard_dtor`

```
CURLcode Curl_wildcard_init(struct WildcardData *wc);
void Curl_wildcard_dtor(struct WildcardData **wcp);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Curl_wildcard_init`

```

CURLcode Curl_wildcard_init(struct WildcardData *wc);
void Curl_wildcard_dtor(struct WildcardData **wcp);
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `callback`

```

/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `cases`

```
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `char`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `concrete`

```
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `connptr`

```
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](ftplistparser_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `data`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `deallocate`

```
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_FTPLISTPARSER_H
#define HEADER_CURL_FTPLISTPARSER_H
/***************************************************************************
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `defined`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `directory`

```
struct WildcardData {
  char *path; /* path to the directory, where we trying wildcard-match */
  char *pattern; /* wildcard pattern */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `disabled`

```
#else
/* FTP is disabled */
#define Curl_wildcard_dtor(x)
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `download`

```
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
  CURLWC_DOWNLOADING,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `downloading`

```
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
  CURLWC_DOWNLOADING,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `dtor`

```

typedef void (*wildcard_dtor)(void *ptr);

```

[↑ Back to docs](ftplistparser_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `else`

```

#else
/* FTP is disabled */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `end`

```
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
                   will end */
} wildcard_states;
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `endif`

```
#define Curl_wildcard_dtor(x)
#endif /* CURL_DISABLE_FTP */
#endif /* HEADER_CURL_FTPLISTPARSER_H */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `enum`

```
/* list of wildcard process states */
typedef enum {
  CURLWC_CLEAR = 0,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `error`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)


## F

### `FTP`

```
#ifndef HEADER_CURL_FTPLISTPARSER_H
#define HEADER_CURL_FTPLISTPARSER_H
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `filelist`

```
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP ...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `for`

```

/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ftp_parselist_data`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ftp_wc`

```
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP wildcard data */
  wildcard_dtor dtor;
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ftplibparser`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ftpwc`

```
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP wildcard data */
  wildcard_dtor dtor;
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)


## G

### `get`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)


## H

### `HEADER_CURL_FTPLISTPARSER_H`

```
#ifndef HEADER_CURL_FTPLISTPARSER_H
#define HEADER_CURL_FTPLISTPARSER_H
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_FTPLISTPARSER_H
#define HEADER_CURL_FTPLISTPARSER_H
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `information`

```

/* struct keeping information about wildcard download process */
struct WildcardData {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `inside`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `keeping`

```

/* struct keeping information about wildcard download process */
struct WildcardData {
```

[↑ Back to docs](ftplistparser_h_docs.md)


## L

### `LIST`

```
#ifndef HEADER_CURL_FTPLISTPARSER_H
#define HEADER_CURL_FTPLISTPARSER_H
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `library`

```
  CURLWC_INIT = 1,
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `list`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `llist`

```
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP ...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `loop`

```
  CURLWC_ERROR, /* error cases */
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
                   will end */
```

[↑ Back to docs](ftplistparser_h_docs.md)


## M

### `match`

```
struct WildcardData {
  char *path; /* path to the directory, where we trying wildcard-match */
  char *pattern; /* wildcard pattern */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)


## N

### `nmemb`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `over`

```
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
```

[↑ Back to docs](ftplistparser_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `parsing`

```

/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `path`

```
struct WildcardData {
  char *path; /* path to the directory, where we trying wildcard-match */
  char *pattern; /* wildcard pattern */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `pattern`

```
  char *path; /* path to the directory, where we trying wildcard-match */
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* lli...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `pl_data`

```

CURLcode Curl_ftp_parselist_geterror(struct ftp_parselist_data *pl_data);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `pointer`

```
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP wildcard data */
  wildcard_dtor dtor;
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `process`

```

/* list of wildcard process states */
typedef enum {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `ptr`

```
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `reset`

```
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `resources`

```
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `responses`

```

/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
```

[↑ Back to docs](ftplistparser_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `settings`

```
  CURLWC_DOWNLOADING,
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `size`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `size_t`

```
/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          v...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `skip`

```
  CURLWC_CLEAN, /* deallocate resources and reset settings */
  CURLWC_SKIP,  /* skip over concrete file */
  CURLWC_ERROR, /* error cases */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `state`

```

/* list of wildcard process states */
typedef enum {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `states`

```

/* list of wildcard process states */
typedef enum {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `struct`

```

struct ftp_parselist_data; /* defined inside ftplibparser.c */

```

[↑ Back to docs](ftplistparser_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `trying`

```
  CURLWC_INIT = 1,
  CURLWC_MATCHING, /* library is trying to get list of addresses for
                      downloading */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `typedef`

```
/* list of wildcard process states */
typedef enum {
  CURLWC_CLEAR = 0,
```

[↑ Back to docs](ftplistparser_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `unsigned`

```
  wildcard_dtor dtor;
  unsigned char state; /* wildcard_states */
};
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)


## V

### `void`

```
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
                          void *connptr);

```

[↑ Back to docs](ftplistparser_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `WRITEFUNCTION`

```

/* WRITEFUNCTION callback for parsing LIST responses */
size_t Curl_ftp_parselist(char *buffer, size_t size, size_t nmemb,
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `WildcardData`

```
/* struct keeping information about wildcard download process */
struct WildcardData {
  char *path; /* path to the directory, where we trying wildcar...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `wcp`

```
CURLcode Curl_wildcard_init(struct WildcardData *wc);
void Curl_wildcard_dtor(struct WildcardData **wcp);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `where`

```
struct WildcardData {
  char *path; /* path to the directory, where we trying wildcard-match */
  char *pattern; /* wildcard pattern */
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `wildcard`

```

/* list of wildcard process states */
typedef enum {
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `wildcard_dtor`

```

typedef void (*wildcard_dtor)(void *ptr);

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `wildcard_states`

```
                   will end */
} wildcard_states;

```

[↑ Back to docs](ftplistparser_h_docs.md)

### `will`

```
  CURLWC_DONE   /* if is wildcard->state == CURLWC_DONE wildcard loop
                   will end */
} wildcard_states;
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `with`

```
  char *pattern; /* wildcard pattern */
  struct Curl_llist filelist; /* llist with struct Curl_fileinfo */
  struct ftp_wc *ftpwc; /* pointer to FTP ...
```

[↑ Back to docs](ftplistparser_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ftplistparser_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ftplistparser_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
