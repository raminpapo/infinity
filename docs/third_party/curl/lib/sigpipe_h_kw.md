# Keywords Index: sigpipe.h

**Source:** `third_party/curl/lib/sigpipe.h`
**Total Keywords:** 139

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sigpipe_h_docs.md)

### `action`

```
struct sigpipe_ignore {
  struct sigaction old_pipe_act;
  bool no_signal;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `after`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `again`

```
 * internals, and then sigpipe_restore() will restore the situation when we
 * return from libcurl again.
 */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `around`

```
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
  ig->no_signal = data->set.no_signal;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)


## B

### `back`

```
/*
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
```

[↑ Back to docs](sigpipe_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sigpipe_h_docs.md)

### `because`

```
{
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `bool`

```
  struct sigaction old_pipe_act;
  bool no_signal;
};
```

[↑ Back to docs](sigpipe_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `Curl_easy`

```
 */
static void sigpipe_ignore(struct Curl_easy *data,
                           struct sigpipe_ignore *ig)
```

[↑ Back to docs](sigpipe_h_docs.md)

### `Curl_nop_stmt`

```
/* for systems without sigaction */
#define sigpipe_ignore(x,y) Curl_nop_stmt
#define sigpipe_apply(x,y) Curl_nop_stmt
```

[↑ Back to docs](sigpipe_h_docs.md)

### `called`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `corresponding`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](sigpipe_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `data`

```
 */
static void sigpipe_ignore(struct Curl_easy *data,
                           struct sigpipe_ignore *ig)
```

[↑ Back to docs](sigpipe_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SIGPIPE_H
#define HEADER_CURL_SIGPIPE_H
/***************************************************************************
```

[↑ Back to docs](sigpipe_h_docs.md)

### `defined`

```

#if defined(HAVE_SIGACTION) &&        \
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](sigpipe_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sigpipe_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `else`

```

#else
/* for systems without sigaction */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `endif`

```
#define SIGPIPE_VARIABLE(x)
#endif

```

[↑ Back to docs](sigpipe_h_docs.md)

### `existing`

```
    struct sigaction action;
    /* first, extract the existing situation */
    sigaction(SIGPIPE, NULL, &ig->old_pipe_act);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `extract`

```
    struct sigaction action;
    /* first, extract the existing situation */
    sigaction(SIGPIPE, NULL, &ig->old_pipe_act);
```

[↑ Back to docs](sigpipe_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `first`

```
    struct sigaction action;
    /* first, extract the existing situation */
    sigaction(SIGPIPE, NULL, &ig->old_pipe_act);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `for`

```
#else
/* for systems without sigaction */
#define sigpipe_ignore(x,y) Curl_nop_stmt
```

[↑ Back to docs](sigpipe_h_docs.md)

### `from`

```
 * internals, and then sigpipe_restore() will restore the situation when we
 * return from libcurl again.
 */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)


## G

### `get`

```
{
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
```

[↑ Back to docs](sigpipe_h_docs.md)


## H

### `HAVE_SIGACTION`

```

#if defined(HAVE_SIGACTION) &&        \
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](sigpipe_h_docs.md)

### `HEADER_CURL_SIGPIPE_H`

```
#ifndef HEADER_CURL_SIGPIPE_H
#define HEADER_CURL_SIGPIPE_H
```

[↑ Back to docs](sigpipe_h_docs.md)

### `handler`

```
    /* ignore this signal */
    action.sa_handler = SIG_IGN;
    sigaction(SIGPIPE, &action, NULL);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `handling`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SIGPIPE_H
#define HEADER_CURL_SIGPIPE_H
```

[↑ Back to docs](sigpipe_h_docs.md)

### `ignore`

```

struct sigpipe_ignore {
  struct sigaction old_pipe_act;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](sigpipe_h_docs.md)

### `internals`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `libcurl`

```
/*
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
```

[↑ Back to docs](sigpipe_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `local`

```
{
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
```

[↑ Back to docs](sigpipe_h_docs.md)


## M

### `MUST`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `makes`

```
/*
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
```

[↑ Back to docs](sigpipe_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `memset`

```
{
  memset(ig, 0, sizeof(*ig));
}
```

[↑ Back to docs](sigpipe_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `might`

```
{
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)


## N

### `NULL`

```
    /* first, extract the existing situation */
    sigaction(SIGPIPE, NULL, &ig->old_pipe_act);
    action = ig->old_pipe_act;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `no_signal`

```
  struct sigaction old_pipe_act;
  bool no_signal;
};
```

[↑ Back to docs](sigpipe_h_docs.md)

### `not`

```
{
  /* get a local copy of no_signal because the Curl_easy might not be
     around when we restore */
```

[↑ Back to docs](sigpipe_h_docs.md)


## O

### `old_pipe_act`

```
struct sigpipe_ignore {
  struct sigaction old_pipe_act;
  bool no_signal;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `only`

```
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `opinion`

```
/*
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
```

[↑ Back to docs](sigpipe_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `outside`

```
/*
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
```

[↑ Back to docs](sigpipe_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `puts`

```
/*
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
```

[↑ Back to docs](sigpipe_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `restore`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `return`

```
 * internals, and then sigpipe_restore() will restore the situation when we
 * return from libcurl again.
 */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `running`

```
/*
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
```

[↑ Back to docs](sigpipe_h_docs.md)


## S

### `SIGPIPE`

```
#ifndef HEADER_CURL_SIGPIPE_H
#define HEADER_CURL_SIGPIPE_H
```

[↑ Back to docs](sigpipe_h_docs.md)

### `SIGPIPE_VARIABLE`

```

#define SIGPIPE_VARIABLE(x) struct sigpipe_ignore x

```

[↑ Back to docs](sigpipe_h_docs.md)

### `SIG_IGN`

```
    /* ignore this signal */
    action.sa_handler = SIG_IGN;
    sigaction(SIGPIPE, &action, NULL);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sa_handler`

```
    /* ignore this signal */
    action.sa_handler = SIG_IGN;
    sigaction(SIGPIPE, &action, NULL);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](sigpipe_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sigaction`

```
struct sigpipe_ignore {
  struct sigaction old_pipe_act;
  bool no_signal;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `signal`

```
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
#include <signal.h>

```

[↑ Back to docs](sigpipe_h_docs.md)

### `sigpipe_apply`

```

static void sigpipe_apply(struct Curl_easy *data,
                          struct sigpipe_ignore *ig)
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sigpipe_ignore`

```

struct sigpipe_ignore {
  struct sigaction old_pipe_act;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sigpipe_init`

```

static void sigpipe_init(struct sigpipe_ignore *ig)
{
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sigpipe_restore`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `situation`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sizeof`

```
{
  memset(ig, 0, sizeof(*ig));
}
```

[↑ Back to docs](sigpipe_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `state`

```
  if(!ig->no_signal)
    /* restore the outside state */
    sigaction(SIGPIPE, &ig->old_pipe_act, NULL);
```

[↑ Back to docs](sigpipe_h_docs.md)

### `static`

```

static void sigpipe_init(struct sigpipe_ignore *ig)
{
```

[↑ Back to docs](sigpipe_h_docs.md)

### `struct`

```

struct sigpipe_ignore {
  struct sigaction old_pipe_act;
```

[↑ Back to docs](sigpipe_h_docs.md)

### `sure`

```
/*
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
```

[↑ Back to docs](sigpipe_h_docs.md)

### `systems`

```
#else
/* for systems without sigaction */
#define sigpipe_ignore(x,y) Curl_nop_stmt
```

[↑ Back to docs](sigpipe_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `then`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)


## U

### `USE_MBEDTLS`

```
#if defined(HAVE_SIGACTION) &&        \
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
#include <signal.h>
```

[↑ Back to docs](sigpipe_h_docs.md)

### `USE_OPENSSL`

```
#if defined(HAVE_SIGACTION) &&        \
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
#include <signal.h>
```

[↑ Back to docs](sigpipe_h_docs.md)

### `USE_WOLFSSL`

```
#if defined(HAVE_SIGACTION) &&        \
  (defined(USE_OPENSSL) || defined(USE_MBEDTLS) || defined(USE_WOLFSSL))
#include <signal.h>
```

[↑ Back to docs](sigpipe_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sigpipe_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `used`

```
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * sigpipe_ignore() was used.
 */
```

[↑ Back to docs](sigpipe_h_docs.md)


## V

### `void`

```

static void sigpipe_init(struct sigpipe_ignore *ig)
{
```

[↑ Back to docs](sigpipe_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sigpipe_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sigpipe_h_docs.md)

### `was`

```
 * and SIGPIPE handling. It MUST only be called after a corresponding
 * sigpipe_ignore() was used.
 */
```

[↑ Back to docs](sigpipe_h_docs.md)

### `when`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sigpipe_h_docs.md)

### `while`

```
/*
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
```

[↑ Back to docs](sigpipe_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `will`

```
 * sigpipe_ignore() makes sure we ignore SIGPIPE while running libcurl
 * internals, and then sigpipe_restore() will restore the situation when we
 * ...
```

[↑ Back to docs](sigpipe_h_docs.md)

### `without`

```
#else
/* for systems without sigaction */
#define sigpipe_ignore(x,y) Curl_nop_stmt
```

[↑ Back to docs](sigpipe_h_docs.md)

### `world`

```
/*
 * sigpipe_restore() puts back the outside world's opinion of signal handler
 * and SIGPIPE handling. It MUST only be called after a corresponding
```

[↑ Back to docs](sigpipe_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sigpipe_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sigpipe_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
