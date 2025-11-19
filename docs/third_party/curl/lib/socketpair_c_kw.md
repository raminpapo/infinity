# Keywords Index: socketpair.c

**Source:** `third_party/curl/lib/socketpair.c`
**Total Keywords:** 230

---


## A

### `AF_INET`

```

  listener = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
  if(listener == CURL_SOCKET_BAD)
```

[↑ Back to docs](socketpair_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_c_docs.md)

### `accept`

```

  /* use non-blocking accept to make sure we do not block forever */
  if(curlx_nonblock(listener, TRUE) < 0)
```

[↑ Back to docs](socketpair_c_docs.md)

### `addr`

```
  union {
    struct sockaddr_in inaddr;
    struct sockaddr addr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `addrlen`

```
  curl_socket_t listener;
  curl_socklen_t addrlen = sizeof(a.inaddr);
  int reuse = 1;
```

[↑ Back to docs](socketpair_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_c_docs.md)

### `before`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "timeval.h"  /* needed before select.h */
#include "select.h"   /* for Curl_poll */
```

[↑ Back to docs](socketpair_c_docs.md)

### `bind`

```
#endif
  if(bind(listener, &a.addr, sizeof(a.inaddr)) == -1)
    goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `block`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `blocking`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `bool`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `both`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `break`

```
        goto error;
      break;
    } while(1);
```

[↑ Back to docs](socketpair_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```

#ifndef CURL_DISABLE_SOCKETPAIR
#ifdef HAVE_SOCKETPAIR
```

[↑ Back to docs](socketpair_c_docs.md)

### `CURL_SOCKET_BAD`

```
  if(efd == -1) {
    socks[0] = socks[1] = CURL_SOCKET_BAD;
    return -1;
```

[↑ Back to docs](socketpair_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_eventfd`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_now`

```
  else {
    struct curltime start = Curl_now();
    char rnd[9];
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_pipe`

```

int Curl_pipe(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_poll`

```
#include "timeval.h"  /* needed before select.h */
#include "select.h"   /* for Curl_poll */

```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_rand`

```

    if(Curl_rand(NULL, (unsigned char *)rnd, sizeof(rnd)))
      goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_socketpair`

```
#ifdef HAVE_SOCKETPAIR
int Curl_socketpair(int domain, int type, int protocol,
                    curl_socket_t socks[2], bool nonblocking)
```

[↑ Back to docs](socketpair_c_docs.md)

### `Curl_timediff`

```
        /* Do not block forever */
        if(Curl_timediff(Curl_now(), start) > (60 * 1000))
          goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `char`

```
    if(setsockopt(listener, SOL_SOCKET, SO_EXCLUSIVEADDRUSE,
                  (char *)&exclusive, (curl_socklen_t)sizeof(exclusive)) == -1)
      got...
```

[↑ Back to docs](socketpair_c_docs.md)

### `check`

```
    char rnd[9];
    char check[sizeof(rnd)];
    char *p = &check[0];
```

[↑ Back to docs](socketpair_c_docs.md)

### `close`

```
     fcntl(socks[1], F_SETFD, FD_CLOEXEC) ) {
    close(socks[0]);
    close(socks[1]);
```

[↑ Back to docs](socketpair_c_docs.md)

### `codes`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `connect`

```
    goto error;
  if(connect(socks[0], &a.addr, sizeof(a.inaddr)) == -1)
    goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `continue`

```
          ) {
          continue;
        }
```

[↑ Back to docs](socketpair_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `correct`

```
    swrite(socks[0], rnd, sizeof(rnd));
    /* verify that we read the correct data */
    do {
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl_socket_t`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `curl_socklen_t`

```
  curl_socket_t listener;
  curl_socklen_t addrlen = sizeof(a.inaddr);
  int reuse = 1;
```

[↑ Back to docs](socketpair_c_docs.md)

### `curltime`

```
  else {
    struct curltime start = Curl_now();
    char rnd[9];
```

[↑ Back to docs](socketpair_c_docs.md)

### `curlx_nonblock`

```
  if(nonblocking) {
    if(curlx_nonblock(socks[0], TRUE) < 0 ||
       curlx_nonblock(socks[1], TRUE) < 0) {
```

[↑ Back to docs](socketpair_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `data`

```
#include "socketpair.h"
#include "urldata.h"
#include "rand.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `define`

```

#if defined(USE_EVENTFD)
#ifdef HAVE_SYS_EVENTFD_H
```

[↑ Back to docs](socketpair_c_docs.md)

### `defined`

```

#if defined(USE_EVENTFD)
#ifdef HAVE_SYS_EVENTFD_H
```

[↑ Back to docs](socketpair_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `does`

```
#ifdef WSAEWOULDBLOCK
          /* This is how Windows does it */
          (WSAEWOULDBLOCK == sockerr)
```

[↑ Back to docs](socketpair_c_docs.md)

### `domain`

```
#ifdef HAVE_SOCKETPAIR
int Curl_socketpair(int domain, int type, int protocol,
                    curl_socket_t socks[2], bool nonblocking)
```

[↑ Back to docs](socketpair_c_docs.md)

### `due`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)


## E

### `EAGAIN`

```
#else
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
```

[↑ Back to docs](socketpair_c_docs.md)

### `EFD_CLOEXEC`

```
{
  int efd = eventfd(0, nonblocking ? EFD_CLOEXEC | EFD_NONBLOCK : EFD_CLOEXEC);
  if(efd == -1) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `EFD_NONBLOCK`

```
{
  int efd = eventfd(0, nonblocking ? EFD_CLOEXEC | EFD_NONBLOCK : EFD_CLOEXEC);
  if(efd == -1) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `EINPROGRESS`

```
          (EWOULDBLOCK == sockerr) || (EAGAIN == sockerr) ||
          (EINTR == sockerr) || (EINPROGRESS == sockerr)
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `EINTR`

```
          (EWOULDBLOCK == sockerr) || (EAGAIN == sockerr) ||
          (EINTR == sockerr) || (EINPROGRESS == sockerr)
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `EWOULDBLOCK`

```
        if(
#ifdef WSAEWOULDBLOCK
          /* This is how Windows does it */
```

[↑ Back to docs](socketpair_c_docs.md)

### `efd`

```
{
  int efd = eventfd(0, nonblocking ? EFD_CLOEXEC | EFD_NONBLOCK : EFD_CLOEXEC);
  if(efd == -1) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `elif`

```
}
#elif defined(HAVE_PIPE)
#ifdef HAVE_FCNTL
```

[↑ Back to docs](socketpair_c_docs.md)

### `else`

```
}
#else /* !HAVE_SOCKETPAIR */
#ifdef _WIN32
```

[↑ Back to docs](socketpair_c_docs.md)

### `endif`

```
#include <sys/eventfd.h>
#endif

```

[↑ Back to docs](socketpair_c_docs.md)

### `errno`

```
#else
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
```

[↑ Back to docs](socketpair_c_docs.md)

### `error`

```
                  (char *)&exclusive, (curl_socklen_t)sizeof(exclusive)) == -1)
      goto error;
  }
```

[↑ Back to docs](socketpair_c_docs.md)

### `eventfd`

```
#ifdef HAVE_SYS_EVENTFD_H
#include <sys/eventfd.h>
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `events`

```
  pfd[0].fd = listener;
  pfd[0].events = POLLIN;
  pfd[0].revents = 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `exclusive`

```
  {
    int exclusive = 1;
    if(setsockopt(listener, SOL_SOCKET, SO_EXCLUSIVEADDRUSE,
```

[↑ Back to docs](socketpair_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_c_docs.md)


## F

### `FD_CLOEXEC`

```
{
  int efd = eventfd(0, nonblocking ? EFD_CLOEXEC | EFD_NONBLOCK : EFD_CLOEXEC);
  if(efd == -1) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `F_SETFD`

```
#ifdef HAVE_FCNTL
  if(fcntl(socks[0], F_SETFD, FD_CLOEXEC) ||
     fcntl(socks[1], F_SETFD, FD_CLOEXEC) ) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL
#include <fcntl.h>
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `for`

```
/*
 * This is a socketpair() implementation for Windows.
 */
```

[↑ Back to docs](socketpair_c_docs.md)

### `forever`

```

  /* use non-blocking accept to make sure we do not block forever */
  if(curlx_nonblock(listener, TRUE) < 0)
```

[↑ Back to docs](socketpair_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socketpair_c_docs.md)


## G

### `getsockname`

```
    goto error;
  if(getsockname(listener, &a.addr, &addrlen) == -1 ||
     addrlen < (int)sizeof(a.inaddr))
```

[↑ Back to docs](socketpair_c_docs.md)

### `goto`

```
                  (char *)&exclusive, (curl_socklen_t)sizeof(exclusive)) == -1)
      goto error;
  }
```

[↑ Back to docs](socketpair_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_FCNTL`

```
#elif defined(HAVE_PIPE)
#ifdef HAVE_FCNTL
#include <fcntl.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_NETDB_H`

```
#else
#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_NETINET_IN_H`

```
#endif
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* IPPROTO_TCP */
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_PIPE`

```
}
#elif defined(HAVE_PIPE)
#ifdef HAVE_FCNTL
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_SOCKETPAIR`

```
#ifndef CURL_DISABLE_SOCKETPAIR
#ifdef HAVE_SOCKETPAIR
int Curl_socketpair(int domain, int type, int protocol,
```

[↑ Back to docs](socketpair_c_docs.md)

### `HAVE_SYS_EVENTFD_H`

```
#if defined(USE_EVENTFD)
#ifdef HAVE_SYS_EVENTFD_H
#include <sys/eventfd.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `here`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `how`

```
#ifdef WSAEWOULDBLOCK
          /* This is how Windows does it */
          (WSAEWOULDBLOCK == sockerr)
```

[↑ Back to docs](socketpair_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `htonl`

```
  a.inaddr.sin_family = AF_INET;
  a.inaddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
  a.inaddr.sin_port = 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_c_docs.md)


## I

### `INADDR_LOOPBACK`

```
#endif
#ifndef INADDR_LOOPBACK
#define INADDR_LOOPBACK 0x7f000001
```

[↑ Back to docs](socketpair_c_docs.md)

### `IPPROTO_TCP`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* IPPROTO_TCP */
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `ifdef`

```
#if defined(USE_EVENTFD)
#ifdef HAVE_SYS_EVENTFD_H
#include <sys/eventfd.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_SOCKETPAIR
#ifdef HAVE_SOCKETPAIR
```

[↑ Back to docs](socketpair_c_docs.md)

### `implementation`

```
/*
 * This is a socketpair() implementation for Windows.
 */
```

[↑ Back to docs](socketpair_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `inability`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `inaddr`

```
  union {
    struct sockaddr_in inaddr;
    struct sockaddr addr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* IPPROTO_TCP */
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `int`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `its`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `listen`

```
  } a;
  curl_socket_t listener;
  curl_socklen_t addrlen = sizeof(a.inaddr);
```

[↑ Back to docs](socketpair_c_docs.md)

### `listener`

```
  } a;
  curl_socket_t listener;
  curl_socklen_t addrlen = sizeof(a.inaddr);
```

[↑ Back to docs](socketpair_c_docs.md)


## M

### `make`

```

  /* use non-blocking accept to make sure we do not block forever */
  if(curlx_nonblock(listener, TRUE) < 0)
```

[↑ Back to docs](socketpair_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `memcmp`

```
      }
      if(memcmp(rnd, check, sizeof(check)))
        goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](socketpair_c_docs.md)

### `memset`

```

  memset(&a, 0, sizeof(a));
  a.inaddr.sin_family = AF_INET;
```

[↑ Back to docs](socketpair_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)


## N

### `NULL`

```
  (void)Curl_poll(pfd, 1, 1000); /* one second */
  socks[1] = accept(listener, NULL, NULL);
  if(socks[1] == CURL_SOCKET_BAD)
```

[↑ Back to docs](socketpair_c_docs.md)

### `needed`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "timeval.h"  /* needed before select.h */
#include "select.h"   /* for Curl_poll */
```

[↑ Back to docs](socketpair_c_docs.md)

### `netdb`

```
#ifdef HAVE_NETDB_H
#include <netdb.h>
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h> /* IPPROTO_TCP */
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `non`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `nonblock`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `nonblocking`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `not`

```
#if defined(_WIN32) || defined(__CYGWIN__)
  /* do not set SO_REUSEADDR on Windows */
  (void)reuse;
```

[↑ Back to docs](socketpair_c_docs.md)

### `nread`

```
    do {
      ssize_t nread;

```

[↑ Back to docs](socketpair_c_docs.md)


## O

### `off`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `one`

```
  pfd[0].revents = 0;
  (void)Curl_poll(pfd, 1, 1000); /* one second */
  socks[1] = accept(listener, NULL, NULL);
```

[↑ Back to docs](socketpair_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socketpair_c_docs.md)


## P

### `POLLIN`

```
  pfd[0].fd = listener;
  pfd[0].events = POLLIN;
  pfd[0].revents = 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_c_docs.md)

### `pfd`

```
  int reuse = 1;
  struct pollfd pfd[1];
  (void)domain;
```

[↑ Back to docs](socketpair_c_docs.md)

### `pipe`

```

int Curl_pipe(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `pollfd`

```
  int reuse = 1;
  struct pollfd pfd[1];
  (void)domain;
```

[↑ Back to docs](socketpair_c_docs.md)

### `protocol`

```
#ifdef HAVE_SOCKETPAIR
int Curl_socketpair(int domain, int type, int protocol,
                    curl_socket_t socks[2], bool nonblocking)
```

[↑ Back to docs](socketpair_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)


## R

### `rand`

```
#include "urldata.h"
#include "rand.h"

```

[↑ Back to docs](socketpair_c_docs.md)

### `read`

```
    swrite(socks[0], rnd, sizeof(rnd));
    /* verify that we read the correct data */
    do {
```

[↑ Back to docs](socketpair_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `return`

```
    socks[0] = socks[1] = CURL_SOCKET_BAD;
    return -1;
  }
```

[↑ Back to docs](socketpair_c_docs.md)

### `returned`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `reuse`

```
  curl_socklen_t addrlen = sizeof(a.inaddr);
  int reuse = 1;
  struct pollfd pfd[1];
```

[↑ Back to docs](socketpair_c_docs.md)

### `revents`

```
  pfd[0].events = POLLIN;
  pfd[0].revents = 0;
  (void)Curl_poll(pfd, 1, 1000); /* one second */
```

[↑ Back to docs](socketpair_c_docs.md)

### `rnd`

```
    struct curltime start = Curl_now();
    char rnd[9];
    char check[sizeof(rnd)];
```

[↑ Back to docs](socketpair_c_docs.md)


## S

### `SOCKERRNO`

```
      if(nread == -1) {
        int sockerr = SOCKERRNO;
        /* Do not block forever */
```

[↑ Back to docs](socketpair_c_docs.md)

### `SOCK_NONBLOCK`

```
{
#ifdef SOCK_NONBLOCK
  type = nonblocking ? type | SOCK_NONBLOCK : type;
```

[↑ Back to docs](socketpair_c_docs.md)

### `SOCK_STREAM`

```

  listener = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
  if(listener == CURL_SOCKET_BAD)
```

[↑ Back to docs](socketpair_c_docs.md)

### `SOL_SOCKET`

```
    int exclusive = 1;
    if(setsockopt(listener, SOL_SOCKET, SO_EXCLUSIVEADDRUSE,
                  (char *)&exclusive, (curl_socklen_t)sizeof(exclu...
```

[↑ Back to docs](socketpair_c_docs.md)

### `SO_EXCLUSIVEADDRUSE`

```
  (void)reuse;
#ifdef SO_EXCLUSIVEADDRUSE
  {
```

[↑ Back to docs](socketpair_c_docs.md)

### `SO_REUSEADDR`

```
#if defined(_WIN32) || defined(__CYGWIN__)
  /* do not set SO_REUSEADDR on Windows */
  (void)reuse;
```

[↑ Back to docs](socketpair_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `s_addr`

```
  a.inaddr.sin_family = AF_INET;
  a.inaddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
  a.inaddr.sin_port = 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `same`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `sclose`

```
      goto error;
  sclose(listener);
  return 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `second`

```
  pfd[0].revents = 0;
  (void)Curl_poll(pfd, 1, 1000); /* one second */
  socks[1] = accept(listener, NULL, NULL);
```

[↑ Back to docs](socketpair_c_docs.md)

### `select`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "timeval.h"  /* needed before select.h */
#include "select.h"   /* for Curl_poll */
```

[↑ Back to docs](socketpair_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `send`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include "socketpair.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `setsockopt`

```
    int exclusive = 1;
    if(setsockopt(listener, SOL_SOCKET, SO_EXCLUSIVEADDRUSE,
                  (char *)&exclusive, (curl_socklen_t)sizeof(exclu...
```

[↑ Back to docs](socketpair_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `sin_addr`

```
  a.inaddr.sin_family = AF_INET;
  a.inaddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
  a.inaddr.sin_port = 0;
```

[↑ Back to docs](socketpair_c_docs.md)

### `sin_family`

```
  memset(&a, 0, sizeof(a));
  a.inaddr.sin_family = AF_INET;
  a.inaddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
```

[↑ Back to docs](socketpair_c_docs.md)

### `sin_port`

```
  a.inaddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
  a.inaddr.sin_port = 0;

```

[↑ Back to docs](socketpair_c_docs.md)

### `size_t`

```
    char *p = &check[0];
    size_t s = sizeof(check);

```

[↑ Back to docs](socketpair_c_docs.md)

### `sizeof`

```
  curl_socket_t listener;
  curl_socklen_t addrlen = sizeof(a.inaddr);
  int reuse = 1;
```

[↑ Back to docs](socketpair_c_docs.md)

### `sockaddr`

```
  union {
    struct sockaddr_in inaddr;
    struct sockaddr addr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `sockaddr_in`

```
  union {
    struct sockaddr_in inaddr;
    struct sockaddr addr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `sockerr`

```
      if(nread == -1) {
        int sockerr = SOCKERRNO;
        /* Do not block forever */
```

[↑ Back to docs](socketpair_c_docs.md)

### `socket`

```
#include "curl_setup.h"
#include "socketpair.h"
#include "urldata.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `socketpair`

```
#include "curl_setup.h"
#include "socketpair.h"
#include "urldata.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `socks`

```

int Curl_eventfd(curl_socket_t socks[2], bool nonblocking)
{
```

[↑ Back to docs](socketpair_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `some`

```
#else
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
```

[↑ Back to docs](socketpair_c_docs.md)

### `sread`

```

      nread = sread(socks[1], p, s);
      if(nread == -1) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `ssize_t`

```
    do {
      ssize_t nread;

```

[↑ Back to docs](socketpair_c_docs.md)

### `start`

```
  else {
    struct curltime start = Curl_now();
    char rnd[9];
```

[↑ Back to docs](socketpair_c_docs.md)

### `string`

```
 */
#include <string.h>
#include <io.h>
```

[↑ Back to docs](socketpair_c_docs.md)

### `struct`

```
  union {
    struct sockaddr_in inaddr;
    struct sockaddr addr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `sure`

```

  /* use non-blocking accept to make sure we do not block forever */
  if(curlx_nonblock(listener, TRUE) < 0)
```

[↑ Back to docs](socketpair_c_docs.md)

### `swrite`

```
    /* write data to the socket */
    swrite(socks[0], rnd, sizeof(rnd));
    /* verify that we read the correct data */
```

[↑ Back to docs](socketpair_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_EVENTFD_H
#include <sys/eventfd.h>
#endif
```

[↑ Back to docs](socketpair_c_docs.md)

### `systems`

```
#else
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
```

[↑ Back to docs](socketpair_c_docs.md)


## T

### `TRUE`

```
  if(nonblocking) {
    if(curlx_nonblock(socks[0], TRUE) < 0 ||
       curlx_nonblock(socks[1], TRUE) < 0) {
```

[↑ Back to docs](socketpair_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `that`

```
    swrite(socks[0], rnd, sizeof(rnd));
    /* verify that we read the correct data */
    do {
```

[↑ Back to docs](socketpair_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `therefore`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)

### `timeval`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "timeval.h"  /* needed before select.h */
#include "select.h"   /* for Curl_poll */
```

[↑ Back to docs](socketpair_c_docs.md)

### `treat`

```
             returned due to its inability to send off data without
             blocking. We therefore treat both error codes the same here */
      ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `type`

```
#ifdef HAVE_SOCKETPAIR
int Curl_socketpair(int domain, int type, int protocol,
                    curl_socket_t socks[2], bool nonblocking)
```

[↑ Back to docs](socketpair_c_docs.md)


## U

### `USE_EVENTFD`

```

#if defined(USE_EVENTFD)
#ifdef HAVE_SYS_EVENTFD_H
```

[↑ Back to docs](socketpair_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socketpair_c_docs.md)

### `union`

```
{
  union {
    struct sockaddr_in inaddr;
```

[↑ Back to docs](socketpair_c_docs.md)

### `unsigned`

```

    if(Curl_rand(NULL, (unsigned char *)rnd, sizeof(rnd)))
      goto error;
```

[↑ Back to docs](socketpair_c_docs.md)

### `urldata`

```
#include "socketpair.h"
#include "urldata.h"
#include "rand.h"
```

[↑ Back to docs](socketpair_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)


## V

### `verify`

```
    swrite(socks[0], rnd, sizeof(rnd));
    /* verify that we read the correct data */
    do {
```

[↑ Back to docs](socketpair_c_docs.md)

### `void`

```
  struct pollfd pfd[1];
  (void)domain;
  (void)type;
```

[↑ Back to docs](socketpair_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_c_docs.md)

### `WSAEWOULDBLOCK`

```
        if(
#ifdef WSAEWOULDBLOCK
          /* This is how Windows does it */
```

[↑ Back to docs](socketpair_c_docs.md)

### `Windows`

```
/*
 * This is a socketpair() implementation for Windows.
 */
```

[↑ Back to docs](socketpair_c_docs.md)

### `when`

```
#else
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
```

[↑ Back to docs](socketpair_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_c_docs.md)

### `while`

```
      break;
    } while(1);
  }
```

[↑ Back to docs](socketpair_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_c_docs.md)

### `without`

```
          /* errno may be EWOULDBLOCK or on some systems EAGAIN when it
             returned due to its inability to send off data without
          ...
```

[↑ Back to docs](socketpair_c_docs.md)

### `write`

```

    /* write data to the socket */
    swrite(socks[0], rnd, sizeof(rnd));
```

[↑ Back to docs](socketpair_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
