# Keywords Index: ws.h

**Source:** `third_party/curl/lib/ws.h`
**Total Keywords:** 182

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_h_docs.md)

### `bit`

```
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame ...
```

[↑ Back to docs](ws_h_docs.md)

### `bool`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `boundaries`

```
/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
struct websocket {
```

[↑ Back to docs](ws_h_docs.md)

### `bufq`

```
  struct ws_encoder enc;  /* decode of we frames */
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to ...
```

[↑ Back to docs](ws_h_docs.md)

### `byte`

```
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* ...
```

[↑ Back to docs](ws_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `CURLE_OK`

```
#else
#define Curl_ws_request(x,y) CURLE_OK
#define Curl_ws_free(x) Curl_nop_stmt
```

[↑ Back to docs](ws_h_docs.md)

### `CURLWS_`

```
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at *...
```

[↑ Back to docs](ws_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_h_docs.md)

### `CURLcode`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);
```

[↑ Back to docs](ws_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_easy`

```
struct websocket {
  struct Curl_easy *data; /* used for write callback handling */
  struct ws_decoder dec;  /* decode of we frames */
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_handler`

```

extern const struct Curl_handler Curl_handler_ws;
#ifdef USE_SSL
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_handler_ws`

```

extern const struct Curl_handler Curl_handler_ws;
#ifdef USE_SSL
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_handler_wss`

```
#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_wss;
#endif
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_nop_stmt`

```
#define Curl_ws_request(x,y) CURLE_OK
#define Curl_ws_free(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_ws_accept`

```
CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);

```

[↑ Back to docs](ws_h_docs.md)

### `Curl_ws_free`

```
#define Curl_ws_request(x,y) CURLE_OK
#define Curl_ws_free(x) Curl_nop_stmt
#endif
```

[↑ Back to docs](ws_h_docs.md)

### `Curl_ws_request`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);
```

[↑ Back to docs](ws_h_docs.md)

### `callback`

```
struct websocket {
  struct Curl_easy *data; /* used for write callback handling */
  struct ws_decoder dec;  /* decode of we frames */
```

[↑ Back to docs](ws_h_docs.md)

### `char`

```
  curl_off_t payload_len;
  unsigned char head[10];
  int head_len, head_total;
```

[↑ Back to docs](ws_h_docs.md)

### `client`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `connection`

```
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame ...
```

[↑ Back to docs](ws_h_docs.md)

### `const`

```
CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);

```

[↑ Back to docs](ws_h_docs.md)

### `contfragment`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `converting`

```
/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder ...
```

[↑ Back to docs](ws_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `curl_off_t`

```
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at */
  curl_off_t payload_len;
```

[↑ Back to docs](ws_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](ws_h_docs.md)

### `curl_ws_frame`

```
  struct bufq sendbuf;    /* raw data to be sent to the server */
  struct curl_ws_frame frame;  /* the current WS FRAME received */
};
```

[↑ Back to docs](ws_h_docs.md)

### `current`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `data`

```
/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder ...
```

[↑ Back to docs](ws_h_docs.md)

### `dec`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `decode`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `decoder`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_WS_H
#define HEADER_CURL_WS_H
/***************************************************************************
```

[↑ Back to docs](ws_h_docs.md)

### `defined`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_h_docs.md)

### `defines`

```
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at *...
```

[↑ Back to docs](ws_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `dynbuf`

```
#else
#define REQTYPE struct dynbuf
#endif
```

[↑ Back to docs](ws_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `else`

```
#define REQTYPE void
#else
#define REQTYPE struct dynbuf
```

[↑ Back to docs](ws_h_docs.md)

### `enc`

```

/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
```

[↑ Back to docs](ws_h_docs.md)

### `encode`

```

/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
```

[↑ Back to docs](ws_h_docs.md)

### `encoder`

```

/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
```

[↑ Back to docs](ws_h_docs.md)

### `endif`

```
#define REQTYPE struct dynbuf
#endif

```

[↑ Back to docs](ws_h_docs.md)

### `enum`

```
 * payload, keeping track of current position and stats */
enum ws_dec_state {
  WS_DEC_INIT,
```

[↑ Back to docs](ws_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `extern`

```

extern const struct Curl_handler Curl_handler_ws;
#ifdef USE_SSL
```

[↑ Back to docs](ws_h_docs.md)


## F

### `FRAME`

```
  struct bufq sendbuf;    /* raw data to be sent to the server */
  struct curl_ws_frame frame;  /* the current WS FRAME received */
};
```

[↑ Back to docs](ws_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `final`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `first`

```
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* ...
```

[↑ Back to docs](ws_h_docs.md)

### `firstbyte`

```
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* ...
```

[↑ Back to docs](ws_h_docs.md)

### `for`

```
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame ...
```

[↑ Back to docs](ws_h_docs.md)

### `fragment`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `frame`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `frame_age`

```
struct ws_decoder {
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
```

[↑ Back to docs](ws_h_docs.md)

### `frame_flags`

```
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at *...
```

[↑ Back to docs](ws_h_docs.md)

### `frames`

```

/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
```

[↑ Back to docs](ws_h_docs.md)

### `from`

```
  struct ws_encoder enc;  /* decode of we frames */
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to ...
```

[↑ Back to docs](ws_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ws_h_docs.md)


## G

### `generating`

```

/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
```

[↑ Back to docs](ws_h_docs.md)


## H

### `HEADER_CURL_WS_H`

```
#ifndef HEADER_CURL_WS_H
#define HEADER_CURL_WS_H
```

[↑ Back to docs](ws_h_docs.md)

### `handling`

```
struct websocket {
  struct Curl_easy *data; /* used for write callback handling */
  struct ws_decoder dec;  /* decode of we frames */
```

[↑ Back to docs](ws_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `head`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `head_len`

```
  unsigned char head[10];
  int head_len, head_total;
  enum ws_dec_state state;
```

[↑ Back to docs](ws_h_docs.md)

### `head_total`

```
  unsigned char head[10];
  int head_len, head_total;
  enum ws_dec_state state;
```

[↑ Back to docs](ws_h_docs.md)

### `headers`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_h_docs.md)

### `ifdef`

```

#ifdef USE_HYPER
#define REQTYPE void
```

[↑ Back to docs](ws_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_WS_H
#define HEADER_CURL_WS_H
```

[↑ Back to docs](ws_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](ws_h_docs.md)

### `index`

```
  curl_off_t payload_remain;  /* remaining payload of current */
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this...
```

[↑ Back to docs](ws_h_docs.md)

### `int`

```
struct ws_decoder {
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
```

[↑ Back to docs](ws_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `keep`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)

### `keeping`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_h_docs.md)

### `len`

```
  curl_off_t payload_offset;   /* the offset parsing is at */
  curl_off_t payload_len;
  unsigned char head[10];
```

[↑ Back to docs](ws_h_docs.md)

### `length`

```
struct ws_encoder {
  curl_off_t payload_len;  /* payload length of current frame */
  curl_off_t payload_remain;  /* remaining payload of current */
```

[↑ Back to docs](ws_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)


## M

### `mask`

```
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this connection */
  unsigned char firstbyte; /* first byte of frame ...
```

[↑ Back to docs](ws_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `mem`

```
CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);

```

[↑ Back to docs](ws_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)


## N

### `not`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)


## O

### `offset`

```
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at */
  curl_off_t payload_len;
```

[↑ Back to docs](ws_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ws_h_docs.md)

### `parsing`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `payload`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)

### `payload_len`

```
  curl_off_t payload_offset;   /* the offset parsing is at */
  curl_off_t payload_len;
  unsigned char head[10];
```

[↑ Back to docs](ws_h_docs.md)

### `payload_offset`

```
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at */
  curl_off_t payload_len;
```

[↑ Back to docs](ws_h_docs.md)

### `payload_remain`

```
  curl_off_t payload_len;  /* payload length of current frame */
  curl_off_t payload_remain;  /* remaining payload of current */
  unsigned int xori;...
```

[↑ Back to docs](ws_h_docs.md)

### `payloads`

```
/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder ...
```

[↑ Back to docs](ws_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_h_docs.md)

### `position`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)

### `previous`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)


## R

### `REQTYPE`

```
#ifdef USE_HYPER
#define REQTYPE void
#else
```

[↑ Back to docs](ws_h_docs.md)

### `raw`

```
  struct ws_encoder enc;  /* decode of we frames */
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to ...
```

[↑ Back to docs](ws_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `recvbuf`

```
  struct ws_encoder enc;  /* decode of we frames */
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to ...
```

[↑ Back to docs](ws_h_docs.md)

### `remaining`

```
/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder ...
```

[↑ Back to docs](ws_h_docs.md)

### `req`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);
```

[↑ Back to docs](ws_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_h_docs.md)

### `See`

```
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
  curl_off_t payload_offset;   /* the offset parsing is at *...
```

[↑ Back to docs](ws_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `sendbuf`

```
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to be sent to the server */
  struct curl_ws_frame fram...
```

[↑ Back to docs](ws_h_docs.md)

### `sent`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `server`

```
  struct ws_encoder enc;  /* decode of we frames */
  struct bufq recvbuf;    /* raw data from the server */
  struct bufq sendbuf;    /* raw data to ...
```

[↑ Back to docs](ws_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](ws_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `side`

```

/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
```

[↑ Back to docs](ws_h_docs.md)

### `size_t`

```
CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req);
CURLcode Curl_ws_accept(struct Curl_easy *data, const char *mem, size_t len);

```

[↑ Back to docs](ws_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `state`

```
 * payload, keeping track of current position and stats */
enum ws_dec_state {
  WS_DEC_INIT,
```

[↑ Back to docs](ws_h_docs.md)

### `stats`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)

### `struct`

```
#else
#define REQTYPE struct dynbuf
#endif
```

[↑ Back to docs](ws_h_docs.md)


## T

### `TRUE`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `that`

```

/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
```

[↑ Back to docs](ws_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)

### `track`

```
/* a client-side WS frame decoder, parsing frame headers and
 * payload, keeping track of current position and stats */
enum ws_dec_state {
```

[↑ Back to docs](ws_h_docs.md)

### `tracking`

```
/* a client-side WS frame encoder, generating frame headers and
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder ...
```

[↑ Back to docs](ws_h_docs.md)

### `treat`

```

/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
```

[↑ Back to docs](ws_h_docs.md)


## U

### `USE_HYPER`

```

#ifdef USE_HYPER
#define REQTYPE void
```

[↑ Back to docs](ws_h_docs.md)

### `USE_SSL`

```
extern const struct Curl_handler Curl_handler_ws;
#ifdef USE_SSL
extern const struct Curl_handler Curl_handler_wss;
```

[↑ Back to docs](ws_h_docs.md)

### `USE_WEBSOCKETS`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ws_h_docs.md)

### `unsigned`

```
  curl_off_t payload_len;
  unsigned char head[10];
  int head_len, head_total;
```

[↑ Back to docs](ws_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `used`

```
struct websocket {
  struct Curl_easy *data; /* used for write callback handling */
  struct ws_decoder dec;  /* decode of we frames */
```

[↑ Back to docs](ws_h_docs.md)


## V

### `void`

```
#ifdef USE_HYPER
#define REQTYPE void
#else
```

[↑ Back to docs](ws_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_h_docs.md)

### `WS_DEC_HEAD`

```
  WS_DEC_INIT,
  WS_DEC_HEAD,
  WS_DEC_PAYLOAD
```

[↑ Back to docs](ws_h_docs.md)

### `WS_DEC_INIT`

```
enum ws_dec_state {
  WS_DEC_INIT,
  WS_DEC_HEAD,
```

[↑ Back to docs](ws_h_docs.md)

### `WS_DEC_PAYLOAD`

```
  WS_DEC_HEAD,
  WS_DEC_PAYLOAD
};
```

[↑ Back to docs](ws_h_docs.md)

### `was`

```
  unsigned char firstbyte; /* first byte of frame we encode */
  bool contfragment; /* set TRUE if the previous fragment sent was not final */
};
```

[↑ Back to docs](ws_h_docs.md)

### `websocket`

```

/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
```

[↑ Back to docs](ws_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_h_docs.md)

### `with`

```

/* A websocket connection with en- and decoder that treat frames
 * and keep track of boundaries. */
```

[↑ Back to docs](ws_h_docs.md)

### `write`

```
struct websocket {
  struct Curl_easy *data; /* used for write callback handling */
  struct ws_decoder dec;  /* decode of we frames */
```

[↑ Back to docs](ws_h_docs.md)

### `ws_dec_state`

```
 * payload, keeping track of current position and stats */
enum ws_dec_state {
  WS_DEC_INIT,
```

[↑ Back to docs](ws_h_docs.md)

### `ws_decoder`

```

struct ws_decoder {
  int frame_age;        /* zero */
```

[↑ Back to docs](ws_h_docs.md)

### `ws_encoder`

```
 * converting payloads, tracking remaining data in current frame */
struct ws_encoder {
  curl_off_t payload_len;  /* payload length of current frame ...
```

[↑ Back to docs](ws_h_docs.md)


## X

### `xor`

```
  curl_off_t payload_remain;  /* remaining payload of current */
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this...
```

[↑ Back to docs](ws_h_docs.md)

### `xori`

```
  curl_off_t payload_remain;  /* remaining payload of current */
  unsigned int xori; /* xor index */
  unsigned char mask[4]; /* 32-bit mask for this...
```

[↑ Back to docs](ws_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_h_docs.md)


## Z

### `zero`

```
struct ws_decoder {
  int frame_age;        /* zero */
  int frame_flags;      /* See the CURLWS_* defines */
```

[↑ Back to docs](ws_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
