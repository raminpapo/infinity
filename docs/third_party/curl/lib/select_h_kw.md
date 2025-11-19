# Keywords Index: select.h

**Source:** `third_party/curl/lib/select.h`
**Total Keywords:** 185

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_h_docs.md)

### `according`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `allocated_pfds`

```
  unsigned int count;
  BIT(allocated_pfds);
};
```

[↑ Back to docs](select_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)


## B

### `BIT`

```
  unsigned int count;
  BIT(allocated_pfds);
};
```

[↑ Back to docs](select_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_h_docs.md)

### `bit`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `CSELECT`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `CURL_CSELECT_ERR`

```
   therefore defined here */
#define CURL_CSELECT_IN2 (CURL_CSELECT_ERR << 1)

```

[↑ Back to docs](select_h_docs.md)

### `CURL_CSELECT_IN2`

```
   therefore defined here */
#define CURL_CSELECT_IN2 (CURL_CSELECT_ERR << 1)

```

[↑ Back to docs](select_h_docs.md)

### `CURL_SOCKET_BAD`

```
#define SOCKET_READABLE(x,z) \
  Curl_socket_check(x, CURL_SOCKET_BAD, CURL_SOCKET_BAD, z)
#define SOCKET_WRITABLE(x,z) \
```

[↑ Back to docs](select_h_docs.md)

### `CURLcode`

```

CURLcode Curl_pollfds_add_ps(struct curl_pollfds *cpfds,
                             struct easy_pollset *ps);
```

[↑ Back to docs](select_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_h_docs.md)

### `Curl_poll`

```

int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms);
int Curl_wait_ms(timediff_t timeout_ms);
```

[↑ Back to docs](select_h_docs.md)

### `Curl_pollfds_add_ps`

```

CURLcode Curl_pollfds_add_ps(struct curl_pollfds *cpfds,
                             struct easy_pollset *ps);
```

[↑ Back to docs](select_h_docs.md)

### `Curl_pollfds_add_sock`

```

CURLcode Curl_pollfds_add_sock(struct curl_pollfds *cpfds,
                               curl_socket_t sock, short events);
```

[↑ Back to docs](select_h_docs.md)

### `Curl_pollfds_cleanup`

```

void Curl_pollfds_cleanup(struct curl_pollfds *cpfds);

```

[↑ Back to docs](select_h_docs.md)

### `Curl_pollfds_init`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_h_docs.md)

### `Curl_socket_check`

```

int Curl_socket_check(curl_socket_t readfd, curl_socket_t readfd2,
                      curl_socket_t writefd,
```

[↑ Back to docs](select_h_docs.md)

### `Curl_wait_ms`

```
int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms);
int Curl_wait_ms(timediff_t timeout_ms);

```

[↑ Back to docs](select_h_docs.md)

### `Curl_waitfds_add_ps`

```

CURLcode Curl_waitfds_add_ps(struct curl_waitfds *cwfds,
                             struct easy_pollset *ps);
```

[↑ Back to docs](select_h_docs.md)

### `Curl_waitfds_init`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_h_docs.md)

### `com`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `constants`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)

### `count`

```
  unsigned int n;
  unsigned int count;
  BIT(allocated_pfds);
```

[↑ Back to docs](select_h_docs.md)

### `cpfds`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)

### `curl_pollfds`

```

struct curl_pollfds {
  struct pollfd *pfds;
```

[↑ Back to docs](select_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_h_docs.md)

### `curl_socket_t`

```
{
    curl_socket_t fd;
    short   events;
```

[↑ Back to docs](select_h_docs.md)

### `curl_waitfd`

```

struct curl_waitfds {
  struct curl_waitfd *wfds;
```

[↑ Back to docs](select_h_docs.md)

### `curl_waitfds`

```

struct curl_waitfds {
  struct curl_waitfd *wfds;
```

[↑ Back to docs](select_h_docs.md)

### `cwfds`

```

void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
```

[↑ Back to docs](select_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_h_docs.md)

### `Definition`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_h_docs.md)

### `data`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SELECT_H
#define HEADER_CURL_SELECT_H
/***************************************************************************
```

[↑ Back to docs](select_h_docs.md)

### `defined`

```
#include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
#include <sys/poll.h>
```

[↑ Back to docs](select_h_docs.md)

### `defines`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)


## E

### `EINVAL`

```
  if(!VALID_SOCK(x)) { \
    SET_SOCKERRNO(WSAEINVAL); \
    return -1; \
```

[↑ Back to docs](select_h_docs.md)

### `easy_pollset`

```
CURLcode Curl_pollfds_add_ps(struct curl_pollfds *cpfds,
                             struct easy_pollset *ps);

```

[↑ Back to docs](select_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_h_docs.md)

### `elif`

```
#include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
#include <sys/poll.h>
```

[↑ Back to docs](select_h_docs.md)

### `else`

```
} while(0)
#else
#define VALID_SOCK(s) ((s) >= 0)
```

[↑ Back to docs](select_h_docs.md)

### `endif`

```
#include <sys/poll.h>
#endif

```

[↑ Back to docs](select_h_docs.md)

### `enough`

```

/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)
```

[↑ Back to docs](select_h_docs.md)

### `events`

```
    curl_socket_t fd;
    short   events;
    short   revents;
```

[↑ Back to docs](select_h_docs.md)

### `ever`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `exposed`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_h_docs.md)


## F

### `FDSET_SOCK`

```
#define VALID_SOCK(s) ((s) < INVALID_SOCKET)
#define FDSET_SOCK(x) 1
#define VERIFY_SOCK(x) do { \
```

[↑ Back to docs](select_h_docs.md)

### `FD_SETSIZE`

```
/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)

```

[↑ Back to docs](select_h_docs.md)

### `fdset`

```

/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)
```

[↑ Back to docs](select_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `for`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `from`

```

/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)
```

[↑ Back to docs](select_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](select_h_docs.md)


## G

### `get`

```

/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)
```

[↑ Back to docs](select_h_docs.md)


## H

### `HAVE_POLL_H`

```

#ifdef HAVE_POLL_H
#include <poll.h>
```

[↑ Back to docs](select_h_docs.md)

### `HAVE_SYS_POLL_H`

```
#include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
#include <sys/poll.h>
```

[↑ Back to docs](select_h_docs.md)

### `HEADER_CURL_SELECT_H`

```
#ifndef HEADER_CURL_SELECT_H
#define HEADER_CURL_SELECT_H
```

[↑ Back to docs](select_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_h_docs.md)

### `header`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `here`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](select_h_docs.md)


## I

### `IN2`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `INVALID_SOCKET`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_h_docs.md)

### `ifdef`

```

#ifdef HAVE_POLL_H
#include <poll.h>
```

[↑ Back to docs](select_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SELECT_H
#define HEADER_CURL_SELECT_H
```

[↑ Back to docs](select_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_h_docs.md)

### `int`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `internally`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](select_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_h_docs.md)

### `lacking`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `microsoft`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)


## N

### `nfds`

```

int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms);
int Curl_wait_ms(timediff_t timeout_ms);
```

[↑ Back to docs](select_h_docs.md)


## O

### `only`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)


## P

### `POLLERR`

```
#define POLLOUT     0x04
#define POLLERR     0x08
#define POLLHUP     0x10
```

[↑ Back to docs](select_h_docs.md)

### `POLLHUP`

```
#define POLLERR     0x08
#define POLLHUP     0x10
#define POLLNVAL    0x20
```

[↑ Back to docs](select_h_docs.md)

### `POLLIN`

```
    !defined(HAVE_POLL_H) && \
    !defined(POLLIN)

```

[↑ Back to docs](select_h_docs.md)

### `POLLNVAL`

```
#define POLLHUP     0x10
#define POLLNVAL    0x20

```

[↑ Back to docs](select_h_docs.md)

### `POLLOUT`

```
#define POLLPRI     0x02
#define POLLOUT     0x04
#define POLLERR     0x08
```

[↑ Back to docs](select_h_docs.md)

### `POLLPRI`

```
#define POLLIN      0x01
#define POLLPRI     0x02
#define POLLOUT     0x04
```

[↑ Back to docs](select_h_docs.md)

### `POLLRDBAND`

```

#ifndef POLLRDBAND
#define POLLRDBAND POLLPRI
```

[↑ Back to docs](select_h_docs.md)

### `POLLRDNORM`

```

#ifndef POLLRDNORM
#define POLLRDNORM POLLIN
```

[↑ Back to docs](select_h_docs.md)

### `POLLWRNORM`

```

#ifndef POLLWRNORM
#define POLLWRNORM POLLOUT
```

[↑ Back to docs](select_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](select_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_h_docs.md)

### `pfds`

```
struct curl_pollfds {
  struct pollfd *pfds;
  unsigned int n;
```

[↑ Back to docs](select_h_docs.md)

### `platforms`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `poll`

```
#ifdef HAVE_POLL_H
#include <poll.h>
#elif defined(HAVE_SYS_POLL_H)
```

[↑ Back to docs](select_h_docs.md)

### `pollfd`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `public`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)


## R

### `range`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `read`

```

int Curl_socket_check(curl_socket_t readfd, curl_socket_t readfd2,
                      curl_socket_t writefd,
```

[↑ Back to docs](select_h_docs.md)

### `readfd`

```

int Curl_socket_check(curl_socket_t readfd, curl_socket_t readfd2,
                      curl_socket_t writefd,
```

[↑ Back to docs](select_h_docs.md)

### `readfd2`

```

int Curl_socket_check(curl_socket_t readfd, curl_socket_t readfd2,
                      curl_socket_t writefd,
```

[↑ Back to docs](select_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `return`

```
    SET_SOCKERRNO(WSAEINVAL); \
    return -1; \
  } \
```

[↑ Back to docs](select_h_docs.md)

### `revents`

```
    short   events;
    short   revents;
};
```

[↑ Back to docs](select_h_docs.md)


## S

### `SET_SOCKERRNO`

```
  if(!VALID_SOCK(x)) { \
    SET_SOCKERRNO(WSAEINVAL); \
    return -1; \
```

[↑ Back to docs](select_h_docs.md)

### `SOCKET_READABLE`

```
                      timediff_t timeout_ms);
#define SOCKET_READABLE(x,z) \
  Curl_socket_check(x, CURL_SOCKET_BAD, CURL_SOCKET_BAD, z)
```

[↑ Back to docs](select_h_docs.md)

### `SOCKET_WRITABLE`

```
  Curl_socket_check(x, CURL_SOCKET_BAD, CURL_SOCKET_BAD, z)
#define SOCKET_WRITABLE(x,z) \
  Curl_socket_check(CURL_SOCKET_BAD, CURL_SOCKET_BAD, x, z)
```

[↑ Back to docs](select_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](select_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](select_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](select_h_docs.md)

### `short`

```
    curl_socket_t fd;
    short   events;
    short   revents;
```

[↑ Back to docs](select_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `small`

```

/* If the socket is small enough to get set or read from an fdset */
#define FDSET_SOCK(s) ((s) < FD_SETSIZE)
```

[↑ Back to docs](select_h_docs.md)

### `sock`

```
{
    curl_socket_t fd;
    short   events;
```

[↑ Back to docs](select_h_docs.md)

### `socket`

```
{
    curl_socket_t fd;
    short   events;
```

[↑ Back to docs](select_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `static_count`

```
                       struct pollfd *static_pfds,
                       unsigned int static_count);

```

[↑ Back to docs](select_h_docs.md)

### `static_pfds`

```
void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
                       unsigned int static_count...
```

[↑ Back to docs](select_h_docs.md)

### `static_wfds`

```
void Curl_waitfds_init(struct curl_waitfds *cwfds,
                       struct curl_waitfd *static_wfds,
                       unsigned int static_...
```

[↑ Back to docs](select_h_docs.md)

### `struct`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `sys`

```
#elif defined(HAVE_SYS_POLL_H)
#include <sys/poll.h>
#endif
```

[↑ Back to docs](select_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `that`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `them`

```
/*
 * Definition of pollfd struct and constants for platforms lacking them.
 */
```

[↑ Back to docs](select_h_docs.md)

### `there`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `therefore`

```
   are exposed to users, but this *IN2 bit is only ever used internally and
   therefore defined here */
#define CURL_CSELECT_IN2 (CURL_CSELECT_ERR <<...
```

[↑ Back to docs](select_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)

### `three`

```

/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally...
```

[↑ Back to docs](select_h_docs.md)

### `timediff_t`

```
                      curl_socket_t writefd,
                      timediff_t timeout_ms);
#define SOCKET_READABLE(x,z) \
```

[↑ Back to docs](select_h_docs.md)

### `timeout_ms`

```
                      curl_socket_t writefd,
                      timediff_t timeout_ms);
#define SOCKET_READABLE(x,z) \
```

[↑ Back to docs](select_h_docs.md)

### `type`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)


## U

### `USE_WINSOCK`

```
*/
#ifdef USE_WINSOCK
#define VALID_SOCK(s) ((s) < INVALID_SOCKET)
```

[↑ Back to docs](select_h_docs.md)

### `ufds`

```

int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms);
int Curl_wait_ms(timediff_t timeout_ms);
```

[↑ Back to docs](select_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](select_h_docs.md)

### `unsigned`

```

int Curl_poll(struct pollfd ufds[], unsigned int nfds, timediff_t timeout_ms);
int Curl_wait_ms(timediff_t timeout_ms);
```

[↑ Back to docs](select_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `used`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)

### `users`

```
/* there are three CSELECT defines that are defined in the public header that
   are exposed to users, but this *IN2 bit is only ever used internally ...
```

[↑ Back to docs](select_h_docs.md)


## V

### `VALID_SOCK`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `VERIFY_SOCK`

```
#define FDSET_SOCK(x) 1
#define VERIFY_SOCK(x) do { \
  if(!VALID_SOCK(x)) { \
```

[↑ Back to docs](select_h_docs.md)

### `valid`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `void`

```

void Curl_pollfds_init(struct curl_pollfds *cpfds,
                       struct pollfd *static_pfds,
```

[↑ Back to docs](select_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](select_h_docs.md)

### `WSAEINVAL`

```
  if(!VALID_SOCK(x)) { \
    SET_SOCKERRNO(WSAEINVAL); \
    return -1; \
```

[↑ Back to docs](select_h_docs.md)

### `Winsock`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `With`

```
/*
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
```

[↑ Back to docs](select_h_docs.md)

### `wfds`

```
struct curl_waitfds {
  struct curl_waitfd *wfds;
  unsigned int n;
```

[↑ Back to docs](select_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](select_h_docs.md)

### `while`

```
  } \
} while(0)
#else
```

[↑ Back to docs](select_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](select_h_docs.md)

### `win32`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `windows`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `winsock`

```
   With Winsock the valid range is [0..INVALID_SOCKET-1] according to
   https://docs.microsoft.com/en-us/windows/win32/winsock/socket-data-type-2
*/
```

[↑ Back to docs](select_h_docs.md)

### `writefd`

```
int Curl_socket_check(curl_socket_t readfd, curl_socket_t readfd2,
                      curl_socket_t writefd,
                      timediff_t timeo...
```

[↑ Back to docs](select_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](select_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](select_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
