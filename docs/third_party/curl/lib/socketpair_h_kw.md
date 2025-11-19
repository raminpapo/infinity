# Keywords Index: socketpair.h

**Source:** `third_party/curl/lib/socketpair.h`
**Total Keywords:** 147

---


## A

### `AF_UNIX`

```
#if defined(USE_UNIX_SOCKETS) && defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY AF_UNIX
#elif !defined(HAVE_SOCKETPAIR)
```

[↑ Back to docs](socketpair_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `architectures`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_h_docs.md)

### `because`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `bit`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `bool`

```
#include <curl/curl.h>
int Curl_eventfd(curl_socket_t socks[2], bool nonblocking);

```

[↑ Back to docs](socketpair_h_docs.md)

### `broken`

```
 * various reasons (memory limitations, compatibility with older code),
 * which makes eventfd broken.
 */
```

[↑ Back to docs](socketpair_h_docs.md)

### `buffer`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `build`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `byte`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `CPU`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `CURL_DISABLE_SOCKETPAIR`

```

#ifndef CURL_DISABLE_SOCKETPAIR
#include <curl/curl.h>
```

[↑ Back to docs](socketpair_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `Curl_eventfd`

```
#define wakeup_close  close
#define wakeup_create(p,nb) Curl_eventfd(p,nb)

```

[↑ Back to docs](socketpair_h_docs.md)

### `Curl_pipe`

```
#define wakeup_close  close
#define wakeup_create(p,nb) Curl_pipe(p,nb)

```

[↑ Back to docs](socketpair_h_docs.md)

### `Curl_socketpair`

```
#define wakeup_create(p,nb)\
Curl_socketpair(SOCKETPAIR_FAMILY, SOCKETPAIR_TYPE, 0, p, nb)

```

[↑ Back to docs](socketpair_h_docs.md)

### `calling`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `cases`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `choose`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)

### `close`

```
#define wakeup_read   read
#define wakeup_close  close
#define wakeup_create(p,nb) Curl_eventfd(p,nb)
```

[↑ Back to docs](socketpair_h_docs.md)

### `code`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `combo`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `compatibility`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](socketpair_h_docs.md)

### `curl_socket_t`

```
#include <curl/curl.h>
int Curl_eventfd(curl_socket_t socks[2], bool nonblocking);

```

[↑ Back to docs](socketpair_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SOCKETPAIR_H
#define HEADER_CURL_SOCKETPAIR_H
/***************************************************************************
```

[↑ Back to docs](socketpair_h_docs.md)

### `defined`

```

#if defined(HAVE_EVENTFD) && \
    defined(__x86_64__) && \
```

[↑ Back to docs](socketpair_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `domain`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `elif`

```

#elif defined(HAVE_PIPE)

```

[↑ Back to docs](socketpair_h_docs.md)

### `else`

```

#else /* !USE_EVENTFD && !HAVE_PIPE */

```

[↑ Back to docs](socketpair_h_docs.md)

### `endif`

```
#error "unsupported unix domain and socketpair build combo"
#endif

```

[↑ Back to docs](socketpair_h_docs.md)

### `error`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `eventfd`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `for`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socketpair_h_docs.md)


## H

### `HAVE_EVENTFD`

```

#if defined(HAVE_EVENTFD) && \
    defined(__x86_64__) && \
```

[↑ Back to docs](socketpair_h_docs.md)

### `HAVE_PIPE`

```

#elif defined(HAVE_PIPE)

```

[↑ Back to docs](socketpair_h_docs.md)

### `HAVE_SOCKETPAIR`

```

#if defined(USE_UNIX_SOCKETS) && defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY AF_UNIX
```

[↑ Back to docs](socketpair_h_docs.md)

### `HEADER_CURL_SOCKETPAIR_H`

```
#ifndef HEADER_CURL_SOCKETPAIR_H
#define HEADER_CURL_SOCKETPAIR_H
```

[↑ Back to docs](socketpair_h_docs.md)

### `has`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socketpair_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `ifdef`

```

#ifdef SOCK_CLOEXEC
#define SOCKETPAIR_TYPE (SOCK_STREAM | SOCK_CLOEXEC)
```

[↑ Back to docs](socketpair_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SOCKETPAIR_H
#define HEADER_CURL_SOCKETPAIR_H
```

[↑ Back to docs](socketpair_h_docs.md)

### `implementation`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](socketpair_h_docs.md)

### `int`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socketpair_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `library`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `limitations`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)


## M

### `makes`

```
 * various reasons (memory limitations, compatibility with older code),
 * which makes eventfd broken.
 */
```

[↑ Back to docs](socketpair_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `memory`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `might`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)


## N

### `nonblocking`

```
#include <curl/curl.h>
int Curl_eventfd(curl_socket_t socks[2], bool nonblocking);

```

[↑ Back to docs](socketpair_h_docs.md)

### `not`

```
#elif !defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY 0 /* not used */
#else
```

[↑ Back to docs](socketpair_h_docs.md)


## O

### `older`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `only`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_h_docs.md)

### `protocol`

```

int Curl_socketpair(int domain, int type, int protocol,
                    curl_socket_t socks[2], bool nonblocking);
```

[↑ Back to docs](socketpair_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)


## R

### `rare`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `read`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `reasons`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `requiring`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `rule`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)


## S

### `SOCKETPAIR_FAMILY`

```
#if defined(USE_UNIX_SOCKETS) && defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY AF_UNIX
#elif !defined(HAVE_SOCKETPAIR)
```

[↑ Back to docs](socketpair_h_docs.md)

### `SOCKETPAIR_TYPE`

```
#ifdef SOCK_CLOEXEC
#define SOCKETPAIR_TYPE (SOCK_STREAM | SOCK_CLOEXEC)
#else
```

[↑ Back to docs](socketpair_h_docs.md)

### `SOCK_CLOEXEC`

```

#ifdef SOCK_CLOEXEC
#define SOCKETPAIR_TYPE (SOCK_STREAM | SOCK_CLOEXEC)
```

[↑ Back to docs](socketpair_h_docs.md)

### `SOCK_STREAM`

```
#ifdef SOCK_CLOEXEC
#define SOCKETPAIR_TYPE (SOCK_STREAM | SOCK_CLOEXEC)
#else
```

[↑ Back to docs](socketpair_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `sclose`

```
#define wakeup_read      sread
#define wakeup_close     sclose

```

[↑ Back to docs](socketpair_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `socketpair`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `socks`

```
#include <curl/curl.h>
int Curl_eventfd(curl_socket_t socks[2], bool nonblocking);

```

[↑ Back to docs](socketpair_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `some`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `sread`

```
#define wakeup_write     swrite
#define wakeup_read      sread
#define wakeup_close     sclose
```

[↑ Back to docs](socketpair_h_docs.md)

### `standard`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)

### `stringent`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `swrite`

```

#define wakeup_write     swrite
#define wakeup_read      sread
```

[↑ Back to docs](socketpair_h_docs.md)

### `system`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)

### `type`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)


## U

### `USE_EVENTFD`

```
 */
#define USE_EVENTFD 1

```

[↑ Back to docs](socketpair_h_docs.md)

### `USE_UNIX_SOCKETS`

```

#if defined(USE_UNIX_SOCKETS) && defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY AF_UNIX
```

[↑ Back to docs](socketpair_h_docs.md)

### `Use`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `uint64_t`

```
 * write(2) on it. In some rare cases, the C standard library implementation
 * on a 32-bit system might choose to define uint64_t as a 32-bit type fo...
```

[↑ Back to docs](socketpair_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socketpair_h_docs.md)

### `unix`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `unsupported`

```
#else
#error "unsupported unix domain and socketpair build combo"
#endif
```

[↑ Back to docs](socketpair_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `used`

```
#elif !defined(HAVE_SOCKETPAIR)
#define SOCKETPAIR_FAMILY 0 /* not used */
#else
```

[↑ Back to docs](socketpair_h_docs.md)


## V

### `various`

```
 * on a 32-bit system might choose to define uint64_t as a 32-bit type for
 * various reasons (memory limitations, compatibility with older code),
 * ...
```

[↑ Back to docs](socketpair_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socketpair_h_docs.md)

### `wakeup_close`

```
#define wakeup_read   read
#define wakeup_close  close
#define wakeup_create(p,nb) Curl_eventfd(p,nb)
```

[↑ Back to docs](socketpair_h_docs.md)

### `wakeup_create`

```
#define wakeup_close  close
#define wakeup_create(p,nb) Curl_eventfd(p,nb)

```

[↑ Back to docs](socketpair_h_docs.md)

### `wakeup_read`

```
#define wakeup_write  write
#define wakeup_read   read
#define wakeup_close  close
```

[↑ Back to docs](socketpair_h_docs.md)

### `wakeup_write`

```

#define wakeup_write  write
#define wakeup_read   read
```

[↑ Back to docs](socketpair_h_docs.md)

### `when`

```
/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * w...
```

[↑ Back to docs](socketpair_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socketpair_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socketpair_h_docs.md)

### `with`

```

/* Use eventfd only with 64-bit CPU architectures because eventfd has a
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
```

[↑ Back to docs](socketpair_h_docs.md)

### `write`

```
 * stringent rule of requiring the 8-byte buffer when calling read(2) and
 * write(2) on it. In some rare cases, the C standard library implementation...
```

[↑ Back to docs](socketpair_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socketpair_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socketpair_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
