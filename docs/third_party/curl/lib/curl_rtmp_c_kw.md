# Keywords Index: curl_rtmp.c

**Source:** `third_party/curl/lib/curl_rtmp.c`
**Total Keywords:** 258

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `and`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `attach`

```
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_RTMP,           ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## B

### `BytesReceived`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `based`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `before`

```

  /* We have to know if it is a write before we send the
   * connect request packet
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `bool`

```
                                      struct connectdata *conn);
static CURLcode rtmp_do(struct Curl_easy *data, bool *done);
static CURLcode rtmp_don...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `buf`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `buffer`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `bytecount`

```
       r->m_read.status == RTMP_READ_EOF) {
      data->req.size = data->req.bytecount;
      nread = 0;
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!RTMP_Connect1(r, NULL))
    return CURLE_FAILED_INIT;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_OK`

```
  conn->proto.rtmp = r;
  return CURLE_OK;
}
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!r)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_RECV_ERROR`

```
    else
      *err = CURLE_RECV_ERROR;
  }
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_SEND_ERROR`

```
  if(num < 0)
    *err = CURLE_SEND_ERROR;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
    RTMP_Free(r);
    return CURLE_URL_MALFORMAT;
  }
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMP`

```
  PORT_RTMP,                            /* defport */
  CURLPROTO_RTMP,                       /* protocol */
  CURLPROTO_RTMP,                       /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMPE`

```
  PORT_RTMP,                            /* defport */
  CURLPROTO_RTMPE,                      /* protocol */
  CURLPROTO_RTMPE,                      /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMPS`

```
  PORT_RTMPS,                           /* defport */
  CURLPROTO_RTMPS,                      /* protocol */
  CURLPROTO_RTMP,                       /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMPT`

```
  PORT_RTMPT,                           /* defport */
  CURLPROTO_RTMPT,                      /* protocol */
  CURLPROTO_RTMPT,                      /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMPTE`

```
  PORT_RTMPT,                           /* defport */
  CURLPROTO_RTMPTE,                     /* protocol */
  CURLPROTO_RTMPTE,                     /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLPROTO_RTMPTS`

```
  PORT_RTMPS,                           /* defport */
  CURLPROTO_RTMPTS,                     /* protocol */
  CURLPROTO_RTMPT,                      /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURL_XFER_RECV`

```
  else
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, FALSE);
  *done = TRUE;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURL_XFER_SEND`

```
    Curl_pgrsSetUploadSize(data, data->state.infilesize);
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);
  }
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `CURLcode`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Chu`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Clients`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_easy`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_rtmp = {
  "rtmp",                               /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmp`

```

const struct Curl_handler Curl_handler_rtmp = {
  "rtmp",                               /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmpe`

```

const struct Curl_handler Curl_handler_rtmpe = {
  "rtmpe",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmps`

```

const struct Curl_handler Curl_handler_rtmps = {
  "rtmps",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmpt`

```

const struct Curl_handler Curl_handler_rtmpt = {
  "rtmpt",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmpte`

```

const struct Curl_handler Curl_handler_rtmpte = {
  "rtmpte",                             /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_handler_rtmpts`

```

const struct Curl_handler Curl_handler_rtmpts = {
  "rtmpts",                             /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "progress.h" /* for Curl_pgrsSetUploadSize */
#include "transfer.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_recv`

```

static Curl_recv rtmp_recv;
static Curl_send rtmp_send;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_rtmp_version`

```

void Curl_rtmp_version(char *version, size_t len)
{
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_send`

```
static Curl_recv rtmp_recv;
static Curl_send rtmp_send;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Curl_xfer_setup1`

```
    Curl_pgrsSetUploadSize(data, data->state.infilesize);
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);
  }
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `char`

```
#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
#define SET_RCVTIMEO(tv,s)   in...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `conn`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connect`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  rtmp_connect,                         /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connectdata`

```
static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
static CURLcode rtmp_do...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connecting`

```
  rtmp_connect,                         /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connection`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `const`

```
#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
#define SET_RCVTIMEO(tv,s)   in...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curl_rtmp`

```

#include "curl_rtmp.h"
#include "urldata.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curlx_nonblock`

```
#include "urldata.h"
#include "nonblock.h" /* for curlx_nonblock */
#include "progress.h" /* for Curl_pgrsSetUploadSize */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `curlx_uztosi`

```

  nread = RTMP_Read(r, buf, curlx_uztosi(len));
  if(nread < 0) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## D

### `DEF_BUFTIME`

```

#define DEF_BUFTIME    (2*60*60*1000)    /* 2 hours */

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `data`

```
#include "curl_rtmp.h"
#include "urldata.h"
#include "nonblock.h" /* for curlx_nonblock */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `dead`

```
static CURLcode rtmp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `dead_connection`

```
                                struct connectdata *conn,
                                bool dead_connection)
{
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `define`

```

#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTMP,                            /* defport */
  CURLPROTO_RTMP,               ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `disconnect`

```
static CURLcode rtmp_connect(struct Curl_easy *data, bool *done);
static CURLcode rtmp_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `do_it`

```
  rtmp_setup_connection,                /* setup_connection */
  rtmp_do,                              /* do_it */
  rtmp_done,                       ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `do_more`

```
  rtmp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtmp_connect,                         /* co...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `domore_getsock`

```
  ZERO_NULL,                            /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `done`

```
                                      struct connectdata *conn);
static CURLcode rtmp_do(struct Curl_easy *data, bool *done);
static CURLcode rtmp_don...
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `elif`

```
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
#elif defined(LWIP_SO_SNDRCVTIMEO_NONSTANDARD)
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `else`

```
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
#else
#define SET_RCVTIMEO(tv,s)   struct timeval tv = {s,0}
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `endif`

```
#define SET_RCVTIMEO(tv,s)   struct timeval tv = {s,0}
#endif

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `err`

```
static ssize_t rtmp_recv(struct Curl_easy *data, int sockindex, char *buf,
                         size_t len, CURLcode *err)
{
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## F

### `FALSE`

```

  (void)curlx_nonblock(r->m_sb.sb_socket, FALSE);
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `FIRSTSOCKET`

```

  r->m_sb.sb_socket = (int)conn->sock[FIRSTSOCKET];

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `For`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `family`

```
  CURLPROTO_RTMP,                       /* protocol */
  CURLPROTO_RTMP,                       /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `flags`

```
  CURLPROTO_RTMP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `flowing`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `for`

```
#include "urldata.h"
#include "nonblock.h" /* for curlx_nonblock */
#include "progress.h" /* for Curl_pgrsSetUploadSize */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## H

### `Howard`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `handler`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `highlandsun`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `hours`

```

#define DEF_BUFTIME    (2*60*60*1000)    /* 2 hours */

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `hyc`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `ifdef`

```

#ifdef USE_LIBRTMP

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `infilesize`

```
  if(data->state.upload) {
    Curl_pgrsSetUploadSize(data, data->state.infilesize);
    Curl_xfer_setup1(data, CURL_XFER_SEND, -1, FALSE);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `keep`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `know`

```

  /* We have to know if it is a write before we send the
   * connect request packet
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## L

### `LWIP_SO_SNDRCVTIMEO_NONSTANDARD`

```
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
#elif defined(LWIP_SO_SNDRCVTIMEO_NONSTANDARD)
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Link`

```
  if(data->state.upload)
    r->Link.protocol |= RTMP_FEATURE_WRITE;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `len`

```
static ssize_t rtmp_recv(struct Curl_easy *data, int sockindex, char *buf,
                         size_t len, CURLcode *err)
{
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `librtmp`

```
#include <curl/curl.h>
#include <librtmp/rtmp.h>

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## M

### `m_read`

```
  if(nread < 0) {
    if(r->m_read.status == RTMP_READ_COMPLETE ||
       r->m_read.status == RTMP_READ_EOF) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `m_sb`

```

  r->m_sb.sb_socket = (int)conn->sock[FIRSTSOCKET];

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `mplayerhq`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `msnprintf`

```

  msnprintf(version, len, "librtmp/%d.%d%s",
            RTMP_LIB_VERSION >> 16, (RTMP_LIB_VERSION >> 8) & 0xff,
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `must`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## N

### `NULL`

```
  rtmp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtmp_connect,                         /* co...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `nonblock`

```
#include "urldata.h"
#include "nonblock.h" /* for curlx_nonblock */
#include "progress.h" /* for Curl_pgrsSetUploadSize */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `nread`

```
  RTMP *r = conn->proto.rtmp;
  ssize_t nread;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `num`

```
  RTMP *r = conn->proto.rtmp;
  ssize_t num;

```

[↑ Back to docs](curl_rtmp_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## P

### `PORT_RTMP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTMP,                            /* defport */
  CURLPROTO_RTMP,               ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `PORT_RTMPS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTMPS,                           /* defport */
  CURLPROTO_RTMPS,              ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `PORT_RTMPT`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTMPT,                           /* defport */
  CURLPROTO_RTMPT,              ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_RTMP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Project`

```
 *                      _   _ ____  _
 *  Project         ___| | | |  _ \| |
 *                 / __| | | | |_) | |
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `packet`

```
  /* We have to know if it is a write before we send the
   * connect request packet
   */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  rtmp_disconnect,         ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `periodic`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `plain`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `premature`

```
static CURLcode rtmp_do(struct Curl_easy *data, bool *done);
static CURLcode rtmp_done(struct Curl_easy *data, CURLcode, bool premature);
static CURLc...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `progress`

```
#include "nonblock.h" /* for curlx_nonblock */
#include "progress.h" /* for Curl_pgrsSetUploadSize */
#include "transfer.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `proto`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  ZERO_NULL,                          ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `protocol`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## R

### `RTMP`

```

#ifdef USE_LIBRTMP

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Alloc`

```
{
  RTMP *r = RTMP_Alloc();
  if(!r)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Close`

```
    conn->proto.rtmp = NULL;
    RTMP_Close(r);
    RTMP_Free(r);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Connect1`

```

  if(!RTMP_Connect1(r, NULL))
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_ConnectStream`

```

  if(!RTMP_ConnectStream(r, 0))
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_FEATURE_HTTP`

```
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
     !(r->Link.protocol & RTMP_FEATURE_HTTP))
    r->Link.lFlags |= RTMP_LF_BUFX;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_FEATURE_WRITE`

```
  if(data->state.upload)
    r->Link.protocol |= RTMP_FEATURE_WRITE;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Free`

```
  if(!RTMP_SetupURL(r, data->state.url)) {
    RTMP_Free(r);
    return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Init`

```

  RTMP_Init(r);
  RTMP_SetBufferMS(r, DEF_BUFTIME);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_LF_BUFX`

```
     !(r->Link.protocol & RTMP_FEATURE_HTTP))
    r->Link.lFlags |= RTMP_LF_BUFX;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_LF_LIVE`

```
  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
     !(r->Link.protocol & RTMP_FE...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_LIB_VERSION`

```
  char suff[2];
  if(RTMP_LIB_VERSION & 0xff) {
    suff[0] = (RTMP_LIB_VERSION & 0xff) + 'a' - 1;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_READ_COMPLETE`

```
  if(nread < 0) {
    if(r->m_read.status == RTMP_READ_COMPLETE ||
       r->m_read.status == RTMP_READ_EOF) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_READ_EOF`

```
    if(r->m_read.status == RTMP_READ_COMPLETE ||
       r->m_read.status == RTMP_READ_EOF) {
      data->req.size = data->req.bytecount;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Read`

```

  nread = RTMP_Read(r, buf, curlx_uztosi(len));
  if(nread < 0) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_SetBufferMS`

```
  RTMP_Init(r);
  RTMP_SetBufferMS(r, DEF_BUFTIME);
  if(!RTMP_SetupURL(r, data->state.url)) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_SetupURL`

```
  RTMP_SetBufferMS(r, DEF_BUFTIME);
  if(!RTMP_SetupURL(r, data->state.url)) {
    RTMP_Free(r);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `RTMP_Write`

```

  num = RTMP_Write(r, (char *)buf, curlx_uztosi(len));
  if(num < 0)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `recv`

```

static Curl_recv rtmp_recv;
static Curl_send rtmp_send;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `report`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `req`

```
  /* We have to know if it is a write before we send the
   * connect request packet
   */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `request`

```
  /* We have to know if it is a write before we send the
   * connect request packet
   */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `return`

```
  if(!r)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp`

```

#include "curl_rtmp.h"
#include "urldata.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_connect`

```
static CURLcode rtmp_done(struct Curl_easy *data, CURLcode, bool premature);
static CURLcode rtmp_connect(struct Curl_easy *data, bool *done);
static ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_disconnect`

```
static CURLcode rtmp_connect(struct Curl_easy *data, bool *done);
static CURLcode rtmp_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_do`

```
                                      struct connectdata *conn);
static CURLcode rtmp_do(struct Curl_easy *data, bool *done);
static CURLcode rtmp_don...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_done`

```
static CURLcode rtmp_do(struct Curl_easy *data, bool *done);
static CURLcode rtmp_done(struct Curl_easy *data, CURLcode, bool premature);
static CURLc...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_recv`

```

static Curl_recv rtmp_recv;
static Curl_send rtmp_send;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_send`

```
static Curl_recv rtmp_recv;
static Curl_send rtmp_send;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmp_setup_connection`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmpdump`

```
/*
 * RTMP protocol handler.h, based on https://rtmpdump.mplayerhq.hu
 */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmpe`

```

const struct Curl_handler Curl_handler_rtmpe = {
  "rtmpe",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmps`

```

const struct Curl_handler Curl_handler_rtmps = {
  "rtmps",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmpt`

```

const struct Curl_handler Curl_handler_rtmpt = {
  "rtmpt",                              /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmpte`

```

const struct Curl_handler Curl_handler_rtmpte = {
  "rtmpte",                             /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `rtmpts`

```

const struct Curl_handler Curl_handler_rtmpts = {
  "rtmpts",                             /* scheme */
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## S

### `SET_RCVTIMEO`

```
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
#define SET_RCVTIMEO(tv,s)   int tv = s*1000
#elif defined(LWIP_SO_SNDRCVTIME...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `SOL_SOCKET`

```
  (void)curlx_nonblock(r->m_sb.sb_socket, FALSE);
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
             (char *)&tv, sizeof(tv));
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `SO_RCVTIMEO`

```
  (void)curlx_nonblock(r->m_sb.sb_socket, FALSE);
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
             (char *)&tv, sizeof(tv));
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Howard Chu, <hyc@highlandsun.com>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `sb_socket`

```

  r->m_sb.sb_socket = (int)conn->sock[FIRSTSOCKET];

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_rtmp = {
  "rtmp",                               /* scheme */
  rtmp_setup_connection,                /* setup_...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `send`

```
static Curl_recv rtmp_recv;
static Curl_send rtmp_send;

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `server`

```

  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `setsockopt`

```
#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
#define SET_RCVTIMEO(tv,s)   in...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `setup_connection`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `size`

```
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
             (char *)&tv, sizeof(tv));

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `size_t`

```

static ssize_t rtmp_recv(struct Curl_easy *data, int sockindex, char *buf,
                         size_t len, CURLcode *err)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `sizeof`

```
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
             (char *)&tv, sizeof(tv));

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `sock`

```
#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
#define SET_RCVTIMEO(tv,s)   in...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `sockindex`

```

static ssize_t rtmp_recv(struct Curl_easy *data, int sockindex, char *buf,
                         size_t len, CURLcode *err)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `ssize_t`

```

static ssize_t rtmp_recv(struct Curl_easy *data, int sockindex, char *buf,
                         size_t len, CURLcode *err)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `state`

```
  RTMP_SetBufferMS(r, DEF_BUFTIME);
  if(!RTMP_SetupURL(r, data->state.url)) {
    RTMP_Free(r);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `static`

```

static CURLcode rtmp_setup_connection(struct Curl_easy *data,
                                      struct connectdata *conn);
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `status`

```

static CURLcode rtmp_done(struct Curl_easy *data, CURLcode status,
                          bool premature)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `streams`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `struct`

```
#else
#define SET_RCVTIMEO(tv,s)   struct timeval tv = {s,0}
#endif
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `suff`

```
{
  char suff[2];
  if(RTMP_LIB_VERSION & 0xff) {
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## T

### `TRUE`

```

  *done = TRUE;
  conn->recv[FIRSTSOCKET] = rtmp_recv;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `timeval`

```
#else
#define SET_RCVTIMEO(tv,s)   struct timeval tv = {s,0}
#endif
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `toggle`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `transfer`

```
#include "progress.h" /* for Curl_pgrsSetUploadSize */
#include "transfer.h"
#include "warnless.h"
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `trick`

```

  /* For plain streams, use the buffer toggle trick to keep data flowing */
  if(!(r->Link.lFlags & RTMP_LF_LIVE) &&
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `true`

```
  /* Clients must send a periodic BytesReceived report to the server */
  r->m_bSendCounter = true;

```

[↑ Back to docs](curl_rtmp_c_docs.md)


## U

### `USE_LIBRTMP`

```

#ifdef USE_LIBRTMP

```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `USE_LWIPSOCK`

```

#if defined(_WIN32) && !defined(USE_LWIPSOCK)
#define setsockopt(a,b,c,d,e) (setsockopt)(a,b,c,(const char *)d,(int)e)
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `unused`

```
{
  (void)data; /* unused */
  (void)status; /* unused */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `upload`

```
   */
  if(data->state.upload)
    r->Link.protocol |= RTMP_FEATURE_WRITE;
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `urldata`

```
#include "curl_rtmp.h"
#include "urldata.h"
#include "nonblock.h" /* for curlx_nonblock */
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## V

### `version`

```

void Curl_rtmp_version(char *version, size_t len)
{
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `void`

```

  (void)curlx_nonblock(r->m_sb.sb_socket, FALSE);
  setsockopt(r->m_sb.sb_socket, SOL_SOCKET, SO_RCVTIMEO,
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `warnless`

```
#include "transfer.h"
#include "warnless.h"
#include <curl/curl.h>
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `write`

```
  rtmp_disconnect,                      /* disconnect */
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                        ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `write_resp`

```
  rtmp_disconnect,                      /* disconnect */
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                        ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `write_resp_hd`

```
  ZERO_NULL,                            /* write_resp */
  ZERO_NULL,                            /* write_resp_hd */
  ZERO_NULL,                     ...
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_rtmp_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_rtmp_c_docs.md)


## Z

### `ZERO_NULL`

```
  rtmp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtmp_connect,                         /* co...
```

[↑ Back to docs](curl_rtmp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
