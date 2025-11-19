# Keywords Index: ws.c

**Source:** `third_party/curl/lib/ws.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_c_docs.md)

### `Accept`

```
  }
  /* Verify the Sec-WebSocket-Accept response.

```

[↑ Back to docs](ws_c_docs.md)

### `And`

```
  else { /* !connect_only */
    /* And pass any additional data to the writers */
    if(nread) {
```

[↑ Back to docs](ws_c_docs.md)

### `above`

```
  default:
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `accept`

```
 */
CURLcode Curl_ws_accept(struct Curl_easy *data,
                        const char *mem, size_t nread)
```

[↑ Back to docs](ws_c_docs.md)

### `add`

```
    if(nwritten < 0) {
      infof(data, "WS: error adding data to buffer %d", result);
      return result;
```

[↑ Back to docs](ws_c_docs.md)

### `added`

```
      }
      DEBUGF(infof(data, "curl_ws_recv, added %zu bytes from network",
                   Curl_bufq_len(&ws->recvbuf)));
```

[↑ Back to docs](ws_c_docs.md)

### `adding`

```
    if(nwritten < 0) {
      infof(data, "WS: error adding data to buffer %d", result);
      return result;
```

[↑ Back to docs](ws_c_docs.md)

### `additional`

```
  else { /* !connect_only */
    /* And pass any additional data to the writers */
    if(nread) {
```

[↑ Back to docs](ws_c_docs.md)

### `afaict`

```

  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
```

[↑ Back to docs](ws_c_docs.md)

### `after`

```
    /* In CONNECT_ONLY setup, the payloads from `mem` need to be received
     * when using `curl_ws_recv` later on after this transfer is already
   ...
```

[↑ Back to docs](ws_c_docs.md)

### `age`

```
typedef ssize_t ws_write_payload(const unsigned char *buf, size_t buflen,
                                 int frame_age, int frame_flags,
           ...
```

[↑ Back to docs](ws_c_docs.md)

### `all`

```
  default:
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `allow`

```
          }
          /* TODO: the current design does not allow for buffered writes.
           * We need to flush the buffer now. There is no ws_flu...
```

[↑ Back to docs](ws_c_docs.md)

### `already`

```
/*
 * 'nread' is number of bytes of websocket data already in the buffer at
 * 'mem'.
```

[↑ Back to docs](ws_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `always`

```
  if((size_t)n != hlen) {
    /* We use a bufq with SOFT_LIMIT, writing should always succeed */
    DEBUGASSERT(0);
```

[↑ Back to docs](ws_c_docs.md)

### `amount`

```
    if(result == CURLE_AGAIN) {
      /* insufficient amount of data, keep it for later.
       * we pretend to have written all since we have a copy ...
```

[↑ Back to docs](ws_c_docs.md)

### `analyzers`

```
  default:
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `any`

```
  else { /* !connect_only */
    /* And pass any additional data to the writers */
    if(nread) {
```

[↑ Back to docs](ws_c_docs.md)

### `application`

```
  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
  space = Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)

### `associated`

```
  if(!data->conn) {
    failf(data, "No associated connection");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `atm`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `attach`

```
  if(!data->conn && data->set.connect_only) {
    result = Curl_connect_only_attach(data);
    if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `auto`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)


## B

### `BIN`

```
#define WSBIT_OPCODE_TEXT  (1)
#define WSBIT_OPCODE_BIN   (2)
#define WSBIT_OPCODE_CLOSE (8)
```

[↑ Back to docs](ws_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  (void)data;
  Curl_bufq_init2(&ctx->buf, WS_CHUNK_SIZE, 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](ws_c_docs.md)

### `back`

```
    infof(data, "WS: auto-respond to PING with a PONG");
    /* send back the exact same content as a PONG */
    *err = curl_ws_send(data, buf, bufle...
```

[↑ Back to docs](ws_c_docs.md)

### `base64`

```
#include "rand.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](ws_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_c_docs.md)

### `been`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `before`

```
  if(enc->payload_remain > 0) {
    /* trying to write a new frame before the previous one is finished */
    failf(data, "WS: starting new frame with...
```

[↑ Back to docs](ws_c_docs.md)

### `big`

```
    if(fragsize) {
      /* a frame series 'fragsize' bytes big, this is the first */
      n = ws_enc_write_head(data, &ws->enc, flags, fragsize,
```

[↑ Back to docs](ws_c_docs.md)

### `bit`

```
      /* marked as continuing, this is the final fragment; set CONT
         opcode and FIN bit */
      firstbyte |= WSBIT_FIN | WSBIT_OPCODE_CONT;
```

[↑ Back to docs](ws_c_docs.md)

### `bool`

```
  curl_off_t payload_len;
  bool written;
};
```

[↑ Back to docs](ws_c_docs.md)

### `break`

```
  case 0:
    break;
  case 1:
```

[↑ Back to docs](ws_c_docs.md)

### `buf`

```
#include "urldata.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `buffer`

```

/* buffer dimensioning */
#define WS_CHUNK_SIZE 65535
```

[↑ Back to docs](ws_c_docs.md)

### `buffered`

```
       * we pretend to have written all since we have a copy */
      CURL_TRC_WRITE(data, "websocket, buffered incomplete frame head");
      return ...
```

[↑ Back to docs](ws_c_docs.md)

### `bufidx`

```
  size_t buflen;
  size_t bufidx;
  int frame_age;
```

[↑ Back to docs](ws_c_docs.md)

### `buflen`

```

typedef ssize_t ws_write_payload(const unsigned char *buf, size_t buflen,
                                 int frame_age, int frame_flags,
```

[↑ Back to docs](ws_c_docs.md)

### `bufq`

```
#include "urldata.h"
#include "bufq.h"
#include "dynbuf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `byte`

```
    remain = dec->payload_len - dec->payload_offset;
    CURL_TRC_WRITE(data, "websocket, passed %zd bytes payload, %"
                   CURL_FORMAT_...
```

[↑ Back to docs](ws_c_docs.md)

### `bytes`

```
    remain = dec->payload_len - dec->payload_offset;
    CURL_TRC_WRITE(data, "websocket, passed %zd bytes payload, %"
                   CURL_FORMAT_...
```

[↑ Back to docs](ws_c_docs.md)

### `bytesleft`

```
  ws->frame.len = cur_len;
  ws->frame.bytesleft = (payload_len - payload_offset - cur_len);
}
```

[↑ Back to docs](ws_c_docs.md)


## C

### `C5AB0DC85B11`

```
     |Sec-WebSocket-Key| header field concatenated with
     the string "258EAFA5-E914-47DA-95CA-C5AB0DC85B11".
  */
```

[↑ Back to docs](ws_c_docs.md)

### `CLIENTWRITE_BODY`

```

  if(!(type & CLIENTWRITE_BODY) || data->set.ws_raw_mode)
    return Curl_cwriter_write(data, writer->next, type, buf, nbytes);
```

[↑ Back to docs](ws_c_docs.md)

### `CLIENTWRITE_EOS`

```

  if((type & CLIENTWRITE_EOS) && !Curl_bufq_is_empty(&ctx->buf)) {
    infof(data, "WS: decode ending with %zd frame bytes remaining",
```

[↑ Back to docs](ws_c_docs.md)

### `CLOSE`

```
#define WSBIT_OPCODE_BIN   (2)
#define WSBIT_OPCODE_CLOSE (8)
#define WSBIT_OPCODE_PING  (9)
```

[↑ Back to docs](ws_c_docs.md)

### `CONNECT_ONLY`

```
    ssize_t nwritten;
    /* In CONNECT_ONLY setup, the payloads from `mem` need to be received
     * when using `curl_ws_recv` later on after this t...
```

[↑ Back to docs](ws_c_docs.md)

### `CONT`

```
#define WSBIT_FIN 0x80
#define WSBIT_OPCODE_CONT  0
#define WSBIT_OPCODE_TEXT  (1)
```

[↑ Back to docs](ws_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)

### `CURL`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_AGAIN`

```
  }
  return CURLE_AGAIN;
}
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
      failf(data, "connection not found");
      return CURLE_BAD_FUNCTION_ARGUMENT;
    }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_FAILED_INIT`

```
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_GOT_NOTHING`

```
        infof(data, "connection expectedly closed?");
        return CURLE_GOT_NOTHING;
      }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void)metap;
  return CURLE_NOT_BUILT_IN;
}
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_OK`

```
    ws_dec_info(dec, data, "decoded");
    return CURLE_OK;
  }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!ws)
      return CURLE_OUT_OF_MEMORY;
    data->conn->proto.ws = ws;
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_RECV_ERROR`

```
        ws_dec_reset(dec);
        return CURLE_RECV_ERROR;
      }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_SEND_ERROR`

```
                CURL_FORMAT_CURL_OFF_T, payload_len);
    *err = CURLE_SEND_ERROR;
    return -1;
```

[↑ Back to docs](ws_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
      failf(data, "CONNECT_ONLY is required");
      return CURLE_UNSUPPORTED_PROTOCOL;
    }
```

[↑ Back to docs](ws_c_docs.md)

### `CURLMIN`

```
    DEBUGASSERT(ctx->buflen >= ctx->bufidx);
    nwritten = CURLMIN(buflen, ctx->buflen - ctx->bufidx);
    if(!nwritten) {
```

[↑ Back to docs](ws_c_docs.md)

### `CURLPROTO_HTTP`

```
  CURLPROTO_WS,                         /* protocol */
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_CREDSPERREQUEST |             /*...
```

[↑ Back to docs](ws_c_docs.md)

### `CURLPROTO_WS`

```
  PORT_HTTP,                            /* defport */
  CURLPROTO_WS,                         /* protocol */
  CURLPROTO_HTTP,                       /...
```

[↑ Back to docs](ws_c_docs.md)

### `CURLPROTO_WSS`

```
  PORT_HTTPS,                           /* defport */
  CURLPROTO_WSS,                        /* protocol */
  CURLPROTO_HTTP,                       /...
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_BINARY`

```
  { WSBIT_OPCODE_TEXT,  CURLWS_TEXT,   "TEXT" },
  { WSBIT_OPCODE_BIN,   CURLWS_BINARY, "BIN" },
  { WSBIT_OPCODE_CLOSE, CURLWS_CLOSE,  "CLOSE" },
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_CLOSE`

```
  { WSBIT_OPCODE_BIN,   CURLWS_BINARY, "BIN" },
  { WSBIT_OPCODE_CLOSE, CURLWS_CLOSE,  "CLOSE" },
  { WSBIT_OPCODE_PING,  CURLWS_PING,   "PING" },
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_CONT`

```
static struct ws_frame_meta WS_FRAMES[] = {
  { WSBIT_OPCODE_CONT,  CURLWS_CONT,   "CONT" },
  { WSBIT_OPCODE_TEXT,  CURLWS_TEXT,   "TEXT" },
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_OFFSET`

```

  if(flags & CURLWS_OFFSET) {
    if(fragsize) {
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_PING`

```
  { WSBIT_OPCODE_CLOSE, CURLWS_CLOSE,  "CLOSE" },
  { WSBIT_OPCODE_PING,  CURLWS_PING,   "PING" },
  { WSBIT_OPCODE_PONG,  CURLWS_PONG,   "PONG" },
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_PONG`

```
  { WSBIT_OPCODE_PING,  CURLWS_PING,   "PING" },
  { WSBIT_OPCODE_PONG,  CURLWS_PONG,   "PONG" },
};
```

[↑ Back to docs](ws_c_docs.md)

### `CURLWS_TEXT`

```
  { WSBIT_OPCODE_CONT,  CURLWS_CONT,   "CONT" },
  { WSBIT_OPCODE_TEXT,  CURLWS_TEXT,   "TEXT" },
  { WSBIT_OPCODE_BIN,   CURLWS_BINARY, "BIN" },
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_CW_CONTENT_DECODE`

```
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
                               CURL_CW_CONTENT_DECODE);
  if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_c_docs.md)

### `CURL_EXTERN`

```

CURL_EXTERN CURLcode curl_ws_recv(struct Curl_easy *data, void *buffer,
                                  size_t buflen, size_t *nread,
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
      CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s payload=%"
                     CURL_FORMAT_CURL_OFF_T "/%" CURL_FORMAT_CURL_OFF_T "]",
      ...
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
  /* websockets is 1.1 only (for now) */
  data->state.httpwant = CURL_HTTP_VERSION_1_1;
  return Curl_http_setup_conn(data, conn);
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_TRC_WRITE`

```
  case 1:
    CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s]", msg,
                   ws_frame_name_of_op(dec->head[0]),
```

[↑ Back to docs](ws_c_docs.md)

### `CURL_WS_CHUNK_SIZE`

```
    {
      char *p = getenv("CURL_WS_CHUNK_SIZE");
      if(p) {
```

[↑ Back to docs](ws_c_docs.md)

### `CURLcode`

```
                                 void *userp,
                                 CURLcode *err);

```

[↑ Back to docs](ws_c_docs.md)

### `Connection`

```
    {
      /* The request MUST contain a |Connection| header field whose value
         MUST include the "Upgrade" token. */
```

[↑ Back to docs](ws_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_base64_encode`

```
    return result;
  result = Curl_base64_encode((char *)rand, sizeof(rand), &randstr, &randlen);
  if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_free`

```
  (void) data;
  Curl_bufq_free(&ctx->buf);
}
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_init2`

```
  (void)data;
  Curl_bufq_init2(&ctx->buf, WS_CHUNK_SIZE, 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(Curl_bufq_is_empty(inraw))
    return CURLE_AGAIN;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_is_full`

```

  if(Curl_bufq_is_full(out)) {
    *err = CURLE_AGAIN;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_len`

```
    infof(data, "WS: decode ending with %zd frame bytes remaining",
          Curl_bufq_len(&ctx->buf));
    return CURLE_RECV_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_peek`

```

  while(Curl_bufq_peek(inraw, &inbuf, &inlen)) {
    if(dec->head_len == 0) {
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_reset`

```
  else {
    Curl_bufq_reset(&ws->recvbuf);
    ws_dec_reset(&ws->dec);
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_skip`

```
      dec->head[0] = *inbuf;
      Curl_bufq_skip(inraw, 1);

```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_slurp`

```
    if(Curl_bufq_is_empty(&ws->recvbuf)) {
      ssize_t n = Curl_bufq_slurp(&ws->recvbuf, nw_in_recv, data, &result);
      if(n < 0) {
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_space`

```
   * It is not clear how the application is supposed to react. */
  space = Curl_bufq_space(&ws->sendbuf);
  DEBUGF(infof(data, "curl_ws_send(len=%zu)...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_bufq_write`

```
    ssize_t nwritten;
    nwritten = Curl_bufq_write(&ctx->buf, (const unsigned char *)buf,
                               nbytes, &result);
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_checkheaders`

```
  for(i = 0; !result && (i < sizeof(heads)/sizeof(heads[0])); i++) {
    if(!Curl_checkheaders(data, STRCONST(heads[i].name))) {
#ifdef USE_HYPER
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_client_write`

```
    if(nread) {
      result = Curl_client_write(data, CLIENTWRITE_BODY, (char *)mem, nread);
    }
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_connect_only_attach`

```
  if(!data->conn && data->set.connect_only) {
    result = Curl_connect_only_attach(data);
    if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwriter`

```
struct ws_cw_ctx {
  struct Curl_cwriter super;
  struct bufq buf;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwriter_add`

```

  result = Curl_cwriter_add(data, ws_dec_writer);
  if(result) {
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwriter_create`

```
  /* Install our client writer that decodes WS frames payload */
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
                 ...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwriter_free`

```
  if(result) {
    Curl_cwriter_free(data, ws_dec_writer);
    return result;
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwriter_write`

```

    *err = Curl_cwriter_write(data, ctx->next_writer, ctx->cw_type,
                              (const char *)buf, buflen);
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_cwtype`

```
/* WebSocket payload decoding client writer. */
static const struct Curl_cwtype ws_cw_decode = {
  "ws-decode",
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_dyn_addf`

```
      (void)data;
      result = Curl_dyn_addf(req, "%s %s\r\n", heads[i].name,
                             heads[i].val);
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_easy`

```

static void ws_dec_info(struct ws_decoder *dec, struct Curl_easy *data,
                        const char *msg)
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_getconnectinfo`

```

    Curl_getconnectinfo(data, &conn);
    if(!conn) {
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_handler`

```

const struct Curl_handler Curl_handler_ws = {
  "WS",                                 /* scheme */
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_handler_ws`

```

const struct Curl_handler Curl_handler_ws = {
  "WS",                                 /* scheme */
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_handler_wss`

```
#ifdef USE_SSL
const struct Curl_handler Curl_handler_wss = {
  "WSS",                                /* scheme */
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http`

```
  data->state.httpwant = CURL_HTTP_VERSION_1_1;
  return Curl_http_setup_conn(data, conn);
}
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_connect`

```
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_done`

```
  Curl_http,                            /* do_it */
  Curl_http_done,                       /* done */
  ZERO_NULL,                            /* do_m...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_getsock_do`

```
  ZERO_NULL,                            /* proto_getsock */
  Curl_http_getsock_do,                 /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_setup_conn`

```
  data->state.httpwant = CURL_HTTP_VERSION_1_1;
  return Curl_http_setup_conn(data, conn);
}
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_write_resp`

```
  ws_disconnect,                        /* disconnect */
  Curl_http_write_resp,                 /* write_resp */
  Curl_http_write_resp_hd,          ...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_http_write_resp_hd`

```
  Curl_http_write_resp,                 /* write_resp */
  Curl_http_write_resp_hd,              /* write_resp_hd */
  ZERO_NULL,                     ...
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_hyper_header`

```
                heads[i].val);
      result = Curl_hyper_header(data, req, field);
#else
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_is_in_callback`

```
       the write callback */
    if(Curl_is_in_callback(data)) {
      result = Curl_xfer_send(data, buffer, buflen, &nwritten);
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_rand`

```
  /* 16 bytes random */
  result = Curl_rand(data, (unsigned char *)rand, sizeof(rand));
  if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_safefree`

```
    Curl_bufq_free(&conn->proto.ws->sendbuf);
    Curl_safefree(conn->proto.ws);
  }
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_senddata`

```
      if(data->set.connect_only)
        result = Curl_senddata(data, out, outlen, &n);
      else {
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_ws_accept`

```
 */
CURLcode Curl_ws_accept(struct Curl_easy *data,
                        const char *mem, size_t nread)
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_ws_request`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req)
{
```

[↑ Back to docs](ws_c_docs.md)

### `Curl_xfer_send`

```
      else {
        result = Curl_xfer_send(data, out, outlen, &n);
        if(!result && !n && outlen)
```

[↑ Back to docs](ws_c_docs.md)

### `callback`

```
    /* raw mode sends exactly what was requested, and this is from within
       the write callback */
    if(Curl_is_in_callback(data)) {
```

[↑ Back to docs](ws_c_docs.md)

### `called`

```
{
  /* we only return something for websocket, called from within the callback
     when not using raw mode */
```

[↑ Back to docs](ws_c_docs.md)

### `caller`

```
    else if(ctx.written) {
      /* The decoded frame is passed back to our caller.
       * There are frames like PING were we auto-respond to and
```

[↑ Back to docs](ws_c_docs.md)

### `calloc`

```
    size_t chunk_size = WS_CHUNK_SIZE;
    ws = calloc(1, sizeof(*ws));
    if(!ws)
```

[↑ Back to docs](ws_c_docs.md)

### `cannot`

```
      DEBUGF(infof(data, "ws_send: "
                   "fragsize and flags cannot be non-zero in raw mode"));
      return CURLE_BAD_FUNCTION_ARGUMEN...
```

[↑ Back to docs](ws_c_docs.md)

### `case`

```
  switch(dec->head_len) {
  case 0:
    break;
```

[↑ Back to docs](ws_c_docs.md)

### `char`

```
struct ws_frame_meta {
  char proto_opcode;
  int flags;
```

[↑ Back to docs](ws_c_docs.md)

### `chunk`

```
  if(!ws) {
    size_t chunk_size = WS_CHUNK_SIZE;
    ws = calloc(1, sizeof(*ws));
```

[↑ Back to docs](ws_c_docs.md)

### `chunk_size`

```
  if(!ws) {
    size_t chunk_size = WS_CHUNK_SIZE;
    ws = calloc(1, sizeof(*ws));
```

[↑ Back to docs](ws_c_docs.md)

### `clear`

```
  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
  space = Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `client`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `close`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `closed`

```
      else if(n == 0) {
        /* connection closed */
        infof(data, "connection expectedly closed?");
```

[↑ Back to docs](ws_c_docs.md)

### `code`

```
struct ws_frame_meta {
  char proto_opcode;
  int flags;
```

[↑ Back to docs](ws_c_docs.md)

### `come`

```
  hlen += 4;
  /* reset for payload to come */
  enc->xori = 0;
```

[↑ Back to docs](ws_c_docs.md)

### `complete`

```
    }
    /* got the complete frame head */
    DEBUGASSERT(dec->head_len == dec->head_total);
```

[↑ Back to docs](ws_c_docs.md)

### `concatenated`

```
     The sent value is the base64 encoded version of a SHA-1 hash done on the
     |Sec-WebSocket-Key| header field concatenated with
     the string ...
```

[↑ Back to docs](ws_c_docs.md)

### `conn`

```
#include "curl_base64.h"
#include "connect.h"
#include "sendf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `connect`

```
#include "curl_base64.h"
#include "connect.h"
#include "sendf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](ws_c_docs.md)

### `connect_only`

```

  if(data->set.connect_only) {
    ssize_t nwritten;
```

[↑ Back to docs](ws_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = data->conn;
  struct websocket *ws;
```

[↑ Back to docs](ws_c_docs.md)

### `connecting`

```
  Curl_http_connect,                    /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](ws_c_docs.md)

### `connection`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `connection_check`

```
  Curl_http_write_resp_hd,              /* write_resp_hd */
  ZERO_NULL,                            /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](ws_c_docs.md)

### `consisting`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `const`

```
  int flags;
  const char *name;
};
```

[↑ Back to docs](ws_c_docs.md)

### `contain`

```
    {
      /* The request MUST contain an |Upgrade| header field whose value
         MUST include the "websocket" keyword. */
```

[↑ Back to docs](ws_c_docs.md)

### `content`

```
    infof(data, "WS: auto-respond to PING with a PONG");
    /* send back the exact same content as a PONG */
    *err = curl_ws_send(data, buf, bufle...
```

[↑ Back to docs](ws_c_docs.md)

### `contfragment`

```
  enc->xori = 0;
  enc->contfragment = FALSE;
}
```

[↑ Back to docs](ws_c_docs.md)

### `continue`

```
      /* ws_dec_info(dec, data, "seeing opcode"); */
      continue;
    }
```

[↑ Back to docs](ws_c_docs.md)

### `continued`

```
     +-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
     |     Extended payload length continued, if payload len == 127  |
     + -...
```

[↑ Back to docs](ws_c_docs.md)

### `continuing`

```
    if(!enc->contfragment)
      /* not marked as continuing, this is the final fragment */
      firstbyte |= WSBIT_FIN | opcode;
```

[↑ Back to docs](ws_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `covered`

```
  default:
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `ctx`

```
                                    ws_write_payload *write_payload,
                                    void *write_ctx)
{
```

[↑ Back to docs](ws_c_docs.md)

### `cur_len`

```
                        curl_off_t payload_len,
                        size_t cur_len)
{
```

[↑ Back to docs](ws_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `curl_base64`

```
#include "rand.h"
#include "curl_base64.h"
#include "connect.h"
```

[↑ Back to docs](ws_c_docs.md)

### `curl_easy_recv`

```

  *err = curl_easy_recv(data, buf, buflen, &nread);
  if(*err)
```

[↑ Back to docs](ws_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ws_c_docs.md)

### `curl_off_t`

```
                                 int frame_age, int frame_flags,
                                 curl_off_t payload_offset,
                         ...
```

[↑ Back to docs](ws_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](ws_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](ws_c_docs.md)

### `curl_ws_frame`

```
                                  size_t buflen, size_t *nread,
                                  const struct curl_ws_frame **metap)
{
```

[↑ Back to docs](ws_c_docs.md)

### `curl_ws_meta`

```

CURL_EXTERN const struct curl_ws_frame *curl_ws_meta(struct Curl_easy *data)
{
```

[↑ Back to docs](ws_c_docs.md)

### `curl_ws_recv`

```
    /* In CONNECT_ONLY setup, the payloads from `mem` need to be received
     * when using `curl_ws_recv` later on after this transfer is already
   ...
```

[↑ Back to docs](ws_c_docs.md)

### `curl_ws_send`

```
    /* send back the exact same content as a PONG */
    *err = curl_ws_send(data, buf, buflen, &bytes, 0, CURLWS_PONG);
    if(*err)
```

[↑ Back to docs](ws_c_docs.md)

### `current`

```
          }
          /* TODO: the current design does not allow for buffered writes.
           * We need to flush the buffer now. There is no ws_flu...
```

[↑ Back to docs](ws_c_docs.md)

### `cw_type`

```
  struct Curl_cwriter *next_writer;
  int cw_type;
};
```

[↑ Back to docs](ws_c_docs.md)


## D

### `DEBUGASSERT`

```
    /* got the complete frame head */
    DEBUGASSERT(dec->head_len == dec->head_total);
    switch(dec->head_total) {
```

[↑ Back to docs](ws_c_docs.md)

### `DEBUGBUILD`

```
    data->conn->proto.ws = ws;
#ifdef DEBUGBUILD
    {
```

[↑ Back to docs](ws_c_docs.md)

### `DEBUGF`

```
#endif
    DEBUGF(infof(data, "WS, using chunk size %zu", chunk_size));
    Curl_bufq_init2(&ws->recvbuf, chunk_size, WS_CHUNK_COUNT,
```

[↑ Back to docs](ws_c_docs.md)

### `DONE`

```
     * when using `curl_ws_recv` later on after this transfer is already
     * marked as DONE. */
    nwritten = Curl_bufq_write(&ws->recvbuf, (const...
```

[↑ Back to docs](ws_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `Data`

```
     +-------------------------------+-------------------------------+
     | Masking-key (continued)       |          Payload Data         |
     +--...
```

[↑ Back to docs](ws_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `data`

```

#include "urldata.h"
#include "bufq.h"
```

[↑ Back to docs](ws_c_docs.md)

### `dead_connection`

```
                              struct connectdata *conn,
                              bool dead_connection)
{
```

[↑ Back to docs](ws_c_docs.md)

### `dec`

```

static void ws_dec_info(struct ws_decoder *dec, struct Curl_easy *data,
                        const char *msg)
```

[↑ Back to docs](ws_c_docs.md)

### `decode`

```

static void ws_dec_info(struct ws_decoder *dec, struct Curl_easy *data,
                        const char *msg)
```

[↑ Back to docs](ws_c_docs.md)

### `decoded`

```
  case 1:
    CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s]", msg,
                   ws_frame_name_of_op(dec->head[0]),
```

[↑ Back to docs](ws_c_docs.md)

### `decodes`

```

  /* Install our client writer that decodes WS frames payload */
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
```

[↑ Back to docs](ws_c_docs.md)

### `decoding`

```
      if(dec->head_len < dec->head_total) {
        /* ws_dec_info(dec, data, "decoding head"); */
        continue;
```

[↑ Back to docs](ws_c_docs.md)

### `default`

```
    break;
  default:
    if(dec->head_len < dec->head_total) {
```

[↑ Back to docs](ws_c_docs.md)

### `define`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_c_docs.md)

### `defined`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_HTTP,                            /* defport */
  CURLPROTO_WS,                 ...
```

[↑ Back to docs](ws_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)

### `design`

```
          }
          /* TODO: the current design does not allow for buffered writes.
           * We need to flush the buffer now. There is no ws_flu...
```

[↑ Back to docs](ws_c_docs.md)

### `detects`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `dimensioning`

```

/* buffer dimensioning */
#define WS_CHUNK_SIZE 65535
```

[↑ Back to docs](ws_c_docs.md)

### `disconnect`

```

static CURLcode ws_disconnect(struct Curl_easy *data,
                              struct connectdata *conn,
```

[↑ Back to docs](ws_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `do_it`

```
  ws_setup_conn,                        /* setup_connection */
  Curl_http,                            /* do_it */
  Curl_http_done,                  ...
```

[↑ Back to docs](ws_c_docs.md)

### `do_more`

```
  Curl_http_done,                       /* done */
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* co...
```

[↑ Back to docs](ws_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `does`

```
          }
          /* TODO: the current design does not allow for buffered writes.
           * We need to flush the buffer now. There is no ws_flu...
```

[↑ Back to docs](ws_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](ws_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  Curl_http_getsock_do,                 /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](ws_c_docs.md)

### `domore_getsock`

```
  Curl_http_getsock_do,                 /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](ws_c_docs.md)

### `done`

```
    }
    /* head parsing done */
    dec->state = WS_DEC_PAYLOAD;
```

[↑ Back to docs](ws_c_docs.md)

### `dynbuf`

```
#include "bufq.h"
#include "dynbuf.h"
#include "rand.h"
```

[↑ Back to docs](ws_c_docs.md)


## E

### `E914`

```
     |Sec-WebSocket-Key| header field concatenated with
     the string "258EAFA5-E914-47DA-95CA-C5AB0DC85B11".
  */
```

[↑ Back to docs](ws_c_docs.md)

### `EAGAIN`

```
          if(!complete) {
            infof(data, "WS: flush EAGAIN, %zu bytes remain in buffer",
                  Curl_bufq_len(&ws->sendbuf));
```

[↑ Back to docs](ws_c_docs.md)

### `ENC`

```
{
  infof(data, "WS-ENC: %s [%s%s%s payload=%" CURL_FORMAT_CURL_OFF_T
              "/%" CURL_FORMAT_CURL_OFF_T "]",
```

[↑ Back to docs](ws_c_docs.md)

### `Extended`

```
     +-+-+-+-+-------+-+-------------+-------------------------------+
     |F|R|R|R| opcode|M| Payload len |    Extended payload length    |
     |I|...
```

[↑ Back to docs](ws_c_docs.md)

### `Extensions`

```

  /* If the response includes a |Sec-WebSocket-Extensions| header field and
     this header field indicates the use of an extension that was not pre...
```

[↑ Back to docs](ws_c_docs.md)

### `each`

```
         base64-encoded (see Section 4 of [RFC4648]). The nonce MUST be
         selected randomly for each connection. */
      "Sec-WebSocket-Key:",...
```

[↑ Back to docs](ws_c_docs.md)

### `easyif`

```
#include "ws.h"
#include "easyif.h"
#include "transfer.h"
```

[↑ Back to docs](ws_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `else`

```
    }
    else {
      CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s payload=%"
```

[↑ Back to docs](ws_c_docs.md)

### `empty`

```

  if(Curl_bufq_is_empty(inraw))
    return CURLE_AGAIN;
```

[↑ Back to docs](ws_c_docs.md)

### `enc`

```

static void ws_enc_info(struct ws_encoder *enc, struct Curl_easy *data,
                        const char *msg)
```

[↑ Back to docs](ws_c_docs.md)

### `encoded`

```
         consisting of a randomly selected 16-byte value that has been
         base64-encoded (see Section 4 of [RFC4648]). The nonce MUST be
       ...
```

[↑ Back to docs](ws_c_docs.md)

### `encoding`

```

  /* Not RAW mode, buf we do the frame encoding */
  result = ws_flush(data, ws, FALSE);
```

[↑ Back to docs](ws_c_docs.md)

### `endif`

```
                             heads[i].val);
#endif
    }
```

[↑ Back to docs](ws_c_docs.md)

### `ending`

```
  if((type & CLIENTWRITE_EOS) && !Curl_bufq_is_empty(&ctx->buf)) {
    infof(data, "WS: decode ending with %zd frame bytes remaining",
          Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `enums`

```
  default:
    /* we covered all enums above, but some code analyzers are whimps */
    result = CURLE_FAILED_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `err`

```
                                 void *userp,
                                 CURLcode *err);

```

[↑ Back to docs](ws_c_docs.md)

### `error`

```
      if(result != CURLE_AGAIN) {
        infof(data, "WS: decode error %d", (int)result);
        break;  /* real error */
```

[↑ Back to docs](ws_c_docs.md)

### `exact`

```
    infof(data, "WS: auto-respond to PING with a PONG");
    /* send back the exact same content as a PONG */
    *err = curl_ws_send(data, buf, bufle...
```

[↑ Back to docs](ws_c_docs.md)

### `exactly`

```
      return CURLE_OK;
    /* raw mode sends exactly what was requested, and this is from within
       the write callback */
```

[↑ Back to docs](ws_c_docs.md)

### `expectedly`

```
        /* connection closed */
        infof(data, "connection expectedly closed?");
        return CURLE_GOT_NOTHING;
```

[↑ Back to docs](ws_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `extension`

```
  /* If the response includes a |Sec-WebSocket-Extensions| header field and
     this header field indicates the use of an extension that was not pres...
```

[↑ Back to docs](ws_c_docs.md)


## F

### `FALLTHROUGH`

```
    dec->state = WS_DEC_HEAD;
    FALLTHROUGH();
  case WS_DEC_HEAD:
```

[↑ Back to docs](ws_c_docs.md)

### `FALSE`

```
  enc->xori = 0;
  enc->contfragment = FALSE;
}
```

[↑ Back to docs](ws_c_docs.md)

### `FIN`

```

#define WSBIT_FIN 0x80
#define WSBIT_OPCODE_CONT  0
```

[↑ Back to docs](ws_c_docs.md)

### `FINAL`

```
                   ws_frame_name_of_op(dec->head[0]),
                   (dec->head[0] & WSBIT_FIN)? "" : " NON-FINAL");
    break;
```

[↑ Back to docs](ws_c_docs.md)

### `Fail`

```
     in the client's handshake (the server has indicated an extension not
     requested by the client), the client MUST Fail the WebSocket Connection...
```

[↑ Back to docs](ws_c_docs.md)

### `For`

```
       * There are frames like PING were we auto-respond to and
       * that we do not return. For these `ctx.written` is not set. */
      done = TR...
```

[↑ Back to docs](ws_c_docs.md)

### `failf`

```
      if(!dec->frame_flags) {
        failf(data, "WS: unknown opcode: %x", dec->head[0]);
        ws_dec_reset(dec);
```

[↑ Back to docs](ws_c_docs.md)

### `family`

```
  CURLPROTO_WS,                         /* protocol */
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_CREDSPERREQUEST |             /*...
```

[↑ Back to docs](ws_c_docs.md)

### `field`

```

struct wsfield {
  const char *name;
```

[↑ Back to docs](ws_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `filled`

```
  struct websocket *ws;
  bool done = FALSE; /* not filled passed buffer yet */
  struct ws_collect ctx;
```

[↑ Back to docs](ws_c_docs.md)

### `final`

```
    if(!enc->contfragment)
      /* not marked as continuing, this is the final fragment */
      firstbyte |= WSBIT_FIN | opcode;
```

[↑ Back to docs](ws_c_docs.md)

### `finished`

```
  if(enc->payload_remain > 0) {
    /* trying to write a new frame before the previous one is finished */
    failf(data, "WS: starting new frame with...
```

[↑ Back to docs](ws_c_docs.md)

### `first`

```
              "/%" CURL_FORMAT_CURL_OFF_T "]",
        msg, ws_frame_name_of_op(enc->firstbyte),
        (enc->firstbyte & WSBIT_OPCODE_MASK) == WSBIT...
```

[↑ Back to docs](ws_c_docs.md)

### `firstbyte`

```
              "/%" CURL_FORMAT_CURL_OFF_T "]",
        msg, ws_frame_name_of_op(enc->firstbyte),
        (enc->firstbyte & WSBIT_OPCODE_MASK) == WSBIT...
```

[↑ Back to docs](ws_c_docs.md)

### `flags`

```
  char proto_opcode;
  int flags;
  const char *name;
```

[↑ Back to docs](ws_c_docs.md)

### `flush`

```

static CURLcode ws_flush(struct Curl_easy *data, struct websocket *ws,
                         bool complete)
```

[↑ Back to docs](ws_c_docs.md)

### `flushed`

```
      else {
        infof(data, "WS: flushed %zu bytes", n);
        Curl_bufq_skip(&ws->sendbuf, n);
```

[↑ Back to docs](ws_c_docs.md)

### `for`

```
  size_t i;
  for(i = 0; i < sizeof(WS_FRAMES)/sizeof(WS_FRAMES[0]); ++i) {
    if(WS_FRAMES[i].proto_opcode == opcode)
```

[↑ Back to docs](ws_c_docs.md)

### `forward`

```
  else if(buflen || !remain) {
    /* forward the decoded frame to the next client writer. */
    update_meta(ws, frame_age, frame_flags, payload_offs...
```

[↑ Back to docs](ws_c_docs.md)

### `found`

```
    if(!conn) {
      failf(data, "connection not found");
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](ws_c_docs.md)

### `fragment`

```
  enc->xori = 0;
  enc->contfragment = FALSE;
}
```

[↑ Back to docs](ws_c_docs.md)

### `fragsize`

```
                                  size_t buflen, size_t *sent,
                                  curl_off_t fragsize,
                                ...
```

[↑ Back to docs](ws_c_docs.md)

### `frame`

```

struct ws_frame_meta {
  char proto_opcode;
```

[↑ Back to docs](ws_c_docs.md)

### `frame_age`

```
typedef ssize_t ws_write_payload(const unsigned char *buf, size_t buflen,
                                 int frame_age, int frame_flags,
           ...
```

[↑ Back to docs](ws_c_docs.md)

### `frame_flags`

```

static unsigned char ws_frame_flags2op(int flags)
{
```

[↑ Back to docs](ws_c_docs.md)

### `frames`

```

  /* Install our client writer that decodes WS frames payload */
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
```

[↑ Back to docs](ws_c_docs.md)

### `free`

```
  (void) data;
  Curl_bufq_free(&ctx->buf);
}
```

[↑ Back to docs](ws_c_docs.md)

### `from`

```
    /* trying to write a new frame before the previous one is finished */
    failf(data, "WS: starting new frame with %zd bytes from last one"
      ...
```

[↑ Back to docs](ws_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ws_c_docs.md)


## G

### `GOOD_EASY_HANDLE`

```
     when not using raw mode */
  if(GOOD_EASY_HANDLE(data) && Curl_is_in_callback(data) && data->conn &&
     data->conn->proto.ws && !data->set.ws_r...
```

[↑ Back to docs](ws_c_docs.md)

### `getenv`

```
    {
      char *p = getenv("CURL_WS_CHUNK_SIZE");
      if(p) {
```

[↑ Back to docs](ws_c_docs.md)

### `got`

```
    }
    /* got the complete frame head */
    DEBUGASSERT(dec->head_len == dec->head_total);
```

[↑ Back to docs](ws_c_docs.md)


## H

### `How`

```
      }
      /* How long is the frame head? */
      if(dec->head[1] == 126) {
```

[↑ Back to docs](ws_c_docs.md)

### `hack`

```
  if(!conn) {
    /* Unhappy hack with lifetimes of transfers and connection */
    if(!data->set.connect_only) {
```

[↑ Back to docs](ws_c_docs.md)

### `handshake`

```
     this header field indicates the use of an extension that was not present
     in the client's handshake (the server has indicated an extension no...
```

[↑ Back to docs](ws_c_docs.md)

### `happen`

```
    default:
      /* this should never happen */
      DEBUGASSERT(0);
```

[↑ Back to docs](ws_c_docs.md)

### `has`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `hash`

```

     The sent value is the base64 encoded version of a SHA-1 hash done on the
     |Sec-WebSocket-Key| header field concatenated with
```

[↑ Back to docs](ws_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `head`

```
{
  switch(dec->head_len) {
  case 0:
```

[↑ Back to docs](ws_c_docs.md)

### `head_len`

```
{
  switch(dec->head_len) {
  case 0:
```

[↑ Back to docs](ws_c_docs.md)

### `head_total`

```
  default:
    if(dec->head_len < dec->head_total) {
      CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s](%d/%d)", msg,
```

[↑ Back to docs](ws_c_docs.md)

### `header`

```
      DEBUGASSERT(0);
      failf(data, "WS: unexpected frame header length");
      return CURLE_RECV_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `heads`

```
  struct SingleRequest *k = &data->req;
  struct wsfield heads[]= {
    {
```

[↑ Back to docs](ws_c_docs.md)

### `hlen`

```
  unsigned char head[14];
  size_t hlen;
  ssize_t n;
```

[↑ Back to docs](ws_c_docs.md)

### `how`

```
  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
  space = Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `httpwant`

```
  /* websockets is 1.1 only (for now) */
  data->state.httpwant = CURL_HTTP_VERSION_1_1;
  return Curl_http_setup_conn(data, conn);
```

[↑ Back to docs](ws_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_c_docs.md)

### `Install`

```

  /* Install our client writer that decodes WS frames payload */
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
```

[↑ Back to docs](ws_c_docs.md)

### `ifdef`

```
    if(!Curl_checkheaders(data, STRCONST(heads[i].name))) {
#ifdef USE_HYPER
      char field[128];
```

[↑ Back to docs](ws_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `inbuf`

```
{
  const unsigned char *inbuf;
  size_t inlen;
```

[↑ Back to docs](ws_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](ws_c_docs.md)

### `includes`

```

  /* If the response includes a |Sec-WebSocket-Extensions| header field and
     this header field indicates the use of an extension that was not pre...
```

[↑ Back to docs](ws_c_docs.md)

### `incomplete`

```
      }
      /* incomplete ws frame head */
      DEBUGASSERT(Curl_bufq_is_empty(inraw));
```

[↑ Back to docs](ws_c_docs.md)

### `indicated`

```
     this header field indicates the use of an extension that was not present
     in the client's handshake (the server has indicated an extension no...
```

[↑ Back to docs](ws_c_docs.md)

### `indicates`

```
  /* If the response includes a |Sec-WebSocket-Extensions| header field and
     this header field indicates the use of an extension that was not pres...
```

[↑ Back to docs](ws_c_docs.md)

### `infof`

```
      if(result != CURLE_AGAIN) {
        infof(data, "WS: decode error %d", (int)result);
        break;  /* real error */
```

[↑ Back to docs](ws_c_docs.md)

### `information`

```

  /* update frame information to be passed back */
  update_meta(ws, ctx.frame_age, ctx.frame_flags, ctx.payload_offset,
```

[↑ Back to docs](ws_c_docs.md)

### `inlen`

```
  const unsigned char *inbuf;
  size_t inlen;

```

[↑ Back to docs](ws_c_docs.md)

### `input`

```
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked input frame");
        ws_dec_reset(dec);
```

[↑ Back to docs](ws_c_docs.md)

### `inraw`

```
                                 struct Curl_easy *data,
                                 struct bufq *inraw)
{
```

[↑ Back to docs](ws_c_docs.md)

### `instead`

```
      if((curl_off_t)buflen > ws->enc.payload_remain) {
        infof(data, "WS: unaligned frame size (sending %zu instead of %"
                    C...
```

[↑ Back to docs](ws_c_docs.md)

### `insufficient`

```
    if(result == CURLE_AGAIN) {
      /* insufficient amount of data, keep it for later.
       * we pretend to have written all since we have a copy ...
```

[↑ Back to docs](ws_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](ws_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `Key`

```
      /* The request MUST include a header field with the name
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         c...
```

[↑ Back to docs](ws_c_docs.md)

### `keep`

```
    if(result == CURLE_AGAIN) {
      /* insufficient amount of data, keep it for later.
       * we pretend to have written all since we have a copy ...
```

[↑ Back to docs](ws_c_docs.md)

### `key`

```
     + - - - - - - - - - - - - - - - +-------------------------------+
     |                               |Masking-key, if MASK set to 1  |
     +--...
```

[↑ Back to docs](ws_c_docs.md)

### `keyval`

```
  size_t randlen;
  char keyval[40];
  struct SingleRequest *k = &data->req;
```

[↑ Back to docs](ws_c_docs.md)

### `keyword`

```
      /* The request MUST contain an |Upgrade| header field whose value
         MUST include the "websocket" keyword. */
      "Upgrade:", "websocket...
```

[↑ Back to docs](ws_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `later`

```
    if(result == CURLE_AGAIN) {
      /* insufficient amount of data, keep it for later.
       * we pretend to have written all since we have a copy ...
```

[↑ Back to docs](ws_c_docs.md)

### `left`

```
  ws->frame.len = cur_len;
  ws->frame.bytesleft = (payload_len - payload_offset - cur_len);
}
```

[↑ Back to docs](ws_c_docs.md)

### `len`

```
{
  switch(dec->head_len) {
  case 0:
```

[↑ Back to docs](ws_c_docs.md)

### `length`

```
      if(dec->head[2] > 127) {
        failf(data, "WS: frame length longer than 64 signed not supported");
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)

### `lifetimes`

```
  if(!conn) {
    /* Unhappy hack with lifetimes of transfers and connection */
    if(!data->set.connect_only) {
```

[↑ Back to docs](ws_c_docs.md)

### `like`

```
      /* The decoded frame is passed back to our caller.
       * There are frames like PING were we auto-respond to and
       * that we do not retur...
```

[↑ Back to docs](ws_c_docs.md)

### `long`

```
      }
      /* How long is the frame head? */
      if(dec->head[1] == 126) {
```

[↑ Back to docs](ws_c_docs.md)

### `longer`

```
      if(dec->head[2] > 127) {
        failf(data, "WS: frame length longer than 64 signed not supported");
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](ws_c_docs.md)


## M

### `MASK`

```
#define WSBIT_OPCODE_PONG  (0xa)
#define WSBIT_OPCODE_MASK  (0xf)

```

[↑ Back to docs](ws_c_docs.md)

### `MUST`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `Masking`

```
     + - - - - - - - - - - - - - - - +-------------------------------+
     |                               |Masking-key, if MASK set to 1  |
     +--...
```

[↑ Back to docs](ws_c_docs.md)

### `marked`

```
    if(!enc->contfragment)
      /* not marked as continuing, this is the final fragment */
      firstbyte |= WSBIT_FIN | opcode;
```

[↑ Back to docs](ws_c_docs.md)

### `mask`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `masked`

```
      if(dec->head[1] & WSBIT_MASK) {
        /* A client MUST close a connection if it detects a masked frame. */
        failf(data, "WS: masked inp...
```

[↑ Back to docs](ws_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `mem`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ws_c_docs.md)

### `memcpy`

```
  /* add 4 bytes mask */
  memcpy(&head[hlen], &enc->mask, 4);
  hlen += 4;
```

[↑ Back to docs](ws_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](ws_c_docs.md)

### `memset`

```

  memset(&ctx, 0, sizeof(ctx));
  ctx.data = data;
```

[↑ Back to docs](ws_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `metap`

```
                                  size_t buflen, size_t *nread,
                                  const struct curl_ws_frame **metap)
{
```

[↑ Back to docs](ws_c_docs.md)

### `mode`

```

  if(!(type & CLIENTWRITE_BODY) || data->set.ws_raw_mode)
    return Curl_cwriter_write(data, writer->next, type, buf, nbytes);
```

[↑ Back to docs](ws_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `more`

```
      }
      *err = CURLE_AGAIN;  /* no more space */
      return -1;
```

[↑ Back to docs](ws_c_docs.md)

### `most`

```

  /* not the most performant way to do this */
  len = buflen;
```

[↑ Back to docs](ws_c_docs.md)

### `msg`

```
static void ws_dec_info(struct ws_decoder *dec, struct Curl_easy *data,
                        const char *msg)
{
```

[↑ Back to docs](ws_c_docs.md)

### `msnprintf`

```
      char field[128];
      msnprintf(field, sizeof(field), "%s %s", heads[i].name,
                heads[i].val);
```

[↑ Back to docs](ws_c_docs.md)

### `multiif`

```
#include "sendf.h"
#include "multiif.h"
#include "ws.h"
```

[↑ Back to docs](ws_c_docs.md)


## N

### `NON`

```
                   ws_frame_name_of_op(dec->head[0]),
                   (dec->head[0] & WSBIT_FIN)? "" : " NON-FINAL");
    break;
```

[↑ Back to docs](ws_c_docs.md)

### `NULL`

```
  "ws-decode",
  NULL,
  ws_cw_init,
```

[↑ Back to docs](ws_c_docs.md)

### `Not`

```
  if(!data->conn->proto.ws) {
    failf(data, "Not a websocket transfer");
    return CURLE_SEND_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `name`

```
  int flags;
  const char *name;
};
```

[↑ Back to docs](ws_c_docs.md)

### `nbytes`

```
                            struct Curl_cwriter *writer, int type,
                            const char *buf, size_t nbytes)
{
```

[↑ Back to docs](ws_c_docs.md)

### `need`

```
      const unsigned char tmp = '\0';
      /* special case of a 0 length frame, need to write once */
      nwritten = write_payload(&tmp, 0, dec->fr...
```

[↑ Back to docs](ws_c_docs.md)

### `negative`

```
  if(payload_len < 0) {
    failf(data, "WS: starting new frame with negative payload length %"
                CURL_FORMAT_CURL_OFF_T, payload_len);
```

[↑ Back to docs](ws_c_docs.md)

### `network`

```
      }
      DEBUGF(infof(data, "curl_ws_recv, added %zu bytes from network",
                   Curl_bufq_len(&ws->recvbuf)));
```

[↑ Back to docs](ws_c_docs.md)

### `never`

```
    default:
      /* this should never happen */
      DEBUGASSERT(0);
```

[↑ Back to docs](ws_c_docs.md)

### `new`

```
  if(payload_len < 0) {
    failf(data, "WS: starting new frame with negative payload length %"
                CURL_FORMAT_CURL_OFF_T, payload_len);
```

[↑ Back to docs](ws_c_docs.md)

### `next`

```
  struct websocket *ws;
  struct Curl_cwriter *next_writer;
  int cw_type;
```

[↑ Back to docs](ws_c_docs.md)

### `next_writer`

```
  struct websocket *ws;
  struct Curl_cwriter *next_writer;
  int cw_type;
```

[↑ Back to docs](ws_c_docs.md)

### `non`

```
#include "transfer.h"
#include "nonblock.h"

```

[↑ Back to docs](ws_c_docs.md)

### `nonblock`

```
#include "transfer.h"
#include "nonblock.h"

```

[↑ Back to docs](ws_c_docs.md)

### `nonce`

```
      /* The request MUST include a header field with the name
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         c...
```

[↑ Back to docs](ws_c_docs.md)

### `not`

```
      if(dec->head[2] > 127) {
        failf(data, "WS: frame length longer than 64 signed not supported");
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `nothing`

```
        ws_dec_info(&ws->dec, data, "need more input");
        continue;  /* nothing written, try more input */
      }
```

[↑ Back to docs](ws_c_docs.md)

### `now`

```
      if(!dec->frame_flags) {
        failf(data, "WS: unknown opcode: %x", dec->head[0]);
        ws_dec_reset(dec);
```

[↑ Back to docs](ws_c_docs.md)

### `nread`

```
/*
 * 'nread' is number of bytes of websocket data already in the buffer at
 * 'mem'.
```

[↑ Back to docs](ws_c_docs.md)

### `number`

```
/*
 * 'nread' is number of bytes of websocket data already in the buffer at
 * 'mem'.
```

[↑ Back to docs](ws_c_docs.md)

### `nw_in_recv`

```

static ssize_t nw_in_recv(void *reader_ctx,
                          unsigned char *buf, size_t buflen,
```

[↑ Back to docs](ws_c_docs.md)

### `nwritten`

```
  size_t inlen;
  ssize_t nwritten;
  CURLcode result;
```

[↑ Back to docs](ws_c_docs.md)


## O

### `offset`

```
                     (dec->head[0] & WSBIT_FIN)? "" : " NON-FINAL",
                     dec->payload_offset, dec->payload_len);
    }
```

[↑ Back to docs](ws_c_docs.md)

### `once`

```
      const unsigned char tmp = '\0';
      /* special case of a 0 length frame, need to write once */
      nwritten = write_payload(&tmp, 0, dec->fr...
```

[↑ Back to docs](ws_c_docs.md)

### `one`

```
    }
    /* head parsing done */
    dec->state = WS_DEC_PAYLOAD;
```

[↑ Back to docs](ws_c_docs.md)

### `only`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `opcode`

```
struct ws_frame_meta {
  char proto_opcode;
  int flags;
```

[↑ Back to docs](ws_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](ws_c_docs.md)

### `our`

```

  /* Install our client writer that decodes WS frames payload */
  result = Curl_cwriter_create(&ws_dec_writer, data, &ws_cw_decode,
```

[↑ Back to docs](ws_c_docs.md)

### `out`

```
                                 curl_off_t payload_len,
                                 struct bufq *out,
                                 CURLcode ...
```

[↑ Back to docs](ws_c_docs.md)

### `outlen`

```
    const unsigned char *out;
    size_t outlen, n;

```

[↑ Back to docs](ws_c_docs.md)


## P

### `PING`

```
#define WSBIT_OPCODE_CLOSE (8)
#define WSBIT_OPCODE_PING  (9)
#define WSBIT_OPCODE_PONG  (0xa)
```

[↑ Back to docs](ws_c_docs.md)

### `PINGs`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `PONG`

```
#define WSBIT_OPCODE_PING  (9)
#define WSBIT_OPCODE_PONG  (0xa)
#define WSBIT_OPCODE_MASK  (0xf)
```

[↑ Back to docs](ws_c_docs.md)

### `PORT_HTTP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_HTTP,                            /* defport */
  CURLPROTO_WS,                 ...
```

[↑ Back to docs](ws_c_docs.md)

### `PORT_HTTPS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_HTTPS,                           /* defport */
  CURLPROTO_WSS,                ...
```

[↑ Back to docs](ws_c_docs.md)

### `PROTOPT_CREDSPERREQUEST`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_CREDSPERREQUEST |             /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](ws_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_SSL | PROTOPT_CREDSPERREQUEST | /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](ws_c_docs.md)

### `PROTOPT_USERPWDCTRL`

```
  PROTOPT_CREDSPERREQUEST |             /* flags */
  PROTOPT_USERPWDCTRL
};
```

[↑ Back to docs](ws_c_docs.md)

### `Payload`

```
     +-+-+-+-+-------+-+-------------+-------------------------------+
     |F|R|R|R| opcode|M| Payload len |    Extended payload length    |
     |I|...
```

[↑ Back to docs](ws_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ws_c_docs.md)

### `Protocol`

```

  /* If the response includes a |Sec-WebSocket-Protocol| header field
     and this header field indicates the use of a subprotocol that was
```

[↑ Back to docs](ws_c_docs.md)

### `parsing`

```
    }
    /* head parsing done */
    dec->state = WS_DEC_PAYLOAD;
```

[↑ Back to docs](ws_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `partial`

```

  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
```

[↑ Back to docs](ws_c_docs.md)

### `pass`

```

static CURLcode ws_dec_pass_payload(struct ws_decoder *dec,
                                    struct Curl_easy *data,
```

[↑ Back to docs](ws_c_docs.md)

### `pass_ctx`

```
  while(!Curl_bufq_is_empty(&ctx->buf)) {
    struct ws_cw_dec_ctx pass_ctx;
    pass_ctx.data = data;
```

[↑ Back to docs](ws_c_docs.md)

### `passed`

```
    remain = dec->payload_len - dec->payload_offset;
    CURL_TRC_WRITE(data, "websocket, passed %zd bytes payload, %"
                   CURL_FORMAT_...
```

[↑ Back to docs](ws_c_docs.md)

### `passing`

```
    result = ws_dec_pass_payload(dec, data, inraw, write_payload, write_ctx);
    ws_dec_info(dec, data, "passing");
    if(result)
```

[↑ Back to docs](ws_c_docs.md)

### `payload`

```
    else {
      CURL_TRC_WRITE(data, "websocket, decoded %s [%s%s payload=%"
                     CURL_FORMAT_CURL_OFF_T "/%" CURL_FORMAT_CURL_OFF_T ...
```

[↑ Back to docs](ws_c_docs.md)

### `payload_len`

```
                     (dec->head[0] & WSBIT_FIN)? "" : " NON-FINAL",
                     dec->payload_offset, dec->payload_len);
    }
```

[↑ Back to docs](ws_c_docs.md)

### `payload_offset`

```
                     (dec->head[0] & WSBIT_FIN)? "" : " NON-FINAL",
                     dec->payload_offset, dec->payload_len);
    }
```

[↑ Back to docs](ws_c_docs.md)

### `payload_remain`

```
        (enc->firstbyte & WSBIT_FIN)? "" : " NON-FIN",
        enc->payload_len - enc->payload_remain, enc->payload_len);
}
```

[↑ Back to docs](ws_c_docs.md)

### `payloads`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `paylod`

```
      return result;
    /* paylod parsing done */
    dec->state = WS_DEC_INIT;
```

[↑ Back to docs](ws_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  ws_disconnect,           ...
```

[↑ Back to docs](ws_c_docs.md)

### `performant`

```

  /* not the most performant way to do this */
  len = buflen;
```

[↑ Back to docs](ws_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_c_docs.md)

### `present`

```
  /* If the response includes a |Sec-WebSocket-Extensions| header field and
     this header field indicates the use of an extension that was not pres...
```

[↑ Back to docs](ws_c_docs.md)

### `pretend`

```
      /* insufficient amount of data, keep it for later.
       * we pretend to have written all since we have a copy */
      CURL_TRC_WRITE(data, "w...
```

[↑ Back to docs](ws_c_docs.md)

### `previous`

```
  if(enc->payload_remain > 0) {
    /* trying to write a new frame before the previous one is finished */
    failf(data, "WS: starting new frame with...
```

[↑ Back to docs](ws_c_docs.md)

### `proto`

```
struct ws_frame_meta {
  char proto_opcode;
  int flags;
```

[↑ Back to docs](ws_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  Curl_http_getsock_do,               ...
```

[↑ Back to docs](ws_c_docs.md)

### `proto_opcode`

```
struct ws_frame_meta {
  char proto_opcode;
  int flags;
```

[↑ Back to docs](ws_c_docs.md)

### `protocol`

```
  /* If the response includes a |Sec-WebSocket-Protocol| header field
     and this header field indicates the use of a subprotocol that was
     not ...
```

[↑ Back to docs](ws_c_docs.md)

### `provided`

```
  if(!opcode) {
    failf(data, "WS: provided flags not recognized '%x'", flags);
    *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)


## R

### `RAW`

```

  /* Not RAW mode, buf we do the frame encoding */
  result = ws_flush(data, ws, FALSE);
```

[↑ Back to docs](ws_c_docs.md)

### `REQTYPE`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req)
{
```

[↑ Back to docs](ws_c_docs.md)

### `RFC`

```
/***
    RFC 6455 Section 5.2

```

[↑ Back to docs](ws_c_docs.md)

### `RFC4648`

```
         consisting of a randomly selected 16-byte value that has been
         base64-encoded (see Section 4 of [RFC4648]). The nonce MUST be
       ...
```

[↑ Back to docs](ws_c_docs.md)

### `Received`

```
    return result;
  infof(data, "Received 101, switch to WebSocket; mask %02x%02x%02x%02x",
        ws->enc.mask[0], ws->enc.mask[1], ws->enc.mask[2]...
```

[↑ Back to docs](ws_c_docs.md)

### `rand`

```
#include "dynbuf.h"
#include "rand.h"
#include "curl_base64.h"
```

[↑ Back to docs](ws_c_docs.md)

### `randlen`

```
  char *randstr;
  size_t randlen;
  char keyval[40];
```

[↑ Back to docs](ws_c_docs.md)

### `random`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `randomly`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `randstr`

```
  unsigned char rand[16];
  char *randstr;
  size_t randlen;
```

[↑ Back to docs](ws_c_docs.md)

### `raw`

```
                                 struct Curl_easy *data,
                                 struct bufq *inraw)
{
```

[↑ Back to docs](ws_c_docs.md)

### `react`

```
  /* TODO: the current design does not allow partial writes, afaict.
   * It is not clear how the application is supposed to react. */
  space = Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `reader_ctx`

```

static ssize_t nw_in_recv(void *reader_ctx,
                          unsigned char *buf, size_t buflen,
```

[↑ Back to docs](ws_c_docs.md)

### `real`

```
        infof(data, "WS: decode error %d", (int)result);
        break;  /* real error */
      }
```

[↑ Back to docs](ws_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `recognized`

```
  if(!opcode) {
    failf(data, "WS: provided flags not recognized '%x'", flags);
    *err = CURLE_SEND_ERROR;
```

[↑ Back to docs](ws_c_docs.md)

### `recvbuf`

```
    DEBUGF(infof(data, "WS, using chunk size %zu", chunk_size));
    Curl_bufq_init2(&ws->recvbuf, chunk_size, WS_CHUNK_COUNT,
                    BUF...
```

[↑ Back to docs](ws_c_docs.md)

### `remain`

```
  CURLcode result;
  curl_off_t remain = dec->payload_len - dec->payload_offset;

```

[↑ Back to docs](ws_c_docs.md)

### `remaining`

```
  if((type & CLIENTWRITE_EOS) && !Curl_bufq_is_empty(&ctx->buf)) {
    infof(data, "WS: decode ending with %zd frame bytes remaining",
          Curl_...
```

[↑ Back to docs](ws_c_docs.md)

### `req`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req)
{
```

[↑ Back to docs](ws_c_docs.md)

### `request`

```

CURLcode Curl_ws_request(struct Curl_easy *data, REQTYPE *req)
{
```

[↑ Back to docs](ws_c_docs.md)

### `requested`

```
     in the client's handshake (the server has indicated an extension not
     requested by the client), the client MUST Fail the WebSocket Connection...
```

[↑ Back to docs](ws_c_docs.md)

### `required`

```
    if(!data->set.connect_only) {
      failf(data, "CONNECT_ONLY is required");
      return CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](ws_c_docs.md)

### `reset`

```

static void ws_dec_reset(struct ws_decoder *dec)
{
```

[↑ Back to docs](ws_c_docs.md)

### `respond`

```
  if((frame_flags & CURLWS_PING) && !remain) {
    /* auto-respond to PINGs, only works for single-frame payloads atm */
    size_t bytes;
```

[↑ Back to docs](ws_c_docs.md)

### `response`

```
  }
  /* Verify the Sec-WebSocket-Accept response.

```

[↑ Back to docs](ws_c_docs.md)

### `result`

```
  ssize_t nwritten;
  CURLcode result;
  curl_off_t remain = dec->payload_len - dec->payload_offset;
```

[↑ Back to docs](ws_c_docs.md)

### `return`

```
    if(WS_FRAMES[i].proto_opcode == opcode)
      return WS_FRAMES[i].name;
  }
```

[↑ Back to docs](ws_c_docs.md)


## S

### `SHA`

```

     The sent value is the base64 encoded version of a SHA-1 hash done on the
     |Sec-WebSocket-Key| header field concatenated with
```

[↑ Back to docs](ws_c_docs.md)

### `SOFT_LIMIT`

```
  (void)data;
  Curl_bufq_init2(&ctx->buf, WS_CHUNK_SIZE, 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](ws_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ws_c_docs.md)

### `STRCONST`

```
  for(i = 0; !result && (i < sizeof(heads)/sizeof(heads[0])); i++) {
    if(!Curl_checkheaders(data, STRCONST(heads[i].name))) {
#ifdef USE_HYPER
```

[↑ Back to docs](ws_c_docs.md)

### `Sec`

```
/***
    RFC 6455 Section 5.2

```

[↑ Back to docs](ws_c_docs.md)

### `Section`

```
/***
    RFC 6455 Section 5.2

```

[↑ Back to docs](ws_c_docs.md)

### `SingleRequest`

```
  char keyval[40];
  struct SingleRequest *k = &data->req;
  struct wsfield heads[]= {
```

[↑ Back to docs](ws_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ws_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ws_c_docs.md)

### `same`

```
    infof(data, "WS: auto-respond to PING with a PONG");
    /* send back the exact same content as a PONG */
    *err = curl_ws_send(data, buf, bufle...
```

[↑ Back to docs](ws_c_docs.md)

### `scheme`

```
const struct Curl_handler Curl_handler_ws = {
  "WS",                                 /* scheme */
  ws_setup_conn,                        /* setup_co...
```

[↑ Back to docs](ws_c_docs.md)

### `see`

```
      dec->head_len = 1;
      /* ws_dec_info(dec, data, "seeing opcode"); */
      continue;
```

[↑ Back to docs](ws_c_docs.md)

### `seeing`

```
      dec->head_len = 1;
      /* ws_dec_info(dec, data, "seeing opcode"); */
      continue;
```

[↑ Back to docs](ws_c_docs.md)

### `selected`

```
         |Sec-WebSocket-Key|. The value of this header field MUST be a nonce
         consisting of a randomly selected 16-byte value that has been
  ...
```

[↑ Back to docs](ws_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)

### `send`

```
#include "connect.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](ws_c_docs.md)

### `sendbuf`

```
                    BUFQ_OPT_SOFT_LIMIT);
    Curl_bufq_init2(&ws->sendbuf, chunk_size, WS_CHUNK_COUNT,
                    BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](ws_c_docs.md)

### `sendf`

```
#include "connect.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](ws_c_docs.md)


## T

### `TEXT`

```
#define WSBIT_OPCODE_CONT  0
#define WSBIT_OPCODE_TEXT  (1)
#define WSBIT_OPCODE_BIN   (2)
```

[↑ Back to docs](ws_c_docs.md)

### `TODO`

```
          }
          /* TODO: the current design does not allow for buffered writes.
           * We need to flush the buffer now. There is no ws_flu...
```

[↑ Back to docs](ws_c_docs.md)

### `TRUE`

```
    firstbyte = opcode;
    enc->contfragment = TRUE;
  }
```

[↑ Back to docs](ws_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ws_c_docs.md)

### `There`

```
      /* The decoded frame is passed back to our caller.
       * There are frames like PING were we auto-respond to and
       * that we do not retur...
```

[↑ Back to docs](ws_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ws_c_docs.md)


## U

### `UPGR101_RECEIVED`

```
  }
  k->upgr101 = UPGR101_RECEIVED;

```

[↑ Back to docs](ws_c_docs.md)

### `UPGR101_WS`

```
  }
  k->upgr101 = UPGR101_WS;
  return result;
```

[↑ Back to docs](ws_c_docs.md)

### `USE_HYPER`

```
    if(!Curl_checkheaders(data, STRCONST(heads[i].name))) {
#ifdef USE_HYPER
      char field[128];
```

[↑ Back to docs](ws_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
const struct Curl_handler Curl_handler_wss = {
```

[↑ Back to docs](ws_c_docs.md)

### `USE_WEBSOCKETS`

```

#if defined(USE_WEBSOCKETS) && !defined(CURL_DISABLE_HTTP)

```

[↑ Back to docs](ws_c_docs.md)

### `Unhappy`

```
  if(!conn) {
    /* Unhappy hack with lifetimes of transfers and connection */
    if(!data->set.connect_only) {
```

[↑ Back to docs](ws_c_docs.md)

### `Upgrade`

```
    {
      /* The request MUST contain an |Upgrade| header field whose value
         MUST include the "websocket" keyword. */
```

[↑ Back to docs](ws_c_docs.md)


## V

### `Verify`

```
  }
  /* Verify the Sec-WebSocket-Accept response.

```

[↑ Back to docs](ws_c_docs.md)

### `Version`

```
      /* The request MUST include a header field with the name
         |Sec-WebSocket-Version|. The value of this header field MUST be
         13. *...
```

[↑ Back to docs](ws_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_FIN`

```

#define WSBIT_FIN 0x80
#define WSBIT_OPCODE_CONT  0
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_MASK`

```

#define WSBIT_MASK 0x80

```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_BIN`

```
#define WSBIT_OPCODE_TEXT  (1)
#define WSBIT_OPCODE_BIN   (2)
#define WSBIT_OPCODE_CLOSE (8)
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_CLOSE`

```
#define WSBIT_OPCODE_BIN   (2)
#define WSBIT_OPCODE_CLOSE (8)
#define WSBIT_OPCODE_PING  (9)
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_CONT`

```
#define WSBIT_FIN 0x80
#define WSBIT_OPCODE_CONT  0
#define WSBIT_OPCODE_TEXT  (1)
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_MASK`

```
#define WSBIT_OPCODE_PONG  (0xa)
#define WSBIT_OPCODE_MASK  (0xf)

```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_PING`

```
#define WSBIT_OPCODE_CLOSE (8)
#define WSBIT_OPCODE_PING  (9)
#define WSBIT_OPCODE_PONG  (0xa)
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_PONG`

```
#define WSBIT_OPCODE_PING  (9)
#define WSBIT_OPCODE_PONG  (0xa)
#define WSBIT_OPCODE_MASK  (0xf)
```

[↑ Back to docs](ws_c_docs.md)

### `WSBIT_OPCODE_TEXT`

```
#define WSBIT_OPCODE_CONT  0
#define WSBIT_OPCODE_TEXT  (1)
#define WSBIT_OPCODE_BIN   (2)
```

[↑ Back to docs](ws_c_docs.md)

### `WSS`

```
const struct Curl_handler Curl_handler_wss = {
  "WSS",                                /* scheme */
  ws_setup_conn,                        /* setup_c...
```

[↑ Back to docs](ws_c_docs.md)

### `WS_CHUNK_COUNT`

```
#define WS_CHUNK_SIZE 65535
#define WS_CHUNK_COUNT 2

```

[↑ Back to docs](ws_c_docs.md)

### `WS_CHUNK_SIZE`

```
/* buffer dimensioning */
#define WS_CHUNK_SIZE 65535
#define WS_CHUNK_COUNT 2
```

[↑ Back to docs](ws_c_docs.md)

### `WS_DEC_HEAD`

```
    ws_dec_reset(dec);
    dec->state = WS_DEC_HEAD;
    FALLTHROUGH();
```

[↑ Back to docs](ws_c_docs.md)

### `WS_DEC_INIT`

```
  dec->head_len = dec->head_total = 0;
  dec->state = WS_DEC_INIT;
}
```

[↑ Back to docs](ws_c_docs.md)

### `WS_DEC_PAYLOAD`

```
    /* head parsing done */
    dec->state = WS_DEC_PAYLOAD;
    if(dec->payload_len == 0) {
```

[↑ Back to docs](ws_c_docs.md)

### `WS_FRAMES`

```

static struct ws_frame_meta WS_FRAMES[] = {
  { WSBIT_OPCODE_CONT,  CURLWS_CONT,   "CONT" },
```

[↑ Back to docs](ws_c_docs.md)

### `WebSocket`

```

/* WebSockets decoding client writer */
struct ws_cw_ctx {
```

[↑ Back to docs](ws_c_docs.md)

### `WebSockets`

```

/* WebSockets decoding client writer */
struct ws_cw_ctx {
```

[↑ Back to docs](ws_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ws_c_docs.md)


## Z

### `ZERO_NULL`

```
  Curl_http_done,                       /* done */
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* co...
```

[↑ Back to docs](ws_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
