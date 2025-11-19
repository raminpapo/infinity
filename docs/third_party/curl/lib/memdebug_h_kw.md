# Keywords Index: memdebug.h

**Source:** `third_party/curl/lib/memdebug.h`
**Total Keywords:** 243

---


## A

### `ALLOC_FUNC`

```
#if defined(__GNUC__) && __GNUC__ >= 3
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
```

[↑ Back to docs](memdebug_h_docs.md)

### `ALLOC_SIZE`

```
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
#  define ALLOC_SIZE2(n, s) __attribute__((alloc_s...
```

[↑ Back to docs](memdebug_h_docs.md)

### `ALLOC_SIZE2`

```
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
#  define ALLOC_SIZE2(n, s) __attribute__((alloc_size(n, s)))
#elif defined(_MSC_VER)
```

[↑ Back to docs](memdebug_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_h_docs.md)

### `accept`

```
                                int line, const char *source);
CURL_EXTERN curl_socket_t curl_dbg_accept(curl_socket_t s, void *a, void *alen,
       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `addr`

```
#undef accept /* for those with accept as a macro */
#define accept(sock,addr,len)\
 curl_dbg_accept(sock, addr, len, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `alen`

```
                                int line, const char *source);
CURL_EXTERN curl_socket_t curl_dbg_accept(curl_socket_t s, void *a, void *alen,
       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `all`

```
#if defined(__GNUC__) && __GNUC__ >= 3
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
```

[↑ Back to docs](memdebug_h_docs.md)

### `alloc_size`

```
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
#  define ALLOC_SIZE2(n, s) __attribute__((alloc_s...
```

[↑ Back to docs](memdebug_h_docs.md)

### `allow`

```
/*
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
```

[↑ Back to docs](memdebug_h_docs.md)

### `already`

```
#if defined(getaddrinfo) && defined(__osf__)
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other pl...
```

[↑ Back to docs](memdebug_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `app`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `applies`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](memdebug_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `assigns`

```
 * to log free() calls at same location where Curl_safefree is used.
 * This macro also assigns NULL to given pointer when free'd.
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_h_docs.md)

### `become`

```
   our macro as for other platforms. Instead, we redefine the new name they
   define getaddrinfo to become! */
#define ogetaddrinfo(host,serv,hint,re...
```

[↑ Back to docs](memdebug_h_docs.md)

### `buf`

```
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
          ...
```

[↑ Back to docs](memdebug_h_docs.md)


## C

### `CAUTION`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `CURLDEBUG`

```
#define HEADER_CURL_MEMDEBUG_H
#ifdef CURLDEBUG
/***************************************************************************
```

[↑ Back to docs](memdebug_h_docs.md)

### `CURL_EXTERN`

```
/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
                                                       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `CURL_MT_LOGFNAME_BUFSIZE`

```

#define CURL_MT_LOGFNAME_BUFSIZE 512

```

[↑ Back to docs](memdebug_h_docs.md)

### `CURL_PRINTF`

```
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *format, ...) CURL_PRINTF(1, 2);

```

[↑ Back to docs](memdebug_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `Curl_nop_stmt`

```
#ifndef fake_sclose
#define fake_sclose(x)  Curl_nop_stmt
#endif
```

[↑ Back to docs](memdebug_h_docs.md)

### `Curl_safefree`

```
/*
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
```

[↑ Back to docs](memdebug_h_docs.md)

### `calloc`

```
                                                           const char *source);
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE2(1, 2) void *curl_dbg_calloc(size_t ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `calls`

```
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
 * This macro...
```

[↑ Back to docs](memdebug_h_docs.md)

### `cannot`

```
#if defined(getaddrinfo) && defined(__osf__)
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other pl...
```

[↑ Back to docs](memdebug_h_docs.md)

### `char`

```
                                                           int line,
                                                           const char *source);
C...
```

[↑ Back to docs](memdebug_h_docs.md)

### `command`

```

/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
```

[↑ Back to docs](memdebug_h_docs.md)

### `const`

```
                                                           int line,
                                                           const char *source);
C...
```

[↑ Back to docs](memdebug_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_accept`

```
                                int line, const char *source);
CURL_EXTERN curl_socket_t curl_dbg_accept(curl_socket_t s, void *a, void *alen,
       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_calloc`

```
                                                           const char *source);
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE2(1, 2) void *curl_dbg_calloc(size_t ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_fclose`

```

CURL_EXTERN int curl_dbg_fclose(FILE *file, int line, const char *source);

```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_fdopen`

```
                                  int line, const char *source);
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
         ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_fopen`

```
/* FILE functions */
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fopen(const char *file, const char *mode,
                                  int line, const...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_free`

```
                                                 const char *source);
CURL_EXTERN void curl_dbg_free(void *ptr, int line, const char *source);
CURL_EX...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_freeaddrinfo`

```
#define freeaddrinfo(data) \
  curl_dbg_freeaddrinfo(data, __LINE__, __FILE__)
#endif /* HAVE_FREEADDRINFO */
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_getaddrinfo`

```
#define ogetaddrinfo(host,serv,hint,res) \
  curl_dbg_getaddrinfo(host, serv, hint, res, __LINE__, __FILE__)
#else
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_log`

```

extern FILE *curl_dbg_logfile;

```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_logfile`

```

extern FILE *curl_dbg_logfile;

```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_malloc`

```
/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
                                                       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_mark_sclose`

```
                                          int line, const char *source);
CURL_EXTERN void curl_dbg_mark_sclose(curl_socket_t sockfd,
                 ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_memdebug`

```

CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_memlimit`

```
CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *for...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_realloc`

```
                                   size_t size, int line, const char *source);
CURL_EXTERN ALLOC_SIZE(2) void *curl_dbg_realloc(void *ptr,
           ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_recv`

```
                                         const char *source);
CURL_EXTERN RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd,
                        ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_sclose`

```
                                      int line, const char *source);
CURL_EXTERN int curl_dbg_sclose(curl_socket_t sockfd,
                           ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_send`

```
/* send/receive sockets */
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEN...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_socket`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_socketpair`

```
#ifdef HAVE_SOCKETPAIR
CURL_EXTERN int curl_dbg_socketpair(int domain, int type, int protocol,
                                    curl_socket_t socke...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_strdup`

```
CURL_EXTERN void curl_dbg_free(void *ptr, int line, const char *source);
CURL_EXTERN ALLOC_FUNC char *curl_dbg_strdup(const char *str, int line,
     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_dbg_wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
CURL_EXTERN ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `curl_socket_t`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `data`

```
#undef freeaddrinfo
#define freeaddrinfo(data) \
  curl_dbg_freeaddrinfo(data, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MEMDEBUG_H
#define HEADER_CURL_MEMDEBUG_H
#ifdef CURLDEBUG
```

[↑ Back to docs](memdebug_h_docs.md)

### `defined`

```

#if defined(__GNUC__) && __GNUC__ >= 3
#  define ALLOC_FUNC __attribute__((malloc))
```

[↑ Back to docs](memdebug_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `descriptor`

```

/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
```

[↑ Back to docs](memdebug_h_docs.md)

### `designed`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `domain`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `elements`

```
                                                           const char *source);
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE2(1, 2) void *curl_dbg_calloc(size_t ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `elif`

```
#  define ALLOC_SIZE2(n, s) __attribute__((alloc_size(n, s)))
#elif defined(_MSC_VER)
#  define ALLOC_FUNC __declspec(restrict)
```

[↑ Back to docs](memdebug_h_docs.md)

### `else`

```
#  define ALLOC_SIZE2(n, s)
#else
#  define ALLOC_FUNC
```

[↑ Back to docs](memdebug_h_docs.md)

### `endif`

```
#  define ALLOC_SIZE2(n, s)
#endif

```

[↑ Back to docs](memdebug_h_docs.md)

### `even`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](memdebug_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `extern`

```

extern FILE *curl_dbg_logfile;

```

[↑ Back to docs](memdebug_h_docs.md)


## F

### `FILE`

```

extern FILE *curl_dbg_logfile;

```

[↑ Back to docs](memdebug_h_docs.md)

### `Following`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](memdebug_h_docs.md)

### `fake_sclose`

```

#define fake_sclose(sockfd) curl_dbg_mark_sclose(sockfd,__LINE__,__FILE__)

```

[↑ Back to docs](memdebug_h_docs.md)

### `fclose`

```

CURL_EXTERN int curl_dbg_fclose(FILE *file, int line, const char *source);

```

[↑ Back to docs](memdebug_h_docs.md)

### `fdopen`

```
                                  int line, const char *source);
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
         ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `feature`

```
/*
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
```

[↑ Back to docs](memdebug_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `filedes`

```
                                  int line, const char *source);
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
         ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `flags`

```
                                         SEND_TYPE_ARG3 len,
                                         SEND_TYPE_ARG4 flags, int line,
                ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `fopen`

```
/* FILE functions */
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fopen(const char *file, const char *mode,
                                  int line, const...
```

[↑ Back to docs](memdebug_h_docs.md)

### `for`

```
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *format, ...) CURL_PRINTF(1, 2);

```

[↑ Back to docs](memdebug_h_docs.md)

### `format`

```
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *format, ...) CURL_PRINTF(1, 2);

```

[↑ Back to docs](memdebug_h_docs.md)

### `free`

```
                                                 const char *source);
CURL_EXTERN void curl_dbg_free(void *ptr, int line, const char *source);
CURL_EX...
```

[↑ Back to docs](memdebug_h_docs.md)

### `freeaddrinfo`

```
#ifdef HAVE_FREEADDRINFO
#undef freeaddrinfo
#define freeaddrinfo(data) \
```

[↑ Back to docs](memdebug_h_docs.md)

### `functions`

```

/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
```

[↑ Back to docs](memdebug_h_docs.md)

### `functypes`

```
#include <curl/curl.h>
#include "functypes.h"

```

[↑ Back to docs](memdebug_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](memdebug_h_docs.md)


## G

### `getaddrinfo`

```
#ifdef HAVE_GETADDRINFO
#if defined(getaddrinfo) && defined(__osf__)
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
```

[↑ Back to docs](memdebug_h_docs.md)

### `given`

```
 * to log free() calls at same location where Curl_safefree is used.
 * This macro also assigns NULL to given pointer when free'd.
 */
```

[↑ Back to docs](memdebug_h_docs.md)


## H

### `HAVE_FREEADDRINFO`

```

#ifdef HAVE_FREEADDRINFO
#undef freeaddrinfo
```

[↑ Back to docs](memdebug_h_docs.md)

### `HAVE_GETADDRINFO`

```

#ifdef HAVE_GETADDRINFO
#if defined(getaddrinfo) && defined(__osf__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `HAVE_SOCKETPAIR`

```
                                          int line, const char *source);
#ifdef HAVE_SOCKETPAIR
CURL_EXTERN int curl_dbg_socketpair(int domain, int ty...
```

[↑ Back to docs](memdebug_h_docs.md)

### `HEADER_CURL_MEMDEBUG_H`

```
#ifndef HEADER_CURL_MEMDEBUG_H
#define HEADER_CURL_MEMDEBUG_H
```

[↑ Back to docs](memdebug_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `header`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `hint`

```
   define getaddrinfo to become! */
#define ogetaddrinfo(host,serv,hint,res) \
  curl_dbg_getaddrinfo(host, serv, hint, res, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `host`

```
   define getaddrinfo to become! */
#define ogetaddrinfo(host,serv,hint,res) \
  curl_dbg_getaddrinfo(host, serv, hint, res, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `Instead`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `ifdef`

```
#define HEADER_CURL_MEMDEBUG_H
#ifdef CURLDEBUG
/***************************************************************************
```

[↑ Back to docs](memdebug_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MEMDEBUG_H
#define HEADER_CURL_MEMDEBUG_H
```

[↑ Back to docs](memdebug_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `include`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `included`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `int`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `internals`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `len`

```
                                int line, const char *source);
CURL_EXTERN curl_socket_t curl_dbg_accept(curl_socket_t s, void *a, void *alen,
       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `lib`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `library`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `limit`

```
CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *for...
```

[↑ Back to docs](memdebug_h_docs.md)

### `line`

```
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
                                                           int line,
         ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `location`

```
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
 * This macro...
```

[↑ Back to docs](memdebug_h_docs.md)

### `log`

```

extern FILE *curl_dbg_logfile;

```

[↑ Back to docs](memdebug_h_docs.md)

### `logname`

```

CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
```

[↑ Back to docs](memdebug_h_docs.md)

### `long`

```
CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
CURL_EXTERN void curl_dbg_log(const char *for...
```

[↑ Back to docs](memdebug_h_docs.md)


## M

### `MEMDEBUG_NODEFINES`

```

#ifndef MEMDEBUG_NODEFINES

```

[↑ Back to docs](memdebug_h_docs.md)

### `MemoryTracking`

```
/*
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
```

[↑ Back to docs](memdebug_h_docs.md)

### `macro`

```
 curl_dbg_socket((int)domain, type, protocol, __LINE__, __FILE__)
#undef accept /* for those with accept as a macro */
#define accept(sock,addr,len)\
```

[↑ Back to docs](memdebug_h_docs.md)

### `malloc`

```
#if defined(__GNUC__) && __GNUC__ >= 3
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
```

[↑ Back to docs](memdebug_h_docs.md)

### `manipulators`

```

/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
```

[↑ Back to docs](memdebug_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `memory`

```

/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
```

[↑ Back to docs](memdebug_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `mix`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `mode`

```
/* FILE functions */
CURL_EXTERN ALLOC_FUNC FILE *curl_dbg_fopen(const char *file, const char *mode,
                                  int line, const...
```

[↑ Back to docs](memdebug_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)


## N

### `NULL`

```
 * to log free() calls at same location where Curl_safefree is used.
 * This macro also assigns NULL to given pointer when free'd.
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `name`

```

CURL_EXTERN void curl_dbg_memdebug(const char *logname);
CURL_EXTERN void curl_dbg_memlimit(long limit);
```

[↑ Back to docs](memdebug_h_docs.md)

### `nbelem`

```
#define malloc(size) curl_dbg_malloc(size, __LINE__, __FILE__)
#define calloc(nbelem,size) curl_dbg_calloc(nbelem, size, __LINE__, __FILE__)
#define r...
```

[↑ Back to docs](memdebug_h_docs.md)

### `new`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `not`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)


## O

### `OSF`

```
#if defined(getaddrinfo) && defined(__osf__)
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other pl...
```

[↑ Back to docs](memdebug_h_docs.md)

### `ogetaddrinfo`

```
   define getaddrinfo to become! */
#define ogetaddrinfo(host,serv,hint,res) \
  curl_dbg_getaddrinfo(host, serv, hint, res, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `other`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `our`

```
                                                           int line,
                                                           const char *source);
C...
```

[↑ Back to docs](memdebug_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_h_docs.md)

### `platforms`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `pointer`

```
 * to log free() calls at same location where Curl_safefree is used.
 * This macro also assigns NULL to given pointer when free'd.
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `probably`

```

/* sclose is probably already defined, redefine it! */
#undef sclose
```

[↑ Back to docs](memdebug_h_docs.md)

### `protocol`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `ptr`

```
                                   size_t size, int line, const char *source);
CURL_EXTERN ALLOC_SIZE(2) void *curl_dbg_realloc(void *ptr,
           ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)


## R

### `RECV_TYPE_ARG1`

```
                                         const char *source);
CURL_EXTERN RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd,
                        ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `RECV_TYPE_ARG2`

```
CURL_EXTERN RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd,
                                         RECV_TYPE_ARG2 buf,
                         ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `RECV_TYPE_ARG3`

```
                                         RECV_TYPE_ARG2 buf,
                                         RECV_TYPE_ARG3 len,
                            ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `RECV_TYPE_ARG4`

```
                                         RECV_TYPE_ARG3 len,
                                         RECV_TYPE_ARG4 flags, int line,
                ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `RECV_TYPE_RETV`

```
                                         const char *source);
CURL_EXTERN RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd,
                        ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `realloc`

```
                                   size_t size, int line, const char *source);
CURL_EXTERN ALLOC_SIZE(2) void *curl_dbg_realloc(void *ptr,
           ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `recompile`

```

/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
```

[↑ Back to docs](memdebug_h_docs.md)

### `recv`

```
                                         const char *source);
CURL_EXTERN RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd,
                        ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `redefine`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `restrict`

```
#elif defined(_MSC_VER)
#  define ALLOC_FUNC __declspec(restrict)
#  define ALLOC_SIZE(s)
```

[↑ Back to docs](memdebug_h_docs.md)


## S

### `SEND_QUAL_ARG2`

```
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SEND_TYPE_ARG1`

```
/* send/receive sockets */
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEN...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SEND_TYPE_ARG2`

```
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SEND_TYPE_ARG3`

```
                                         SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                                         SEND_TYPE_ARG3 len,
             ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SEND_TYPE_ARG4`

```
                                         SEND_TYPE_ARG3 len,
                                         SEND_TYPE_ARG4 flags, int line,
                ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SEND_TYPE_RETV`

```
/* send/receive sockets */
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                                         SEND_QUAL_ARG2 SEN...
```

[↑ Back to docs](memdebug_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `Set`

```

/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
```

[↑ Back to docs](memdebug_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `same`

```
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
 * This macro...
```

[↑ Back to docs](memdebug_h_docs.md)

### `sclose`

```
                                          int line, const char *source);
CURL_EXTERN void curl_dbg_mark_sclose(curl_socket_t sockfd,
                 ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `section`

```
/*
** Following section applies even when CURLDEBUG is not defined.
*/
```

[↑ Back to docs](memdebug_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `send`

```

/* send/receive sockets */
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
```

[↑ Back to docs](memdebug_h_docs.md)

### `serv`

```
   define getaddrinfo to become! */
#define ogetaddrinfo(host,serv,hint,res) \
  curl_dbg_getaddrinfo(host, serv, hint, res, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `side`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `size`

```
#  define ALLOC_FUNC __attribute__((malloc))
#  define ALLOC_SIZE(s) __attribute__((alloc_size(s)))
#  define ALLOC_SIZE2(n, s) __attribute__((alloc_s...
```

[↑ Back to docs](memdebug_h_docs.md)

### `size_t`

```
/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
                                                       ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `sock`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `socket`

```
/* file descriptor manipulators */
CURL_EXTERN curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                                     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `socket_vector`

```
CURL_EXTERN int curl_dbg_socketpair(int domain, int type, int protocol,
                                    curl_socket_t socket_vector[2],
          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `socketpair`

```
#ifdef HAVE_SOCKETPAIR
CURL_EXTERN int curl_dbg_socketpair(int domain, int type, int protocol,
                                    curl_socket_t socke...
```

[↑ Back to docs](memdebug_h_docs.md)

### `sockets`

```

/* send/receive sockets */
CURL_EXTERN SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
```

[↑ Back to docs](memdebug_h_docs.md)

### `sockfd`

```
                                          int line, const char *source);
CURL_EXTERN void curl_dbg_mark_sclose(curl_socket_t sockfd,
                 ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `source`

```
                                                           int line,
                                                           const char *source);
C...
```

[↑ Back to docs](memdebug_h_docs.md)

### `sources`

```

/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
```

[↑ Back to docs](memdebug_h_docs.md)

### `src`

```
CURL_EXTERN ALLOC_FUNC char *curl_dbg_strdup(const char *str, int line,
                                             const char *src);
#if defined(_WI...
```

[↑ Back to docs](memdebug_h_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `strdup`

```
CURL_EXTERN void curl_dbg_free(void *ptr, int line, const char *source);
CURL_EXTERN ALLOC_FUNC char *curl_dbg_strdup(const char *str, int line,
     ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `symbol`

```

/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
```

[↑ Back to docs](memdebug_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `Tru64`

```
#if defined(getaddrinfo) && defined(__osf__)
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other pl...
```

[↑ Back to docs](memdebug_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `they`

```
/* OSF/1 and Tru64 have getaddrinfo as a define already, so we cannot define
   our macro as for other platforms. Instead, we redefine the new name th...
```

[↑ Back to docs](memdebug_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)

### `those`

```
 curl_dbg_socket((int)domain, type, protocol, __LINE__, __FILE__)
#undef accept /* for those with accept as a macro */
#define accept(sock,addr,len)\
```

[↑ Back to docs](memdebug_h_docs.md)

### `type`

```
#include <curl/curl.h>
#include "functypes.h"

```

[↑ Back to docs](memdebug_h_docs.md)


## U

### `UNICODE`

```
                                             const char *src);
#if defined(_WIN32) && defined(UNICODE)
CURL_EXTERN ALLOC_FUNC wchar_t *curl_dbg_wcsdup...
```

[↑ Back to docs](memdebug_h_docs.md)

### `undef`

```
/* Set this symbol on the command-line, recompile all lib-sources */
#undef strdup
#define strdup(ptr) curl_dbg_strdup(ptr, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](memdebug_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `used`

```
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
 * This macro...
```

[↑ Back to docs](memdebug_h_docs.md)


## V

### `void`

```
/* memory functions */
CURL_EXTERN ALLOC_FUNC ALLOC_SIZE(1) void *curl_dbg_malloc(size_t size,
                                                       ...
```

[↑ Back to docs](memdebug_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_h_docs.md)

### `wchar_t`

```
#if defined(_WIN32) && defined(UNICODE)
CURL_EXTERN ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
CURL_EXTERN ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                          ...
```

[↑ Back to docs](memdebug_h_docs.md)

### `well`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `when`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)

### `where`

```
 * Curl_safefree defined as a macro to allow MemoryTracking feature
 * to log free() calls at same location where Curl_safefree is used.
 * This macro...
```

[↑ Back to docs](memdebug_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_h_docs.md)

### `while`

```
#define Curl_safefree(ptr) \
  do { free((ptr)); (ptr) = NULL;} while(0)

```

[↑ Back to docs](memdebug_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_h_docs.md)

### `with`

```
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
 */
```

[↑ Back to docs](memdebug_h_docs.md)

### `work`

```
/*
 * CAUTION: this header is designed to work when included by the app-side
 * as well as the library. Do not mix with library internals!
```

[↑ Back to docs](memdebug_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_h_docs.md)


## _

### `_tcsdup`

```
#    define _wcsdup(ptr) curl_dbg_wcsdup(ptr, __LINE__, __FILE__)
#    undef _tcsdup
#    define _tcsdup(ptr) curl_dbg_wcsdup(ptr, __LINE__, __FILE__)
```

[↑ Back to docs](memdebug_h_docs.md)

### `_wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
CURL_EXTERN ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                          ...
```

[↑ Back to docs](memdebug_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
