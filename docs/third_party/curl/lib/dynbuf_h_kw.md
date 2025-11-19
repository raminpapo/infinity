# Keywords Index: dynbuf.h

**Source:** `third_party/curl/lib/dynbuf.h`
**Total Keywords:** 175

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_h_docs.md)

### `API`

```
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `allc`

```
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t allc;   /* size of the current allocation */
  size_t toobig; /* size ...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `allocated`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `allocation`

```
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t allc;   /* size of the current allocation */
  size_t toobig; /* size ...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `ap_save`

```
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save);

```

[↑ Back to docs](dynbuf_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)


## B

### `BUILDING_LIBCURL`

```

#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
```

[↑ Back to docs](dynbuf_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_h_docs.md)

### `buffer`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `bufr`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `bytes`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `CURL_PRINTF`

```
CURLcode Curl_dyn_addf(struct dynbuf *s, const char *fmt, ...)
  WARN_UNUSED_RESULT CURL_PRINTF(2, 3);
CURLcode Curl_dyn_vaddf(struct dynbuf *s, const...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `CURLcode`

```
void Curl_dyn_free(struct dynbuf *s);
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
  WARN_UNUSED_RESULT;
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_add`

```
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_addf`

```
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
#define Curl_dyn_addf curlx_dyn_addf
#define Curl_dyn_vaddf curlx_dyn_vaddf
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_addn`

```
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
#define Curl_dyn_addf curlx_dyn_addf
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_free`

```
#define Curl_dyn_vaddf curlx_dyn_vaddf
#define Curl_dyn_free(a) curlx_dyn_free(a)
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_init`

```
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_len`

```
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_ptr`

```
#define Curl_dyn_free(a) curlx_dyn_free(a)
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_reset`

```
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_setlen`

```
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name *...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_tail`

```
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_uptr`

```
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
#define Curl_dyn_len(a) curlx_dyn_len(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_vaddf`

```
#define Curl_dyn_addf curlx_dyn_addf
#define Curl_dyn_vaddf curlx_dyn_vaddf
#define Curl_dyn_free(a) curlx_dyn_free(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Curl_dyn_vprintf`

```
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save);

```

[↑ Back to docs](dynbuf_h_docs.md)

### `can`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `char`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `code`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `collisions`

```
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `const`

```
void Curl_dyn_free(struct dynbuf *s);
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
  WARN_UNUSED_RESULT;
```

[↑ Back to docs](dynbuf_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_add`

```
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_addf`

```
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
#define Curl_dyn_addf curlx_dyn_addf
#define Curl_dyn_vaddf curlx_dyn_vaddf
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_addn`

```
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
#define Curl_dyn_addn(a,b,c) curlx_dyn_addn(a,b,c)
#define Curl_dyn_addf curlx_dyn_addf
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_free`

```
#define Curl_dyn_vaddf curlx_dyn_vaddf
#define Curl_dyn_free(a) curlx_dyn_free(a)
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_init`

```
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_len`

```
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_ptr`

```
#define Curl_dyn_free(a) curlx_dyn_free(a)
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_reset`

```
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_setlen`

```
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name *...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_tail`

```
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_uptr`

```
#define Curl_dyn_ptr(a) curlx_dyn_ptr(a)
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
#define Curl_dyn_len(a) curlx_dyn_len(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dyn_vaddf`

```
#define Curl_dyn_addf curlx_dyn_addf
#define Curl_dyn_vaddf curlx_dyn_vaddf
#define Curl_dyn_free(a) curlx_dyn_free(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `curlx_dynbuf`

```
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `current`

```
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t allc;   /* size of the current allocation */
  size_t toobig; /* size ...
```

[↑ Back to docs](dynbuf_h_docs.md)


## D

### `DEBUGBUILD`

```
  size_t toobig; /* size limit for the buffer */
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_APRINTF`

```
#define DYN_HTTP_REQUEST    (1024*1024)
#define DYN_APRINTF         8000000
#define DYN_RTSP_REQ_HEADER (64*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_DOH_CNAME`

```
#define DYN_DOH_RESPONSE    3000
#define DYN_DOH_CNAME       256
#define DYN_PAUSE_BUFFER    (64 * 1024 * 1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_DOH_RESPONSE`

```
/* Dynamic buffer max sizes */
#define DYN_DOH_RESPONSE    3000
#define DYN_DOH_CNAME       256
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_H1_TRAILER`

```
#define DYN_QLOG_NAME       1024
#define DYN_H1_TRAILER      4096
#define DYN_PINGPPONG_CMD   (64*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_HAXPROXY`

```
#define DYN_PAUSE_BUFFER    (64 * 1024 * 1024)
#define DYN_HAXPROXY        2048
#define DYN_HTTP_REQUEST    (1024*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_HTTP_REQUEST`

```
#define DYN_HAXPROXY        2048
#define DYN_HTTP_REQUEST    (1024*1024)
#define DYN_APRINTF         8000000
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_IMAP_CMD`

```
#define DYN_PINGPPONG_CMD   (64*1024)
#define DYN_IMAP_CMD        (64*1024)
#define DYN_MQTT_RECV       (64*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_MQTT_RECV`

```
#define DYN_IMAP_CMD        (64*1024)
#define DYN_MQTT_RECV       (64*1024)
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_PAUSE_BUFFER`

```
#define DYN_DOH_CNAME       256
#define DYN_PAUSE_BUFFER    (64 * 1024 * 1024)
#define DYN_HAXPROXY        2048
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_PINGPPONG_CMD`

```
#define DYN_H1_TRAILER      4096
#define DYN_PINGPPONG_CMD   (64*1024)
#define DYN_IMAP_CMD        (64*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_PROXY_CONNECT_HEADERS`

```
#define DYN_TRAILERS        (64*1024)
#define DYN_PROXY_CONNECT_HEADERS 16384
#define DYN_QLOG_NAME       1024
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_QLOG_NAME`

```
#define DYN_PROXY_CONNECT_HEADERS 16384
#define DYN_QLOG_NAME       1024
#define DYN_H1_TRAILER      4096
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_RTSP_REQ_HEADER`

```
#define DYN_APRINTF         8000000
#define DYN_RTSP_REQ_HEADER (64*1024)
#define DYN_TRAILERS        (64*1024)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `DYN_TRAILERS`

```
#define DYN_RTSP_REQ_HEADER (64*1024)
#define DYN_TRAILERS        (64*1024)
#define DYN_PROXY_CONNECT_HEADERS 16384
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Dynamic`

```

/* Dynamic buffer max sizes */
#define DYN_DOH_RESPONSE    3000
```

[↑ Back to docs](dynbuf_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_DYNBUF_H
#define HEADER_CURL_DYNBUF_H
/***************************************************************************
```

[↑ Back to docs](dynbuf_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `detect`

```
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `dyn`

```
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `dynbuf`

```
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)


## E

### `EXCLUDING`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `endif`

```
#define curlx_dynbuf dynbuf /* for the struct name */
#endif

```

[↑ Back to docs](dynbuf_h_docs.md)

### `error`

```

/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `exists`

```
/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const c...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `fmt`

```
  WARN_UNUSED_RESULT;
CURLcode Curl_dyn_addf(struct dynbuf *s, const char *fmt, ...)
  WARN_UNUSED_RESULT CURL_PRINTF(2, 3);
```

[↑ Back to docs](dynbuf_h_docs.md)

### `for`

```
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `format`

```
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const char *format, va_list ap_save);

```

[↑ Back to docs](dynbuf_h_docs.md)

### `function`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `functions`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)


## G

### `getting`

```
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn...
```

[↑ Back to docs](dynbuf_h_docs.md)


## H

### `HEADER_CURL_DYNBUF_H`

```
#ifndef HEADER_CURL_DYNBUF_H
#define HEADER_CURL_DYNBUF_H
```

[↑ Back to docs](dynbuf_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `ifdef`

```
  size_t toobig; /* size limit for the buffer */
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_DYNBUF_H
#define HEADER_CURL_DYNBUF_H
```

[↑ Back to docs](dynbuf_h_docs.md)

### `implementation`

```
/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const c...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `include`

```

#include <curl/curl.h>

```

[↑ Back to docs](dynbuf_h_docs.md)

### `init`

```
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn_init(a,b)
#define Curl_dyn_add(a,b) curlx_dyn_add(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `int`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `len`

```
#define Curl_dyn_uptr(a) curlx_dyn_uptr(a)
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `leng`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `limit`

```
  size_t allc;   /* size of the current allocation */
  size_t toobig; /* size limit for the buffer */
#ifdef DEBUGBUILD
```

[↑ Back to docs](dynbuf_h_docs.md)


## M

### `max`

```

/* Dynamic buffer max sizes */
#define DYN_DOH_RESPONSE    3000
```

[↑ Back to docs](dynbuf_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `mem`

```
void Curl_dyn_free(struct dynbuf *s);
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
  WARN_UNUSED_RESULT;
```

[↑ Back to docs](dynbuf_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `mistakes`

```
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `mprintf`

```
/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
int Curl_dyn_vprintf(struct dynbuf *dyn, const c...
```

[↑ Back to docs](dynbuf_h_docs.md)


## N

### `name`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `null`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `number`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `point`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `renames`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `returns`

```

/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
```

[↑ Back to docs](dynbuf_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `same`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `set`

```
#define Curl_dyn_len(a) curlx_dyn_len(a)
#define Curl_dyn_reset(a) curlx_dyn_reset(a)
#define Curl_dyn_tail(a,b) curlx_dyn_tail(a,b)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `size`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `size_t`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `sizes`

```

/* Dynamic buffer max sizes */
#define DYN_DOH_RESPONSE    3000
```

[↑ Back to docs](dynbuf_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `struct`

```
#define Curl_dyn_setlen(a,b) curlx_dyn_setlen(a,b)
#define curlx_dynbuf dynbuf /* for the struct name */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `success`

```

/* returns 0 on success, -1 on error */
/* The implementation of this function exists in mprintf.c */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `symbol`

```
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn...
```

[↑ Back to docs](dynbuf_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `terminated`

```
struct dynbuf {
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `terminator`

```
  char *bufr;    /* point to a null-terminated allocated buffer */
  size_t leng;   /* number of bytes *EXCLUDING* the null-terminator */
  size_t all...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `that`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `toobig`

```
  size_t allc;   /* size of the current allocation */
  size_t toobig; /* size limit for the buffer */
#ifdef DEBUGBUILD
```

[↑ Back to docs](dynbuf_h_docs.md)

### `tool`

```
#ifndef BUILDING_LIBCURL
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
```

[↑ Back to docs](dynbuf_h_docs.md)

### `trail`

```
void Curl_dyn_reset(struct dynbuf *s);
CURLcode Curl_dyn_tail(struct dynbuf *s, size_t trail);
CURLcode Curl_dyn_setlen(struct dynbuf *s, size_t set);
```

[↑ Back to docs](dynbuf_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](dynbuf_h_docs.md)

### `unsigned`

```
char *Curl_dyn_ptr(const struct dynbuf *s);
unsigned char *Curl_dyn_uptr(const struct dynbuf *s);
size_t Curl_dyn_len(const struct dynbuf *s);
```

[↑ Back to docs](dynbuf_h_docs.md)

### `usage`

```
#ifdef DEBUGBUILD
  int init;     /* detect API usage mistakes */
#endif
```

[↑ Back to docs](dynbuf_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)


## V

### `va_list`

```
  WARN_UNUSED_RESULT CURL_PRINTF(2, 3);
CURLcode Curl_dyn_vaddf(struct dynbuf *s, const char *fmt, va_list ap)
  WARN_UNUSED_RESULT CURL_PRINTF(2, 0);
```

[↑ Back to docs](dynbuf_h_docs.md)

### `void`

```

void Curl_dyn_init(struct dynbuf *s, size_t toobig);
void Curl_dyn_free(struct dynbuf *s);
```

[↑ Back to docs](dynbuf_h_docs.md)


## W

### `WARN_UNUSED_RESULT`

```
CURLcode Curl_dyn_addn(struct dynbuf *s, const void *mem, size_t len)
  WARN_UNUSED_RESULT;
CURLcode Curl_dyn_add(struct dynbuf *s, const char *str)
```

[↑ Back to docs](dynbuf_h_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](dynbuf_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](dynbuf_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](dynbuf_h_docs.md)

### `without`

```
/* this renames the functions so that the tool code can use the same code
   without getting symbol collisions */
#define Curl_dyn_init(a,b) curlx_dyn...
```

[↑ Back to docs](dynbuf_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](dynbuf_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](dynbuf_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
