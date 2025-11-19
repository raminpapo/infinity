# Keywords Index: nonblock.c

**Source:** `third_party/curl/lib/nonblock.c`
**Total Keywords:** 138

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](nonblock_c_docs.md)

### `Amiga`

```

  /* Amiga */
  long flags = nonblock ? 1L : 0L;
```

[↑ Back to docs](nonblock_c_docs.md)

### `already`

```
    return -1;
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate ...
```

[↑ Back to docs](nonblock_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `argument`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## B

### `based`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](nonblock_c_docs.md)

### `blocking`

```
/*
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is high...
```

[↑ Back to docs](nonblock_c_docs.md)

### `boolean`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `Check`

```
    return -1;
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate ...
```

[↑ Back to docs](nonblock_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `call`

```
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate it.
   */
```

[↑ Back to docs](nonblock_c_docs.md)

### `char`

```
  long flags = nonblock ? 1L : 0L;
  return IoctlSocket(sockfd, FIONBIO, (char *)&flags);

```

[↑ Back to docs](nonblock_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](nonblock_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](nonblock_c_docs.md)

### `curl_socket_t`

```
 */
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
```

[↑ Back to docs](nonblock_c_docs.md)

### `curlx_nonblock`

```
/*
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is high...
```

[↑ Back to docs](nonblock_c_docs.md)

### `current`

```
    return -1;
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate ...
```

[↑ Back to docs](nonblock_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `defined`

```
{
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
```

[↑ Back to docs](nonblock_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](nonblock_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `elif`

```

#elif defined(HAVE_IOCTL_FIONBIO)

```

[↑ Back to docs](nonblock_c_docs.md)

### `else`

```
    flags |= O_NONBLOCK;
  else
    flags &= ~O_NONBLOCK;
```

[↑ Back to docs](nonblock_c_docs.md)

### `endif`

```
#include <sys/ioctl.h>
#endif
#ifdef HAVE_FCNTL_H
```

[↑ Back to docs](nonblock_c_docs.md)

### `error`

```
#else
#  error "no non-blocking method was found/used/set"
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## F

### `FALSE`

```
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
{
```

[↑ Back to docs](nonblock_c_docs.md)

### `FIONBIO`

```

#elif defined(HAVE_IOCTL_FIONBIO)

```

[↑ Back to docs](nonblock_c_docs.md)

### `F_GETFL`

```
  int flags;
  flags = sfcntl(sockfd, F_GETFL, 0);
  if(flags < 0)
```

[↑ Back to docs](nonblock_c_docs.md)

### `F_SETFL`

```
    flags &= ~O_NONBLOCK;
  return sfcntl(sockfd, F_SETFL, flags);

```

[↑ Back to docs](nonblock_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `flags`

```
  /* most recent unix versions */
  int flags;
  flags = sfcntl(sockfd, F_GETFL, 0);
```

[↑ Back to docs](nonblock_c_docs.md)

### `found`

```
#else
#  error "no non-blocking method was found/used/set"
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `function`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## G

### `given`

```
/*
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is high...
```

[↑ Back to docs](nonblock_c_docs.md)


## H

### `HAVE_FCNTL_H`

```
#endif
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_FCNTL_O_NONBLOCK`

```
{
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_IOCTLSOCKET_CAMEL_FIONBIO`

```

#elif defined(HAVE_IOCTLSOCKET_CAMEL_FIONBIO)

```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_IOCTLSOCKET_FIONBIO`

```

#elif defined(HAVE_IOCTLSOCKET_FIONBIO)

```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_IOCTL_FIONBIO`

```

#elif defined(HAVE_IOCTL_FIONBIO)

```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_SETSOCKOPT_SO_NONBLOCK`

```

#elif defined(HAVE_SETSOCKOPT_SO_NONBLOCK)

```

[↑ Back to docs](nonblock_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```

#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](nonblock_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `highly`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `IoctlSocket`

```
  long flags = nonblock ? 1L : 0L;
  return IoctlSocket(sockfd, FIONBIO, (char *)&flags);

```

[↑ Back to docs](nonblock_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](nonblock_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](nonblock_c_docs.md)

### `inet`

```
#include <in.h>
#include <inet.h>
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `int`

```
 */
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
```

[↑ Back to docs](nonblock_c_docs.md)

### `ioctl`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `ioctlsocket`

```
  unsigned long flags = nonblock ? 1UL : 0UL;
  return ioctlsocket(sockfd, (long)FIONBIO, &flags);

```

[↑ Back to docs](nonblock_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](nonblock_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `long`

```
  /* Windows */
  unsigned long flags = nonblock ? 1UL : 0UL;
  return ioctlsocket(sockfd, (long)FIONBIO, &flags);
```

[↑ Back to docs](nonblock_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `method`

```
#else
#  error "no non-blocking method was found/used/set"
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `mode`

```
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is highly
...
```

[↑ Back to docs](nonblock_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `most`

```
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
  int flags;
```

[↑ Back to docs](nonblock_c_docs.md)


## N

### `need`

```
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate it.
   */
```

[↑ Back to docs](nonblock_c_docs.md)

### `non`

```

#include "nonblock.h"

```

[↑ Back to docs](nonblock_c_docs.md)

### `nonblock`

```

#include "nonblock.h"

```

[↑ Back to docs](nonblock_c_docs.md)


## O

### `O_NONBLOCK`

```
{
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
```

[↑ Back to docs](nonblock_c_docs.md)

### `Orbis`

```

  /* Orbis OS */
  long b = nonblock ? 1L : 0L;
```

[↑ Back to docs](nonblock_c_docs.md)

### `older`

```

  /* older unix versions */
  int flags = nonblock ? 1 : 0;
```

[↑ Back to docs](nonblock_c_docs.md)

### `operate`

```
 */
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
```

[↑ Back to docs](nonblock_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](nonblock_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](nonblock_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](nonblock_c_docs.md)

### `portable`

```
 * mode based on the 'nonblock' boolean argument. This function is highly
 * portable.
 */
```

[↑ Back to docs](nonblock_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `recent`

```
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
  int flags;
```

[↑ Back to docs](nonblock_c_docs.md)

### `replicate`

```
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate it.
   */
```

[↑ Back to docs](nonblock_c_docs.md)

### `request`

```
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate it.
   */
```

[↑ Back to docs](nonblock_c_docs.md)

### `return`

```
  if(flags < 0)
    return -1;
  /* Check if the current file status flags have already satisfied
```

[↑ Back to docs](nonblock_c_docs.md)


## S

### `SOL_SOCKET`

```
  long b = nonblock ? 1L : 0L;
  return setsockopt(sockfd, SOL_SOCKET, SO_NONBLOCK, &b, sizeof(b));

```

[↑ Back to docs](nonblock_c_docs.md)

### `SO_NONBLOCK`

```

#elif defined(HAVE_SETSOCKOPT_SO_NONBLOCK)

```

[↑ Back to docs](nonblock_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](nonblock_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `satisfied`

```
    return -1;
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate ...
```

[↑ Back to docs](nonblock_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](nonblock_c_docs.md)

### `setsockopt`

```
  long b = nonblock ? 1L : 0L;
  return setsockopt(sockfd, SOL_SOCKET, SO_NONBLOCK, &b, sizeof(b));

```

[↑ Back to docs](nonblock_c_docs.md)

### `sfcntl`

```
  int flags;
  flags = sfcntl(sockfd, F_GETFL, 0);
  if(flags < 0)
```

[↑ Back to docs](nonblock_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `sizeof`

```
  long b = nonblock ? 1L : 0L;
  return setsockopt(sockfd, SOL_SOCKET, SO_NONBLOCK, &b, sizeof(b));

```

[↑ Back to docs](nonblock_c_docs.md)

### `socket`

```
/*
 * curlx_nonblock() set the given socket to either blocking or non-blocking
 * mode based on the 'nonblock' boolean argument. This function is high...
```

[↑ Back to docs](nonblock_c_docs.md)

### `sockfd`

```
 */
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
```

[↑ Back to docs](nonblock_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `status`

```
    return -1;
  /* Check if the current file status flags have already satisfied
   * the request, if so, it is no need to call fcntl() to replicate ...
```

[↑ Back to docs](nonblock_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
#endif
```

[↑ Back to docs](nonblock_c_docs.md)


## T

### `TRUE`

```
int curlx_nonblock(curl_socket_t sockfd,    /* operate on this */
                   int nonblock   /* TRUE or FALSE */)
{
```

[↑ Back to docs](nonblock_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](nonblock_c_docs.md)

### `unix`

```
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
  int flags;
```

[↑ Back to docs](nonblock_c_docs.md)

### `unsigned`

```
  /* Windows */
  unsigned long flags = nonblock ? 1UL : 0UL;
  return ioctlsocket(sockfd, (long)FIONBIO, &flags);
```

[↑ Back to docs](nonblock_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `used`

```
#else
#  error "no non-blocking method was found/used/set"
#endif
```

[↑ Back to docs](nonblock_c_docs.md)


## V

### `versions`

```
#if defined(HAVE_FCNTL_O_NONBLOCK)
  /* most recent unix versions */
  int flags;
```

[↑ Back to docs](nonblock_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](nonblock_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](nonblock_c_docs.md)

### `Windows`

```

  /* Windows */
  unsigned long flags = nonblock ? 1UL : 0UL;
```

[↑ Back to docs](nonblock_c_docs.md)

### `was`

```
#else
#  error "no non-blocking method was found/used/set"
#endif
```

[↑ Back to docs](nonblock_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](nonblock_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](nonblock_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](nonblock_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](nonblock_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
