# Keywords Index: tool_cb_rea.c

**Source:** `third_party/curl/src/tool_cb_rea.c`
**Total Keywords:** 225

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `activity`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `again`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `allow`

```
     (per->uploadedsofar + rc > per->uploadfilesize)) {
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `anything`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `average`

```
      if(prev.tv_sec)
        /* get a rolling average rate */
        /* rate = rate - rate/4 + tvdiff(now, prev)/4; */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## B

### `back`

```
/*
** callback for CURLOPT_READFUNCTION
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `because`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `bits`

```
    else {
      fd_set bits;
      struct timeval timeout;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `buffer`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `busy`

```
      errno = 0;
      config->readbusy = TRUE;
      return CURL_READFUNC_PAUSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `bytes`

```
    warnf(per->config->global, "File size larger in the end than when "
          "started. Dropping at least %" CURL_FORMAT_CURL_OFF_T " bytes",
    ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURLOPT_READFUNCTION`

```
/*
** callback for CURLOPT_READFUNCTION
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURLOPT_XFERINFOFUNCTION`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION used to unpause busy reads
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURLPAUSE_CONT`

```
      config->readbusy = FALSE;
      curl_easy_pause(per->curl, CURLPAUSE_CONT);
    }
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    warnf(per->config->global, "File size larger in the end than when "
          "started. Dropping at least %" CURL_FORMAT_CURL_OFF_T " bytes",
    ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURL_PROGRESSFUNC_CONTINUE`

```

  return per->noprogress? 0 : CURL_PROGRESSFUNC_CONTINUE;
}
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `CURL_READFUNC_PAUSE`

```
      config->readbusy = TRUE;
      return CURL_READFUNC_PAUSE;
    }
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `call`

```
/*
** callback for CURLOPT_READFUNCTION
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `callback`

```
/*
** callback for CURLOPT_READFUNCTION
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `cannot`

```
    }
    /* since size_t is unsigned we cannot return negative values fine */
    rc = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `case`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `char`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `clientp`

```

int tool_readbusy_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `code`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `come`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `config`

```
  struct per_transfer *per = userdata;
  struct OperationConfig *config = per->config;

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `crazy`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `curl_easy_pause`

```
      config->readbusy = FALSE;
      curl_easy_pause(per->curl, CURLPAUSE_CONT);
    }
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `curl_off_t`

```
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(pe...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `curlx`

```
/* use our own printf() functions */
#include "curlx.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `Dropping`

```
    warnf(per->config->global, "File size larger in the end than when "
          "started. Dropping at least %" CURL_FORMAT_CURL_OFF_T " bytes",
    ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `define`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `deliver`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `delta`

```
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `descriptor`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `did`

```
    if(ulprev == ulnow) {
      /* it did not upload anything since last call */
      struct timeval now = tvnow();
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `dlnow`

```
int tool_readbusy_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `dltotal`

```
int tool_readbusy_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t uln...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `done`

```
     (per->uploadedsofar == per->uploadfilesize)) {
    /* done */
    return 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `down`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## E

### `EAGAIN`

```
  if(rc < 0) {
    if(errno == EAGAIN) {
      errno = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `else`

```
       socket which makes it not work with select() on Windows */
    else {
      fd_set bits;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `end`

```
#include <sys/select.h>
#endif

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `endif`

```
#include <sys/select.h>
#endif

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `errno`

```
  if(rc < 0) {
    if(errno == EAGAIN) {
      errno = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## F

### `FALSE`

```
  }
  config->readbusy = FALSE;

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `FD_SET`

```
      FD_ZERO(&bits);
      FD_SET(per->infd, &bits);
      if(!select(per->infd + 1, &bits, NULL, NULL, &timeout))
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `FD_ZERO`

```

      FD_ZERO(&bits);
      FD_SET(per->infd, &bits);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `File`

```
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(per->config->global, "File size larger in the end than when "
        ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `fd_set`

```
    else {
      fd_set bits;
      struct timeval timeout;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `fine`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `for`

```
/*
** callback for CURLOPT_READFUNCTION
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `functions`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## G

### `get`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `global`

```
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(per->config->global, "File size larger in the end than when "
        ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## H

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `half`

```
    else
      /* sleep half a period */
      tool_go_sleep(25);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `here`

```

  /* when select() returned zero here, it timed out */
  return (size_t)rc;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ifdef`

```

#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ifndef`

```
      return 0;
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `immediately`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `infd`

```
      FD_ZERO(&bits);
      FD_SET(per->infd, &bits);
      if(!select(per->infd + 1, &bits, NULL, NULL, &timeout))
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `input`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `int`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `keeps`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `lame`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `larger`

```
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(per->config->global, "File size larger in the end than when "
        ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `last`

```
    if(ulprev == ulnow) {
      /* it did not upload anything since last call */
      struct timeval now = tvnow();
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `least`

```
    warnf(per->config->global, "File size larger in the end than when "
          "started. Dropping at least %" CURL_FORMAT_CURL_OFF_T " bytes",
    ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `logic`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `long`

```
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `looping`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## M

### `makes`

```
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Windows */
    else...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `might`

```
  if(config->readbusy) {
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back he...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `more`

```
     (per->uploadedsofar + rc > per->uploadfilesize)) {
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `most`

```

      /* wait this long at the most */
      timeout.tv_sec = wait/1000;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `msdelta`

```
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## N

### `NULL`

```
      FD_SET(per->infd, &bits);
      if(!select(per->infd + 1, &bits, NULL, NULL, &timeout))
        return 0; /* timeout */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `negative`

```
    }
    /* since size_t is unsigned we cannot return negative values fine */
    rc = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `nmemb`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `noprogress`

```

  return per->noprogress? 0 : CURL_PROGRESSFUNC_CONTINUE;
}
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `not`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `now`

```
  if(config->timeout_ms) {
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## O

### `OperationConfig`

```
  struct per_transfer *per = userdata;
  struct OperationConfig *config = per->config;

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `originally`

```
     (per->uploadedsofar + rc > per->uploadfilesize)) {
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `our`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `out`

```

  if(config->timeout_ms) {
    struct timeval now = tvnow();
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `own`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `paused`

```
    /* lame code to keep the rate down because the input might not deliver
       anything, get paused again and come back here immediately */
    sta...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `per_transfer`

```
  ssize_t rc = 0;
  struct per_transfer *per = userdata;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `period`

```
    else
      /* sleep half a period */
      tool_go_sleep(25);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `prev`

```
    static long rate = 500;
    static struct timeval prev;
    static curl_off_t ulprev;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `printf`

```
#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
#include "curlx.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## R

### `rate`

```
#include "tool_cb_rea.h"
#include "tool_operate.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `read`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `readbusy`

```
      errno = 0;
      config->readbusy = TRUE;
      return CURL_READFUNC_PAUSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `reads`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION used to unpause busy reads
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `return`

```
    /* done */
    return 0;
  }
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `returned`

```

  /* when select() returned zero here, it timed out */
  return (size_t)rc;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `rolling`

```
      if(prev.tv_sec)
        /* get a rolling average rate */
        /* rate = rate - rate/4 + tvdiff(now, prev)/4; */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `second`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `select`

```
#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
#endif
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `set`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `since`

```
    }
    /* since size_t is unsigned we cannot return negative values fine */
    rc = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `size`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `size_t`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `sleep`

```
#include "tool_msgs.h"
#include "tool_sleep.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `socket`

```
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Windows */
    else...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ssize_t`

```
{
  ssize_t rc = 0;
  struct per_transfer *per = userdata;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `start`

```
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `started`

```
    warnf(per->config->global, "File size larger in the end than when "
          "started. Dropping at least %" CURL_FORMAT_CURL_OFF_T " bytes",
    ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `static`

```
       anything, get paused again and come back here immediately */
    static long rate = 500;
    static struct timeval prev;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `struct`

```
  ssize_t rc = 0;
  struct per_transfer *per = userdata;
  struct OperationConfig *config = per->config;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `sys`

```
#ifdef HAVE_SYS_SELECT_H
#include <sys/select.h>
#endif
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## T

### `TRUE`

```
      errno = 0;
      config->readbusy = TRUE;
      return CURL_READFUNC_PAUSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `than`

```
     (per->uploadedsofar + rc > per->uploadfilesize)) {
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `that`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `timed`

```

  /* when select() returned zero here, it timed out */
  return (size_t)rc;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `timeout`

```

  if(config->timeout_ms) {
    struct timeval now = tvnow();
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `timeout_ms`

```

  if(config->timeout_ms) {
    struct timeval now = tvnow();
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `times`

```
    if(rate >= 50) {
      /* keeps the looping down to 20 times per second in the crazy case */
      config->readbusy = FALSE;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `timeval`

```
  if(config->timeout_ms) {
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_cb_rea`

```
#include "tool_cfgable.h"
#include "tool_cb_rea.h"
#include "tool_operate.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_cfgable`

```

#include "tool_cfgable.h"
#include "tool_cb_rea.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_go_sleep`

```
      /* sleep half a period */
      tool_go_sleep(25);
  }
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_msgs`

```
#include "tool_util.h"
#include "tool_msgs.h"
#include "tool_sleep.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_operate`

```
#include "tool_cb_rea.h"
#include "tool_operate.h"
#include "tool_util.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_read_cb`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_readbusy_cb`

```

int tool_readbusy_cb(void *clientp,
                     curl_off_t dltotal, curl_off_t dlnow,
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_sleep`

```
#include "tool_msgs.h"
#include "tool_sleep.h"

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tool_util`

```
#include "tool_operate.h"
#include "tool_util.h"
#include "tool_msgs.h"
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tv_sec`

```
      /* wait this long at the most */
      timeout.tv_sec = wait/1000;
      timeout.tv_usec = (int)((wait%1000)*1000);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tv_usec`

```
      timeout.tv_sec = wait/1000;
      timeout.tv_usec = (int)((wait%1000)*1000);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tvdiff`

```
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `tvnow`

```
  if(config->timeout_ms) {
    struct timeval now = tvnow();
    long msdelta = tvdiff(now, per->start);
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## U

### `ulnow`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ulprev`

```
    static struct timeval prev;
    static curl_off_t ulprev;

```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `ultotal`

```
                     curl_off_t dltotal, curl_off_t dlnow,
                     curl_off_t ultotal, curl_off_t ulnow)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `unpause`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION used to unpause busy reads
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `unsigned`

```
    }
    /* since size_t is unsigned we cannot return negative values fine */
    rc = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `unused`

```

  (void)dltotal;  /* unused */
  (void)dlnow;  /* unused */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `upload`

```

  if((per->uploadfilesize != -1) &&
     (per->uploadedsofar == per->uploadfilesize)) {
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `uploadedsofar`

```
  if((per->uploadfilesize != -1) &&
     (per->uploadedsofar == per->uploadfilesize)) {
    /* done */
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `uploadfilesize`

```

  if((per->uploadfilesize != -1) &&
     (per->uploadedsofar == per->uploadfilesize)) {
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `uploading`

```
     (per->uploadedsofar + rc > per->uploadfilesize)) {
    /* do not allow uploading more than originally set out to do */
    curl_off_t delta = per...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `used`

```
/*
** callback for CURLOPT_XFERINFOFUNCTION used to unpause busy reads
*/
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `userdata`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## V

### `values`

```
    }
    /* since size_t is unsigned we cannot return negative values fine */
    rc = 0;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `void`

```

size_t tool_read_cb(char *buffer, size_t sz, size_t nmemb, void *userdata)
{
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `Windows`

```
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Windows */
    else...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `wait`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `waits`

```
#ifndef _WIN32
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Wind...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `warnf`

```
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(per->config->global, "File size larger in the end than when "
        ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `when`

```
    curl_off_t delta = per->uploadedsofar + rc - per->uploadfilesize;
    warnf(per->config->global, "File size larger in the end than when "
        ...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `with`

```
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Windows */
    else...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `work`

```
    /* this logic waits on read activity on a file descriptor that is not a
       socket which makes it not work with select() on Windows */
    else...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_cb_rea_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


## Z

### `zero`

```

  /* when select() returned zero here, it timed out */
  return (size_t)rc;
```

[↑ Back to docs](tool_cb_rea_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
