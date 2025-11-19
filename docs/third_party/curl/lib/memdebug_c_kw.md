# Keywords Index: memdebug.c

**Source:** `third_party/curl/lib/memdebug.c`
**Total Keywords:** 343

---


## A

### `ALL`

```

ALLOC_FUNC void *curl_dbg_malloc(size_t wantedsize,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `ALLOC_FUNC`

```

ALLOC_FUNC void *curl_dbg_malloc(size_t wantedsize,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_c_docs.md)

### `accept`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `accepts`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `addr`

```

curl_socket_t curl_dbg_accept(curl_socket_t s, void *saddr, void *saddrlen,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `addrlen`

```

curl_socket_t curl_dbg_accept(curl_socket_t s, void *saddr, void *saddrlen,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `advanced`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `after`

```
   Though _exit() does not call atexit handlers such as this, LSAN's call to
   _exit() comes after the atexit handlers are called. curl/curl#6620 */
...
```

[↑ Back to docs](memdebug_c_docs.md)

### `alignment`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `alloc`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `allow`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `allowed`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `analysis`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `analyze`

```
 * remain so. For advanced analysis, record a log file and write perl scripts
 * to analyze them!
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `ares`

```
/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(voi...
```

[↑ Back to docs](memdebug_c_docs.md)

### `atexit`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_c_docs.md)

### `because`

```
              source, line, func);
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
```

[↑ Back to docs](memdebug_c_docs.md)

### `bool`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `bsiz`

```
  wchar_t *mem;
  size_t wsiz, bsiz;

```

[↑ Back to docs](memdebug_c_docs.md)

### `buf`

```
    if(curl_dbg_logfile)
      setbuf(curl_dbg_logfile, (char *)NULL);
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `bytes`

```

  /* alloc at least 64 bytes */
  size = sizeof(struct memdebug) + wantedsize;
```

[↑ Back to docs](memdebug_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `CURLDEBUG`

```

#ifdef CURLDEBUG

```

[↑ Back to docs](memdebug_c_docs.md)

### `CURL_FORMAT_SOCKET_T`

```
  if(source && (sockfd != CURL_SOCKET_BAD))
    curl_dbg_log("FD %s:%d socket() = %" CURL_FORMAT_SOCKET_T "\n",
                 source, line, sockfd)...
```

[↑ Back to docs](memdebug_c_docs.md)

### `CURL_SOCKET_BAD`

```
  if(countcheck("socket", line, source))
    return CURL_SOCKET_BAD;

```

[↑ Back to docs](memdebug_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `Curl_ccalloc`

```

  mem = (Curl_ccalloc)(1, size);
  if(mem)
```

[↑ Back to docs](memdebug_c_docs.md)

### `Curl_cfree`

```
    /* free for real */
    (Curl_cfree)(mem);
  }
```

[↑ Back to docs](memdebug_c_docs.md)

### `Curl_cmalloc`

```

  mem = (Curl_cmalloc)(size);
  if(mem) {
```

[↑ Back to docs](memdebug_c_docs.md)

### `Curl_crealloc`

```

  mem = (Curl_crealloc)(mem, size);
  if(source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `call`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `called`

```
   Though _exit() does not call atexit handlers such as this, LSAN's call to
   _exit() comes after the atexit handlers are called. curl/curl#6620 */
...
```

[↑ Back to docs](memdebug_c_docs.md)

### `calloc`

```

ALLOC_FUNC void *curl_dbg_calloc(size_t wanted_elements, size_t wanted_size,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `calls`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `char`

```
/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `check`

```
/* returns TRUE if this is not allowed! */
static bool countcheck(const char *func, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `cleanup`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `close`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)

### `closed`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)

### `comes`

```
   Though _exit() does not call atexit handlers such as this, LSAN's call to
   _exit() comes after the atexit handlers are called. curl/curl#6620 */
...
```

[↑ Back to docs](memdebug_c_docs.md)

### `const`

```
/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `conversion`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `could`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)

### `countcheck`

```
/* returns TRUE if this is not allowed! */
static bool countcheck(const char *func, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `countdown`

```
    else
      memsize--; /* countdown */

```

[↑ Back to docs](memdebug_c_docs.md)

### `crash`

```
#ifdef MEMDEBUG_LOG_SYNC
    /* Flush the log file after every line so the log is not lost in a crash */
    if(curl_dbg_logfile)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_accept`

```

curl_socket_t curl_dbg_accept(curl_socket_t s, void *saddr, void *saddrlen,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_calloc`

```

ALLOC_FUNC void *curl_dbg_calloc(size_t wanted_elements, size_t wanted_size,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_cleanup`

```
   _exit() comes after the atexit handlers are called. curl/curl#6620 */
static void curl_dbg_cleanup(void)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_fclose`

```

int curl_dbg_fclose(FILE *file, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_fdopen`

```

ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_fopen`

```

ALLOC_FUNC FILE *curl_dbg_fopen(const char *file, const char *mode,
                                int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_free`

```

void curl_dbg_free(void *ptr, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_log`

```

FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_logfile`

```

FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_malloc`

```

ALLOC_FUNC void *curl_dbg_malloc(size_t wantedsize,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_mark_sclose`

```
/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_memdebug`

```
/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_memlimit`

```
   successfully! */
void curl_dbg_memlimit(long limit)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_realloc`

```
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(void *ptr, size_t wantedsize,
                      int line, const char...
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_recv`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_sclose`

```
/* this is our own defined way to close sockets on *ALL* platforms */
int curl_dbg_sclose(curl_socket_t sockfd, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_send`

```

SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_socket`

```

curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_socketpair`

```
#ifdef HAVE_SOCKETPAIR
int curl_dbg_socketpair(int domain, int type, int protocol,
                       curl_socket_t socket_vector[2],
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_strdup`

```

ALLOC_FUNC char *curl_dbg_strdup(const char *str,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_dbg_wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                    int line, const ch...
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_off_t`

```
  union {
    curl_off_t o;
    double d;
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_socket_t`

```

curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `curl_socklen_t`

```
  struct sockaddr *addr = (struct sockaddr *)saddr;
  curl_socklen_t *addrlen = (curl_socklen_t *)saddrlen;

```

[↑ Back to docs](memdebug_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(wantedsize != 0);

```

[↑ Back to docs](memdebug_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `data`

```

#include "urldata.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `define`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `defined`

```

#if defined(_WIN32) && defined(UNICODE)
ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
```

[↑ Back to docs](memdebug_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `detected`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `disable`

```
#  pragma warning(push)
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
```

[↑ Back to docs](memdebug_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `does`

```
   on exit so the logfile must be closed explicitly or data could be lost.
   Though _exit() does not call atexit handlers such as this, LSAN's call t...
```

[↑ Back to docs](memdebug_c_docs.md)

### `domain`

```

curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `double`

```
    curl_off_t o;
    double d;
    void *p;
```

[↑ Back to docs](memdebug_c_docs.md)


## E

### `ENOMEM`

```
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
      return TRUE; /* RETURN ERROR! */
```

[↑ Back to docs](memdebug_c_docs.md)

### `ERROR`

```
      errno = ENOMEM;
      return TRUE; /* RETURN ERROR! */
    }
```

[↑ Back to docs](memdebug_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `else`

```
      curl_dbg_logfile = fopen(logname, FOPEN_WRITETEXT);
    else
      curl_dbg_logfile = stderr;
```

[↑ Back to docs](memdebug_c_docs.md)

### `enable`

```
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `endif`

```
      setbuf(curl_dbg_logfile, (char *)NULL);
#endif
  }
```

[↑ Back to docs](memdebug_c_docs.md)

### `errno`

```
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
      return TRUE; /* RETURN ERROR! */
```

[↑ Back to docs](memdebug_c_docs.md)

### `every`

```
#ifdef MEMDEBUG_LOG_SYNC
    /* Flush the log file after every line so the log is not lost in a crash */
    if(curl_dbg_logfile)
```

[↑ Back to docs](memdebug_c_docs.md)

### `exit`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `explicitly`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_c_docs.md)


## F

### `FALSE`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `FILE`

```

FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
```

[↑ Back to docs](memdebug_c_docs.md)

### `FOPEN_WRITETEXT`

```
    if(logname && *logname)
      curl_dbg_logfile = fopen(logname, FOPEN_WRITETEXT);
    else
```

[↑ Back to docs](memdebug_c_docs.md)

### `Flush`

```
#ifdef MEMDEBUG_LOG_SYNC
    /* Flush the log file after every line so the log is not lost in a crash */
    if(curl_dbg_logfile)
```

[↑ Back to docs](memdebug_c_docs.md)

### `For`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `faked`

```

/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `fclose`

```
     curl_dbg_logfile != stdout) {
    fclose(curl_dbg_logfile);
  }
```

[↑ Back to docs](memdebug_c_docs.md)

### `fdopen`

```

ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `fflush`

```
              source, line, func);
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
```

[↑ Back to docs](memdebug_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `filedes`

```

ALLOC_FUNC FILE *curl_dbg_fdopen(int filedes, const char *mode,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `filename`

```

/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
```

[↑ Back to docs](memdebug_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `flags`

```
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                            SEND_TYPE_ARG3 len, SEND_TYPE_ARG4 flags, int line,
       ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `fopen`

```
    if(logname && *logname)
      curl_dbg_logfile = fopen(logname, FOPEN_WRITETEXT);
    else
```

[↑ Back to docs](memdebug_c_docs.md)

### `for`

```
/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(voi...
```

[↑ Back to docs](memdebug_c_docs.md)

### `format`

```
/* this does the writing to the memory tracking log file */
void curl_dbg_log(const char *format, ...)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `fprintf`

```
      /* log to stderr also */
      fprintf(stderr, "LIMIT %s:%d %s reached memlimit\n",
              source, line, func);
```

[↑ Back to docs](memdebug_c_docs.md)

### `free`

```

void curl_dbg_free(void *ptr, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `from`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `func`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `function`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `functions`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `fwrite`

```
  if(nchars > 0)
    fwrite(buf, 1, (size_t)nchars, curl_dbg_logfile);

```

[↑ Back to docs](memdebug_c_docs.md)


## H

### `HAVE_SOCKETPAIR`

```

#ifdef HAVE_SOCKETPAIR
int curl_dbg_socketpair(int domain, int type, int protocol,
```

[↑ Back to docs](memdebug_c_docs.md)

### `handlers`

```
   on exit so the logfile must be closed explicitly or data could be lost.
   Though _exit() does not call atexit handlers such as this, LSAN's call t...
```

[↑ Back to docs](memdebug_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `hoping`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](memdebug_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `ifdef`

```

#ifdef CURLDEBUG

```

[↑ Back to docs](memdebug_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `instead`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `integral`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `internally`

```
{
  /* if source is NULL, then the call is made internally and this check
     should not be made */
```

[↑ Back to docs](memdebug_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_c_docs.md)


## L

### `LIMIT`

```
      /* log to file */
      curl_dbg_log("LIMIT %s:%d %s reached memlimit\n",
                   source, line, func);
```

[↑ Back to docs](memdebug_c_docs.md)

### `LOGLINE_BUFSIZE`

```

#define LOGLINE_BUFSIZE  1024

```

[↑ Back to docs](memdebug_c_docs.md)

### `LSAN`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `LeakSantizier`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `leak`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `least`

```

  /* alloc at least 64 bytes */
  size = sizeof(struct memdebug) + wantedsize;
```

[↑ Back to docs](memdebug_c_docs.md)

### `len`

```

/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
```

[↑ Back to docs](memdebug_c_docs.md)

### `libcurl`

```

/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `limit`

```
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `line`

```
#ifdef MEMDEBUG_LOG_SYNC
    /* Flush the log file after every line so the log is not lost in a crash */
    if(curl_dbg_logfile)
```

[↑ Back to docs](memdebug_c_docs.md)

### `log`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `logfile`

```

FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
```

[↑ Back to docs](memdebug_c_docs.md)

### `logging`

```

  mem = curl_dbg_malloc(len, 0, NULL); /* NULL prevents logging */
  if(mem)
```

[↑ Back to docs](memdebug_c_docs.md)

### `logname`

```
/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `long`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `lost`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)


## M

### `MEM`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `MEMDEBUG_LOG_SYNC`

```
      curl_dbg_logfile = stderr;
#ifdef MEMDEBUG_LOG_SYNC
    /* Flush the log file after every line so the log is not lost in a crash */
```

[↑ Back to docs](memdebug_c_docs.md)

### `MEMDEBUG_NODEFINES`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `made`

```
{
  /* if source is NULL, then the call is made internally and this check
     should not be made */
```

[↑ Back to docs](memdebug_c_docs.md)

### `malloc`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `mallocs`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `mark`

```

/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `means`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `meant`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `memcpy`

```
  if(mem)
    memcpy(mem, str, len);

```

[↑ Back to docs](memdebug_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `memlimit`

```
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `memsize`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `might`

```
              source, line, func);
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
```

[↑ Back to docs](memdebug_c_docs.md)

### `mode`

```

ALLOC_FUNC FILE *curl_dbg_fopen(const char *file, const char *mode,
                                int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `multithreaded`

```
 *
 * Do not use these with multithreaded test programs!
 */
```

[↑ Back to docs](memdebug_c_docs.md)

### `must`

```
/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be l...
```

[↑ Back to docs](memdebug_c_docs.md)

### `mvsnprintf`

```
  va_start(ap, format);
  nchars = mvsnprintf(buf, LOGLINE_BUFSIZE, format, ap);
  va_end(ap);
```

[↑ Back to docs](memdebug_c_docs.md)


## N

### `NULL`

```

FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
```

[↑ Back to docs](memdebug_c_docs.md)

### `Note`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `nchars`

```
  char *buf;
  int nchars;
  va_list ap;
```

[↑ Back to docs](memdebug_c_docs.md)

### `not`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `now`

```
              source, line, func);
      fflush(curl_dbg_logfile); /* because it might crash now */
      errno = ENOMEM;
```

[↑ Back to docs](memdebug_c_docs.md)

### `number`

```
static bool memlimit = FALSE; /* enable memory limit */
static long memsize = 0;  /* set number of mallocs allowed */

```

[↑ Back to docs](memdebug_c_docs.md)


## O

### `offsetof`

```
  if(ptr)
    mem = (void *)((char *)ptr - offsetof(struct memdebug, mem));

```

[↑ Back to docs](memdebug_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](memdebug_c_docs.md)

### `our`

```
/* returns TRUE if this is not allowed! */
static bool countcheck(const char *func, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `own`

```
    else
      memsize--; /* countdown */

```

[↑ Back to docs](memdebug_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `performs`

```
/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(voi...
```

[↑ Back to docs](memdebug_c_docs.md)

### `perl`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_c_docs.md)

### `platforms`

```

/* this is our own defined way to close sockets on *ALL* platforms */
int curl_dbg_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `pointer`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `pop`

```
#ifdef __INTEL_COMPILER
#  pragma warning(pop)
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `pragma`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:1684)
```

[↑ Back to docs](memdebug_c_docs.md)

### `prevents`

```

  mem = curl_dbg_malloc(len, 0, NULL); /* NULL prevents logging */
  if(mem)
```

[↑ Back to docs](memdebug_c_docs.md)

### `programs`

```
 *
 * Do not use these with multithreaded test programs!
 */
```

[↑ Back to docs](memdebug_c_docs.md)

### `protocol`

```

curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `provide`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `ptr`

```
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(void *ptr, size_t wantedsize,
                      int line, const char...
```

[↑ Back to docs](memdebug_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `push`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:1684)
```

[↑ Back to docs](memdebug_c_docs.md)


## R

### `RECV`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RECV_TYPE_ARG1`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RECV_TYPE_ARG2`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RECV_TYPE_ARG3`

```
RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int line...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RECV_TYPE_ARG4`

```
RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int line...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RECV_TYPE_RETV`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `RETURN`

```
      errno = ENOMEM;
      return TRUE; /* RETURN ERROR! */
    }
```

[↑ Back to docs](memdebug_c_docs.md)

### `reached`

```
      /* log to file */
      curl_dbg_log("LIMIT %s:%d %s reached memlimit\n",
                   source, line, func);
```

[↑ Back to docs](memdebug_c_docs.md)

### `real`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `realloc`

```

/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
```

[↑ Back to docs](memdebug_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `record`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `recv`

```

RECV_TYPE_RETV curl_dbg_recv(RECV_TYPE_ARG1 sockfd, RECV_TYPE_ARG2 buf,
                            RECV_TYPE_ARG3 len, RECV_TYPE_ARG4 flags, int lin...
```

[↑ Back to docs](memdebug_c_docs.md)

### `redefine`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `registered`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `registered_cleanup`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `remain`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `requirements`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `return`

```

/* This function sets the number of malloc() calls that should return
   successfully! */
```

[↑ Back to docs](memdebug_c_docs.md)

### `returns`

```

/* returns TRUE if this is not allowed! */
static bool countcheck(const char *func, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)


## S

### `SEND`

```

SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_QUAL_ARG2`

```
SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                            SEND_TY...
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_TYPE_ARG1`

```

SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_TYPE_ARG2`

```
SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                            SEND_TY...
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_TYPE_ARG3`

```
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                            SEND_TYPE_ARG3 len, SEND_TYPE_ARG4 flags, int line,
       ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_TYPE_ARG4`

```
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
                            SEND_TYPE_ARG3 len, SEND_TYPE_ARG4 flags, int line,
       ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `SEND_TYPE_RETV`

```

SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
```

[↑ Back to docs](memdebug_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `saddr`

```

curl_socket_t curl_dbg_accept(curl_socket_t s, void *saddr, void *saddrlen,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `saddrlen`

```

curl_socket_t curl_dbg_accept(curl_socket_t s, void *saddr, void *saddrlen,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `same`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `sclose`

```
/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `scripts`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `send`

```

SEND_TYPE_RETV curl_dbg_send(SEND_TYPE_ARG1 sockfd,
                            SEND_QUAL_ARG2 SEND_TYPE_ARG2 buf,
```

[↑ Back to docs](memdebug_c_docs.md)

### `separate`

```

/* separate function to allow libcurl to mark a "faked" close */
void curl_dbg_mark_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `setbuf`

```
    if(curl_dbg_logfile)
      setbuf(curl_dbg_logfile, (char *)NULL);
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `sets`

```

/* this sets the log filename */
void curl_dbg_memdebug(const char *logname)
```

[↑ Back to docs](memdebug_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `simple`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `size`

```
struct memdebug {
  size_t size;
  union {
```

[↑ Back to docs](memdebug_c_docs.md)

### `size_t`

```
struct memdebug {
  size_t size;
  union {
```

[↑ Back to docs](memdebug_c_docs.md)

### `sized`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)

### `sizeof`

```
  /* alloc at least 64 bytes */
  size = sizeof(struct memdebug) + wantedsize;

```

[↑ Back to docs](memdebug_c_docs.md)

### `sockaddr`

```
{
  struct sockaddr *addr = (struct sockaddr *)saddr;
  curl_socklen_t *addrlen = (curl_socklen_t *)saddrlen;
```

[↑ Back to docs](memdebug_c_docs.md)

### `socket`

```

curl_socket_t curl_dbg_socket(int domain, int type, int protocol,
                             int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `socket_vector`

```
int curl_dbg_socketpair(int domain, int type, int protocol,
                       curl_socket_t socket_vector[2],
                       int line, co...
```

[↑ Back to docs](memdebug_c_docs.md)

### `socketpair`

```
#ifdef HAVE_SOCKETPAIR
int curl_dbg_socketpair(int domain, int type, int protocol,
                       curl_socket_t socket_vector[2],
```

[↑ Back to docs](memdebug_c_docs.md)

### `sockets`

```

/* this is our own defined way to close sockets on *ALL* platforms */
int curl_dbg_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `sockfd`

```
{
  curl_socket_t sockfd;

```

[↑ Back to docs](memdebug_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `some`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `source`

```
/* returns TRUE if this is not allowed! */
static bool countcheck(const char *func, int line, const char *source)
{
```

[↑ Back to docs](memdebug_c_docs.md)

### `space`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `standard`

```

#define MEMDEBUG_NODEFINES /* do not redefine the standard functions */

```

[↑ Back to docs](memdebug_c_docs.md)

### `static`

```
FILE *curl_dbg_logfile = NULL;
static bool registered_cleanup = FALSE; /* atexit registered cleanup */
static bool memlimit = FALSE; /* enable memory ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `stderr`

```
  if(curl_dbg_logfile &&
     curl_dbg_logfile != stderr &&
     curl_dbg_logfile != stdout) {
```

[↑ Back to docs](memdebug_c_docs.md)

### `stdout`

```
     curl_dbg_logfile != stderr &&
     curl_dbg_logfile != stdout) {
    fclose(curl_dbg_logfile);
```

[↑ Back to docs](memdebug_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `strdup`

```

ALLOC_FUNC char *curl_dbg_strdup(const char *str,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `strictest`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `strlen`

```

  len = strlen(str) + 1;

```

[↑ Back to docs](memdebug_c_docs.md)

### `struct`

```

struct memdebug {
  size_t size;
```

[↑ Back to docs](memdebug_c_docs.md)

### `successfully`

```
/* This function sets the number of malloc() calls that should return
   successfully! */
void curl_dbg_memlimit(long limit)
```

[↑ Back to docs](memdebug_c_docs.md)

### `such`

```
   on exit so the logfile must be closed explicitly or data could be lost.
   Though _exit() does not call atexit handlers such as this, LSAN's call t...
```

[↑ Back to docs](memdebug_c_docs.md)


## T

### `TRUE`

```
  if(!memlimit) {
    memlimit = TRUE;
    memsize = limit;
```

[↑ Back to docs](memdebug_c_docs.md)

### `That`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `Though`

```
   on exit so the logfile must be closed explicitly or data could be lost.
   Though _exit() does not call atexit handlers such as this, LSAN's call t...
```

[↑ Back to docs](memdebug_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `test`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `that`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `them`

```
 * remain so. For advanced analysis, record a log file and write perl scripts
 * to analyze them!
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `then`

```
{
  /* if source is NULL, then the call is made internally and this check
     should not be made */
```

[↑ Back to docs](memdebug_c_docs.md)

### `these`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `they`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `thing`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)

### `to`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `tracking`

```

/* this does the writing to the memory tracking log file */
void curl_dbg_log(const char *format, ...)
```

[↑ Back to docs](memdebug_c_docs.md)

### `type`

```
#  pragma warning(disable:1684)
   /* 1684: conversion from pointer to same-sized integral type */
#endif
```

[↑ Back to docs](memdebug_c_docs.md)


## U

### `UNICODE`

```

#if defined(_WIN32) && defined(UNICODE)
ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
```

[↑ Back to docs](memdebug_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](memdebug_c_docs.md)

### `union`

```
  size_t size;
  union {
    curl_off_t o;
```

[↑ Back to docs](memdebug_c_docs.md)

### `unsigned`

```
    curl_dbg_log("SEND %s:%d send(%lu) = %ld\n",
                source, line, (unsigned long)len, (long)rc);
  return rc;
```

[↑ Back to docs](memdebug_c_docs.md)

### `urldata`

```

#include "urldata.h"

```

[↑ Back to docs](memdebug_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `user_size`

```
  struct memdebug *mem;
  size_t size, user_size;

```

[↑ Back to docs](memdebug_c_docs.md)


## V

### `va_end`

```
  nchars = mvsnprintf(buf, LOGLINE_BUFSIZE, format, ap);
  va_end(ap);

```

[↑ Back to docs](memdebug_c_docs.md)

### `va_list`

```
  int nchars;
  va_list ap;

```

[↑ Back to docs](memdebug_c_docs.md)

### `va_start`

```

  va_start(ap, format);
  nchars = mvsnprintf(buf, LOGLINE_BUFSIZE, format, ap);
```

[↑ Back to docs](memdebug_c_docs.md)

### `very`

```
/*
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scri...
```

[↑ Back to docs](memdebug_c_docs.md)

### `void`

```
    double d;
    void *p;
  } mem[1];
```

[↑ Back to docs](memdebug_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](memdebug_c_docs.md)

### `wanted_elements`

```

ALLOC_FUNC void *curl_dbg_calloc(size_t wanted_elements, size_t wanted_size,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `wanted_size`

```

ALLOC_FUNC void *curl_dbg_calloc(size_t wanted_elements, size_t wanted_size,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `wantedsize`

```

ALLOC_FUNC void *curl_dbg_malloc(size_t wantedsize,
                                 int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `warning`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:1684)
```

[↑ Back to docs](memdebug_c_docs.md)

### `waste`

```
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
};
```

[↑ Back to docs](memdebug_c_docs.md)

### `way`

```

/* this is our own defined way to close sockets on *ALL* platforms */
int curl_dbg_sclose(curl_socket_t sockfd, int line, const char *source)
```

[↑ Back to docs](memdebug_c_docs.md)

### `wchar_t`

```
#if defined(_WIN32) && defined(UNICODE)
ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                    int line, const ch...
```

[↑ Back to docs](memdebug_c_docs.md)

### `wcsdup`

```
#if defined(_WIN32) && defined(UNICODE)
ALLOC_FUNC wchar_t *curl_dbg_wcsdup(const wchar_t *str,
                                    int line, const ch...
```

[↑ Back to docs](memdebug_c_docs.md)

### `wcslen`

```

  wsiz = wcslen(str) + 1;
  bsiz = wsiz * sizeof(wchar_t);
```

[↑ Back to docs](memdebug_c_docs.md)

### `when`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](memdebug_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](memdebug_c_docs.md)

### `with`

```
  } mem[1];
  /* I am hoping this is the thing with the strictest alignment
   * requirements. That also means we waste some space :-( */
```

[↑ Back to docs](memdebug_c_docs.md)

### `work`

```
/* We provide a realloc() that accepts a NULL as pointer, which then
   performs a malloc(). In order to work with ares. */
void *curl_dbg_realloc(voi...
```

[↑ Back to docs](memdebug_c_docs.md)

### `write`

```
 * Note that these debug functions are very simple and they are meant to
 * remain so. For advanced analysis, record a log file and write perl scripts...
```

[↑ Back to docs](memdebug_c_docs.md)

### `writing`

```

/* this does the writing to the memory tracking log file */
void curl_dbg_log(const char *format, ...)
```

[↑ Back to docs](memdebug_c_docs.md)

### `wsiz`

```
  wchar_t *mem;
  size_t wsiz, bsiz;

```

[↑ Back to docs](memdebug_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](memdebug_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](memdebug_c_docs.md)


## _

### `_exit`

```

/* LeakSantizier (LSAN) calls _exit() instead of exit() when a leak is detected
   on exit so the logfile must be closed explicitly or data could be ...
```

[↑ Back to docs](memdebug_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
