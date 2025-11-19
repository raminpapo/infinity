# Keywords Index: pingpong.h

**Source:** `third_party/curl/lib/pingpong.h`
**Total Keywords:** 258

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_h_docs.md)

### `after`

```
  struct dynbuf recvbuf;
  size_t overflow; /* number of bytes left after a final response line */
  size_t nfinal;   /* number of bytes in the final ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `already`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `amount`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `any`

```
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anything and do not get info */
} curl_pp_transfer;
```

[↑ Back to docs](pingpong_h_docs.md)

### `anything`

```
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anything and do not get info */
} curl_pp_transfer;
```

[↑ Back to docs](pingpong_h_docs.md)

### `append`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_h_docs.md)

### `appended`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `args`

```
                        const char *fmt,
                        va_list args) CURL_PRINTF(3, 0);

```

[↑ Back to docs](pingpong_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `await`

```
  timediff_t response_time; /* When no timeout is given, this is the amount of
                               milliseconds we await for a server respo...
```

[↑ Back to docs](pingpong_h_docs.md)


## B

### `back`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_h_docs.md)

### `been`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `block`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `blocking`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `body`

```
typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
```

[↑ Back to docs](pingpong_h_docs.md)

### `bool`

```
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server response is pending or...
```

[↑ Back to docs](pingpong_h_docs.md)

### `buffer`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `bytes`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `CRLF`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_h_docs.md)

### `CURL_DISABLE_FTP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
```

[↑ Back to docs](pingpong_h_docs.md)

### `CURL_DISABLE_IMAP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
```

[↑ Back to docs](pingpong_h_docs.md)

### `CURL_DISABLE_POP3`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
#define USE_PINGPONG
```

[↑ Back to docs](pingpong_h_docs.md)

### `CURL_DISABLE_SMTP`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
#define USE_PINGPONG
```

[↑ Back to docs](pingpong_h_docs.md)

### `CURL_PRINTF`

```
                       struct pingpong *pp,
                       const char *fmt, ...) CURL_PRINTF(3, 4);

```

[↑ Back to docs](pingpong_h_docs.md)

### `CURLcode`

```

  CURLcode (*statemachine)(struct Curl_easy *data, struct connectdata *conn);
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
```

[↑ Back to docs](pingpong_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_easy`

```

  CURLcode (*statemachine)(struct Curl_easy *data, struct connectdata *conn);
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_now`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_disconnect`

```
/* call this when a pingpong connection is disconnected */
CURLcode Curl_pp_disconnect(struct pingpong *pp);

```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_flushsend`

```

CURLcode Curl_pp_flushsend(struct Curl_easy *data,
                           struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_getsock`

```

int Curl_pp_getsock(struct Curl_easy *data, struct pingpong *pp,
                    curl_socket_t *socks);
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_init`

```
/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);

```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_moredata`

```
 *
 * Curl_pp_moredata()
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_readresp`

```
/*
 * Curl_pp_readresp()
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_sendf`

```
 *
 * Curl_pp_sendf()
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_state_timeout`

```
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
                                 struct pingpong *pp, bool disconnecting);
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_statemach`

```
/*
 * Curl_pp_statemach()
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Curl_pp_vsendf`

```
 *
 * Curl_pp_vsendf()
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `cache`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `call`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `called`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `char`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `cleared`

```
  bool pending_resp;  /* set TRUE when a server response is pending or in
                         progress, and is cleared once the last response is
...
```

[↑ Back to docs](pingpong_h_docs.md)

### `client`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `code`

```

  CURLcode (*statemachine)(struct Curl_easy *data, struct connectdata *conn);
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
```

[↑ Back to docs](pingpong_h_docs.md)

### `command`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `conn`

```
/* forward-declaration, this is defined in urldata.h */
struct connectdata;

```

[↑ Back to docs](pingpong_h_docs.md)

### `connectdata`

```
/* forward-declaration, this is defined in urldata.h */
struct connectdata;

```

[↑ Back to docs](pingpong_h_docs.md)

### `connection`

```

/* call this when a pingpong connection is disconnected */
CURLcode Curl_pp_disconnect(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `const`

```
                       struct pingpong *pp,
                       const char *fmt, ...) CURL_PRINTF(3, 4);

```

[↑ Back to docs](pingpong_h_docs.md)

### `conversations`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `curl_pp_transfer`

```
  PPTRANSFER_NONE  /* do not get anything and do not get info */
} curl_pp_transfer;

```

[↑ Back to docs](pingpong_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_h_docs.md)

### `curl_socket_t`

```
int Curl_pp_getsock(struct Curl_easy *data, struct pingpong *pp,
                    curl_socket_t *socks);

```

[↑ Back to docs](pingpong_h_docs.md)

### `curltime`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `currently`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `data`

```

/* forward-declaration, this is defined in urldata.h */
struct connectdata;
```

[↑ Back to docs](pingpong_h_docs.md)

### `declaration`

```

/* forward-declaration, this is defined in urldata.h */
struct connectdata;
```

[↑ Back to docs](pingpong_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_PINGPONG_H
#define HEADER_CURL_PINGPONG_H
/***************************************************************************
```

[↑ Back to docs](pingpong_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
```

[↑ Back to docs](pingpong_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `disconnected`

```

/* call this when a pingpong connection is disconnected */
CURLcode Curl_pp_disconnect(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `disconnecting`

```
CURLcode Curl_pp_statemach(struct Curl_easy *data, struct pingpong *pp,
                           bool block, bool disconnecting);

```

[↑ Back to docs](pingpong_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `doing`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `done`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `dynbuf`

```
                               milliseconds we await for a server response. */
  struct dynbuf sendbuf;
  struct dynbuf recvbuf;
```

[↑ Back to docs](pingpong_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `endif`

```
#define USE_PINGPONG
#endif

```

[↑ Back to docs](pingpong_h_docs.md)

### `endofresp`

```
  CURLcode (*statemachine)(struct Curl_easy *data, struct connectdata *conn);
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
  ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `enum`

```

typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
```

[↑ Back to docs](pingpong_h_docs.md)

### `etc`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## F

### `FTP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
```

[↑ Back to docs](pingpong_h_docs.md)

### `Function`

```

  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */
```

[↑ Back to docs](pingpong_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `final`

```
  struct dynbuf recvbuf;
  size_t overflow; /* number of bytes left after a final response line */
  size_t nfinal;   /* number of bytes in the final ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `first`

```
  size_t nfinal;   /* number of bytes in the final response line, which
                      after a match is first in the receice buffer */

```

[↑ Back to docs](pingpong_h_docs.md)

### `fmt`

```
                       struct pingpong *pp,
                       const char *fmt, ...) CURL_PRINTF(3, 4);

```

[↑ Back to docs](pingpong_h_docs.md)

### `for`

```

/* forward-declaration, this is defined in urldata.h */
struct connectdata;
```

[↑ Back to docs](pingpong_h_docs.md)

### `formatted`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_h_docs.md)

### `forth`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `forward`

```

/* forward-declaration, this is defined in urldata.h */
struct connectdata;
```

[↑ Back to docs](pingpong_h_docs.md)

### `fresh`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `from`

```
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes left to send from the sendthis buff...
```

[↑ Back to docs](pingpong_h_docs.md)

### `function`

```
  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */

```

[↑ Back to docs](pingpong_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## G

### `generic`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `get`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `given`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)


## H

### `HEADER_CURL_PINGPONG_H`

```
#ifndef HEADER_CURL_PINGPONG_H
#define HEADER_CURL_PINGPONG_H
```

[↑ Back to docs](pingpong_h_docs.md)

### `has`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `headers`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `holds`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## I

### `IMAP`

```

#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
```

[↑ Back to docs](pingpong_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_PINGPONG_H
#define HEADER_CURL_PINGPONG_H
```

[↑ Back to docs](pingpong_h_docs.md)

### `implement`

```

  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */
```

[↑ Back to docs](pingpong_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_h_docs.md)

### `info`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `initialize`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `int`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `itself`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `last`

```
  bool pending_resp;  /* set TRUE when a server response is pending or in
                         progress, and is cleared once the last response is
...
```

[↑ Back to docs](pingpong_h_docs.md)

### `layer`

```
  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */

```

[↑ Back to docs](pingpong_h_docs.md)

### `left`

```
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes left to send from the sendthis buff...
```

[↑ Back to docs](pingpong_h_docs.md)

### `len`

```
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
                    char *ptr, size_t len, int *code);
};
```

[↑ Back to docs](pingpong_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `line`

```
  struct dynbuf recvbuf;
  size_t overflow; /* number of bytes left after a final response line */
  size_t nfinal;   /* number of bytes in the final ...
```

[↑ Back to docs](pingpong_h_docs.md)


## M

### `MUST`

```

  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */
```

[↑ Back to docs](pingpong_h_docs.md)

### `made`

```
 *
 * made to never block
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `make`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `match`

```
  size_t nfinal;   /* number of bytes in the final response line, which
                      after a match is first in the receice buffer */

```

[↑ Back to docs](pingpong_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `means`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `milliseconds`

```
  timediff_t response_time; /* When no timeout is given, this is the amount of
                               milliseconds we await for a server respo...
```

[↑ Back to docs](pingpong_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `more`

```
 *
 * Curl_pp_moredata()
 *
```

[↑ Back to docs](pingpong_h_docs.md)


## N

### `Note`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_h_docs.md)

### `necessary`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `negative`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_h_docs.md)

### `never`

```
 *
 * made to never block
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `new`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `nfinal`

```
  size_t overflow; /* number of bytes left after a final response line */
  size_t nfinal;   /* number of bytes in the final response line, which
    ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `non`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `not`

```
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anything and do not get info */
} curl_pp_transfer;
```

[↑ Back to docs](pingpong_h_docs.md)

### `nread_resp`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)

### `number`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)


## O

### `off`

```
  struct curltime response; /* set to Curl_now() when a command has been sent
                               off, used to time-out response reading */...
```

[↑ Back to docs](pingpong_h_docs.md)

### `once`

```
  bool pending_resp;  /* set TRUE when a server response is pending or in
                         progress, and is cleared once the last response is
...
```

[↑ Back to docs](pingpong_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `out`

```
  struct curltime response; /* set to Curl_now() when a command has been sent
                               off, used to time-out response reading */...
```

[↑ Back to docs](pingpong_h_docs.md)

### `overflow`

```
  struct dynbuf recvbuf;
  size_t overflow; /* number of bytes left after a final response line */
  size_t nfinal;   /* number of bytes in the final ...
```

[↑ Back to docs](pingpong_h_docs.md)


## P

### `PINGPONG_SETUP`

```

#define PINGPONG_SETUP(pp,s,e)                   \
  do {                                           \
```

[↑ Back to docs](pingpong_h_docs.md)

### `POP3`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
#define USE_PINGPONG
```

[↑ Back to docs](pingpong_h_docs.md)

### `PPTRANSFER_BODY`

```
typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
```

[↑ Back to docs](pingpong_h_docs.md)

### `PPTRANSFER_INFO`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `PPTRANSFER_NONE`

```
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anything and do not get info */
} curl_pp_transfer;
```

[↑ Back to docs](pingpong_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `pending`

```
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server response is pending or...
```

[↑ Back to docs](pingpong_h_docs.md)

### `pending_resp`

```
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server response is pending or...
```

[↑ Back to docs](pingpong_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_h_docs.md)

### `piece`

```
 *
 * Reads a piece of a server response.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `pingpong`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `pointer`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `pointers`

```

  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */
```

[↑ Back to docs](pingpong_h_docs.md)

### `prepare`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `progress`

```
  bool pending_resp;  /* set TRUE when a server response is pending or in
                         progress, and is cleared once the last response is
...
```

[↑ Back to docs](pingpong_h_docs.md)

### `protocols`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `provide`

```

  /* Function pointers the protocols MUST implement and provide for the
     pingpong layer to function */
```

[↑ Back to docs](pingpong_h_docs.md)

### `ptr`

```
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
                    char *ptr, size_t len, int *code);
};
```

[↑ Back to docs](pingpong_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)


## R

### `RESP_TIMEOUT`

```
  do {                                           \
    pp->response_time = RESP_TIMEOUT;            \
    pp->statemachine = s;                       ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `Reads`

```
 *
 * Reads a piece of a server response.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `Returns`

```

/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
```

[↑ Back to docs](pingpong_h_docs.md)

### `read`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)

### `reading`

```
  struct curltime response; /* set to Curl_now() when a command has been sent
                               off, used to time-out response reading */...
```

[↑ Back to docs](pingpong_h_docs.md)

### `receice`

```
  size_t nfinal;   /* number of bytes in the final response line, which
                      after a match is first in the receice buffer */

```

[↑ Back to docs](pingpong_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `recvbuf`

```
  struct dynbuf sendbuf;
  struct dynbuf recvbuf;
  size_t overflow; /* number of bytes left after a final response line */
```

[↑ Back to docs](pingpong_h_docs.md)

### `repeatedly`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `response`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `response_time`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)

### `return`

```
                          struct pingpong *pp,
                          int *code, /* return the server code if done */
                          siz...
```

[↑ Back to docs](pingpong_h_docs.md)


## S

### `SMTP`

```
#if !defined(CURL_DISABLE_IMAP) || !defined(CURL_DISABLE_FTP) || \
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
#define USE_PINGPONG
```

[↑ Back to docs](pingpong_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `Send`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_h_docs.md)

### `Set`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `send`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `sendbuf`

```
                               milliseconds we await for a server response. */
  struct dynbuf sendbuf;
  struct dynbuf recvbuf;
```

[↑ Back to docs](pingpong_h_docs.md)

### `sending`

```
 *
 * It holds response cache and non-blocking sending data.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `sendleft`

```
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes left to send from the sendthis buff...
```

[↑ Back to docs](pingpong_h_docs.md)

### `sendsize`

```
  size_t sendleft; /* number of bytes left to send from the sendthis buffer */
  size_t sendsize; /* total size of the sendthis buffer */
  struct cur...
```

[↑ Back to docs](pingpong_h_docs.md)

### `sendthis`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `sent`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `server`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](pingpong_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `size`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)

### `size_t`

```
struct pingpong {
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server resp...
```

[↑ Back to docs](pingpong_h_docs.md)

### `socket`

```
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `sockindex`

```
CURLcode Curl_pp_readresp(struct Curl_easy *data,
                          int sockindex,
                          struct pingpong *pp,
```

[↑ Back to docs](pingpong_h_docs.md)

### `socks`

```
int Curl_pp_getsock(struct Curl_easy *data, struct pingpong *pp,
                    curl_socket_t *socks);

```

[↑ Back to docs](pingpong_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `statemachine`

```

  CURLcode (*statemachine)(struct Curl_easy *data, struct connectdata *conn);
  bool (*endofresp)(struct Curl_easy *data, struct connectdata *conn,
```

[↑ Back to docs](pingpong_h_docs.md)

### `still`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `string`

```
 *
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
```

[↑ Back to docs](pingpong_h_docs.md)

### `struct`

```
/* forward-declaration, this is defined in urldata.h */
struct connectdata;

```

[↑ Back to docs](pingpong_h_docs.md)

### `stuff`

```

/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);
```

[↑ Back to docs](pingpong_h_docs.md)

### `style`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `such`

```
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SMTP ...
```

[↑ Back to docs](pingpong_h_docs.md)


## T

### `TRUE`

```
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server response is pending or...
```

[↑ Back to docs](pingpong_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `that`

```
                         read */
  char *sendthis; /* pointer to a buffer that is to be sent to the server */
  size_t sendleft; /* number of bytes le...
```

[↑ Back to docs](pingpong_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `there`

```
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `things`

```
 * the string should not have any CRLF appended, as this function will
 * append the necessary things itself.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)

### `through`

```
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
  PPTRANSFER_NONE  /* do not get anyt...
```

[↑ Back to docs](pingpong_h_docs.md)

### `time`

```
  size_t sendsize; /* total size of the sendthis buffer */
  struct curltime response; /* set to Curl_now() when a command has been sent
             ...
```

[↑ Back to docs](pingpong_h_docs.md)

### `timediff_t`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)

### `timeout`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)

### `total`

```
  size_t sendleft; /* number of bytes left to send from the sendthis buffer */
  size_t sendsize; /* total size of the sendthis buffer */
  struct cur...
```

[↑ Back to docs](pingpong_h_docs.md)

### `traffic`

```
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
 */
```

[↑ Back to docs](pingpong_h_docs.md)

### `transfer`

```
typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
```

[↑ Back to docs](pingpong_h_docs.md)

### `triggered`

```
/* Returns timeout in ms. 0 or negative number means the timeout has already
   triggered */
timediff_t Curl_pp_state_timeout(struct Curl_easy *data,
```

[↑ Back to docs](pingpong_h_docs.md)

### `typedef`

```

typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
```

[↑ Back to docs](pingpong_h_docs.md)


## U

### `USE_PINGPONG`

```
  !defined(CURL_DISABLE_POP3) || !defined(CURL_DISABLE_SMTP)
#define USE_PINGPONG
#endif
```

[↑ Back to docs](pingpong_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](pingpong_h_docs.md)

### `until`

```
 *
 * called repeatedly until done. Set 'wait' to make it wait a while on the
 * socket if there is no traffic.
```

[↑ Back to docs](pingpong_h_docs.md)

### `urldata`

```

/* forward-declaration, this is defined in urldata.h */
struct connectdata;
```

[↑ Back to docs](pingpong_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `used`

```
/*
 * 'pingpong' is the generic struct used for protocols doing server<->client
 * conversations in a back-and-forth style such as FTP, IMAP, POP3, SM...
```

[↑ Back to docs](pingpong_h_docs.md)


## V

### `va_list`

```
                        const char *fmt,
                        va_list args) CURL_PRINTF(3, 0);

```

[↑ Back to docs](pingpong_h_docs.md)

### `void`

```
/* initialize stuff to prepare for reading a fresh new response */
void Curl_pp_init(struct pingpong *pp);

```

[↑ Back to docs](pingpong_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](pingpong_h_docs.md)

### `When`

```
                               off, used to time-out response reading */
  timediff_t response_time; /* When no timeout is given, this is the amount o...
```

[↑ Back to docs](pingpong_h_docs.md)

### `wait`

```
  timediff_t response_time; /* When no timeout is given, this is the amount of
                               milliseconds we await for a server respo...
```

[↑ Back to docs](pingpong_h_docs.md)

### `when`

```
  size_t nread_resp;  /* number of bytes currently read of a server response */
  bool pending_resp;  /* set TRUE when a server response is pending or...
```

[↑ Back to docs](pingpong_h_docs.md)

### `whether`

```
 *
 * Returns whether there are still more data in the cache and so a call
 * to Curl_pp_readresp() will not block.
```

[↑ Back to docs](pingpong_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](pingpong_h_docs.md)

### `while`

```
    pp->endofresp = e;                           \
  } while(0)

```

[↑ Back to docs](pingpong_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](pingpong_h_docs.md)

### `will`

```
 * Send the formatted string as a command to a pingpong server. Note that
 * the string should not have any CRLF appended, as this function will
 * ap...
```

[↑ Back to docs](pingpong_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](pingpong_h_docs.md)

### `yes`

```
typedef enum {
  PPTRANSFER_BODY, /* yes do transfer a body */
  PPTRANSFER_INFO, /* do still go through to get info/headers */
```

[↑ Back to docs](pingpong_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](pingpong_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
