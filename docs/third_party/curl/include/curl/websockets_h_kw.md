# Keywords Index: websockets.h

**Source:** `third_party/curl/include/curl/websockets.h`
**Total Keywords:** 135

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](websockets_h_docs.md)

### `after`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `age`

```
struct curl_ws_frame {
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
```

[↑ Back to docs](websockets_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](websockets_h_docs.md)

### `bitmask`

```

/* bits for the CURLOPT_WS_OPTIONS bitmask: */
#define CURLWS_RAW_MODE (1<<0)
```

[↑ Back to docs](websockets_h_docs.md)

### `bits`

```

/* flag bits */
#define CURLWS_TEXT       (1<<0)
```

[↑ Back to docs](websockets_h_docs.md)

### `buffer`

```
 */
CURL_EXTERN CURLcode curl_ws_recv(CURL *curl, void *buffer, size_t buflen,
                                  size_t *recv,
```

[↑ Back to docs](websockets_h_docs.md)

### `buflen`

```
 */
CURL_EXTERN CURLcode curl_ws_recv(CURL *curl, void *buffer, size_t buflen,
                                  size_t *recv,
```

[↑ Back to docs](websockets_h_docs.md)

### `bytes`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)

### `bytesleft`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `CURL`

```
#ifndef CURLINC_WEBSOCKETS_H
#define CURLINC_WEBSOCKETS_H
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLINC_WEBSOCKETS_H`

```
#ifndef CURLINC_WEBSOCKETS_H
#define CURLINC_WEBSOCKETS_H
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLOPT_CONNECT_ONLY`

```
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLOPT_WS_OPTIONS`

```

/* bits for the CURLOPT_WS_OPTIONS bitmask: */
#define CURLWS_RAW_MODE (1<<0)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_`

```
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the ...
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_BINARY`

```
#define CURLWS_TEXT       (1<<0)
#define CURLWS_BINARY     (1<<1)
#define CURLWS_CONT       (1<<2)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_CLOSE`

```
#define CURLWS_CONT       (1<<2)
#define CURLWS_CLOSE      (1<<3)
#define CURLWS_PING       (1<<4)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_CONT`

```
#define CURLWS_BINARY     (1<<1)
#define CURLWS_CONT       (1<<2)
#define CURLWS_CLOSE      (1<<3)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_OFFSET`

```
#define CURLWS_PING       (1<<4)
#define CURLWS_OFFSET     (1<<5)

```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_PING`

```
#define CURLWS_CLOSE      (1<<3)
#define CURLWS_PING       (1<<4)
#define CURLWS_OFFSET     (1<<5)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_PONG`

```
/* flags for curl_ws_send() */
#define CURLWS_PONG       (1<<6)

```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_RAW_MODE`

```
/* bits for the CURLOPT_WS_OPTIONS bitmask: */
#define CURLWS_RAW_MODE (1<<0)

```

[↑ Back to docs](websockets_h_docs.md)

### `CURLWS_TEXT`

```
/* flag bits */
#define CURLWS_TEXT       (1<<0)
#define CURLWS_BINARY     (1<<1)
```

[↑ Back to docs](websockets_h_docs.md)

### `CURL_EXTERN`

```
 */
CURL_EXTERN CURLcode curl_ws_recv(CURL *curl, void *buffer, size_t buflen,
                                  size_t *recv,
```

[↑ Back to docs](websockets_h_docs.md)

### `CURLcode`

```
 */
CURL_EXTERN CURLcode curl_ws_recv(CURL *curl, void *buffer, size_t buflen,
                                  size_t *recv,
```

[↑ Back to docs](websockets_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `chunk`

```
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_t len;           /* size of the current data chunk */
};
```

[↑ Back to docs](websockets_h_docs.md)

### `connection`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `const`

```
                                  size_t *recv,
                                  const struct curl_ws_frame **metap);

```

[↑ Back to docs](websockets_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](websockets_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `curl_easy_perform`

```
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](websockets_h_docs.md)

### `curl_off_t`

```
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /*...
```

[↑ Back to docs](websockets_h_docs.md)

### `curl_ws_frame`

```

struct curl_ws_frame {
  int age;              /* zero */
```

[↑ Back to docs](websockets_h_docs.md)

### `curl_ws_meta`

```

CURL_EXTERN const struct curl_ws_frame *curl_ws_meta(CURL *curl);

```

[↑ Back to docs](websockets_h_docs.md)

### `curl_ws_recv`

```
/*
 * NAME curl_ws_recv()
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `curl_ws_send`

```

/* flags for curl_ws_send() */
#define CURLWS_PONG       (1<<6)
```

[↑ Back to docs](websockets_h_docs.md)

### `current`

```
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_t len;           /* size of the current data chunk */
};
```

[↑ Back to docs](websockets_h_docs.md)


## D

### `DESCRIPTION`

```
 *
 * DESCRIPTION
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `data`

```
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /*...
```

[↑ Back to docs](websockets_h_docs.md)

### `define`

```
#ifndef CURLINC_WEBSOCKETS_H
#define CURLINC_WEBSOCKETS_H
/***************************************************************************
```

[↑ Back to docs](websockets_h_docs.md)

### `defines`

```
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the ...
```

[↑ Back to docs](websockets_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](websockets_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `endif`

```
extern "C" {
#endif

```

[↑ Back to docs](websockets_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `extern`

```
#ifdef  __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](websockets_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `flag`

```
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the ...
```

[↑ Back to docs](websockets_h_docs.md)

### `flags`

```
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the ...
```

[↑ Back to docs](websockets_h_docs.md)

### `for`

```
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](websockets_h_docs.md)

### `fragsize`

```
                                  size_t buflen, size_t *sent,
                                  curl_off_t fragsize,
                                ...
```

[↑ Back to docs](websockets_h_docs.md)

### `frame`

```

struct curl_ws_frame {
  int age;              /* zero */
```

[↑ Back to docs](websockets_h_docs.md)

### `from`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](websockets_h_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](websockets_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `ifdef`

```

#ifdef  __cplusplus
extern "C" {
```

[↑ Back to docs](websockets_h_docs.md)

### `ifndef`

```
#ifndef CURLINC_WEBSOCKETS_H
#define CURLINC_WEBSOCKETS_H
```

[↑ Back to docs](websockets_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `int`

```
struct curl_ws_frame {
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
```

[↑ Back to docs](websockets_h_docs.md)

### `into`

```
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /*...
```

[↑ Back to docs](websockets_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](websockets_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `left`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)

### `len`

```
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_t len;           /* size of the current data chunk */
};
```

[↑ Back to docs](websockets_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `metap`

```
                                  size_t *recv,
                                  const struct curl_ws_frame **metap);

```

[↑ Back to docs](websockets_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)


## N

### `NAME`

```
/*
 * NAME curl_ws_recv()
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `number`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)


## O

### `offset`

```
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /*...
```

[↑ Back to docs](websockets_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `option`

```
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](websockets_h_docs.md)

### `over`

```
 *
 * Sends data over the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](websockets_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `payload`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)

### `pending`

```
  curl_off_t offset;    /* the offset of this data into the frame */
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_...
```

[↑ Back to docs](websockets_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](websockets_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](websockets_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)


## R

### `Receives`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `recv`

```
/*
 * NAME curl_ws_recv()
 *
```

[↑ Back to docs](websockets_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `See`

```
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
  curl_off_t offset;    /* the offset of this data into the ...
```

[↑ Back to docs](websockets_h_docs.md)

### `Sends`

```
 *
 * Sends data over the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](websockets_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `sent`

```
CURL_EXTERN CURLcode curl_ws_send(CURL *curl, const void *buffer,
                                  size_t buflen, size_t *sent,
                     ...
```

[↑ Back to docs](websockets_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `size`

```
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_t len;           /* size of the current data chunk */
};
```

[↑ Back to docs](websockets_h_docs.md)

### `size_t`

```
  curl_off_t bytesleft; /* number of pending bytes left of the payload */
  size_t len;           /* size of the current data chunk */
};
```

[↑ Back to docs](websockets_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `struct`

```

struct curl_ws_frame {
  int age;              /* zero */
```

[↑ Back to docs](websockets_h_docs.md)

### `successful`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)


## U

### `Use`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](websockets_h_docs.md)

### `unsigned`

```
                                  curl_off_t fragsize,
                                  unsigned int flags);

```

[↑ Back to docs](websockets_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)


## V

### `void`

```
 */
CURL_EXTERN CURLcode curl_ws_recv(CURL *curl, void *buffer, size_t buflen,
                                  size_t *recv,
```

[↑ Back to docs](websockets_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](websockets_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](websockets_h_docs.md)

### `websocket`

```
 *
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
```

[↑ Back to docs](websockets_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](websockets_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](websockets_h_docs.md)

### `with`

```
 * Receives data from the websocket connection. Use after successful
 * curl_easy_perform() with CURLOPT_CONNECT_ONLY option.
 */
```

[↑ Back to docs](websockets_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](websockets_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](websockets_h_docs.md)


## Z

### `zero`

```
struct curl_ws_frame {
  int age;              /* zero */
  int flags;            /* See the CURLWS_* defines */
```

[↑ Back to docs](websockets_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
