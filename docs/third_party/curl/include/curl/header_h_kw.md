# Keywords Index: header.h

**Source:** `third_party/curl/include/curl/header.h`
**Total Keywords:** 146

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](header_h_docs.md)

### `API`

```
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /* if API was disabled in the build */
} CURLHcode;
```

[↑ Back to docs](header_h_docs.md)

### `all`

```
  CURLHE_MISSING,       /* no such header exists */
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request ...
```

[↑ Back to docs](header_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)

### `amount`

```
  char *value;
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
```

[↑ Back to docs](header_h_docs.md)

### `anchor`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `argument`

```
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /*...
```

[↑ Back to docs](header_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](header_h_docs.md)

### `below`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)

### `bits`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)

### `build`

```
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /* if API was disabled in the build */
} CURLHcode;
```

[↑ Back to docs](header_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)


## C

### `CONNECT`

```
#define CURLH_TRAILER   (1<<1) /* trailers */
#define CURLH_CONNECT   (1<<2) /* CONNECT headers */
#define CURLH_1XX       (1<<3) /* 1xx headers */
```

[↑ Back to docs](header_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `CURL`

```
#ifndef CURLINC_HEADER_H
#define CURLINC_HEADER_H
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_BADINDEX`

```
  CURLHE_OK,
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_BAD_ARGUMENT`

```
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /*...
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_MISSING`

```
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
  CURLHE_NOHEADERS,     /* no ...
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_NOHEADERS`

```
  CURLHE_MISSING,       /* no such header exists */
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request ...
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_NOREQUEST`

```
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY,...
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_NOT_BUILT_IN`

```
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /* if API was disabled in the build */
} CURLHcode;
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_OK`

```
typedef enum {
  CURLHE_OK,
  CURLHE_BADINDEX,      /* header exists but not with this index */
```

[↑ Back to docs](header_h_docs.md)

### `CURLHE_OUT_OF_MEMORY`

```
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,...
```

[↑ Back to docs](header_h_docs.md)

### `CURLH_1XX`

```
#define CURLH_CONNECT   (1<<2) /* CONNECT headers */
#define CURLH_1XX       (1<<3) /* 1xx headers */
#define CURLH_PSEUDO    (1<<4) /* pseudo headers...
```

[↑ Back to docs](header_h_docs.md)

### `CURLH_CONNECT`

```
#define CURLH_TRAILER   (1<<1) /* trailers */
#define CURLH_CONNECT   (1<<2) /* CONNECT headers */
#define CURLH_1XX       (1<<3) /* 1xx headers */
```

[↑ Back to docs](header_h_docs.md)

### `CURLH_HEADER`

```
/* 'origin' bits */
#define CURLH_HEADER    (1<<0) /* plain server header */
#define CURLH_TRAILER   (1<<1) /* trailers */
```

[↑ Back to docs](header_h_docs.md)

### `CURLH_PSEUDO`

```
#define CURLH_1XX       (1<<3) /* 1xx headers */
#define CURLH_PSEUDO    (1<<4) /* pseudo headers */

```

[↑ Back to docs](header_h_docs.md)

### `CURLH_TRAILER`

```
#define CURLH_HEADER    (1<<0) /* plain server header */
#define CURLH_TRAILER   (1<<1) /* trailers */
#define CURLH_CONNECT   (1<<2) /* CONNECT heade...
```

[↑ Back to docs](header_h_docs.md)

### `CURLHcode`

```
  CURLHE_NOT_BUILT_IN   /* if API was disabled in the build */
} CURLHcode;

```

[↑ Back to docs](header_h_docs.md)

### `CURLINC_HEADER_H`

```
#ifndef CURLINC_HEADER_H
#define CURLINC_HEADER_H
```

[↑ Back to docs](header_h_docs.md)

### `CURL_EXTERN`

```

CURL_EXTERN CURLHcode curl_easy_header(CURL *easy,
                                       const char *name,
```

[↑ Back to docs](header_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](header_h_docs.md)

### `case`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `char`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `const`

```
CURL_EXTERN CURLHcode curl_easy_header(CURL *easy,
                                       const char *name,
                                       siz...
```

[↑ Back to docs](header_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](header_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)

### `curl_easy_header`

```

CURL_EXTERN CURLHcode curl_easy_header(CURL *easy,
                                       const char *name,
```

[↑ Back to docs](header_h_docs.md)

### `curl_easy_nextheader`

```

CURL_EXTERN struct curl_header *curl_easy_nextheader(CURL *easy,
                                                     unsigned int origin,
```

[↑ Back to docs](header_h_docs.md)

### `curl_header`

```

struct curl_header {
  char *name;    /* this might not use the same case */
```

[↑ Back to docs](header_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](header_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](header_h_docs.md)

### `define`

```
#ifndef CURLINC_HEADER_H
#define CURLINC_HEADER_H
/***************************************************************************
```

[↑ Back to docs](header_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `disabled`

```
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /* if API was disabled in the build */
} CURLHcode;
```

[↑ Back to docs](header_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](header_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)


## E

### `easy`

```

CURL_EXTERN CURLHcode curl_easy_header(CURL *easy,
                                       const char *name,
```

[↑ Back to docs](header_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](header_h_docs.md)

### `end`

```
extern "C" {
#endif

```

[↑ Back to docs](header_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](header_h_docs.md)

### `enum`

```

typedef enum {
  CURLHE_OK,
```

[↑ Back to docs](header_h_docs.md)

### `exist`

```
  CURLHE_OK,
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
```

[↑ Back to docs](header_h_docs.md)

### `exists`

```
  CURLHE_OK,
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
```

[↑ Back to docs](header_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](header_h_docs.md)

### `extern`

```
#ifdef  __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](header_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `function`

```
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /*...
```

[↑ Back to docs](header_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](header_h_docs.md)


## H

### `handle`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](header_h_docs.md)

### `header`

```

struct curl_header {
  char *name;    /* this might not use the same case */
```

[↑ Back to docs](header_h_docs.md)

### `headers`

```
  char *value;
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
```

[↑ Back to docs](header_h_docs.md)

### `higher`

```
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits ...
```

[↑ Back to docs](header_h_docs.md)

### `hout`

```
                                       int request,
                                       struct curl_header **hout);

```

[↑ Back to docs](header_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](header_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](header_h_docs.md)

### `ifdef`

```

#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](header_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_HEADER_H
#define CURLINC_HEADER_H
```

[↑ Back to docs](header_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](header_h_docs.md)

### `index`

```
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits ...
```

[↑ Back to docs](header_h_docs.md)

### `instance`

```
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits ...
```

[↑ Back to docs](header_h_docs.md)

### `int`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](header_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](header_h_docs.md)

### `libcurl`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `memory`

```
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,...
```

[↑ Back to docs](header_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `might`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)


## N

### `name`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `not`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `number`

```
  char *value;
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
```

[↑ Back to docs](header_h_docs.md)


## O

### `okay`

```
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,  /* a function argument was not okay */
  CURLHE_NOT_BUILT_IN   /*...
```

[↑ Back to docs](header_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `origin`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)

### `out`

```
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,...
```

[↑ Back to docs](header_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](header_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](header_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](header_h_docs.md)

### `plain`

```
/* 'origin' bits */
#define CURLH_HEADER    (1<<0) /* plain server header */
#define CURLH_TRAILER   (1<<1) /* trailers */
```

[↑ Back to docs](header_h_docs.md)

### `prev`

```
                                                     int request,
                                                     struct curl_header *prev);

```

[↑ Back to docs](header_h_docs.md)

### `privately`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)

### `processing`

```
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,...
```

[↑ Back to docs](header_h_docs.md)

### `pseudo`

```
#define CURLH_1XX       (1<<3) /* 1xx headers */
#define CURLH_PSEUDO    (1<<4) /* pseudo headers */

```

[↑ Back to docs](header_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `request`

```
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY,...
```

[↑ Back to docs](header_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](header_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](header_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](header_h_docs.md)

### `same`

```
struct curl_header {
  char *name;    /* this might not use the same case */
  char *value;
```

[↑ Back to docs](header_h_docs.md)

### `see`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `server`

```
/* 'origin' bits */
#define CURLH_HEADER    (1<<0) /* plain server header */
#define CURLH_TRAILER   (1<<1) /* trailers */
```

[↑ Back to docs](header_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `size_t`

```
  char *value;
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
```

[↑ Back to docs](header_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `struct`

```

struct curl_header {
  char *name;    /* this might not use the same case */
```

[↑ Back to docs](header_h_docs.md)

### `such`

```
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
  CURLHE_NOHEADERS,     /* no ...
```

[↑ Back to docs](header_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)

### `trailers`

```
#define CURLH_HEADER    (1<<0) /* plain server header */
#define CURLH_TRAILER   (1<<1) /* trailers */
#define CURLH_CONNECT   (1<<2) /* CONNECT heade...
```

[↑ Back to docs](header_h_docs.md)

### `typedef`

```

typedef enum {
  CURLHE_OK,
```

[↑ Back to docs](header_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](header_h_docs.md)

### `unsigned`

```
  size_t index;  /* ... of this instance, 0 or higher */
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcu...
```

[↑ Back to docs](header_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `used`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)

### `using`

```
  char *value;
  size_t amount; /* number of headers using this name  */
  size_t index;  /* ... of this instance, 0 or higher */
```

[↑ Back to docs](header_h_docs.md)


## V

### `value`

```
  char *name;    /* this might not use the same case */
  char *value;
  size_t amount; /* number of headers using this name  */
```

[↑ Back to docs](header_h_docs.md)

### `void`

```
  unsigned int origin; /* see bits below */
  void *anchor; /* handle privately used by libcurl */
};
```

[↑ Back to docs](header_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](header_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](header_h_docs.md)

### `was`

```
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY,...
```

[↑ Back to docs](header_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](header_h_docs.md)

### `while`

```
  CURLHE_NOREQUEST,     /* no request with this number was used */
  CURLHE_OUT_OF_MEMORY, /* out of memory while processing */
  CURLHE_BAD_ARGUMENT,...
```

[↑ Back to docs](header_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](header_h_docs.md)

### `with`

```
  CURLHE_OK,
  CURLHE_BADINDEX,      /* header exists but not with this index */
  CURLHE_MISSING,       /* no such header exists */
```

[↑ Back to docs](header_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](header_h_docs.md)

### `yet`

```
  CURLHE_MISSING,       /* no such header exists */
  CURLHE_NOHEADERS,     /* no headers at all exist (yet) */
  CURLHE_NOREQUEST,     /* no request ...
```

[↑ Back to docs](header_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](header_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
