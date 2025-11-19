# Keywords Index: transfer.h

**Source:** `third_party/curl/lib/transfer.h`
**Total Keywords:** 249

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_h_docs.md)

### `actually`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)

### `add`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `all`

```
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stu...
```

[↑ Back to docs](transfer_h_docs.md)

### `allow`

```
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stu...
```

[↑ Back to docs](transfer_h_docs.md)

### `allowed`

```
 * the amount to receive or -1 if unknown. With `shutdown` being
 * set, the transfer is only allowed to either send OR receive
 * and the socket 2 co...
```

[↑ Back to docs](transfer_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `amount`

```
 * @param buf      the raw response bytes
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to...
```

[↑ Back to docs](transfer_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)


## B

### `BODY`

```
 * Will handle all passed bytes or return an error. By default, this will
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_...
```

[↑ Back to docs](transfer_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_h_docs.md)

### `being`

```
 * The transfer will use socket 2 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. With `shutdown` being
 * set, the transfer i...
```

[↑ Back to docs](transfer_h_docs.md)

### `blen`

```
 * @param buf      the raw response bytes
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to...
```

[↑ Back to docs](transfer_h_docs.md)

### `blocked`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)

### `blocking`

```
 * for transfer's outgoing data.
 * Will return CURLE_OK on blocking with (*pnwritten == 0).
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `bool`

```
CURLcode Curl_retry_request(struct Curl_easy *data, char **url);
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc);

```

[↑ Back to docs](transfer_h_docs.md)

### `buf`

```
 * @param data     the transfer
 * @param buf      the raw response bytes
 * @param blen     the amount of bytes in `buf`
```

[↑ Back to docs](transfer_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `bytes`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `CURLE_AGAIN`

```
 * for transfer's incoming data.
 * Will return CURLE_AGAIN on blocking with (*pnrcvd == 0).
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `CURLE_OK`

```
 * for transfer's outgoing data.
 * Will return CURLE_OK on blocking with (*pnwritten == 0).
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `CURL_XFER_NOP`

```

#define CURL_XFER_NOP     (0)
#define CURL_XFER_RECV    (1<<(0))
```

[↑ Back to docs](transfer_h_docs.md)

### `CURL_XFER_RECV`

```
#define CURL_XFER_NOP     (0)
#define CURL_XFER_RECV    (1<<(0))
#define CURL_XFER_SEND    (1<<(1))
```

[↑ Back to docs](transfer_h_docs.md)

### `CURL_XFER_SEND`

```
#define CURL_XFER_RECV    (1<<(0))
#define CURL_XFER_SEND    (1<<(1))
#define CURL_XFER_SENDRECV (CURL_XFER_RECV|CURL_XFER_SEND)
```

[↑ Back to docs](transfer_h_docs.md)

### `CURL_XFER_SENDRECV`

```
#define CURL_XFER_SEND    (1<<(1))
#define CURL_XFER_SENDRECV (CURL_XFER_RECV|CURL_XFER_SEND)

```

[↑ Back to docs](transfer_h_docs.md)

### `CURLcode`

```

CURLcode Curl_pretransfer(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_checkheaders`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_easy`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_follow`

```

CURLcode Curl_follow(struct Curl_easy *data, char *newurl,
                     followtype type);
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_headersep`

```

#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_init_CONNECT`

```

void Curl_init_CONNECT(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_meets_timecondition`

```
CURLcode Curl_retry_request(struct Curl_easy *data, char **url);
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_pretransfer`

```

CURLcode Curl_pretransfer(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_readwrite`

```
                     followtype type);
CURLcode Curl_readwrite(struct Curl_easy *data);
int Curl_single_getsock(struct Curl_easy *data,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_retry_request`

```
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(struct Curl_easy *data, char **url);
bool Curl_me...
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_single_getsock`

```
CURLcode Curl_readwrite(struct Curl_easy *data);
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, cur...
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_is_blocked`

```
 */
bool Curl_xfer_is_blocked(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_recv`

```
 */
CURLcode Curl_xfer_recv(struct Curl_easy *data,
                        char *buf, size_t blen,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_send`

```
 */
CURLcode Curl_xfer_send(struct Curl_easy *data,
                        const void *buf, size_t blen,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_send_close`

```

CURLcode Curl_xfer_send_close(struct Curl_easy *data);
CURLcode Curl_xfer_send_shutdown(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_send_shutdown`

```
CURLcode Curl_xfer_send_close(struct Curl_easy *data);
CURLcode Curl_xfer_send_shutdown(struct Curl_easy *data, bool *done);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_setup1`

```
 */
void Curl_xfer_setup1(struct Curl_easy *data,
                      int send_recv,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_setup2`

```
 */
void Curl_xfer_setup2(struct Curl_easy *data,
                      int send_recv,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_setup_nop`

```
 */
void Curl_xfer_setup_nop(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_write_done`

```
 */
CURLcode Curl_xfer_write_done(struct Curl_easy *data, bool premature);

```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_write_resp`

```
 */
CURLcode Curl_xfer_write_resp(struct Curl_easy *data,
                              const char *buf, size_t blen,
```

[↑ Back to docs](transfer_h_docs.md)

### `Curl_xfer_write_resp_hd`

```
 */
CURLcode Curl_xfer_write_resp_hd(struct Curl_easy *data,
                                 const char *hd0, size_t hdlen, bool is_eos);
```

[↑ Back to docs](transfer_h_docs.md)

### `callback`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `chance`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `char`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `client`

```
 * Will handle all passed bytes or return an error. By default, this will
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_...
```

[↑ Back to docs](transfer_h_docs.md)

### `conn`

```
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(s...
```

[↑ Back to docs](transfer_h_docs.md)

### `connectdata`

```
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(s...
```

[↑ Back to docs](transfer_h_docs.md)

### `connection`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)

### `const`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `curl_off_t`

```
                      int send_recv,
                      curl_off_t recv_size,
                      bool getheader);
```

[↑ Back to docs](transfer_h_docs.md)

### `curl_socket_t`

```
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(s...
```

[↑ Back to docs](transfer_h_docs.md)


## D

### `DONE`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `data`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `default`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_TRANSFER_H
#define HEADER_CURL_TRANSFER_H
/***************************************************************************
```

[↑ Back to docs](transfer_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `designated`

```
/**
 * Send data on the socket/connection filter designated
 * for transfer's outgoing data.
```

[↑ Back to docs](transfer_h_docs.md)

### `differently`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `done`

```
 */
CURLcode Curl_xfer_write_done(struct Curl_easy *data, bool premature);

```

[↑ Back to docs](transfer_h_docs.md)


## E

### `EOS`

```
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `end`

```
 * @param hdlen    the length of the header line
 * @param is_eos   TRUE iff this is the end of the response
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_TRANSFER_H */

```

[↑ Back to docs](transfer_h_docs.md)

### `enum`

```

typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
```

[↑ Back to docs](transfer_h_docs.md)

### `error`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `example`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)

### `expected`

```
 * the amount to receive or -1 if unknown. `getheader` indicates
 * response header processing is expected.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_h_docs.md)


## F

### `FOLLOW_FAKE`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)

### `FOLLOW_NONE`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `FOLLOW_REDIR`

```
                   redirect following */
  FOLLOW_REDIR /* a full true redirect */
} followtype;
```

[↑ Back to docs](transfer_h_docs.md)

### `FOLLOW_RETRY`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `For`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)

### `fail`

```
 * and the socket 2 connection will be shutdown at the end of
 * the transfer. An unclean shutdown will fail the transfer.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `filter`

```
/**
 * Send data on the socket/connection filter designated
 * for transfer's outgoing data.
```

[↑ Back to docs](transfer_h_docs.md)

### `following`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)

### `followtype`

```
  FOLLOW_REDIR /* a full true redirect */
} followtype;

```

[↑ Back to docs](transfer_h_docs.md)

### `for`

```
 * Send data on the socket/connection filter designated
 * for transfer's outgoing data.
 * Will return CURLE_OK on blocking with (*pnwritten == 0).
```

[↑ Back to docs](transfer_h_docs.md)

### `from`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)

### `full`

```
                   redirect following */
  FOLLOW_REDIR /* a full true redirect */
} followtype;
```

[↑ Back to docs](transfer_h_docs.md)

### `function`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `further`

```
/**
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
```

[↑ Back to docs](transfer_h_docs.md)


## G

### `getheader`

```
 * The transfer will use socket 1 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. `getheader` indicates
 * response header pro...
```

[↑ Back to docs](transfer_h_docs.md)


## H

### `HEADER_CURL_TRANSFER_H`

```
#ifndef HEADER_CURL_TRANSFER_H
#define HEADER_CURL_TRANSFER_H
```

[↑ Back to docs](transfer_h_docs.md)

### `HTTP`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `handle`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `handler`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `has`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `hd0`

```
 * Write a single "header" line from a server response.
 * @param hd0      the 0-terminated, single header line
 * @param hdlen    the length of the h...
```

[↑ Back to docs](transfer_h_docs.md)

### `hdlen`

```
 * @param hd0      the 0-terminated, single header line
 * @param hdlen    the length of the header line
 * @param is_eos   TRUE iff this is the end o...
```

[↑ Back to docs](transfer_h_docs.md)

### `header`

```

#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
```

[↑ Back to docs](transfer_h_docs.md)

### `headers`

```

#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
```

[↑ Back to docs](transfer_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `iff`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_TRANSFER_H
#define HEADER_CURL_TRANSFER_H
```

[↑ Back to docs](transfer_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `incoming`

```
 * Receive data on the socket/connection filter designated
 * for transfer's incoming data.
 * Will return CURLE_AGAIN on blocking with (*pnrcvd == 0)...
```

[↑ Back to docs](transfer_h_docs.md)

### `indicates`

```
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to be the last
 *                 bytes of t...
```

[↑ Back to docs](transfer_h_docs.md)

### `initing`

```
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stu...
```

[↑ Back to docs](transfer_h_docs.md)

### `int`

```
CURLcode Curl_readwrite(struct Curl_easy *data);
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, cur...
```

[↑ Back to docs](transfer_h_docs.md)

### `is_eos`

```
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to be the last
 *                 bytes of t...
```

[↑ Back to docs](transfer_h_docs.md)

### `its`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)


## J

### `just`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](transfer_h_docs.md)


## L

### `Last`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `last`

```
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to be the last
 *                 bytes of t...
```

[↑ Back to docs](transfer_h_docs.md)

### `length`

```
 * @param hd0      the 0-terminated, single header line
 * @param hdlen    the length of the header line
 * @param is_eos   TRUE iff this is the end o...
```

[↑ Back to docs](transfer_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `like`

```
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `line`

```
/**
 * Write a single "header" line from a server response.
 * @param hd0      the 0-terminated, single header line
```

[↑ Back to docs](transfer_h_docs.md)


## M

### `Multi`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `missing`

```
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)


## N

### `neither`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `newurl`

```

CURLcode Curl_follow(struct Curl_easy *data, char *newurl,
                     followtype type);
```

[↑ Back to docs](transfer_h_docs.md)

### `nor`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `not`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `now`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)


## O

### `only`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)

### `opposed`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `outgoing`

```
 * Send data on the socket/connection filter designated
 * for transfer's outgoing data.
 * Will return CURLE_OK on blocking with (*pnwritten == 0).
```

[↑ Back to docs](transfer_h_docs.md)


## P

### `PAUSED`

```
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](transfer_h_docs.md)

### `Protocols`

```
 * Will handle all passed bytes or return an error. By default, this will
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_...
```

[↑ Back to docs](transfer_h_docs.md)

### `param`

```
 * HTTP parses response headers and passes them differently to the client.
 * @param data     the transfer
 * @param buf      the raw response bytes
```

[↑ Back to docs](transfer_h_docs.md)

### `parses`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `passed`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `passes`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_h_docs.md)

### `placeholder`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `pnrcvd`

```
 * for transfer's incoming data.
 * Will return CURLE_AGAIN on blocking with (*pnrcvd == 0).
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `pnwritten`

```
 * for transfer's outgoing data.
 * Will return CURLE_OK on blocking with (*pnwritten == 0).
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `premature`

```
 */
CURLcode Curl_xfer_write_done(struct Curl_easy *data, bool premature);

```

[↑ Back to docs](transfer_h_docs.md)

### `processing`

```
 * the amount to receive or -1 if unknown. `getheader` indicates
 * response header processing is expected.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `progress`

```
/**
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
```

[↑ Back to docs](transfer_h_docs.md)

### `provide`

```
 * Will handle all passed bytes or return an error. By default, this will
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_...
```

[↑ Back to docs](transfer_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)


## R

### `Receive`

```
/**
 * Receive data on the socket/connection filter designated
 * for transfer's incoming data.
```

[↑ Back to docs](transfer_h_docs.md)

### `Return`

```
/**
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
```

[↑ Back to docs](transfer_h_docs.md)

### `raw`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)

### `real`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `receiving`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `records`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)

### `recv`

```
/**
 * The transfer will use socket 1 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. `getheader` indicates
```

[↑ Back to docs](transfer_h_docs.md)

### `recv_size`

```
/**
 * The transfer will use socket 1 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. `getheader` indicates
```

[↑ Back to docs](transfer_h_docs.md)

### `redirect`

```
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
                   redirect following */
  FOLLOW_REDIR /* a full true redirect...
```

[↑ Back to docs](transfer_h_docs.md)

### `request`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `response`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)

### `retry`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `return`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `Send`

```
/**
 * Send data on the socket/connection filter designated
 * for transfer's outgoing data.
```

[↑ Back to docs](transfer_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `send`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `send_recv`

```
void Curl_xfer_setup1(struct Curl_easy *data,
                      int send_recv,
                      curl_off_t recv_size,
```

[↑ Back to docs](transfer_h_docs.md)

### `sending`

```
/**
 * The transfer is neither receiving nor sending now.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `server`

```
/**
 * Write a single "header" line from a server response.
 * @param hd0      the 0-terminated, single header line
```

[↑ Back to docs](transfer_h_docs.md)

### `set`

```
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a request retry as opposed to a real
              ...
```

[↑ Back to docs](transfer_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `shutdown`

```
 * The transfer will use socket 2 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. With `shutdown` being
 * set, the transfer i...
```

[↑ Back to docs](transfer_h_docs.md)

### `single`

```
CURLcode Curl_readwrite(struct Curl_easy *data);
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, cur...
```

[↑ Back to docs](transfer_h_docs.md)

### `size_t`

```
                        const char *thisheader,
                        const size_t thislen);

```

[↑ Back to docs](transfer_h_docs.md)

### `socket`

```
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(s...
```

[↑ Back to docs](transfer_h_docs.md)

### `socks`

```
int Curl_single_getsock(struct Curl_easy *data,
                        struct connectdata *conn, curl_socket_t *socks);
CURLcode Curl_retry_request(s...
```

[↑ Back to docs](transfer_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `specific`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `ssize_t`

```
                        char *buf, size_t blen,
                        ssize_t *pnrcvd);

```

[↑ Back to docs](transfer_h_docs.md)

### `struct`

```
#define Curl_headersep(x) ((((x)==':') || ((x)==';')))
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thish...
```

[↑ Back to docs](transfer_h_docs.md)

### `stuff`

```
                   allow initing to this */
  FOLLOW_FAKE,  /* only records stuff, not actually following */
  FOLLOW_RETRY, /* set if this is a reque...
```

[↑ Back to docs](transfer_h_docs.md)


## T

### `TRUE`

```
 * @param blen     the amount of bytes in `buf`
 * @param is_eos   TRUE iff the connection indicates this to be the last
 *                 bytes of t...
```

[↑ Back to docs](transfer_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `terminated`

```
 * Write a single "header" line from a server response.
 * @param hd0      the 0-terminated, single header line
 * @param hdlen    the length of the h...
```

[↑ Back to docs](transfer_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `their`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `them`

```
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP parses response headers and passes them differently to the client.
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `things`

```
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)

### `thisheader`

```
char *Curl_checkheaders(const struct Curl_easy *data,
                        const char *thisheader,
                        const size_t thislen);
```

[↑ Back to docs](transfer_h_docs.md)

### `thislen`

```
                        const char *thisheader,
                        const size_t thislen);

```

[↑ Back to docs](transfer_h_docs.md)

### `time_t`

```
CURLcode Curl_retry_request(struct Curl_easy *data, char **url);
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc);

```

[↑ Back to docs](transfer_h_docs.md)

### `timeofdoc`

```
CURLcode Curl_retry_request(struct Curl_easy *data, char **url);
bool Curl_meets_timecondition(struct Curl_easy *data, time_t timeofdoc);

```

[↑ Back to docs](transfer_h_docs.md)

### `transfer`

```

CURLcode Curl_pretransfer(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)

### `treatment`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `trigger`

```
/**
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
```

[↑ Back to docs](transfer_h_docs.md)

### `true`

```
                   redirect following */
  FOLLOW_REDIR /* a full true redirect */
} followtype;
```

[↑ Back to docs](transfer_h_docs.md)

### `type`

```

typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
```

[↑ Back to docs](transfer_h_docs.md)

### `typedef`

```

typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
```

[↑ Back to docs](transfer_h_docs.md)


## U

### `unclean`

```
 * and the socket 2 connection will be shutdown at the end of
 * the transfer. An unclean shutdown will fail the transfer.
 */
```

[↑ Back to docs](transfer_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `unknown`

```
 * The transfer will use socket 1 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. `getheader` indicates
 * response header pro...
```

[↑ Back to docs](transfer_h_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](transfer_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `used`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)


## V

### `void`

```

void Curl_init_CONNECT(struct Curl_easy *data);

```

[↑ Back to docs](transfer_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](transfer_h_docs.md)

### `Will`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `With`

```
 * The transfer will use socket 2 to send/recv. `recv_size` is
 * the amount to receive or -1 if unknown. With `shutdown` being
 * set, the transfer i...
```

[↑ Back to docs](transfer_h_docs.md)

### `Write`

```
/**
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this wi...
```

[↑ Back to docs](transfer_h_docs.md)

### `when`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](transfer_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](transfer_h_docs.md)

### `will`

```
 * Write the transfer raw response bytes, as received from the connection.
 * Will handle all passed bytes or return an error. By default, this will
 ...
```

[↑ Back to docs](transfer_h_docs.md)

### `with`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `within`

```
typedef enum {
  FOLLOW_NONE,  /* not used within the function, just a placeholder to
                   allow initing to this */
```

[↑ Back to docs](transfer_h_docs.md)

### `write`

```
                     followtype type);
CURLcode Curl_readwrite(struct Curl_easy *data);
int Curl_single_getsock(struct Curl_easy *data,
```

[↑ Back to docs](transfer_h_docs.md)

### `write_resp`

```
 * write the bytes as BODY to the client. Protocols may provide a
 * "write_resp" callback in their handler to add specific treatment. E.g.
 * HTTP pa...
```

[↑ Back to docs](transfer_h_docs.md)

### `writer`

```
 * Return TRUE iff the transfer is not done, but further progress
 * is blocked. For example when it is only receiving and its writer
 * is PAUSED.
```

[↑ Back to docs](transfer_h_docs.md)

### `writing`

```
 * Multi has set transfer to DONE. Last chance to trigger
 * missing response things like writing an EOS to the client.
 */
```

[↑ Back to docs](transfer_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](transfer_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](transfer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
