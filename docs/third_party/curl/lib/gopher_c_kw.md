# Keywords Index: gopher.c

**Source:** `third_party/curl/lib/gopher.c`
**Total Keywords:** 252

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gopher_c_docs.md)

### `all`

```

  *done = TRUE; /* unconditionally */

```

[↑ Back to docs](gopher_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `amount`

```
  ssize_t k;
  size_t amount, len;
  int what;
```

[↑ Back to docs](gopher_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `aprintf`

```
  if(query)
    gopherpath = aprintf("%s?%s", path, query);
  else
```

[↑ Back to docs](gopher_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `around`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_GOPHER,         ...
```

[↑ Back to docs](gopher_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)


## B

### `BLOCKING`

```
    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather b...
```

[↑ Back to docs](gopher_c_docs.md)

### `Break`

```
  for(;;) {
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
```

[↑ Back to docs](gopher_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gopher_c_docs.md)

### `because`

```
  for(;;) {
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
```

[↑ Back to docs](gopher_c_docs.md)

### `behavior`

```
    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather b...
```

[↑ Back to docs](gopher_c_docs.md)

### `bool`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `break`

```
    if(strlen(sel) < 1)
      break;

```

[↑ Back to docs](gopher_c_docs.md)

### `build`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `busyloop`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)


## C

### `CLIENTWRITE_HEADER`

```
    if(!result) { /* Which may not have written it all! */
      result = Curl_client_write(data, CLIENTWRITE_HEADER, sel, amount);
      if(result)
```

[↑ Back to docs](gopher_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLE_OK`

```
  (void)done;
  return CURLE_OK;
}
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    if(timeout_ms < 0) {
      result = CURLE_OPERATION_TIMEDOUT;
      break;
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!gopherpath)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](gopher_c_docs.md)

### `CURLE_SEND_ERROR`

```
    if(what < 0) {
      result = CURLE_SEND_ERROR;
      break;
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLPROTO_GOPHER`

```
  PORT_GOPHER,                          /* defport */
  CURLPROTO_GOPHER,                     /* protocol */
  CURLPROTO_GOPHER,                     /...
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLPROTO_GOPHERS`

```
  PORT_GOPHER,                          /* defport */
  CURLPROTO_GOPHERS,                    /* protocol */
  CURLPROTO_GOPHER,                     /...
```

[↑ Back to docs](gopher_c_docs.md)

### `CURL_DISABLE_GOPHER`

```

#ifndef CURL_DISABLE_GOPHER

```

[↑ Back to docs](gopher_c_docs.md)

### `CURL_XFER_RECV`

```

  Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
  return CURLE_OK;
```

[↑ Back to docs](gopher_c_docs.md)

### `CURLcode`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `Create`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_client_write`

```
    if(!result) { /* Which may not have written it all! */
      result = Curl_client_write(data, CLIENTWRITE_HEADER, sel, amount);
      if(result)
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_conn_connect`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, TRUE, done);
  if(result)
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_easy`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_gopher = {
  "gopher",                             /* scheme */
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_handler_gopher`

```

const struct Curl_handler Curl_handler_gopher = {
  "gopher",                             /* scheme */
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_handler_gophers`

```
#ifdef USE_SSL
const struct Curl_handler Curl_handler_gophers = {
  "gophers",                            /* scheme */
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_timeleft`

```

    timeout_ms = Curl_timeleft(data, NULL, FALSE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_urldecode`

```
    /* ... and finally unescape */
    result = Curl_urldecode(newp, 0, &sel, &len, REJECT_ZERO);
    free(gopherpath);
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_xfer_send`

```

    result = Curl_xfer_send(data, sel, k, &amount);
    if(!result) { /* Which may not have written it all! */
```

[↑ Back to docs](gopher_c_docs.md)

### `Curl_xfer_setup1`

```

  Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
  return CURLE_OK;
```

[↑ Back to docs](gopher_c_docs.md)

### `case`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `cases`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `causes`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `cfilters`

```
#include "sendf.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `char`

```
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
  char *gopherpath;
  char *path = data->state.up.path;
```

[↑ Back to docs](gopher_c_docs.md)

### `character`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)

### `command`

```
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
 */
```

[↑ Back to docs](gopher_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `connclose`

```
  if(result)
    connclose(conn, "Failed TLS connection");
  *done = TRUE;
```

[↑ Back to docs](gopher_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "progress.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](gopher_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = data->conn;
  CURLcode result;
```

[↑ Back to docs](gopher_c_docs.md)

### `connecting`

```
static CURLcode gopher_connect(struct Curl_easy *data, bool *done);
static CURLcode gopher_connecting(struct Curl_easy *data, bool *done);
#endif
```

[↑ Back to docs](gopher_c_docs.md)

### `connection`

```
  "gopher",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  gopher_do,                      ...
```

[↑ Back to docs](gopher_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](gopher_c_docs.md)

### `const`

```

const struct Curl_handler Curl_handler_gopher = {
  "gopher",                             /* scheme */
```

[↑ Back to docs](gopher_c_docs.md)

### `convert`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gopher_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](gopher_c_docs.md)

### `curl_printf`

```
#include "warnless.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](gopher_c_docs.md)

### `curl_socket_t`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
  char *gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)

### `curlx_uztosz`

```

  k = curlx_uztosz(len);

```

[↑ Back to docs](gopher_c_docs.md)


## D

### `DEBUGASSERT`

```
  /* path is guaranteed non-NULL */
  DEBUGASSERT(path);

```

[↑ Back to docs](gopher_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `Degenerate`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](gopher_c_docs.md)

### `declarations`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](gopher_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_GOPHER,                          /* defport */
  CURLPROTO_GOPHER,             ...
```

[↑ Back to docs](gopher_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `did`

```
      if(k < 1)
        break; /* but it did write it all */
    }
```

[↑ Back to docs](gopher_c_docs.md)

### `disconnect`

```
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                   ...
```

[↑ Back to docs](gopher_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gopher_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `do_it`

```
  ZERO_NULL,                            /* setup_connection */
  gopher_do,                            /* do_it */
  ZERO_NULL,                       ...
```

[↑ Back to docs](gopher_c_docs.md)

### `do_more`

```
  ZERO_NULL,                            /* done */
  ZERO_NULL,                            /* do_more */
  ZERO_NULL,                            /* co...
```

[↑ Back to docs](gopher_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](gopher_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](gopher_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](gopher_c_docs.md)

### `done`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `download`

```
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
 */
```

[↑ Back to docs](gopher_c_docs.md)

### `drop`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `else`

```
    gopherpath = aprintf("%s?%s", path, query);
  else
    gopherpath = strdup(path);
```

[↑ Back to docs](gopher_c_docs.md)

### `empty`

```
  for(;;) {
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
```

[↑ Back to docs](gopher_c_docs.md)

### `endif`

```
static CURLcode gopher_connecting(struct Curl_easy *data, bool *done);
#endif

```

[↑ Back to docs](gopher_c_docs.md)

### `entire`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `errno`

```
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
    if(strlen(s...
```

[↑ Back to docs](gopher_c_docs.md)

### `escape`

```
#include "url.h"
#include "escape.h"
#include "warnless.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gopher_c_docs.md)


## F

### `FALSE`

```

    timeout_ms = Curl_timeleft(data, NULL, FALSE);
    if(timeout_ms < 0) {
```

[↑ Back to docs](gopher_c_docs.md)

### `FIRSTSOCKET`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, TRUE, done);
  if(result)
```

[↑ Back to docs](gopher_c_docs.md)

### `Failed`

```
  if(result)
    connclose(conn, "Failed TLS connection");
  *done = TRUE;
```

[↑ Back to docs](gopher_c_docs.md)

### `Forward`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](gopher_c_docs.md)

### `fail`

```
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
    if(strlen(s...
```

[↑ Back to docs](gopher_c_docs.md)

### `failf`

```
  if(result) {
    failf(data, "Failed sending Gopher request");
    return result;
```

[↑ Back to docs](gopher_c_docs.md)

### `family`

```
  CURLPROTO_GOPHER,                     /* protocol */
  CURLPROTO_GOPHER,                     /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](gopher_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `finally`

```

    /* ... and finally unescape */
    result = Curl_urldecode(newp, 0, &sel, &len, REJECT_ZERO);
```

[↑ Back to docs](gopher_c_docs.md)

### `first`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)

### `flags`

```
  CURLPROTO_GOPHER,                     /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](gopher_c_docs.md)

### `for`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `free`

```
    len = strlen(sel);
    free(gopherpath);
  }
```

[↑ Back to docs](gopher_c_docs.md)

### `function`

```
    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather b...
```

[↑ Back to docs](gopher_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gopher_c_docs.md)


## G

### `Gopher`

```
/*
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
```

[↑ Back to docs](gopher_c_docs.md)

### `gopher`

```
#include "progress.h"
#include "gopher.h"
#include "select.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `gopher_connect`

```
#ifdef USE_SSL
static CURLcode gopher_connect(struct Curl_easy *data, bool *done);
static CURLcode gopher_connecting(struct Curl_easy *data, bool *don...
```

[↑ Back to docs](gopher_c_docs.md)

### `gopher_connecting`

```
static CURLcode gopher_connect(struct Curl_easy *data, bool *done);
static CURLcode gopher_connecting(struct Curl_easy *data, bool *done);
#endif
```

[↑ Back to docs](gopher_c_docs.md)

### `gopher_do`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `gopherpath`

```
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
  char *gopherpath;
  char *path = data->state.up.path;
```

[↑ Back to docs](gopher_c_docs.md)

### `gophers`

```
#ifdef USE_SSL
const struct Curl_handler Curl_handler_gophers = {
  "gophers",                            /* scheme */
```

[↑ Back to docs](gopher_c_docs.md)

### `guaranteed`

```

  /* path is guaranteed non-NULL */
  DEBUGASSERT(path);
```

[↑ Back to docs](gopher_c_docs.md)


## H

### `handler`

```
/*
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
```

[↑ Back to docs](gopher_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `ifdef`

```
static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
static CURLcode gopher_connect(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](gopher_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_GOPHER

```

[↑ Back to docs](gopher_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](gopher_c_docs.md)

### `int`

```
#include "warnless.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `item`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gopher_c_docs.md)


## L

### `LibreSSL`

```
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
    if(strlen(s...
```

[↑ Back to docs](gopher_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `len`

```
  ssize_t k;
  size_t amount, len;
  int what;
```

[↑ Back to docs](gopher_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `loop`

```
  for(;;) {
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
```

[↑ Back to docs](gopher_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](gopher_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)


## N

### `NULL`

```
  "gopher",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  gopher_do,                      ...
```

[↑ Back to docs](gopher_c_docs.md)

### `newp`

```
  else {
    char *newp;

```

[↑ Back to docs](gopher_c_docs.md)

### `nice`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `non`

```

  /* path is guaranteed non-NULL */
  DEBUGASSERT(path);
```

[↑ Back to docs](gopher_c_docs.md)

### `not`

```
    result = Curl_xfer_send(data, sel, k, &amount);
    if(!result) { /* Which may not have written it all! */
      result = Curl_client_write(data, ...
```

[↑ Back to docs](gopher_c_docs.md)

### `now`

```
       split up in a do and a doing piece where the pieces that are not
       possible to send now will be sent in the doing function repeatedly
    ...
```

[↑ Back to docs](gopher_c_docs.md)


## O

### `OpenSSL`

```
  for(;;) {
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
```

[↑ Back to docs](gopher_c_docs.md)

### `Otherwise`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)

### `off`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `out`

```
  char *sel_org = NULL;
  timediff_t timeout_ms;
  ssize_t k;
```

[↑ Back to docs](gopher_c_docs.md)


## P

### `PORT_GOPHER`

```
  ZERO_NULL,                            /* attach connection */
  PORT_GOPHER,                          /* defport */
  CURLPROTO_GOPHER,             ...
```

[↑ Back to docs](gopher_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_GOPHER,                     /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](gopher_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_GOPHER,                     /* family */
  PROTOPT_SSL                           /* flags */
};
```

[↑ Back to docs](gopher_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](gopher_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `path`

```
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
  char *gopherpath;
  char *path = data->state.up.path;
```

[↑ Back to docs](gopher_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  ZERO_NULL,               ...
```

[↑ Back to docs](gopher_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gopher_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gopher_c_docs.md)

### `piece`

```
       BLOCKING behavior which is a NO-NO. This function should rather be
       split up in a do and a doing piece where the pieces that are not
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `pieces`

```
       BLOCKING behavior which is a NO-NO. This function should rather be
       split up in a do and a doing piece where the pieces that are not
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `possible`

```
       split up in a do and a doing piece where the pieces that are not
       possible to send now will be sent in the doing function repeatedly
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `progress`

```
#include "connect.h"
#include "progress.h"
#include "gopher.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](gopher_c_docs.md)

### `protocol`

```
/*
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
```

[↑ Back to docs](gopher_c_docs.md)

### `protocols`

```
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
 */
```

[↑ Back to docs](gopher_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)


## Q

### `query`

```
  char *path = data->state.up.path;
  char *query = data->state.up.query;
  char *sel = NULL;
```

[↑ Back to docs](gopher_c_docs.md)


## R

### `REJECT_ZERO`

```
    /* ... and finally unescape */
    result = Curl_urldecode(newp, 0, &sel, &len, REJECT_ZERO);
    free(gopherpath);
```

[↑ Back to docs](gopher_c_docs.md)

### `rather`

```
    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather b...
```

[↑ Back to docs](gopher_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `repeatedly`

```
       split up in a do and a doing piece where the pieces that are not
       possible to send now will be sent in the doing function repeatedly
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `request`

```
       possible to send now will be sent in the doing function repeatedly
       until the entire request is sent.
    */
```

[↑ Back to docs](gopher_c_docs.md)

### `result`

```
  struct connectdata *conn = data->conn;
  CURLcode result;

```

[↑ Back to docs](gopher_c_docs.md)

### `return`

```
  (void)done;
  return CURLE_OK;
}
```

[↑ Back to docs](gopher_c_docs.md)


## S

### `SOCKET_WRITABLE`

```
    */
    what = SOCKET_WRITABLE(sockfd, timeout_ms);
    if(what < 0) {
```

[↑ Back to docs](gopher_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gopher_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_gopher = {
  "gopher",                             /* scheme */
  ZERO_NULL,                            /* setu...
```

[↑ Back to docs](gopher_c_docs.md)

### `sel`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `sel_org`

```
  char *sel = NULL;
  char *sel_org = NULL;
  timediff_t timeout_ms;
```

[↑ Back to docs](gopher_c_docs.md)

### `select`

```
#include "gopher.h"
#include "select.h"
#include "strdup.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `selector`

```

  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
```

[↑ Back to docs](gopher_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `send`

```
#include "transfer.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `sendf`

```
#include "transfer.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `sending`

```
  if(result) {
    failf(data, "Failed sending Gopher request");
    return result;
```

[↑ Back to docs](gopher_c_docs.md)

### `sent`

```
       split up in a do and a doing piece where the pieces that are not
       possible to send now will be sent in the doing function repeatedly
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `setup_connection`

```
  "gopher",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  gopher_do,                      ...
```

[↑ Back to docs](gopher_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `simple`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `size_t`

```
  timediff_t timeout_ms;
  ssize_t k;
  size_t amount, len;
```

[↑ Back to docs](gopher_c_docs.md)

### `sock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](gopher_c_docs.md)

### `sockfd`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sockfd = conn->sock[FIRSTSOCKET];
  char *gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `split`

```
       BLOCKING behavior which is a NO-NO. This function should rather be
       split up in a do and a doing piece where the pieces that are not
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `ssize_t`

```
  timediff_t timeout_ms;
  ssize_t k;
  size_t amount, len;
```

[↑ Back to docs](gopher_c_docs.md)

### `state`

```
  char *gopherpath;
  char *path = data->state.up.path;
  char *query = data->state.up.query;
```

[↑ Back to docs](gopher_c_docs.md)

### `static`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)

### `strdup`

```
#include "select.h"
#include "strdup.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `strlen`

```
  /* Create selector. Degenerate cases: / and /1 => convert to "" */
  if(strlen(gopherpath) <= 2) {
    sel = (char *)"";
```

[↑ Back to docs](gopher_c_docs.md)

### `struct`

```

static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
```

[↑ Back to docs](gopher_c_docs.md)


## T

### `TIMEDIFF_T_MAX`

```
    if(!timeout_ms)
      timeout_ms = TIMEDIFF_T_MAX;

```

[↑ Back to docs](gopher_c_docs.md)

### `TLS`

```
  if(result)
    connclose(conn, "Failed TLS connection");
  *done = TRUE;
```

[↑ Back to docs](gopher_c_docs.md)

### `TRUE`

```

  result = Curl_conn_connect(data, FIRSTSOCKET, TRUE, done);
  if(result)
```

[↑ Back to docs](gopher_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `template`

```
 * Gopher protocol handler.
 * This is also a nice simple template to build off for simple
 * connect-command-download protocols.
```

[↑ Back to docs](gopher_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `that`

```
       BLOCKING behavior which is a NO-NO. This function should rather be
       split up in a do and a doing piece where the pieces that are not
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `thing`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)

### `timediff_t`

```
  char *sel_org = NULL;
  timediff_t timeout_ms;
  ssize_t k;
```

[↑ Back to docs](gopher_c_docs.md)

### `timeout_ms`

```
  char *sel_org = NULL;
  timediff_t timeout_ms;
  ssize_t k;
```

[↑ Back to docs](gopher_c_docs.md)

### `transfer`

```
#include <curl/curl.h>
#include "transfer.h"
#include "sendf.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `type`

```

    /* Otherwise, drop / and the first character (i.e., item type) ... */
    newp = gopherpath;
```

[↑ Back to docs](gopher_c_docs.md)


## U

### `USE_SSL`

```
static CURLcode gopher_do(struct Curl_easy *data, bool *done);
#ifdef USE_SSL
static CURLcode gopher_connect(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](gopher_c_docs.md)

### `unconditionally`

```

  *done = TRUE; /* unconditionally */

```

[↑ Back to docs](gopher_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `unescape`

```

    /* ... and finally unescape */
    result = Curl_urldecode(newp, 0, &sel, &len, REJECT_ZERO);
```

[↑ Back to docs](gopher_c_docs.md)

### `until`

```
       possible to send now will be sent in the doing function repeatedly
       until the entire request is sent.
    */
```

[↑ Back to docs](gopher_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gopher_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](gopher_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)


## V

### `void`

```
{
  (void)data;
  (void)done;
```

[↑ Back to docs](gopher_c_docs.md)

### `vtls`

```
#include "strdup.h"
#include "vtls/vtls.h"
#include "url.h"
```

[↑ Back to docs](gopher_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gopher_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gopher_c_docs.md)

### `Which`

```
    result = Curl_xfer_send(data, sel, k, &amount);
    if(!result) { /* Which may not have written it all! */
      result = Curl_client_write(data, ...
```

[↑ Back to docs](gopher_c_docs.md)

### `warnless`

```
#include "escape.h"
#include "warnless.h"
#include "curl_printf.h"
```

[↑ Back to docs](gopher_c_docs.md)

### `what`

```
  size_t amount, len;
  int what;

```

[↑ Back to docs](gopher_c_docs.md)

### `where`

```
       BLOCKING behavior which is a NO-NO. This function should rather be
       split up in a do and a doing piece where the pieces that are not
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gopher_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gopher_c_docs.md)

### `will`

```
       split up in a do and a doing piece where the pieces that are not
       possible to send now will be sent in the doing function repeatedly
    ...
```

[↑ Back to docs](gopher_c_docs.md)

### `with`

```
    /* Break out of the loop if the selector is empty because OpenSSL and/or
       LibreSSL fail with errno 0 if this is the case. */
    if(strlen(s...
```

[↑ Back to docs](gopher_c_docs.md)

### `work`

```

    /* Do not busyloop. The entire loop thing is a work-around as it causes a
       BLOCKING behavior which is a NO-NO. This function should rather ...
```

[↑ Back to docs](gopher_c_docs.md)

### `write`

```
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                        ...
```

[↑ Back to docs](gopher_c_docs.md)

### `write_resp`

```
  ZERO_NULL,                            /* disconnect */
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                        ...
```

[↑ Back to docs](gopher_c_docs.md)

### `write_resp_hd`

```
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                     ...
```

[↑ Back to docs](gopher_c_docs.md)

### `written`

```
    result = Curl_xfer_send(data, sel, k, &amount);
    if(!result) { /* Which may not have written it all! */
      result = Curl_client_write(data, ...
```

[↑ Back to docs](gopher_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gopher_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gopher_c_docs.md)


## Z

### `ZERO_NULL`

```
  "gopher",                             /* scheme */
  ZERO_NULL,                            /* setup_connection */
  gopher_do,                      ...
```

[↑ Back to docs](gopher_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
