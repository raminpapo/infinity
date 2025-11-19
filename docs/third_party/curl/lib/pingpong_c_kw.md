# Keywords Index: pingpong.c

**Source:** `third_party/curl/lib/pingpong.c`
**Total Keywords:** 372

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_c_docs.md)

### `about`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `accessed`

```
        /* When at "end of response", keep the endofresp line first in the
           buffer since it will be accessed outside (by pingpong
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `additional`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `adjust`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `after`

```
           parsers). Store the overflow counter to inform about additional
           data in this buffer after the endofresp line. */
        pp->nfi...
```

[↑ Back to docs](pingpong_c_docs.md)

### `all`

```
  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
```

[↑ Back to docs](pingpong_c_docs.md)

### `already`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `any`

```
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
     supposed to govern the response for any given server response, not fo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `append`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_c_docs.md)

### `appended`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `args`

```
                        const char *fmt,
                        va_list args)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `around`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `arrive`

```
  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
  timeout_ms = respo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)


## B

### `back`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `bail`

```
  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
  timeout_ms = respo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_c_docs.md)

### `because`

```
  /* if CURLOPT_SERVER_RESPONSE_TIMEOUT is set, use that to determine
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
    ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `before`

```
  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
  timeout_ms = respo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `beginning`

```
  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
```

[↑ Back to docs](pingpong_c_docs.md)

### `block`

```
CURLcode Curl_pp_statemach(struct Curl_easy *data,
                           struct pingpong *pp, bool block,
                           bool disconn...
```

[↑ Back to docs](pingpong_c_docs.md)

### `bool`

```
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `break`

```
        pp->nread_resp = 0; /* restart */
        break;
      }
```

[↑ Back to docs](pingpong_c_docs.md)

### `buffer`

```
                              int sockindex,
                              char *buffer,
                              size_t buflen,
```

[↑ Back to docs](pingpong_c_docs.md)

### `buflen`

```
                              char *buffer,
                              size_t buflen,
                              ssize_t *nread)
```

[↑ Back to docs](pingpong_c_docs.md)

### `bytes`

```
{
  size_t bytes_written = 0;
  size_t write_len;
```

[↑ Back to docs](pingpong_c_docs.md)

### `bytes_written`

```
{
  size_t bytes_written = 0;
  size_t write_len;
```

[↑ Back to docs](pingpong_c_docs.md)


## C

### `CLIENTWRITE_INFO`

```
       */
      result = Curl_client_write(data, CLIENTWRITE_INFO, line, length);
      if(result)
```

[↑ Back to docs](pingpong_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `CRLF`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
    else
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_AGAIN`

```
  result = Curl_conn_send(data, FIRSTSOCKET, s, write_len, &bytes_written);
  if(result == CURLE_AGAIN) {
    bytes_written = 0;
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_OK`

```
  timediff_t timeout_ms = Curl_pp_state_timeout(data, pp, disconnecting);
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    failf(data, "server response timeout");
    return CURLE_OPERATION_TIMEDOUT; /* already too little time */
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    failf(data, "select/poll error");
    result = CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_RECV_ERROR`

```
      failf(data, "response reading failed (errno: %d)", SOCKERRNO);
      return CURLE_RECV_ERROR;
    }
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLE_SEND_ERROR`

```
    /* cannot send without a connection! */
    return CURLE_SEND_ERROR;

```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLINFO_HEADER_IN`

```
#endif
        Curl_debug(data, CURLINFO_HEADER_IN, line, length);

```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLINFO_HEADER_OUT`

```

  Curl_debug(data, CURLINFO_HEADER_OUT, s, bytes_written);

```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLMIN`

```
    /* pick the lowest number */
    timeout_ms = CURLMIN(timeout_ms, timeout2_ms);
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLOPT_SERVER_RESPONSE_TIMEOUT`

```

  /* if CURLOPT_SERVER_RESPONSE_TIMEOUT is set, use that to determine
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURL_SOCKET_BAD`

```
  else
    rc = Curl_socket_check(pp->sendleft?CURL_SOCKET_BAD:sock, /* reading */
                           CURL_SOCKET_BAD,
```

[↑ Back to docs](pingpong_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_pp_statemach(struct Curl_easy *data,
                           struct pingpong *pp, bool block,
```

[↑ Back to docs](pingpong_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_client_write`

```
       */
      result = Curl_client_write(data, CLIENTWRITE_INFO, line, length);
      if(result)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_conn_data_pending`

```

  if(Curl_conn_data_pending(data, FIRSTSOCKET))
    rc = 1;
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_conn_recv`

```
#endif
  result = Curl_conn_recv(data, sockindex, buffer, buflen, nread);
#ifdef HAVE_GSSAPI
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_conn_send`

```
#endif
  result = Curl_conn_send(data, FIRSTSOCKET, s, write_len, &bytes_written);
  if(result == CURLE_AGAIN) {
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_debug`

```

  Curl_debug(data, CURLINFO_HEADER_OUT, s, bytes_written);

```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_addn`

```
  /* append CRLF */
  result = Curl_dyn_addn(&pp->sendbuf, "\r\n", 2);
  if(result)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_free`

```
{
  Curl_dyn_free(&pp->sendbuf);
  Curl_dyn_free(&pp->recvbuf);
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_init`

```
  pp->pending_resp = TRUE;
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
  Curl_dyn_init(&pp->recvbuf, DYN_PINGPPONG_CMD);
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_len`

```
  pp->pending_resp = TRUE;
  write_len = Curl_dyn_len(&pp->sendbuf);
  s = Curl_dyn_ptr(&pp->sendbuf);
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_ptr`

```
  write_len = Curl_dyn_len(&pp->sendbuf);
  s = Curl_dyn_ptr(&pp->sendbuf);

```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_reset`

```

  Curl_dyn_reset(&pp->sendbuf);
  result = Curl_dyn_vaddf(&pp->sendbuf, fmt, args);
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_tail`

```
    /* trim off the "final" leading part */
    Curl_dyn_tail(&pp->recvbuf, full -  pp->nfinal);

```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_dyn_vaddf`

```
  Curl_dyn_reset(&pp->sendbuf);
  result = Curl_dyn_vaddf(&pp->sendbuf, fmt, args);
  if(result)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_easy`

```
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_now`

```
  timeout_ms = response_time -
    Curl_timediff(Curl_now(), pp->response); /* spent time */

```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pgrsUpdate`

```
    /* if we did not wait, we do not have to spend time on this now */
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_disconnect`

```

CURLcode Curl_pp_disconnect(struct pingpong *pp)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_flushsend`

```

CURLcode Curl_pp_flushsend(struct Curl_easy *data,
                           struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_getsock`

```

int Curl_pp_getsock(struct Curl_easy *data,
                    struct pingpong *pp, curl_socket_t *socks)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_init`

```
/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_moredata`

```

bool Curl_pp_moredata(struct pingpong *pp)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_readresp`

```
/*
 * Curl_pp_readresp()
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_sendf`

```
 *
 * Curl_pp_sendf()
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_state_timeout`

```
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_statemach`

```
/*
 * Curl_pp_statemach()
 */
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_pp_vsendf`

```
 *
 * Curl_pp_vsendf()
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_socket_check`

```
  else
    rc = Curl_socket_check(pp->sendleft?CURL_SOCKET_BAD:sock, /* reading */
                           CURL_SOCKET_BAD,
```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_speedcheck`

```
    else
      result = Curl_speedcheck(data, Curl_now());

```

[↑ Back to docs](pingpong_c_docs.md)

### `Curl_timediff`

```
  timeout_ms = response_time -
    Curl_timediff(Curl_now(), pp->response); /* spent time */

```

[↑ Back to docs](pingpong_c_docs.md)

### `cache`

```
  else if(pp->overflow)
    /* We are receiving and there is data in the cache so just read it */
    rc = 1;
```

[↑ Back to docs](pingpong_c_docs.md)

### `call`

```
  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
```

[↑ Back to docs](pingpong_c_docs.md)

### `callback`

```
      /*
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of head...
```

[↑ Back to docs](pingpong_c_docs.md)

### `can`

```
  if(!conn)
    /* cannot send without a connection! */
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `cannot`

```
  if(!conn)
    /* cannot send without a connection! */
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "sendf.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `char`

```
                        struct pingpong *pp,
                        const char *fmt,
                        va_list args)
```

[↑ Back to docs](pingpong_c_docs.md)

### `chunk`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `code`

```
 */
CURLcode Curl_pp_statemach(struct Curl_easy *data,
                           struct pingpong *pp, bool block,
```

[↑ Back to docs](pingpong_c_docs.md)

### `comes`

```
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
      size_t length = ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `command`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_c_docs.md)

### `conn`

```
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `connect`

```
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = data->conn;
  timediff_t timeout_ms; /* in milliseconds */
```

[↑ Back to docs](pingpong_c_docs.md)

### `connection`

```
  if(!conn)
    /* cannot send without a connection! */
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `const`

```
                        struct pingpong *pp,
                        const char *fmt,
                        va_list args)
```

[↑ Back to docs](pingpong_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `counter`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `curl_socket_t`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc;
```

[↑ Back to docs](pingpong_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(pp->sendleft == 0);
  DEBUGASSERT(pp->sendsize == 0);
```

[↑ Back to docs](pingpong_c_docs.md)

### `DYN_PINGPPONG_CMD`

```
  pp->pending_resp = TRUE;
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
  Curl_dyn_init(&pp->recvbuf, DYN_PINGPPONG_CMD);
```

[↑ Back to docs](pingpong_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `data`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `data_prot`

```
#ifdef HAVE_GSSAPI
  conn->data_prot = PROT_CMD;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `data_sec`

```
#ifdef HAVE_GSSAPI
  enum protection_level data_sec;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `determine`

```

  /* if CURLOPT_SERVER_RESPONSE_TIMEOUT is set, use that to determine
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
```

[↑ Back to docs](pingpong_c_docs.md)

### `did`

```
  if(block) {
    /* if we did not wait, we do not have to spend time on this now */
    if(Curl_pgrsUpdate(data))
```

[↑ Back to docs](pingpong_c_docs.md)

### `disconnecting`

```
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `ditch`

```
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
    size_t full = Curl...
```

[↑ Back to docs](pingpong_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `done`

```
                          struct pingpong *pp,
                          int *code, /* return the server code if done */
                          siz...
```

[↑ Back to docs](pingpong_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `else`

```
  }
  else
    interval_ms = 0; /* immediate */
```

[↑ Back to docs](pingpong_c_docs.md)

### `end`

```
#include "cfilters.h"
#include "sendf.h"
#include "select.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `endif`

```
  enum protection_level data_sec;
#endif

```

[↑ Back to docs](pingpong_c_docs.md)

### `endofresp`

```

      if(pp->endofresp(data, conn, line, length, code)) {
        /* When at "end of response", keep the endofresp line first in the
```

[↑ Back to docs](pingpong_c_docs.md)

### `enum`

```
#ifdef HAVE_GSSAPI
  enum protection_level data_sec;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `errno`

```
    if(gotbytes <= 0) {
      failf(data, "response reading failed (errno: %d)", SOCKERRNO);
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `error`

```
  if(rc == -1) {
    failf(data, "select/poll error");
    result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](pingpong_c_docs.md)

### `errors`

```

  *code = 0; /* 0 for errors or not done */
  *size = 0;
```

[↑ Back to docs](pingpong_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_c_docs.md)


## F

### `FALSE`

```

  pp->pending_resp = FALSE;

```

[↑ Back to docs](pingpong_c_docs.md)

### `FIRSTSOCKET`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc;
```

[↑ Back to docs](pingpong_c_docs.md)

### `FTP`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `failed`

```
    if(gotbytes <= 0) {
      failf(data, "response reading failed (errno: %d)", SOCKERRNO);
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `failf`

```
  if(timeout_ms <= 0) {
    failf(data, "server response timeout");
    return CURLE_OPERATION_TIMEDOUT; /* already too little time */
```

[↑ Back to docs](pingpong_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `final`

```

  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
```

[↑ Back to docs](pingpong_c_docs.md)

### `find`

```
  if(data->set.timeout && !disconnecting) {
    /* if timeout is requested, find out how much remaining time we have */
    timediff_t timeout2_ms = d...
```

[↑ Back to docs](pingpong_c_docs.md)

### `first`

```
      if(pp->endofresp(data, conn, line, length, code)) {
        /* When at "end of response", keep the endofresp line first in the
           buffer...
```

[↑ Back to docs](pingpong_c_docs.md)

### `fmt`

```
                        struct pingpong *pp,
                        const char *fmt,
                        va_list args)
```

[↑ Back to docs](pingpong_c_docs.md)

### `for`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `formatted`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_c_docs.md)

### `forth`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `fraction`

```
  if(written != pp->sendleft) {
    /* only a fraction was sent */
    pp->sendleft -= written;
```

[↑ Back to docs](pingpong_c_docs.md)

### `fresh`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `from`

```
     supposed to govern the response for any given server response, not for
     the time from connect to the given server response. */

```

[↑ Back to docs](pingpong_c_docs.md)

### `full`

```
  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
  timeout_ms = respo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `function`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `functions`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pingpong_c_docs.md)


## G

### `GETSOCK_READSOCK`

```
  /* read mode */
  return GETSOCK_READSOCK(0);
}
```

[↑ Back to docs](pingpong_c_docs.md)

### `GETSOCK_WRITESOCK`

```
    /* write mode */
    return GETSOCK_WRITESOCK(0);
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `generic`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `given`

```
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
     supposed to govern the response for any given server response, not fo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `gone`

```

    pp->nfinal = 0; /* now gone */
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `gotbytes`

```
  if(!pp->overflow) {
    ssize_t gotbytes = 0;
    char buffer[900];
```

[↑ Back to docs](pingpong_c_docs.md)

### `govern`

```
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
     supposed to govern the response for any given server response, not fo...
```

[↑ Back to docs](pingpong_c_docs.md)


## H

### `HAVE_GSSAPI`

```

#ifdef HAVE_GSSAPI
  enum protection_level data_sec;
```

[↑ Back to docs](pingpong_c_docs.md)

### `has`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `headerbytecount`

```

    data->req.headerbytecount += (unsigned int)gotbytes;

```

[↑ Back to docs](pingpong_c_docs.md)

### `headers`

```
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of headers.
    ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `how`

```
  if(data->set.timeout && !disconnecting) {
    /* if timeout is requested, find out how much remaining time we have */
    timediff_t timeout2_ms = d...
```

[↑ Back to docs](pingpong_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_c_docs.md)


## I

### `IMAP`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `ifdef`

```

#ifdef USE_PINGPONG

```

[↑ Back to docs](pingpong_c_docs.md)

### `ignored`

```
    if(nl) {
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
```

[↑ Back to docs](pingpong_c_docs.md)

### `immediate`

```
  else
    interval_ms = 0; /* immediate */

```

[↑ Back to docs](pingpong_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `inform`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `initialize`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `interval_ms`

```
  int rc;
  timediff_t interval_ms;
  timediff_t timeout_ms = Curl_pp_state_timeout(data, pp, disconnecting);
```

[↑ Back to docs](pingpong_c_docs.md)

### `intervals`

```
  if(block) {
    interval_ms = 1000;  /* use 1 second timeout intervals */
    if(timeout_ms < interval_ms)
```

[↑ Back to docs](pingpong_c_docs.md)

### `itself`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_c_docs.md)


## J

### `just`

```
  else if(pp->overflow)
    /* We are receiving and there is data in the cache so just read it */
    rc = 1;
```

[↑ Back to docs](pingpong_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `keep`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `kind`

```
static CURLcode pingpong_read(struct Curl_easy *data,
                              int sockindex,
                              char *buffer,
```

[↑ Back to docs](pingpong_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `leading`

```

    /* trim off the "final" leading part */
    Curl_dyn_tail(&pp->recvbuf, full -  pp->nfinal);
```

[↑ Back to docs](pingpong_c_docs.md)

### `left`

```
    rc = 1;
  else if(!pp->sendleft && Curl_conn_data_pending(data, FIRSTSOCKET))
    /* We are receiving and there is data ready in the SSL library *...
```

[↑ Back to docs](pingpong_c_docs.md)

### `length`

```
         the line is not really terminated until the LF comes */
      size_t length = nl - line + 1;

```

[↑ Back to docs](pingpong_c_docs.md)

### `library`

```
  else if(!pp->sendleft && Curl_conn_data_pending(data, FIRSTSOCKET))
    /* We are receiving and there is data ready in the SSL library */
    rc = 1...
```

[↑ Back to docs](pingpong_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `likes`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `line`

```
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
    size_t full = Curl...
```

[↑ Back to docs](pingpong_c_docs.md)

### `lines`

```
      /*
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of head...
```

[↑ Back to docs](pingpong_c_docs.md)

### `little`

```
    failf(data, "server response timeout");
    return CURLE_OPERATION_TIMEDOUT; /* already too little time */
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `lowest`

```

    /* pick the lowest number */
    timeout_ms = CURLMIN(timeout_ms, timeout2_ms);
```

[↑ Back to docs](pingpong_c_docs.md)


## M

### `made`

```
 *
 * made to never block
 */
```

[↑ Back to docs](pingpong_c_docs.md)

### `many`

```
  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
```

[↑ Back to docs](pingpong_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `means`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `memchr`

```
    char *line = Curl_dyn_ptr(&pp->recvbuf);
    char *nl = memchr(line, '\n', Curl_dyn_len(&pp->recvbuf));
    if(nl) {
```

[↑ Back to docs](pingpong_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `milliseconds`

```
  struct connectdata *conn = data->conn;
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeou...
```

[↑ Back to docs](pingpong_c_docs.md)

### `mode`

```
  if(pp->sendleft) {
    /* write mode */
    return GETSOCK_WRITESOCK(0);
```

[↑ Back to docs](pingpong_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `more`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `much`

```
  if(data->set.timeout && !disconnecting) {
    /* if timeout is requested, find out how much remaining time we have */
    timediff_t timeout2_ms = d...
```

[↑ Back to docs](pingpong_c_docs.md)

### `multiif`

```
#include "pingpong.h"
#include "multiif.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](pingpong_c_docs.md)


## N

### `NULL`

```
  DEBUGASSERT(pp->sendsize == 0);
  DEBUGASSERT(pp->sendthis == NULL);

```

[↑ Back to docs](pingpong_c_docs.md)

### `Note`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_c_docs.md)

### `necessary`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `negative`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `never`

```
 *
 * made to never block
 */
```

[↑ Back to docs](pingpong_c_docs.md)

### `new`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `newline`

```
    if(nl) {
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
```

[↑ Back to docs](pingpong_c_docs.md)

### `nfinal`

```

  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
```

[↑ Back to docs](pingpong_c_docs.md)

### `not`

```
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
     supposed to govern the response for any given server response, not fo...
```

[↑ Back to docs](pingpong_c_docs.md)

### `now`

```
  timeout_ms = response_time -
    Curl_timediff(Curl_now(), pp->response); /* spent time */

```

[↑ Back to docs](pingpong_c_docs.md)

### `nread`

```
{
  pp->nread_resp = 0;
  pp->response = Curl_now(); /* start response time-out now! */
```

[↑ Back to docs](pingpong_c_docs.md)

### `nread_resp`

```
{
  pp->nread_resp = 0;
  pp->response = Curl_now(); /* start response time-out now! */
```

[↑ Back to docs](pingpong_c_docs.md)

### `number`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)


## O

### `off`

```

    /* trim off the "final" leading part */
    Curl_dyn_tail(&pp->recvbuf, full -  pp->nfinal);
```

[↑ Back to docs](pingpong_c_docs.md)

### `only`

```

  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
```

[↑ Back to docs](pingpong_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `out`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `output`

```

      /* output debug output if that is requested */
#ifdef HAVE_GSSAPI
```

[↑ Back to docs](pingpong_c_docs.md)

### `outside`

```
        /* When at "end of response", keep the endofresp line first in the
           buffer since it will be accessed outside (by pingpong
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `overflow`

```
    rc = 1;
  else if(pp->overflow)
    /* We are receiving and there is data in the cache so just read it */
```

[↑ Back to docs](pingpong_c_docs.md)


## P

### `POP3`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `PROT_CLEAR`

```
  enum protection_level prot = data->conn->data_prot;
  data->conn->data_prot = PROT_CLEAR;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `PROT_CMD`

```
#ifdef HAVE_GSSAPI
  conn->data_prot = PROT_CMD;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `PROT_LAST`

```
  data_sec = conn->data_prot;
  DEBUGASSERT(data_sec > PROT_NONE && data_sec < PROT_LAST);
  conn->data_prot = (unsigned char)data_sec;
```

[↑ Back to docs](pingpong_c_docs.md)

### `PROT_NONE`

```
  data_sec = conn->data_prot;
  DEBUGASSERT(data_sec > PROT_NONE && data_sec < PROT_LAST);
  conn->data_prot = (unsigned char)data_sec;
```

[↑ Back to docs](pingpong_c_docs.md)

### `Pass`

```
      /*
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of head...
```

[↑ Back to docs](pingpong_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `parsers`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `pending_resp`

```
  pp->response = Curl_now(); /* start response time-out now! */
  pp->pending_resp = TRUE;
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
```

[↑ Back to docs](pingpong_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_c_docs.md)

### `pick`

```

    /* pick the lowest number */
    timeout_ms = CURLMIN(timeout_ms, timeout2_ms);
```

[↑ Back to docs](pingpong_c_docs.md)

### `piece`

```
 *
 * Reads a piece of a server response.
 */
```

[↑ Back to docs](pingpong_c_docs.md)

### `pingpong`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `pingpong_read`

```

static CURLcode pingpong_read(struct Curl_easy *data,
                              int sockindex,
```

[↑ Back to docs](pingpong_c_docs.md)

### `poll`

```
  if(rc == -1) {
    failf(data, "select/poll error");
    result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](pingpong_c_docs.md)

### `prepare`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `previous`

```
  if(pp->nfinal) {
    /* a previous call left this many bytes in the beginning of the buffer as
       that was the final line; now ditch that */
```

[↑ Back to docs](pingpong_c_docs.md)

### `progress`

```
#include "select.h"
#include "progress.h"
#include "speedcheck.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `prot`

```
#ifdef HAVE_GSSAPI
  enum protection_level data_sec;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `protection_level`

```
#ifdef HAVE_GSSAPI
  enum protection_level data_sec;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)


## R

### `Reads`

```
 *
 * Reads a piece of a server response.
 */
```

[↑ Back to docs](pingpong_c_docs.md)

### `Returns`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `read`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `reading`

```
  else
    rc = Curl_socket_check(pp->sendleft?CURL_SOCKET_BAD:sock, /* reading */
                           CURL_SOCKET_BAD,
```

[↑ Back to docs](pingpong_c_docs.md)

### `ready`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `really`

```
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
      size_t length = ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `receiving`

```
  else if(pp->overflow)
    /* We are receiving and there is data in the cache so just read it */
    rc = 1;
```

[↑ Back to docs](pingpong_c_docs.md)

### `recvbuf`

```
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
  Curl_dyn_init(&pp->recvbuf, DYN_PINGPPONG_CMD);
}
```

[↑ Back to docs](pingpong_c_docs.md)

### `registered`

```
      /*
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of head...
```

[↑ Back to docs](pingpong_c_docs.md)

### `remaining`

```
  /* if CURLOPT_SERVER_RESPONSE_TIMEOUT is set, use that to determine
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
    ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `req`

```

  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
```

[↑ Back to docs](pingpong_c_docs.md)

### `requested`

```

  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
```

[↑ Back to docs](pingpong_c_docs.md)

### `response`

```
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeout)?
    data->set.server_response_timeout...
```

[↑ Back to docs](pingpong_c_docs.md)

### `response_time`

```
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeout)?
    data->set.server_response_timeout...
```

[↑ Back to docs](pingpong_c_docs.md)

### `restart`

```
        *size = pp->nread_resp; /* size of the response */
        pp->nread_resp = 0; /* restart */
        break;
```

[↑ Back to docs](pingpong_c_docs.md)

### `result`

```
  timediff_t timeout_ms = Curl_pp_state_timeout(data, pp, disconnecting);
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](pingpong_c_docs.md)

### `return`

```

  return timeout_ms;
}
```

[↑ Back to docs](pingpong_c_docs.md)


## S

### `SERVER_RESPONSE_TIMEOUT`

```

  /* if CURLOPT_SERVER_RESPONSE_TIMEOUT is set, use that to determine
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
```

[↑ Back to docs](pingpong_c_docs.md)

### `SMTP`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `SOCKERRNO`

```
    if(gotbytes <= 0) {
      failf(data, "response reading failed (errno: %d)", SOCKERRNO);
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `SSL`

```
  else if(!pp->sendleft && Curl_conn_data_pending(data, FIRSTSOCKET))
    /* We are receiving and there is data ready in the SSL library */
    rc = 1...
```

[↑ Back to docs](pingpong_c_docs.md)

### `Send`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `Store`

```
           buffer since it will be accessed outside (by pingpong
           parsers). Store the overflow counter to inform about additional
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `scan`

```

  } while(1); /* while there is buffer left to scan */

```

[↑ Back to docs](pingpong_c_docs.md)

### `sec_complete`

```
#ifdef HAVE_GSSAPI
      if(!conn->sec_complete)
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `second`

```
  struct connectdata *conn = data->conn;
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeou...
```

[↑ Back to docs](pingpong_c_docs.md)

### `seconds`

```
  struct connectdata *conn = data->conn;
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeou...
```

[↑ Back to docs](pingpong_c_docs.md)

### `seen`

```
       * Pass all response-lines to the callback function registered for
       * "headers". The response lines can be seen as a kind of headers.
    ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `select`

```
#include "sendf.h"
#include "select.h"
#include "progress.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `send`

```
#include "cfilters.h"
#include "sendf.h"
#include "select.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `sendbuf`

```
  pp->pending_resp = TRUE;
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
  Curl_dyn_init(&pp->recvbuf, DYN_PINGPPONG_CMD);
```

[↑ Back to docs](pingpong_c_docs.md)

### `sendf`

```
#include "cfilters.h"
#include "sendf.h"
#include "select.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `sendleft`

```
    rc = 1;
  else if(!pp->sendleft && Curl_conn_data_pending(data, FIRSTSOCKET))
    /* We are receiving and there is data ready in the SSL library *...
```

[↑ Back to docs](pingpong_c_docs.md)

### `sendsize`

```
  DEBUGASSERT(pp->sendleft == 0);
  DEBUGASSERT(pp->sendsize == 0);
  DEBUGASSERT(pp->sendthis == NULL);
```

[↑ Back to docs](pingpong_c_docs.md)

### `sendthis`

```
  DEBUGASSERT(pp->sendsize == 0);
  DEBUGASSERT(pp->sendthis == NULL);

```

[↑ Back to docs](pingpong_c_docs.md)

### `sent`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `server`

```
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeout)?
    data->set.server_response_timeout...
```

[↑ Back to docs](pingpong_c_docs.md)

### `server_response_timeout`

```
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeout)?
    data->set.server_response_timeout...
```

[↑ Back to docs](pingpong_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `since`

```
        /* When at "end of response", keep the endofresp line first in the
           buffer since it will be accessed outside (by pingpong
          ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `size`

```
{
  size_t bytes_written = 0;
  size_t write_len;
```

[↑ Back to docs](pingpong_c_docs.md)

### `size_t`

```
{
  size_t bytes_written = 0;
  size_t write_len;
```

[↑ Back to docs](pingpong_c_docs.md)

### `sizeof`

```

    result = pingpong_read(data, sockindex, buffer, sizeof(buffer), &gotbytes);
    if(result == CURLE_AGAIN)
```

[↑ Back to docs](pingpong_c_docs.md)

### `sizes`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `sock`

```
  struct connectdata *conn = data->conn;
  curl_socket_t sock = conn->sock[FIRSTSOCKET];
  int rc;
```

[↑ Back to docs](pingpong_c_docs.md)

### `sockindex`

```
static CURLcode pingpong_read(struct Curl_easy *data,
                              int sockindex,
                              char *buffer,
```

[↑ Back to docs](pingpong_c_docs.md)

### `socks`

```
int Curl_pp_getsock(struct Curl_easy *data,
                    struct pingpong *pp, curl_socket_t *socks)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `speedcheck`

```
#include "progress.h"
#include "speedcheck.h"
#include "pingpong.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `spend`

```
  if(block) {
    /* if we did not wait, we do not have to spend time on this now */
    if(Curl_pgrsUpdate(data))
```

[↑ Back to docs](pingpong_c_docs.md)

### `spent`

```
  timeout_ms = response_time -
    Curl_timediff(Curl_now(), pp->response); /* spent time */

```

[↑ Back to docs](pingpong_c_docs.md)

### `ssize_t`

```
                              size_t buflen,
                              ssize_t *nread)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `start`

```
  pp->nread_resp = 0;
  pp->response = Curl_now(); /* start response time-out now! */
  pp->pending_resp = TRUE;
```

[↑ Back to docs](pingpong_c_docs.md)

### `statemachine`

```
  else if(rc)
    result = pp->statemachine(data, data->conn);

```

[↑ Back to docs](pingpong_c_docs.md)

### `static`

```

static CURLcode pingpong_read(struct Curl_easy *data,
                              int sockindex,
```

[↑ Back to docs](pingpong_c_docs.md)

### `still`

```
{
  /* we have a piece of a command still left to send */
  size_t written;
```

[↑ Back to docs](pingpong_c_docs.md)

### `strdup`

```
#include "vtls/vtls.h"
#include "strdup.h"

```

[↑ Back to docs](pingpong_c_docs.md)

### `string`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_c_docs.md)

### `struct`

```
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
```

[↑ Back to docs](pingpong_c_docs.md)

### `stuff`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
```

[↑ Back to docs](pingpong_c_docs.md)

### `support`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)

### `supposed`

```
     remaining time, or use pp->response because SERVER_RESPONSE_TIMEOUT is
     supposed to govern the response for any given server response, not fo...
```

[↑ Back to docs](pingpong_c_docs.md)


## T

### `TRUE`

```
  pp->response = Curl_now(); /* start response time-out now! */
  pp->pending_resp = TRUE;
  Curl_dyn_init(&pp->sendbuf, DYN_PINGPPONG_CMD);
```

[↑ Back to docs](pingpong_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `talk`

```
    if(nl) {
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
```

[↑ Back to docs](pingpong_c_docs.md)

### `terminated`

```
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
      size_t length = ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `that`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `them`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `there`

```
  else if(pp->overflow)
    /* We are receiving and there is data in the cache so just read it */
    rc = 1;
```

[↑ Back to docs](pingpong_c_docs.md)

### `things`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)

### `time`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `timediff_t`

```
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting)
```

[↑ Back to docs](pingpong_c_docs.md)

### `timeout`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_c_docs.md)

### `timeout2_ms`

```
    /* if timeout is requested, find out how much remaining time we have */
    timediff_t timeout2_ms = data->set.timeout - /* timeout time */
      ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `timeout_ms`

```
  struct connectdata *conn = data->conn;
  timediff_t timeout_ms; /* in milliseconds */
  timediff_t response_time = (data->set.server_response_timeou...
```

[↑ Back to docs](pingpong_c_docs.md)

### `too`

```
    failf(data, "server response timeout");
    return CURLE_OPERATION_TIMEDOUT; /* already too little time */
  }
```

[↑ Back to docs](pingpong_c_docs.md)

### `triggered`

```
/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
```

[↑ Back to docs](pingpong_c_docs.md)

### `trim`

```

    /* trim off the "final" leading part */
    Curl_dyn_tail(&pp->recvbuf, full -  pp->nfinal);
```

[↑ Back to docs](pingpong_c_docs.md)


## U

### `USE_PINGPONG`

```

#ifdef USE_PINGPONG

```

[↑ Back to docs](pingpong_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `unsigned`

```
  DEBUGASSERT(data_sec > PROT_NONE && data_sec < PROT_LAST);
  conn->data_prot = (unsigned char)data_sec;
#endif
```

[↑ Back to docs](pingpong_c_docs.md)

### `until`

```
      /* a newline is CRLF in pp-talk, so the CR is ignored as
         the line is not really terminated until the LF comes */
      size_t length = ...
```

[↑ Back to docs](pingpong_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](pingpong_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `used`

```
 *
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
```

[↑ Back to docs](pingpong_c_docs.md)


## V

### `va_end`

```

  va_end(ap);

```

[↑ Back to docs](pingpong_c_docs.md)

### `va_list`

```
                        const char *fmt,
                        va_list args)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `va_start`

```
  va_list ap;
  va_start(ap, fmt);

```

[↑ Back to docs](pingpong_c_docs.md)

### `void`

```
/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp)
{
```

[↑ Back to docs](pingpong_c_docs.md)

### `vtls`

```
#include "multiif.h"
#include "vtls/vtls.h"
#include "strdup.h"
```

[↑ Back to docs](pingpong_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_c_docs.md)

### `When`

```
      if(pp->endofresp(data, conn, line, length, code)) {
        /* When at "end of response", keep the endofresp line first in the
           buffer...
```

[↑ Back to docs](pingpong_c_docs.md)

### `Without`

```

  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
```

[↑ Back to docs](pingpong_c_docs.md)

### `wait`

```

  /* Without a requested timeout, we only wait 'response_time' seconds for the
     full response to arrive before we bail out */
```

[↑ Back to docs](pingpong_c_docs.md)

### `was`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `whatever`

```
 *   'pingpong' is for generic back-and-forth support functions used by FTP,
 *   IMAP, POP3, SMTP and whatever more that likes them.
 *
```

[↑ Back to docs](pingpong_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_c_docs.md)

### `while`

```

  } while(1); /* while there is buffer left to scan */

```

[↑ Back to docs](pingpong_c_docs.md)

### `whole`

```
  if(bytes_written != write_len) {
    /* the whole chunk was not sent, keep it around and adjust sizes */
    pp->sendthis = s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_c_docs.md)

### `will`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_c_docs.md)

### `without`

```
  if(!conn)
    /* cannot send without a connection! */
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](pingpong_c_docs.md)

### `write`

```
  size_t bytes_written = 0;
  size_t write_len;
  char *s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `write_len`

```
  size_t bytes_written = 0;
  size_t write_len;
  char *s;
```

[↑ Back to docs](pingpong_c_docs.md)

### `writing`

```
                           CURL_SOCKET_BAD,
                           pp->sendleft?sock:CURL_SOCKET_BAD, /* writing */
                           int...
```

[↑ Back to docs](pingpong_c_docs.md)

### `written`

```
{
  size_t bytes_written = 0;
  size_t write_len;
```

[↑ Back to docs](pingpong_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
