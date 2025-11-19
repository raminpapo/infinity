# Keywords Index: request.h

**Source:** `third_party/curl/lib/request.h`
**Total Keywords:** 405

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_h_docs.md)

### `Allocated`

```

  /* Allocated protocol-specific data. Each protocol handler makes sure this
     points to data it needs. */
```

[↑ Back to docs](request_h_docs.md)

### `aborted`

```
  BIT(upload_done);   /* set to TRUE when all request data has been sent */
  BIT(upload_aborted); /* set to TRUE when upload was aborted. Will also
 ...
```

[↑ Back to docs](request_h_docs.md)

### `about`

```
/**
 * The request is about to start. Record time and do a soft reset.
 */
```

[↑ Back to docs](request_h_docs.md)

### `afterwards`

```
/**
 * Free the state of the request, not usable afterwards.
 */
```

[↑ Back to docs](request_h_docs.md)

### `all`

```
                                    headers) */
  unsigned int allheadercount;   /* all received headers (server + CONNECT) */
  unsigned int deducthe...
```

[↑ Back to docs](request_h_docs.md)

### `allheadercount`

```
                                    headers) */
  unsigned int allheadercount;   /* all received headers (server + CONNECT) */
  unsigned int deducthe...
```

[↑ Back to docs](request_h_docs.md)

### `allocated`

```
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of the Location:
                       header data */
```

[↑ Back to docs](request_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `amount`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `any`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)

### `anything`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `auth`

```
  BIT(no_body);      /* the response has no body */
  BIT(authneg);      /* TRUE when the auth phase has started, which means
                        ...
```

[↑ Back to docs](request_h_docs.md)

### `authneg`

```
  BIT(no_body);      /* the response has no body */
  BIT(authneg);      /* TRUE when the auth phase has started, which means
                        ...
```

[↑ Back to docs](request_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)


## B

### `BIT`

```
#endif
  BIT(header);        /* incoming data has HTTP header */
  BIT(done);          /* request is done, e.g. no more send/recv should
```

[↑ Back to docs](request_h_docs.md)

### `base`

```
/**
 * Hard reset the state of the request to virgin state base on
 * transfer settings.
```

[↑ Back to docs](request_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_h_docs.md)

### `been`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)

### `before`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `better`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `between`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `blocking`

```
 * @param buf       the complete header bytes, no body
 * @return CURLE_OK (on blocking with *pnwritten == 0) or error.
 */
```

[↑ Back to docs](request_h_docs.md)

### `body`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `bodywritten`

```
#ifdef USE_HYPER
  BIT(bodywritten);
#endif
```

[↑ Back to docs](request_h_docs.md)

### `bool`

```
CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted);

```

[↑ Back to docs](request_h_docs.md)

### `buf`

```

#include "bufq.h"

```

[↑ Back to docs](request_h_docs.md)

### `buffer`

```
/**
 * The request is done. If not aborted, make sure that buffers are
 * flushed to the client.
```

[↑ Back to docs](request_h_docs.md)

### `buffered`

```
 * Send request headers. If not all could be sent
 * they will be buffered. Use `Curl_req_flush()` to make sure
 * bytes are really send.
```

[↑ Back to docs](request_h_docs.md)

### `buffers`

```
/**
 * The request is done. If not aborted, make sure that buffers are
 * flushed to the client.
```

[↑ Back to docs](request_h_docs.md)

### `bufq`

```

#include "bufq.h"

```

[↑ Back to docs](request_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `bytecount`

```
                             -1 means unlimited */
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /*...
```

[↑ Back to docs](request_h_docs.md)

### `bytes`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)


## C

### `CONNECT`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `CURLE_AGAIN`

```
 * @return CURLE_OK on success or the error on the sending.
 *         Never returns CURLE_AGAIN.
 */
```

[↑ Back to docs](request_h_docs.md)

### `CURLE_GOT_NOTHING`

```
                                     a following second response code) result
                                     in a CURLE_GOT_NOTHING error code *...
```

[↑ Back to docs](request_h_docs.md)

### `CURLE_OK`

```
 * @param buf       the complete header bytes, no body
 * @return CURLE_OK (on blocking with *pnwritten == 0) or error.
 */
```

[↑ Back to docs](request_h_docs.md)

### `CURL_DISABLE_COOKIES`

```
#endif
#ifndef CURL_DISABLE_COOKIES
  unsigned char setcookies;
```

[↑ Back to docs](request_h_docs.md)

### `CURL_DISABLE_DOH`

```
  } p;
#ifndef CURL_DISABLE_DOH
  struct dohdata *doh; /* DoH specific data for this request */
```

[↑ Back to docs](request_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_req_start(struct SingleRequest *req,
                        struct Curl_easy *data);
```

[↑ Back to docs](request_h_docs.md)

### `Client`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `Content`

```
  curl_off_t offset;            /* possible resume offset read from the
                                   Content-Range: header */
  int httpversion;...
```

[↑ Back to docs](request_h_docs.md)

### `Continue`

```
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  E...
```

[↑ Back to docs](request_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_h_docs.md)

### `Curl_creader`

```
   * checks, pausing by client callbacks. */
  struct Curl_creader *reader_stack;
  struct bufq sendbuf; /* data which needs to be send to the server ...
```

[↑ Back to docs](request_h_docs.md)

### `Curl_cwriter`

```
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer_stack;
  /* Client Reader stack, handles transfer- and content-encodings, p...
```

[↑ Back to docs](request_h_docs.md)

### `Curl_easy`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `Curl_easys`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_abort_sending`

```
 */
CURLcode Curl_req_abort_sending(struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_done`

```
 */
CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted);
```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_done_sending`

```
 */
bool Curl_req_done_sending(struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_flush`

```
 * Send request headers. If not all could be sent
 * they will be buffered. Use `Curl_req_flush()` to make sure
 * bytes are really send.
```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_free`

```
 */
void Curl_req_free(struct SingleRequest *req, struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_hard_reset`

```
 */
void Curl_req_hard_reset(struct SingleRequest *req, struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_init`

```
 */
void Curl_req_init(struct SingleRequest *req);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_send`

```
 */
CURLcode Curl_req_send(struct Curl_easy *data, struct dynbuf *buf);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_send_more`

```
 */
CURLcode Curl_req_send_more(struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_soft_reset`

```
 */
CURLcode Curl_req_soft_reset(struct SingleRequest *req,
                             struct Curl_easy *data);
```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_start`

```
 */
CURLcode Curl_req_start(struct SingleRequest *req,
                        struct Curl_easy *data);
```

[↑ Back to docs](request_h_docs.md)

### `Curl_req_want_send`

```
 */
bool Curl_req_want_send(struct Curl_easy *data);

```

[↑ Back to docs](request_h_docs.md)

### `calc`

```
 * The request may continue with a follow up. Reset
 * members, but keep start time for overall duration calc.
 */
```

[↑ Back to docs](request_h_docs.md)

### `callbacks`

```
  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer...
```

[↑ Back to docs](request_h_docs.md)

### `can`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `char`

```
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of the Location:
                       header data */
```

[↑ Back to docs](request_h_docs.md)

### `check`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)

### `checks`

```
  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer...
```

[↑ Back to docs](request_h_docs.md)

### `chunk`

```
                         204 or 304 */
  BIT(chunk);         /* if set, this is a chunked transfer-encoding */
  BIT(ignore_cl);     /* ignore content...
```

[↑ Back to docs](request_h_docs.md)

### `chunked`

```
                         204 or 304 */
  BIT(chunk);         /* if set, this is a chunked transfer-encoding */
  BIT(ignore_cl);     /* ignore content...
```

[↑ Back to docs](request_h_docs.md)

### `clear`

```
 * data here. This struct only keeps stuff that is interesting for *this*
 * request, as it will be cleared between multiple ones
 */
```

[↑ Back to docs](request_h_docs.md)

### `cleared`

```
 * data here. This struct only keeps stuff that is interesting for *this*
 * request, as it will be cleared between multiple ones
 */
```

[↑ Back to docs](request_h_docs.md)

### `client`

```
  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer...
```

[↑ Back to docs](request_h_docs.md)

### `code`

```
                                     counter to make only a 100 reply (without
                                     a following second response code) ...
```

[↑ Back to docs](request_h_docs.md)

### `complete`

```
  BIT(content_range); /* set TRUE if Content-Range: was found */
  BIT(download_done); /* set to TRUE when download is complete */
  BIT(eos_written);...
```

[↑ Back to docs](request_h_docs.md)

### `conn`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `connectdata`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `connection`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `content`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `content_range`

```
                       * `download_done` is TRUE. */
  BIT(content_range); /* set TRUE if Content-Range: was found */
  BIT(download_done); /* set to ...
```

[↑ Back to docs](request_h_docs.md)

### `continue`

```
/**
 * The request may continue with a follow up. Reset
 * members, but keep start time for overall duration calc.
```

[↑ Back to docs](request_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `could`

```
/**
 * Send request headers. If not all could be sent
 * they will be buffered. Use `Curl_req_flush()` to make sure
```

[↑ Back to docs](request_h_docs.md)

### `count`

```
                             -1 means unlimited */
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /*...
```

[↑ Back to docs](request_h_docs.md)

### `counter`

```
                                     at the end of a connection. We use this
                                     counter to make only a 100 reply (wi...
```

[↑ Back to docs](request_h_docs.md)

### `counts`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `creating`

```
  BIT(authneg);      /* TRUE when the auth phase has started, which means
                        that we are creating a request with an auth header,
...
```

[↑ Back to docs](request_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `curl_off_t`

```
struct SingleRequest {
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data t...
```

[↑ Back to docs](request_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_h_docs.md)

### `curltime`

```

  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
```

[↑ Back to docs](request_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_h_docs.md)

### `DoH`

```
#ifndef CURL_DISABLE_DOH
  struct dohdata *doh; /* DoH specific data for this request */
#endif
```

[↑ Back to docs](request_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_h_docs.md)

### `data`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `declarations`

```

/* forward declarations */
struct UserDefined;
```

[↑ Back to docs](request_h_docs.md)

### `deductheadercount`

```
  unsigned int allheadercount;   /* all received headers (server + CONNECT) */
  unsigned int deductheadercount; /* this amount of bytes does not coun...
```

[↑ Back to docs](request_h_docs.md)

### `default`

```
enum upgrade101 {
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
```

[↑ Back to docs](request_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_REQUEST_H
#define HEADER_CURL_REQUEST_H
/***************************************************************************
```

[↑ Back to docs](request_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `different`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `does`

```
  unsigned int allheadercount;   /* all received headers (server + CONNECT) */
  unsigned int deductheadercount; /* this amount of bytes does not coun...
```

[↑ Back to docs](request_h_docs.md)

### `doh`

```
#ifndef CURL_DISABLE_DOH
  struct dohdata *doh; /* DoH specific data for this request */
#endif
```

[↑ Back to docs](request_h_docs.md)

### `dohdata`

```
#ifndef CURL_DISABLE_DOH
  struct dohdata *doh; /* DoH specific data for this request */
#endif
```

[↑ Back to docs](request_h_docs.md)

### `doing`

```
  BIT(ignore_cl);     /* ignore content-length */
  BIT(upload_chunky); /* set TRUE if we are doing chunked transfer-encoding
                        ...
```

[↑ Back to docs](request_h_docs.md)

### `done`

```
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
                                 the 100 header once done with the reques...
```

[↑ Back to docs](request_h_docs.md)

### `download`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `download_done`

```
                       * happen. This can be TRUE before `upload_done` or
                       * `download_done` is TRUE. */
  BIT(content_range); /...
```

[↑ Back to docs](request_h_docs.md)

### `duration`

```
 * The request may continue with a follow up. Reset
 * members, but keep start time for overall duration calc.
 */
```

[↑ Back to docs](request_h_docs.md)

### `dynbuf`

```
 */
CURLcode Curl_req_send(struct Curl_easy *data, struct dynbuf *buf);

```

[↑ Back to docs](request_h_docs.md)


## E

### `EOS`

```
  BIT(download_done); /* set to TRUE when download is complete */
  BIT(eos_written);   /* iff EOS has been written to client */
  BIT(eos_read);     ...
```

[↑ Back to docs](request_h_docs.md)

### `EXP100_AWAITING_CONTINUE`

```
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  E...
```

[↑ Back to docs](request_h_docs.md)

### `EXP100_FAILED`

```
                                 the 100 header once done with the request */
  EXP100_FAILED               /* used on 417 Expectation Failed */
};
```

[↑ Back to docs](request_h_docs.md)

### `EXP100_SENDING_REQUEST`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `EXP100_SEND_DATA`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `Each`

```

  /* Allocated protocol-specific data. Each protocol handler makes sure this
     points to data it needs. */
```

[↑ Back to docs](request_h_docs.md)

### `Expectation`

```
                                 the 100 header once done with the request */
  EXP100_FAILED               /* used on 417 Expectation Failed */
};
```

[↑ Back to docs](request_h_docs.md)

### `easy`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_h_docs.md)

### `encoding`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `encodings`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `end`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `endif`

```
  struct dohdata *doh; /* DoH specific data for this request */
#endif
#ifndef CURL_DISABLE_COOKIES
```

[↑ Back to docs](request_h_docs.md)

### `enough`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `enum`

```

enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
```

[↑ Back to docs](request_h_docs.md)

### `eos_read`

```
  BIT(eos_written);   /* iff EOS has been written to client */
  BIT(eos_read);      /* iff EOS has been read from the client */
  BIT(rewind_read);  ...
```

[↑ Back to docs](request_h_docs.md)

### `eos_written`

```
  BIT(download_done); /* set to TRUE when download is complete */
  BIT(eos_written);   /* iff EOS has been written to client */
  BIT(eos_read);     ...
```

[↑ Back to docs](request_h_docs.md)

### `error`

```
                                     a following second response code) result
                                     in a CURLE_GOT_NOTHING error code *...
```

[↑ Back to docs](request_h_docs.md)

### `errored`

```
 * @param data       the transfer
 * @param aborted    TRUE iff the request was aborted/errored
 */
```

[↑ Back to docs](request_h_docs.md)

### `etc`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `expect100`

```

enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
```

[↑ Back to docs](request_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_h_docs.md)


## F

### `FILEPROTO`

```
  union {
    struct FILEPROTO *file;
    struct FTP *ftp;
```

[↑ Back to docs](request_h_docs.md)

### `FTP`

```
    struct FILEPROTO *file;
    struct FTP *ftp;
    struct IMAP *imap;
```

[↑ Back to docs](request_h_docs.md)

### `Failed`

```
                                 the 100 header once done with the request */
  EXP100_FAILED               /* used on 417 Expectation Failed */
};
```

[↑ Back to docs](request_h_docs.md)

### `Free`

```
/**
 * Free the state of the request, not usable afterwards.
 */
```

[↑ Back to docs](request_h_docs.md)

### `fetch`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `final`

```
                        that we are creating a request with an auth header,
                        but it is not the final request in the auth
      ...
```

[↑ Back to docs](request_h_docs.md)

### `first`

```
  int headerline;               /* counts header lines to better track the
                                   first one */
  curl_off_t offset;       ...
```

[↑ Back to docs](request_h_docs.md)

### `flush`

```
 * The request is done. If not aborted, make sure that buffers are
 * flushed to the client.
 * @param req        the request
```

[↑ Back to docs](request_h_docs.md)

### `flushed`

```
 * The request is done. If not aborted, make sure that buffers are
 * flushed to the client.
 * @param req        the request
```

[↑ Back to docs](request_h_docs.md)

### `follow`

```
                                     counter to make only a 100 reply (without
                                     a following second response code) ...
```

[↑ Back to docs](request_h_docs.md)

### `following`

```
                                     counter to make only a 100 reply (without
                                     a following second response code) ...
```

[↑ Back to docs](request_h_docs.md)

### `for`

```

/* This file is for lib internal stuff */

```

[↑ Back to docs](request_h_docs.md)

### `forward`

```

/* forward declarations */
struct UserDefined;
```

[↑ Back to docs](request_h_docs.md)

### `found`

```
                       * `download_done` is TRUE. */
  BIT(content_range); /* set TRUE if Content-Range: was found */
  BIT(download_done); /* set to ...
```

[↑ Back to docs](request_h_docs.md)

### `from`

```
                                   first one */
  curl_off_t offset;            /* possible resume offset read from the
                              ...
```

[↑ Back to docs](request_h_docs.md)

### `ftp`

```
    struct FILEPROTO *file;
    struct FTP *ftp;
    struct IMAP *imap;
```

[↑ Back to docs](request_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](request_h_docs.md)


## G

### `getheader`

```
                         on upload */
  BIT(getheader);    /* TRUE if header parsing is wanted */
  BIT(no_body);      /* the response has no body */
```

[↑ Back to docs](request_h_docs.md)


## H

### `HEADER_CURL_REQUEST_H`

```
#ifndef HEADER_CURL_REQUEST_H
#define HEADER_CURL_REQUEST_H
```

[↑ Back to docs](request_h_docs.md)

### `HTTP`

```
  UPGR101_WS,                 /* upgrade to WebSockets requested */
  UPGR101_H2,                 /* upgrade to HTTP/2 requested */
  UPGR101_RECEIVED...
```

[↑ Back to docs](request_h_docs.md)

### `Hard`

```
/**
 * Hard reset the state of the request to virgin state base on
 * transfer settings.
```

[↑ Back to docs](request_h_docs.md)

### `handle`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `handler`

```

  /* Allocated protocol-specific data. Each protocol handler makes sure this
     points to data it needs. */
```

[↑ Back to docs](request_h_docs.md)

### `handles`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `happen`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `has`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_h_docs.md)

### `header`

```
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  E...
```

[↑ Back to docs](request_h_docs.md)

### `headerbytecount`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `headerline`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `headers`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `here`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `http_bodyless`

```
  BIT(ignorebody);    /* we read a response-body but we ignore it! */
  BIT(http_bodyless); /* HTTP response status code is between 100 and 199,
     ...
```

[↑ Back to docs](request_h_docs.md)

### `httpcode`

```
  int httpversion;              /* Version in response (09, 10, 11, etc.) */
  int httpcode;                 /* error code from the 'HTTP/1.? XXX' or
...
```

[↑ Back to docs](request_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_h_docs.md)

### `httpversion`

```
                                   Content-Range: header */
  int httpversion;              /* Version in response (09, 10, 11, etc.) */
  int httpcod...
```

[↑ Back to docs](request_h_docs.md)


## I

### `IMAP`

```
    struct FTP *ftp;
    struct IMAP *imap;
    struct ldapreqinfo *ldap;
```

[↑ Back to docs](request_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_h_docs.md)

### `Initialize`

```
/**
 * Initialize the state of the request for first use.
 */
```

[↑ Back to docs](request_h_docs.md)

### `ifdef`

```
  BIT(shutdown);     /* request end will shutdown connection */
#ifdef USE_HYPER
  BIT(bodywritten);
```

[↑ Back to docs](request_h_docs.md)

### `iff`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_REQUEST_H
#define HEADER_CURL_REQUEST_H
```

[↑ Back to docs](request_h_docs.md)

### `ignore`

```
                        * show `upload_done` as TRUE. */
  BIT(ignorebody);    /* we read a response-body but we ignore it! */
  BIT(http_bodyless); /...
```

[↑ Back to docs](request_h_docs.md)

### `ignore_cl`

```
  BIT(chunk);         /* if set, this is a chunked transfer-encoding */
  BIT(ignore_cl);     /* ignore content-length */
  BIT(upload_chunky); /* set...
```

[↑ Back to docs](request_h_docs.md)

### `ignorebody`

```
                        * show `upload_done` as TRUE. */
  BIT(ignorebody);    /* we read a response-body but we ignore it! */
  BIT(http_bodyless); /...
```

[↑ Back to docs](request_h_docs.md)

### `imap`

```
    struct FTP *ftp;
    struct IMAP *imap;
    struct ldapreqinfo *ldap;
```

[↑ Back to docs](request_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_h_docs.md)

### `incoming`

```
#endif
  BIT(header);        /* incoming data has HTTP header */
  BIT(done);          /* request is done, e.g. no more send/recv should
```

[↑ Back to docs](request_h_docs.md)

### `initialized`

```
                        negotiation. */
  BIT(sendbuf_init); /* sendbuf is initialized */
  BIT(shutdown);     /* request end will shutdown connection...
```

[↑ Back to docs](request_h_docs.md)

### `int`

```

/* This file is for lib internal stuff */

```

[↑ Back to docs](request_h_docs.md)

### `interesting`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)

### `internal`

```

/* This file is for lib internal stuff */

```

[↑ Back to docs](request_h_docs.md)


## J

### `just`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_h_docs.md)

### `keep`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)

### `keepon`

```
                                   'RTSP/1.? XXX' line */
  int keepon;
  enum upgrade101 upgr101;      /* 101 upgrade state */
```

[↑ Back to docs](request_h_docs.md)

### `keeps`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_h_docs.md)

### `Location`

```
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of the Location:
                       header data */
```

[↑ Back to docs](request_h_docs.md)

### `ldap`

```
    struct IMAP *imap;
    struct ldapreqinfo *ldap;
    struct MQTT *mqtt;
```

[↑ Back to docs](request_h_docs.md)

### `ldapreqinfo`

```
    struct IMAP *imap;
    struct ldapreqinfo *ldap;
    struct MQTT *mqtt;
```

[↑ Back to docs](request_h_docs.md)

### `length`

```
  BIT(chunk);         /* if set, this is a chunked transfer-encoding */
  BIT(ignore_cl);     /* ignore content-length */
  BIT(upload_chunky); /* set...
```

[↑ Back to docs](request_h_docs.md)

### `lib`

```

/* This file is for lib internal stuff */

```

[↑ Back to docs](request_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `line`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `lines`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `location`

```
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of the Location:
                       header data */
```

[↑ Back to docs](request_h_docs.md)


## M

### `MQTT`

```
    struct ldapreqinfo *ldap;
    struct MQTT *mqtt;
    struct POP3 *pop3;
```

[↑ Back to docs](request_h_docs.md)

### `make`

```
                                     at the end of a connection. We use this
                                     counter to make only a 100 reply (wi...
```

[↑ Back to docs](request_h_docs.md)

### `makes`

```

  /* Allocated protocol-specific data. Each protocol handler makes sure this
     points to data it needs. */
```

[↑ Back to docs](request_h_docs.md)

### `making`

```
 * bytes are really send.
 * @param data      the transfer making the request
 * @param buf       the complete header bytes, no body
```

[↑ Back to docs](request_h_docs.md)

### `mark`

```
 * Stop sending any more request data to the server.
 * Will clear the send buffer and mark request sending as done.
 */
```

[↑ Back to docs](request_h_docs.md)

### `maxdownload`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `maximum`

```
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
              ...
```

[↑ Back to docs](request_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `means`

```
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
                             -1 means unlimited */
  curl_off_t bytecount;...
```

[↑ Back to docs](request_h_docs.md)

### `members`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `more`

```
  BIT(header);        /* incoming data has HTTP header */
  BIT(done);          /* request is done, e.g. no more send/recv should
                    ...
```

[↑ Back to docs](request_h_docs.md)

### `mqtt`

```
    struct ldapreqinfo *ldap;
    struct MQTT *mqtt;
    struct POP3 *pop3;
```

[↑ Back to docs](request_h_docs.md)

### `multiple`

```
 * data here. This struct only keeps stuff that is interesting for *this*
 * request, as it will be cleared between multiple ones
 */
```

[↑ Back to docs](request_h_docs.md)


## N

### `Never`

```
 * @return CURLE_OK on success or the error on the sending.
 *         Never returns CURLE_AGAIN.
 */
```

[↑ Back to docs](request_h_docs.md)

### `needs`

```
  struct Curl_creader *reader_stack;
  struct bufq sendbuf; /* data which needs to be send to the server */
  size_t sendbuf_hds_len; /* amount of hea...
```

[↑ Back to docs](request_h_docs.md)

### `negotiation`

```
                        but it is not the final request in the auth
                        negotiation. */
  BIT(sendbuf_init); /* sendbuf is initial...
```

[↑ Back to docs](request_h_docs.md)

### `new`

```
                       header data */
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */
```

[↑ Back to docs](request_h_docs.md)

### `newurl`

```
                       header data */
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */
```

[↑ Back to docs](request_h_docs.md)

### `next`

```
  BIT(eos_read);      /* iff EOS has been read from the client */
  BIT(rewind_read);   /* iff reader needs rewind at next start */
  BIT(upload_done)...
```

[↑ Back to docs](request_h_docs.md)

### `no_body`

```
  BIT(getheader);    /* TRUE if header parsing is wanted */
  BIT(no_body);      /* the response has no body */
  BIT(authneg);      /* TRUE when the ...
```

[↑ Back to docs](request_h_docs.md)

### `not`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `now`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `number`

```
                             -1 means unlimited */
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /*...
```

[↑ Back to docs](request_h_docs.md)


## O

### `offset`

```
                                   first one */
  curl_off_t offset;            /* possible resume offset read from the
                              ...
```

[↑ Back to docs](request_h_docs.md)

### `once`

```
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
                                 the 100 header once done with the reques...
```

[↑ Back to docs](request_h_docs.md)

### `one`

```
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
                                 the 100 header once done with the reques...
```

[↑ Back to docs](request_h_docs.md)

### `ones`

```
 * data here. This struct only keeps stuff that is interesting for *this*
 * request, as it will be cleared between multiple ones
 */
```

[↑ Back to docs](request_h_docs.md)

### `only`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `overall`

```
 * The request may continue with a follow up. Reset
 * members, but keep start time for overall duration calc.
 */
```

[↑ Back to docs](request_h_docs.md)


## P

### `POP3`

```
    struct MQTT *mqtt;
    struct POP3 *pop3;
    struct RTSP *rtsp;
```

[↑ Back to docs](request_h_docs.md)

### `Previously`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](request_h_docs.md)

### `param`

```
 * flushed to the client.
 * @param req        the request
 * @param data       the transfer
```

[↑ Back to docs](request_h_docs.md)

### `parsing`

```
                         on upload */
  BIT(getheader);    /* TRUE if header parsing is wanted */
  BIT(no_body);      /* the response has no body */
```

[↑ Back to docs](request_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `pausing`

```
  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer...
```

[↑ Back to docs](request_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_h_docs.md)

### `phase`

```
  BIT(no_body);      /* the response has no body */
  BIT(authneg);      /* TRUE when the auth phase has started, which means
                        ...
```

[↑ Back to docs](request_h_docs.md)

### `pnwritten`

```
 * @param buf       the complete header bytes, no body
 * @return CURLE_OK (on blocking with *pnwritten == 0) or error.
 */
```

[↑ Back to docs](request_h_docs.md)

### `point`

```
struct SingleRequest {
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data t...
```

[↑ Back to docs](request_h_docs.md)

### `points`

```
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of the Location:
                       header data */
```

[↑ Back to docs](request_h_docs.md)

### `pop3`

```
    struct MQTT *mqtt;
    struct POP3 *pop3;
    struct RTSP *rtsp;
```

[↑ Back to docs](request_h_docs.md)

### `possible`

```
                                   first one */
  curl_off_t offset;            /* possible resume offset read from the
                              ...
```

[↑ Back to docs](request_h_docs.md)

### `protocol`

```
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING             /* talking upgraded protocol */
};
```

[↑ Back to docs](request_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)


## R

### `RTSP`

```
  int httpcode;                 /* error code from the 'HTTP/1.? XXX' or
                                   'RTSP/1.? XXX' line */
  int keepon;
```

[↑ Back to docs](request_h_docs.md)

### `Range`

```
  curl_off_t offset;            /* possible resume offset read from the
                                   Content-Range: header */
  int httpversion;...
```

[↑ Back to docs](request_h_docs.md)

### `Read`

```
  struct Curl_cwriter *writer_stack;
  /* Client Reader stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callba...
```

[↑ Back to docs](request_h_docs.md)

### `Reader`

```
  struct Curl_cwriter *writer_stack;
  /* Client Reader stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callba...
```

[↑ Back to docs](request_h_docs.md)

### `Record`

```
/**
 * The request is about to start. Record time and do a soft reset.
 */
```

[↑ Back to docs](request_h_docs.md)

### `Request`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `Reset`

```
/**
 * The request may continue with a follow up. Reset
 * members, but keep start time for overall duration calc.
```

[↑ Back to docs](request_h_docs.md)

### `read`

```
                             -1 means unlimited */
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /*...
```

[↑ Back to docs](request_h_docs.md)

### `reader`

```
   * checks, pausing by client callbacks. */
  struct Curl_creader *reader_stack;
  struct bufq sendbuf; /* data which needs to be send to the server ...
```

[↑ Back to docs](request_h_docs.md)

### `reader_stack`

```
   * checks, pausing by client callbacks. */
  struct Curl_creader *reader_stack;
  struct bufq sendbuf; /* data which needs to be send to the server ...
```

[↑ Back to docs](request_h_docs.md)

### `really`

```
 * they will be buffered. Use `Curl_req_flush()` to make sure
 * bytes are really send.
 * @param data      the transfer making the request
```

[↑ Back to docs](request_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `recv`

```
  BIT(header);        /* incoming data has HTTP header */
  BIT(done);          /* request is done, e.g. no more send/recv should
                    ...
```

[↑ Back to docs](request_h_docs.md)

### `redirect`

```
                       header data */
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */
```

[↑ Back to docs](request_h_docs.md)

### `reply`

```
                                     at the end of a connection. We use this
                                     counter to make only a 100 reply (wi...
```

[↑ Back to docs](request_h_docs.md)

### `req`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `request`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `requested`

```
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
  UPGR101_H2,                 /*...
```

[↑ Back to docs](request_h_docs.md)

### `reset`

```
/**
 * The request is about to start. Record time and do a soft reset.
 */
```

[↑ Back to docs](request_h_docs.md)

### `response`

```
  UPGR101_H2,                 /* upgrade to HTTP/2 requested */
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING           ...
```

[↑ Back to docs](request_h_docs.md)

### `result`

```
                                     counter to make only a 100 reply (without
                                     a following second response code) ...
```

[↑ Back to docs](request_h_docs.md)

### `resume`

```
                                   first one */
  curl_off_t offset;            /* possible resume offset read from the
                              ...
```

[↑ Back to docs](request_h_docs.md)

### `retry`

```
                       header data */
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */
```

[↑ Back to docs](request_h_docs.md)

### `return`

```
 * @param buf       the complete header bytes, no body
 * @return CURLE_OK (on blocking with *pnwritten == 0) or error.
 */
```

[↑ Back to docs](request_h_docs.md)

### `returns`

```
 * @return CURLE_OK on success or the error on the sending.
 *         Never returns CURLE_AGAIN.
 */
```

[↑ Back to docs](request_h_docs.md)

### `rewind`

```
  BIT(eos_read);      /* iff EOS has been read from the client */
  BIT(rewind_read);   /* iff reader needs rewind at next start */
  BIT(upload_done)...
```

[↑ Back to docs](request_h_docs.md)

### `rewind_read`

```
  BIT(eos_read);      /* iff EOS has been read from the client */
  BIT(rewind_read);   /* iff reader needs rewind at next start */
  BIT(upload_done)...
```

[↑ Back to docs](request_h_docs.md)

### `rtsp`

```
    struct POP3 *pop3;
    struct RTSP *rtsp;
    struct smb_request *smb;
```

[↑ Back to docs](request_h_docs.md)


## S

### `SMTP`

```
    struct smb_request *smb;
    struct SMTP *smtp;
    struct SSHPROTO *ssh;
```

[↑ Back to docs](request_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_h_docs.md)

### `SSHPROTO`

```
    struct SMTP *smtp;
    struct SSHPROTO *ssh;
    struct TELNET *telnet;
```

[↑ Back to docs](request_h_docs.md)

### `Send`

```
/**
 * Send request headers. If not all could be sent
 * they will be buffered. Use `Curl_req_flush()` to make sure
```

[↑ Back to docs](request_h_docs.md)

### `Set`

```
                       header data */
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */
```

[↑ Back to docs](request_h_docs.md)

### `SingleRequest`

```
 */
struct SingleRequest {
  curl_off_t size;        /* -1 if unknown at this point */
```

[↑ Back to docs](request_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_h_docs.md)

### `Stop`

```
/**
 * Stop sending any more request data to the server.
 * Will clear the send buffer and mark request sending as done.
```

[↑ Back to docs](request_h_docs.md)

### `second`

```
                                     counter to make only a 100 reply (without
                                     a following second response code) ...
```

[↑ Back to docs](request_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `send`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `sendbuf`

```
  struct Curl_creader *reader_stack;
  struct bufq sendbuf; /* data which needs to be send to the server */
  size_t sendbuf_hds_len; /* amount of hea...
```

[↑ Back to docs](request_h_docs.md)

### `sendbuf_hds_len`

```
  struct bufq sendbuf; /* data which needs to be send to the server */
  size_t sendbuf_hds_len; /* amount of header bytes in sendbuf */
  time_t time...
```

[↑ Back to docs](request_h_docs.md)

### `sendbuf_init`

```
                        negotiation. */
  BIT(sendbuf_init); /* sendbuf is initialized */
  BIT(shutdown);     /* request end will shutdown connection...
```

[↑ Back to docs](request_h_docs.md)

### `sending`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `sent`

```
  BIT(rewind_read);   /* iff reader needs rewind at next start */
  BIT(upload_done);   /* set to TRUE when all request data has been sent */
  BIT(up...
```

[↑ Back to docs](request_h_docs.md)

### `server`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_h_docs.md)

### `setcookies`

```
#ifndef CURL_DISABLE_COOKIES
  unsigned char setcookies;
#endif
```

[↑ Back to docs](request_h_docs.md)

### `settings`

```
 * Hard reset the state of the request to virgin state base on
 * transfer settings.
 */
```

[↑ Back to docs](request_h_docs.md)

### `shared`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `show`

```
  BIT(upload_aborted); /* set to TRUE when upload was aborted. Will also
                        * show `upload_done` as TRUE. */
  BIT(ignorebody);  ...
```

[↑ Back to docs](request_h_docs.md)

### `shutdown`

```
  BIT(sendbuf_init); /* sendbuf is initialized */
  BIT(shutdown);     /* request end will shutdown connection */
#ifdef USE_HYPER
```

[↑ Back to docs](request_h_docs.md)

### `since`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `size`

```
struct SingleRequest {
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data t...
```

[↑ Back to docs](request_h_docs.md)

### `size_t`

```
  struct bufq sendbuf; /* data which needs to be send to the server */
  size_t sendbuf_hds_len; /* amount of header bytes in sendbuf */
  time_t time...
```

[↑ Back to docs](request_h_docs.md)

### `smb`

```
    struct RTSP *rtsp;
    struct smb_request *smb;
    struct SMTP *smtp;
```

[↑ Back to docs](request_h_docs.md)

### `smb_request`

```
    struct RTSP *rtsp;
    struct smb_request *smb;
    struct SMTP *smtp;
```

[↑ Back to docs](request_h_docs.md)

### `smtp`

```
    struct smb_request *smb;
    struct SMTP *smtp;
    struct SSHPROTO *ssh;
```

[↑ Back to docs](request_h_docs.md)

### `soft`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `specific`

```
/*
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
```

[↑ Back to docs](request_h_docs.md)

### `ssh`

```
    struct SMTP *smtp;
    struct SSHPROTO *ssh;
    struct TELNET *telnet;
```

[↑ Back to docs](request_h_docs.md)

### `stack`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `start`

```

  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
```

[↑ Back to docs](request_h_docs.md)

### `started`

```

  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
```

[↑ Back to docs](request_h_docs.md)

### `state`

```
enum upgrade101 {
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
```

[↑ Back to docs](request_h_docs.md)

### `status`

```
  BIT(ignorebody);    /* we read a response-body but we ignore it! */
  BIT(http_bodyless); /* HTTP response status code is between 100 and 199,
     ...
```

[↑ Back to docs](request_h_docs.md)

### `still`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `store`

```
 * these members were on the connectdata struct but since a conn struct may
 * now be shared between different Curl_easys, we store connection-specifi...
```

[↑ Back to docs](request_h_docs.md)

### `struct`

```
/* forward declarations */
struct UserDefined;

```

[↑ Back to docs](request_h_docs.md)

### `stuff`

```

/* This file is for lib internal stuff */

```

[↑ Back to docs](request_h_docs.md)

### `success`

```
 * Read more from client and flush all buffered request bytes.
 * @return CURLE_OK on success or the error on the sending.
 *         Never returns CU...
```

[↑ Back to docs](request_h_docs.md)

### `sure`

```

  /* Allocated protocol-specific data. Each protocol handler makes sure this
     points to data it needs. */
```

[↑ Back to docs](request_h_docs.md)


## T

### `TELNET`

```
    struct SSHPROTO *ssh;
    struct TELNET *telnet;
  } p;
```

[↑ Back to docs](request_h_docs.md)

### `TRUE`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `talking`

```
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING             /* talking upgraded protocol */
};
```

[↑ Back to docs](request_h_docs.md)

### `telnet`

```
    struct SSHPROTO *ssh;
    struct TELNET *telnet;
  } p;
```

[↑ Back to docs](request_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `that`

```
 * now be shared between different Curl_easys, we store connection-specific
 * data here. This struct only keeps stuff that is interesting for *this*
...
```

[↑ Back to docs](request_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `these`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `they`

```
 * Send request headers. If not all could be sent
 * they will be buffered. Use `Curl_req_flush()` to make sure
 * bytes are really send.
```

[↑ Back to docs](request_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)

### `time`

```

  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
```

[↑ Back to docs](request_h_docs.md)

### `time_t`

```
  size_t sendbuf_hds_len; /* amount of header bytes in sendbuf */
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of th...
```

[↑ Back to docs](request_h_docs.md)

### `timeofdoc`

```
  size_t sendbuf_hds_len; /* amount of header bytes in sendbuf */
  time_t timeofdoc;
  char *location;   /* This points to an allocated version of th...
```

[↑ Back to docs](request_h_docs.md)

### `total`

```
                             -1 means unlimited */
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /*...
```

[↑ Back to docs](request_h_docs.md)

### `track`

```
                                     in a CURLE_GOT_NOTHING error code */
  int headerline;               /* counts header lines to better track the
 ...
```

[↑ Back to docs](request_h_docs.md)

### `transfer`

```

  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
```

[↑ Back to docs](request_h_docs.md)

### `transferred`

```
  unsigned int deductheadercount; /* this amount of bytes does not count when
                                     we check if anything has been trans...
```

[↑ Back to docs](request_h_docs.md)


## U

### `UPGR101_H2`

```
  UPGR101_WS,                 /* upgrade to WebSockets requested */
  UPGR101_H2,                 /* upgrade to HTTP/2 requested */
  UPGR101_RECEIVED...
```

[↑ Back to docs](request_h_docs.md)

### `UPGR101_INIT`

```
enum upgrade101 {
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
```

[↑ Back to docs](request_h_docs.md)

### `UPGR101_RECEIVED`

```
  UPGR101_H2,                 /* upgrade to HTTP/2 requested */
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING           ...
```

[↑ Back to docs](request_h_docs.md)

### `UPGR101_WORKING`

```
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING             /* talking upgraded protocol */
};
```

[↑ Back to docs](request_h_docs.md)

### `UPGR101_WS`

```
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
  UPGR101_H2,                 /*...
```

[↑ Back to docs](request_h_docs.md)

### `URL`

```
#ifndef HEADER_CURL_REQUEST_H
#define HEADER_CURL_REQUEST_H
```

[↑ Back to docs](request_h_docs.md)

### `USE_HYPER`

```
  BIT(shutdown);     /* request end will shutdown connection */
#ifdef USE_HYPER
  BIT(bodywritten);
```

[↑ Back to docs](request_h_docs.md)

### `Use`

```
/* forward declarations */
struct UserDefined;

```

[↑ Back to docs](request_h_docs.md)

### `UserDefined`

```
/* forward declarations */
struct UserDefined;

```

[↑ Back to docs](request_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](request_h_docs.md)

### `union`

```
     points to data it needs. */
  union {
    struct FILEPROTO *file;
```

[↑ Back to docs](request_h_docs.md)

### `unknown`

```
struct SingleRequest {
  curl_off_t size;        /* -1 if unknown at this point */
  curl_off_t maxdownload; /* in bytes, the maximum amount of data t...
```

[↑ Back to docs](request_h_docs.md)

### `unlimited`

```
  curl_off_t maxdownload; /* in bytes, the maximum amount of data to fetch,
                             -1 means unlimited */
  curl_off_t bytecount;...
```

[↑ Back to docs](request_h_docs.md)

### `unsigned`

```
  struct curltime start;         /* transfer started at this time */
  unsigned int headerbytecount;  /* received server headers (not CONNECT
        ...
```

[↑ Back to docs](request_h_docs.md)

### `upgr101`

```
  int keepon;
  enum upgrade101 upgr101;      /* 101 upgrade state */

```

[↑ Back to docs](request_h_docs.md)

### `upgrade`

```

enum upgrade101 {
  UPGR101_INIT,               /* default state */
```

[↑ Back to docs](request_h_docs.md)

### `upgrade101`

```

enum upgrade101 {
  UPGR101_INIT,               /* default state */
```

[↑ Back to docs](request_h_docs.md)

### `upgraded`

```
  UPGR101_RECEIVED,           /* 101 response received */
  UPGR101_WORKING             /* talking upgraded protocol */
};
```

[↑ Back to docs](request_h_docs.md)

### `upload`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `upload_aborted`

```
  BIT(upload_done);   /* set to TRUE when all request data has been sent */
  BIT(upload_aborted); /* set to TRUE when upload was aborted. Will also
 ...
```

[↑ Back to docs](request_h_docs.md)

### `upload_chunky`

```
  BIT(ignore_cl);     /* ignore content-length */
  BIT(upload_chunky); /* set TRUE if we are doing chunked transfer-encoding
                        ...
```

[↑ Back to docs](request_h_docs.md)

### `upload_done`

```
  BIT(done);          /* request is done, e.g. no more send/recv should
                       * happen. This can be TRUE before `upload_done` or
    ...
```

[↑ Back to docs](request_h_docs.md)

### `usable`

```
/**
 * Free the state of the request, not usable afterwards.
 */
```

[↑ Back to docs](request_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `used`

```
                                 the 100 header once done with the request */
  EXP100_FAILED               /* used on 417 Expectation Failed */
};
```

[↑ Back to docs](request_h_docs.md)


## V

### `Version`

```
                                   Content-Range: header */
  int httpversion;              /* Version in response (09, 10, 11, etc.) */
  int httpcod...
```

[↑ Back to docs](request_h_docs.md)

### `version`

```
                                   Content-Range: header */
  int httpversion;              /* Version in response (09, 10, 11, etc.) */
  int httpcod...
```

[↑ Back to docs](request_h_docs.md)

### `virgin`

```
/**
 * Hard reset the state of the request to virgin state base on
 * transfer settings.
```

[↑ Back to docs](request_h_docs.md)

### `void`

```
 */
void Curl_req_init(struct SingleRequest *req);

```

[↑ Back to docs](request_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_h_docs.md)

### `WebSockets`

```
  UPGR101_INIT,               /* default state */
  UPGR101_WS,                 /* upgrade to WebSockets requested */
  UPGR101_H2,                 /*...
```

[↑ Back to docs](request_h_docs.md)

### `Will`

```
  BIT(upload_done);   /* set to TRUE when all request data has been sent */
  BIT(upload_aborted); /* set to TRUE when upload was aborted. Will also
 ...
```

[↑ Back to docs](request_h_docs.md)

### `Writer`

```

  /* Client Writer stack, handles transfer- and content-encodings, protocol
   * checks, pausing by client callbacks. */
```

[↑ Back to docs](request_h_docs.md)

### `wait`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `waiting`

```
enum expect100 {
  EXP100_SEND_DATA,           /* enough waiting, just send the body now */
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Conti...
```

[↑ Back to docs](request_h_docs.md)

### `wanted`

```
  char *newurl;     /* Set to the new URL to use when a redirect or a retry is
                       wanted */

```

[↑ Back to docs](request_h_docs.md)

### `wants`

```
/**
 * TRUE iff the request wants to send, e.g. has buffered bytes.
 */
```

[↑ Back to docs](request_h_docs.md)

### `was`

```
                       * `download_done` is TRUE. */
  BIT(content_range); /* set TRUE if Content-Range: was found */
  BIT(download_done); /* set to ...
```

[↑ Back to docs](request_h_docs.md)

### `were`

```
 * Request specific data in the easy handle (Curl_easy). Previously,
 * these members were on the connectdata struct but since a conn struct may
 * no...
```

[↑ Back to docs](request_h_docs.md)

### `when`

```
  unsigned int allheadercount;   /* all received headers (server + CONNECT) */
  unsigned int deductheadercount; /* this amount of bytes does not coun...
```

[↑ Back to docs](request_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_h_docs.md)

### `will`

```
  EXP100_AWAITING_CONTINUE,   /* waiting for the 100 Continue header */
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
 ...
```

[↑ Back to docs](request_h_docs.md)

### `with`

```
  EXP100_SENDING_REQUEST,     /* still sending the request but will wait for
                                 the 100 header once done with the reques...
```

[↑ Back to docs](request_h_docs.md)

### `without`

```
                                     at the end of a connection. We use this
                                     counter to make only a 100 reply (wi...
```

[↑ Back to docs](request_h_docs.md)

### `writebytecount`

```
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /* number of bytes written */

```

[↑ Back to docs](request_h_docs.md)

### `writer_stack`

```
   * checks, pausing by client callbacks. */
  struct Curl_cwriter *writer_stack;
  /* Client Reader stack, handles transfer- and content-encodings, p...
```

[↑ Back to docs](request_h_docs.md)

### `written`

```
  curl_off_t bytecount;         /* total number of bytes read */
  curl_off_t writebytecount;    /* number of bytes written */

```

[↑ Back to docs](request_h_docs.md)


## X

### `XXX`

```
  int httpversion;              /* Version in response (09, 10, 11, etc.) */
  int httpcode;                 /* error code from the 'HTTP/1.? XXX' or
...
```

[↑ Back to docs](request_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
