# Keywords Index: amigaos.c

**Source:** `third_party/curl/lib/amigaos.c`
**Total Keywords:** 230

---


## A

### `ADD2EXIT`

```
#ifdef __libnix__
ADD2EXIT(Curl_amiga_cleanup, -50);
#endif
```

[↑ Back to docs](amigaos_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](amigaos_c_docs.md)

### `AmiSSL`

```
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
```

[↑ Back to docs](amigaos_c_docs.md)

### `Amiga`

```
/*
 * AmigaOS 4.x specific code
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `AmigaOS`

```
/*
 * AmigaOS 4.x specific code
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `Assumes`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `actioned`

```
  int r = WaitSelect(nfds, readfds, writefds, errorfds, timeout, 0);
  /* Ensure Ctrl-C signal is actioned */
  if((r == -1) && (SOCKERRNO == EINTR))
```

[↑ Back to docs](amigaos_c_docs.md)

### `allocates`

```
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 * allocates memory also.
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `amigaos`

```
#include "hostip.h"
#include "amigaos.h"

```

[↑ Back to docs](amigaos_c_docs.md)

### `amitcp`

```
#  elif !defined(USE_AMISSL)
#    include <amitcp/socketbasetags.h>
#  endif
```

[↑ Back to docs](amigaos_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `atexit`

```

      atexit(Curl_amiga_cleanup);

```

[↑ Back to docs](amigaos_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## B

### `Because`

```
/*
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
```

[↑ Back to docs](amigaos_c_docs.md)

### `base`

```
#  if defined(__amigaos4__)
#    include <bsdsocket/socketbasetags.h>
#  elif !defined(USE_AMISSL)
```

[↑ Back to docs](amigaos_c_docs.md)

### `based`

```
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `baseline`

```
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * we replace it completely with our own as to not complicate the baseline
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](amigaos_c_docs.md)

### `because`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `bsdsocket`

```
#  if defined(__amigaos4__)
#    include <bsdsocket/socketbasetags.h>
#  elif !defined(USE_AMISSL)
```

[↑ Back to docs](amigaos_c_docs.md)

### `buf`

```
    LONG h_errnop = 0;
    struct hostent *buf;

```

[↑ Back to docs](amigaos_c_docs.md)

### `build`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `builds`

```
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
```

[↑ Back to docs](amigaos_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURLE_FAILED_INIT`

```

  return CURLE_FAILED_INIT;
}
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURLE_OK`

```

      return CURLE_OK;
    }
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURLRES_AMIGA`

```

#ifdef CURLRES_AMIGA
/*
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURLRES_THREADED`

```
  else {
    #ifdef CURLRES_THREADED
    /* gethostbyname() is not thread safe, so we need to reopen bsdsocket
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURL_HOSTENT_SIZE`

```

    buf = calloc(1, CURL_HOSTENT_SIZE);
    if(buf) {
```

[↑ Back to docs](amigaos_c_docs.md)

### `CURLcode`

```

CURLcode Curl_amiga_init(void)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `CloseLibrary`

```
    }
    CloseLibrary(base);
  }
```

[↑ Back to docs](amigaos_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `Ctrl`

```
  int r = WaitSelect(nfds, readfds, writefds, errorfds, timeout, 0);
  /* Ensure Ctrl-C signal is actioned */
  if((r == -1) && (SOCKERRNO == EINTR))
```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_addrinfo`

```

struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname,
                                          int port)
```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_amiga_cleanup`

```

      atexit(Curl_amiga_cleanup);

```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_amiga_init`

```

CURLcode Curl_amiga_init(void)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_amiga_select`

```
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout...
```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_he2ai`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `Curl_ipv4_resolve_r`

```
/*
 * hostip4.c - Curl_ipv4_resolve_r() replacement code
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `calloc`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `cases`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `char`

```

struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname,
                                          int port)
```

[↑ Back to docs](amigaos_c_docs.md)

### `clib2`

```
 * - newlib networking
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
```

[↑ Back to docs](amigaos_c_docs.md)

### `code`

```
/*
 * AmigaOS 4.x specific code
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `compile`

```
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `completely`

```
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * we replace it completely with our own as to not complicate the baseline
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `complicate`

```
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * we replace it completely with our own as to not complicate the baseline
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `considered`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `const`

```

struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname,
                                          int port)
```

[↑ Back to docs](amigaos_c_docs.md)

### `context`

```
    /* gethostbyname() is not thread safe, so we need to reopen bsdsocket
     * on the thread's context
     */
```

[↑ Back to docs](amigaos_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](amigaos_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](amigaos_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](amigaos_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `Data`

```
  if(__CurlISocket) {
    struct Library *base = __CurlISocket->Data.LibBase;
    DropInterface((struct Interface *)__CurlISocket);
```

[↑ Back to docs](amigaos_c_docs.md)

### `DropInterface`

```
    struct Library *base = __CurlISocket->Data.LibBase;
    DropInterface((struct Interface *)__CurlISocket);
    CloseLibrary(base);
```

[↑ Back to docs](amigaos_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `define`

```
#ifdef HAVE_PROTO_BSDSOCKET_H
#  if defined(__amigaos4__)
#    include <bsdsocket/socketbasetags.h>
```

[↑ Back to docs](amigaos_c_docs.md)

### `defined`

```
#ifdef HAVE_PROTO_BSDSOCKET_H
#  if defined(__amigaos4__)
#    include <bsdsocket/socketbasetags.h>
```

[↑ Back to docs](amigaos_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `detected`

```
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `different`

```
/*
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
```

[↑ Back to docs](amigaos_c_docs.md)

### `direct`

```
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
```

[↑ Back to docs](amigaos_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](amigaos_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## E

### `EINTR`

```
  /* Ensure Ctrl-C signal is actioned */
  if((r == -1) && (SOCKERRNO == EINTR))
    raise(SIGINT);
```

[↑ Back to docs](amigaos_c_docs.md)

### `ERROR`

```
                    TAG_DONE)) {
    __request("SocketBaseTags ERROR");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](amigaos_c_docs.md)

### `Each`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `Ensure`

```
  int r = WaitSelect(nfds, readfds, writefds, errorfds, timeout, 0);
  /* Ensure Ctrl-C signal is actioned */
  if((r == -1) && (SOCKERRNO == EINTR))
```

[↑ Back to docs](amigaos_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `elif`

```
#    include <bsdsocket/socketbasetags.h>
#  elif !defined(USE_AMISSL)
#    include <amitcp/socketbasetags.h>
```

[↑ Back to docs](amigaos_c_docs.md)

### `else`

```
  }
  else {
    #ifdef CURLRES_THREADED
```

[↑ Back to docs](amigaos_c_docs.md)

### `enabled`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `endif`

```
#    include <amitcp/socketbasetags.h>
#  endif
#  ifdef __libnix__
```

[↑ Back to docs](amigaos_c_docs.md)

### `errno`

```
  if(SocketFeatures & HAVE_BSDSOCKET_GETHOSTBYNAME_R) {
    LONG h_errnop = 0;
    struct hostent *buf;
```

[↑ Back to docs](amigaos_c_docs.md)

### `errorfds`

```
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `extern`

```
struct Library *SocketBase = NULL;
extern int errno, h_errno;

```

[↑ Back to docs](amigaos_c_docs.md)


## F

### `fallback`

```
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
 * gethos...
```

[↑ Back to docs](amigaos_c_docs.md)

### `fd_set`

```
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout...
```

[↑ Back to docs](amigaos_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](amigaos_c_docs.md)

### `following`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `free`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## G

### `GetInterface`

```
  if(base) {
    ISocket = (struct SocketIFace *)GetInterface(base, "main", 1, NULL);
    if(ISocket) {
```

[↑ Back to docs](amigaos_c_docs.md)

### `gethostbyname`

```
 *
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
```

[↑ Back to docs](amigaos_c_docs.md)

### `gethostbyname_r`

```
 *
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
```

[↑ Back to docs](amigaos_c_docs.md)


## H

### `HAVE_BSDSOCKET_GETADDRINFO`

```
#define HAVE_BSDSOCKET_GETHOSTBYNAME_R 0x01
#define HAVE_BSDSOCKET_GETADDRINFO     0x02

```

[↑ Back to docs](amigaos_c_docs.md)

### `HAVE_BSDSOCKET_GETHOSTBYNAME_R`

```

#define HAVE_BSDSOCKET_GETHOSTBYNAME_R 0x01
#define HAVE_BSDSOCKET_GETADDRINFO     0x02
```

[↑ Back to docs](amigaos_c_docs.md)

### `HAVE_PROTO_BSDSOCKET_H`

```

#ifdef HAVE_PROTO_BSDSOCKET_H
#  if defined(__amigaos4__)
```

[↑ Back to docs](amigaos_c_docs.md)

### `h_errno`

```
  if(SocketFeatures & HAVE_BSDSOCKET_GETHOSTBYNAME_R) {
    LONG h_errnop = 0;
    struct hostent *buf;
```

[↑ Back to docs](amigaos_c_docs.md)

### `h_errnop`

```
  if(SocketFeatures & HAVE_BSDSOCKET_GETHOSTBYNAME_R) {
    LONG h_errnop = 0;
    struct hostent *buf;
```

[↑ Back to docs](amigaos_c_docs.md)

### `handle`

```
/*
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
```

[↑ Back to docs](amigaos_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `hostent`

```
  struct Curl_addrinfo *ai = NULL;
  struct hostent *h;
  struct SocketIFace *ISocket = __CurlISocket;
```

[↑ Back to docs](amigaos_c_docs.md)

### `hostip`

```

#include "hostip.h"
#include "amigaos.h"
```

[↑ Back to docs](amigaos_c_docs.md)

### `hostip4`

```
/*
 * hostip4.c - Curl_ipv4_resolve_r() replacement code
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `hostname`

```

struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname,
                                          int port)
```

[↑ Back to docs](amigaos_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## I

### `ISocket`

```

static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;
```

[↑ Back to docs](amigaos_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `Interface`

```
  if(base) {
    ISocket = (struct SocketIFace *)GetInterface(base, "main", 1, NULL);
    if(ISocket) {
```

[↑ Back to docs](amigaos_c_docs.md)

### `ifdef`

```

#ifdef __AMIGA__

```

[↑ Back to docs](amigaos_c_docs.md)

### `ifndef`

```

#ifndef __libnix__
  atexit(Curl_amiga_cleanup);
```

[↑ Back to docs](amigaos_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](amigaos_c_docs.md)

### `int`

```
static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;

```

[↑ Back to docs](amigaos_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## L

### `LONG`

```
    if(ISocket) {
      ULONG enabled = 0;

```

[↑ Back to docs](amigaos_c_docs.md)

### `LibBase`

```
  if(__CurlISocket) {
    struct Library *base = __CurlISocket->Data.LibBase;
    DropInterface((struct Interface *)__CurlISocket);
```

[↑ Back to docs](amigaos_c_docs.md)

### `Library`

```
  struct SocketIFace *ISocket;
  struct Library *base = OpenLibrary("bsdsocket.library", 4);

```

[↑ Back to docs](amigaos_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `Logic`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](amigaos_c_docs.md)

### `library`

```
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
```

[↑ Back to docs](amigaos_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)


## M

### `main`

```
  if(base) {
    ISocket = (struct SocketIFace *)GetInterface(base, "main", 1, NULL);
    if(ISocket) {
```

[↑ Back to docs](amigaos_c_docs.md)

### `malloc`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](amigaos_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](amigaos_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `msg`

```
#ifdef __libnix__
void __request(const char *msg);
#else
```

[↑ Back to docs](amigaos_c_docs.md)


## N

### `NULL`

```

static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;
```

[↑ Back to docs](amigaos_c_docs.md)

### `need`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `needs`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `networking`

```
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
 * - clib2 networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `newlib`

```
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
 * - clib2 networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `nfds`

```
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout...
```

[↑ Back to docs](amigaos_c_docs.md)

### `not`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)


## O

### `OS3`

```
/*
 * Amiga OS3 specific code
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `OpenLibrary`

```
  struct SocketIFace *ISocket;
  struct Library *base = OpenLibrary("bsdsocket.library", 4);

```

[↑ Back to docs](amigaos_c_docs.md)

### `open`

```
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
 * gethos...
```

[↑ Back to docs](amigaos_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `otherwise`

```
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
 * gethos...
```

[↑ Back to docs](amigaos_c_docs.md)

### `our`

```
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * we replace it completely with our own as to not complicate the baseline
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `own`

```
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * we replace it completely with our own as to not complicate the baseline
 *...
```

[↑ Back to docs](amigaos_c_docs.md)


## P

### `Printf`

```
#else
# define __request(msg)       Printf(msg "\n\a")
#endif
```

[↑ Back to docs](amigaos_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](amigaos_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](amigaos_c_docs.md)

### `port`

```
struct Curl_addrinfo *Curl_ipv4_resolve_r(const char *hostname,
                                          int port)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `proto`

```

#include <proto/bsdsocket.h>

```

[↑ Back to docs](amigaos_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)


## R

### `raise`

```
  if((r == -1) && (SOCKERRNO == EINTR))
    raise(SIGINT);
  return r;
```

[↑ Back to docs](amigaos_c_docs.md)

### `readfds`

```
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout...
```

[↑ Back to docs](amigaos_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `reopen`

```
    #ifdef CURLRES_THREADED
    /* gethostbyname() is not thread safe, so we need to reopen bsdsocket
     * on the thread's context
```

[↑ Back to docs](amigaos_c_docs.md)

### `replace`

```
/*
 * hostip4.c - Curl_ipv4_resolve_r() replacement code
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `replacement`

```
/*
 * hostip4.c - Curl_ipv4_resolve_r() replacement code
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `resolver`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `return`

```

      return CURLE_OK;
    }
```

[↑ Back to docs](amigaos_c_docs.md)

### `running`

```
  if(!SocketBase) {
    __request("No TCP/IP Stack running!");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](amigaos_c_docs.md)

### `runtime`

```
/*
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
```

[↑ Back to docs](amigaos_c_docs.md)


## S

### `SBTC_CAN_SHARE_LIBRARY_BASES`

```

      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
```

[↑ Back to docs](amigaos_c_docs.md)

### `SBTC_ERRNOPTR`

```

  if(SocketBaseTags(SBTM_SETVAL(SBTC_ERRNOPTR(sizeof(errno))), (ULONG) &errno,
                    SBTM_SETVAL(SBTC_LOGTAGPTR), (ULONG) "curl",
```

[↑ Back to docs](amigaos_c_docs.md)

### `SBTC_HAVE_GETHOSTADDR_R_API`

```
      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
...
```

[↑ Back to docs](amigaos_c_docs.md)

### `SBTC_LOGTAGPTR`

```
  if(SocketBaseTags(SBTM_SETVAL(SBTC_ERRNOPTR(sizeof(errno))), (ULONG) &errno,
                    SBTM_SETVAL(SBTC_LOGTAGPTR), (ULONG) "curl",
      ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `SBTM_GETREF`

```
      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
...
```

[↑ Back to docs](amigaos_c_docs.md)

### `SBTM_SETVAL`

```

      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
```

[↑ Back to docs](amigaos_c_docs.md)

### `SIGINT`

```
  if((r == -1) && (SOCKERRNO == EINTR))
    raise(SIGINT);
  return r;
```

[↑ Back to docs](amigaos_c_docs.md)

### `SOCKERRNO`

```
  /* Ensure Ctrl-C signal is actioned */
  if((r == -1) && (SOCKERRNO == EINTR))
    raise(SIGINT);
```

[↑ Back to docs](amigaos_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `STRPTR`

```
    if(buf) {
      h = gethostbyname_r((STRPTR)hostname, buf,
                          (char *)buf + sizeof(struct hostent),
```

[↑ Back to docs](amigaos_c_docs.md)

### `SocketBase`

```

      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
```

[↑ Back to docs](amigaos_c_docs.md)

### `SocketBaseTags`

```

      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
```

[↑ Back to docs](amigaos_c_docs.md)

### `SocketFeatures`

```
static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;

```

[↑ Back to docs](amigaos_c_docs.md)

### `SocketIFace`

```

static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;
```

[↑ Back to docs](amigaos_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](amigaos_c_docs.md)

### `Stack`

```
  if(!SocketBase) {
    __request("No TCP/IP Stack running!");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](amigaos_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `safe`

```
 * we replace it completely with our own as to not complicate the baseline
 * code. Assumes malloc/calloc/free are thread safe because Curl_he2ai()
 *...
```

[↑ Back to docs](amigaos_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `signal`

```
#ifdef USE_AMISSL
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
```

[↑ Back to docs](amigaos_c_docs.md)

### `sizeof`

```
      h = gethostbyname_r((STRPTR)hostname, buf,
                          (char *)buf + sizeof(struct hostent),
                          CURL_HOSTEN...
```

[↑ Back to docs](amigaos_c_docs.md)

### `socketbasetags`

```
#  if defined(__amigaos4__)
#    include <bsdsocket/socketbasetags.h>
#  elif !defined(USE_AMISSL)
```

[↑ Back to docs](amigaos_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `specific`

```
/*
 * AmigaOS 4.x specific code
 */
```

[↑ Back to docs](amigaos_c_docs.md)

### `stabs`

```
#  ifdef __libnix__
#    include <stabs.h>
#  endif
```

[↑ Back to docs](amigaos_c_docs.md)

### `static`

```

static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;
```

[↑ Back to docs](amigaos_c_docs.md)

### `struct`

```

static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;
```

[↑ Back to docs](amigaos_c_docs.md)


## T

### `TAG_DONE`

```
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
                     TAG_DONE);

```

[↑ Back to docs](amigaos_c_docs.md)

### `TCP`

```
  if(!SocketBase) {
    __request("No TCP/IP Stack running!");
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](amigaos_c_docs.md)

### `TRUE`

```

      SocketBaseTags(SBTM_SETVAL(SBTC_CAN_SHARE_LIBRARY_BASES), TRUE,
                     SBTM_GETREF(SBTC_HAVE_GETHOSTADDR_R_API), (ULONG)&enabled,
```

[↑ Back to docs](amigaos_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `that`

```
 *
 * Logic that needs to be considered are the following build cases:
 * - newlib networking
```

[↑ Back to docs](amigaos_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)

### `thread`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `threaded`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `time`

```
/*
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
```

[↑ Back to docs](amigaos_c_docs.md)

### `timeout`

```
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `timeval`

```
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout)
{
```

[↑ Back to docs](amigaos_c_docs.md)

### `try`

```
 *
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
```

[↑ Back to docs](amigaos_c_docs.md)


## U

### `ULONG`

```
    if(ISocket) {
      ULONG enabled = 0;

```

[↑ Back to docs](amigaos_c_docs.md)

### `USE_AMISSL`

```
#    include <bsdsocket/socketbasetags.h>
#  elif !defined(USE_AMISSL)
#    include <amitcp/socketbasetags.h>
```

[↑ Back to docs](amigaos_c_docs.md)

### `uint32`

```
static struct SocketIFace *__CurlISocket = NULL;
static uint32 SocketFeatures = 0;

```

[↑ Back to docs](amigaos_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `using`

```
    #else
    /* not using threaded resolver - safe to use this as-is */
    h = gethostbyname(hostname);
```

[↑ Back to docs](amigaos_c_docs.md)

### `usually`

```
 * - clib2 networking
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
```

[↑ Back to docs](amigaos_c_docs.md)


## V

### `void`

```

CURLcode Curl_amiga_init(void)
{
```

[↑ Back to docs](amigaos_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](amigaos_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](amigaos_c_docs.md)

### `WaitSelect`

```
{
  int r = WaitSelect(nfds, readfds, writefds, errorfds, timeout, 0);
  /* Ensure Ctrl-C signal is actioned */
```

[↑ Back to docs](amigaos_c_docs.md)

### `With`

```
 *
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
```

[↑ Back to docs](amigaos_c_docs.md)

### `was`

```
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `what`

```
 * Because we need to handle the different cases in hostip4.c at runtime,
 * not at compile-time, based on what was detected in Curl_amiga_init(),
 * ...
```

[↑ Back to docs](amigaos_c_docs.md)

### `where`

```
 *
 * With the threaded resolver enabled, try to use gethostbyname_r() where
 * available, otherwise (re)open bsdsocket.library and fallback to
```

[↑ Back to docs](amigaos_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](amigaos_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](amigaos_c_docs.md)

### `with`

```
 * - direct bsdsocket.library networking (usually AmiSSL builds)
 * Each with the threaded resolver enabled or not.
 *
```

[↑ Back to docs](amigaos_c_docs.md)

### `writefds`

```
#include <signal.h>
int Curl_amiga_select(int nfds, fd_set *readfds, fd_set *writefds,
                      fd_set *errorfds, struct timeval *timeout...
```

[↑ Back to docs](amigaos_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](amigaos_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](amigaos_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
