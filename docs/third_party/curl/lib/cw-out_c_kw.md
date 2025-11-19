# Keywords Index: cw-out.c

**Source:** `third_party/curl/lib/cw-out.c`
**Total Keywords:** 367

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cw-out_c_docs.md)

### `And`

```
  /* if we do not have a buffer, or it is of another type, make a new one.
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
   * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `actually`

```
        /* Protocols that work without network cannot be paused. This is
           actually only FILE:// just now, and it cannot pause since the
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `added`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `addition`

```
 *
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
```

[↑ Back to docs](cw-out_c_docs.md)

### `after`

```
  if(result) {
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `again`

```

  /* If we errored once, we do not invoke the client callback  again */
  if(ctx->errored)
```

[↑ Back to docs](cw-out_c_docs.md)

### `all`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `allows`

```
 *
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
```

[↑ Back to docs](cw-out_c_docs.md)

### `already`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `always`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `amount`

```
 *
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
```

[↑ Back to docs](cw-out_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `another`

```

  /* if we do not have a buffer, or it is of another type, make a new one.
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
```

[↑ Back to docs](cw-out_c_docs.md)

### `any`

```
 *
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
```

[↑ Back to docs](cw-out_c_docs.md)

### `append`

```

static CURLcode cw_out_append(struct cw_out_ctx *ctx,
                              cw_out_type otype,
```

[↑ Back to docs](cw-out_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `arrive`

```
 * not be written. Data that was already in flight from the server also
 * needs buffering on paused transfer when it arrives.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `arrives`

```
 * not be written. Data that was already in flight from the server also
 * needs buffering on paused transfer when it arrives.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `asked`

```
           transfer is not done using the "normal" procedure. */
        failf(data, "Write callback asked for PAUSE when not supported");
        ret...
```

[↑ Back to docs](cw-out_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)


## B

### `BIT`

```
  struct cw_out_buf *buf;
  BIT(paused);
  BIT(errored);
```

[↑ Back to docs](cw-out_c_docs.md)

### `BODY`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `back`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cw-out_c_docs.md)

### `been`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `being`

```
 *
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
```

[↑ Back to docs](cw-out_c_docs.md)

### `between`

```

  /* write callbacks may get NULLed by the client between calls. */
  cw_get_writefunc(data, otype, &wcb, &wcb_data, &max_write, &min_write);
```

[↑ Back to docs](cw-out_c_docs.md)

### `blen`

```
                                 bool flush_all,
                                 const char *buf, size_t blen,
                                 size_...
```

[↑ Back to docs](cw-out_c_docs.md)

### `blocks`

```

  /* write the end of the chain until it blocks or gets empty */
  while(cwbuf->next) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `body`

```
 *
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
```

[↑ Back to docs](cw-out_c_docs.md)

### `bool`

```
                                 cw_out_type otype,
                                 bool flush_all,
                                 const char *buf,...
```

[↑ Back to docs](cw-out_c_docs.md)

### `break`

```
    *pmin_write = 0;
    break;
  case CW_OUT_HDS:
```

[↑ Back to docs](cw-out_c_docs.md)

### `buf`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `buffer`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `buffered`

```
 *
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
```

[↑ Back to docs](cw-out_c_docs.md)

### `buffering`

```
 * not be written. Data that was already in flight from the server also
 * needs buffering on paused transfer when it arrives.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `buffers`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `bytes`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
  flush_all = (type & CLIENTWRITE_EOS)? TRUE:FALSE;
  if((type & CLIENTWRITE_BODY) ||
     ((type & CLIENTWRITE_HEADER) && data->set.include_header)) ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `CLIENTWRITE_EOS`

```

  flush_all = (type & CLIENTWRITE_EOS)? TRUE:FALSE;
  if((type & CLIENTWRITE_BODY) ||
```

[↑ Back to docs](cw-out_c_docs.md)

### `CLIENTWRITE_HEADER`

```
  if((type & CLIENTWRITE_BODY) ||
     ((type & CLIENTWRITE_HEADER) && data->set.include_header)) {
    result = cw_out_do_write(ctx, data, CW_OUT_BOD...
```

[↑ Back to docs](cw-out_c_docs.md)

### `CLIENTWRITE_INFO`

```

  if(type & (CLIENTWRITE_HEADER|CLIENTWRITE_INFO)) {
    result = cw_out_do_write(ctx, data, CW_OUT_HDS, flush_all, buf, blen);
```

[↑ Back to docs](cw-out_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLE_OK`

```
  ctx->buf = NULL;
  return CURLE_OK;
}
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!cwbuf)
      return CURLE_OUT_OF_MEMORY;
    cwbuf->next = ctx->buf;
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLE_TOO_LARGE`

```
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLE_WRITE_ERROR`

```
  if(ctx->errored)
    return CURLE_WRITE_ERROR;

```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLMIN`

```
      break;
    wlen = max_write? CURLMIN(blen, max_write) : blen;
    Curl_set_in_callback(data, TRUE);
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURL_MAX_WRITE_SIZE`

```
    *pwcb_data = data->set.out;
    *pmax_write = CURL_MAX_WRITE_SIZE;
    /* if we ever want buffering of BODY output, we can set `min_write`
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURL_TRC_WRITE`

```
    Curl_set_in_callback(data, FALSE);
    CURL_TRC_WRITE(data, "cw_out, wrote %zu %s bytes -> %zu",
                   wlen, (otype == CW_OUT_BODY)? ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURL_WRITEFUNC_ERROR`

```
    }
    else if(CURL_WRITEFUNC_ERROR == nwritten) {
      failf(data, "client returned ERROR on write of %zu bytes", wlen);
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURL_WRITEFUNC_PAUSE`

```
 *
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
```

[↑ Back to docs](cw-out_c_docs.md)

### `CURLcode`

```

static CURLcode cw_out_write(struct Curl_easy *data,
                             struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](cw-out_c_docs.md)

### `CW_OUT_BODY`

```
  CW_OUT_NONE,
  CW_OUT_BODY,
  CW_OUT_HDS
```

[↑ Back to docs](cw-out_c_docs.md)

### `CW_OUT_HDS`

```
  CW_OUT_BODY,
  CW_OUT_HDS
} cw_out_type;
```

[↑ Back to docs](cw-out_c_docs.md)

### `CW_OUT_NONE`

```
typedef enum {
  CW_OUT_NONE,
  CW_OUT_BODY,
```

[↑ Back to docs](cw-out_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cw_out_done`

```

CURLcode Curl_cw_out_done(struct Curl_easy *data)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cw_out_is_paused`

```

bool Curl_cw_out_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cw_out_unpause`

```

CURLcode Curl_cw_out_unpause(struct Curl_easy *data)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cwriter`

```
struct cw_out_ctx {
  struct Curl_cwriter super;
  struct cw_out_buf *buf;
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cwriter_get_by_type`

```

  cw_out = Curl_cwriter_get_by_type(data, &Curl_cwt_out);
  if(!cw_out)
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cwt_out`

```

struct Curl_cwtype Curl_cwt_out = {
  "cw-out",
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_cwtype`

```

struct Curl_cwtype Curl_cwt_out = {
  "cw-out",
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_addn`

```
  DEBUGASSERT(ctx->buf && (ctx->buf->type == otype));
  return Curl_dyn_addn(&ctx->buf->b, buf, blen);
}
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_free`

```
  if(cwbuf) {
    Curl_dyn_free(&cwbuf->b);
    free(cwbuf);
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_init`

```
    cwbuf->type = otype;
    Curl_dyn_init(&cwbuf->b, DYN_PAUSE_BUFFER);
  }
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_len`

```
  while(cwbuf) {
    len += Curl_dyn_len(&cwbuf->b);
    cwbuf = cwbuf->next;
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_ptr`

```
    result = cw_out_ptr_flush(ctx, data, cwbuf->type, flush_all,
                              Curl_dyn_ptr(&cwbuf->b),
                              ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_dyn_tail`

```
        DEBUGASSERT(consumed < Curl_dyn_len(&cwbuf->b));
        result = Curl_dyn_tail(&cwbuf->b, Curl_dyn_len(&cwbuf->b) - consumed);
        if(res...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_easy`

```

static CURLcode cw_out_write(struct Curl_easy *data,
                             struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](cw-out_c_docs.md)

### `Curl_set_in_callback`

```
    wlen = max_write? CURLMIN(blen, max_write) : blen;
    Curl_set_in_callback(data, TRUE);
    nwritten = wcb((char *)buf, 1, wlen, wcb_data);
```

[↑ Back to docs](cw-out_c_docs.md)

### `callback`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `callbacks`

```
 * list may be: [BODY]->[HEADER]->[BODY]->[HEADER]....
 * When unpausing, this list is "played back" to the client callbacks.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `called`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `calling`

```
 * data had not been written and the whole transfer should stop receiving
 * new data. Or at least, stop calling the functions. When the transfer
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `calloc`

```
{
  struct cw_out_buf *cwbuf = calloc(1, sizeof(*cwbuf));
  if(cwbuf) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `calls`

```

  /* write callbacks may get NULLed by the client between calls. */
  cw_get_writefunc(data, otype, &wcb, &wcb_data, &max_write, &min_write);
```

[↑ Back to docs](cw-out_c_docs.md)

### `came`

```
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
   * exactly as they came in */
  if(!ctx->buf || (ctx->buf->type != otype) || (...
```

[↑ Back to docs](cw-out_c_docs.md)

### `can`

```
    *pmax_write = CURL_MAX_WRITE_SIZE;
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cannot`

```
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work without network cannot be paused. This is
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `case`

```
  switch(otype) {
  case CW_OUT_BODY:
    *pwcb = data->set.fwrite_func;
```

[↑ Back to docs](cw-out_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "headers.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `chain`

```

static CURLcode cw_out_flush_chain(struct cw_out_ctx *ctx,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `char`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes);
static void cw_out_c...
```

[↑ Back to docs](cw-out_c_docs.md)

### `chunk`

```
    *pwcb_data = data->set.writeheader;
    *pmax_write = 0; /* do not chunk-write headers, write them as they are */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `client`

```
/**
 * OVERALL DESIGN of this client writer
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `comes`

```
     * the preferred size. The default should always be to pass data
     * to the client as it comes without delay */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `conditions`

```
 * so client functions are called less often. That is only enabled on a
 * number of conditions.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `conn`

```
    if(CURL_WRITEFUNC_PAUSE == nwritten) {
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work wit...
```

[↑ Back to docs](cw-out_c_docs.md)

### `connection`

```
      }
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `const`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes);
static void cw_out_c...
```

[↑ Back to docs](cw-out_c_docs.md)

### `consumed`

```
                                 const char *buf, size_t blen,
                                 size_t *pconsumed)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cw-out_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `could`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `ctx`

```

struct cw_out_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](cw-out_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cw-out_c_docs.md)

### `curl_write_callback`

```
/**
 * Return the current curl_write_callback and user_data for the buf type
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `current`

```
/**
 * Return the current curl_write_callback and user_data for the buf type
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_get_writefunc`

```
 */
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_append`

```

static CURLcode cw_out_append(struct cw_out_ctx *ctx,
                              cw_out_type otype,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_buf`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_buf_create`

```

static struct cw_out_buf *cw_out_buf_create(cw_out_type otype)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_buf_flush`

```

static CURLcode cw_out_buf_flush(struct cw_out_ctx *ctx,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_buf_free`

```

static void cw_out_buf_free(struct cw_out_buf *cwbuf)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_bufs_free`

```

static void cw_out_bufs_free(struct cw_out_ctx *ctx)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_bufs_len`

```

static size_t cw_out_bufs_len(struct cw_out_ctx *ctx)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_close`

```
                             const char *buf, size_t nbytes);
static void cw_out_close(struct Curl_easy *data, struct Curl_cwriter *writer);
static CU...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_ctx`

```

struct cw_out_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_do_write`

```

static CURLcode cw_out_do_write(struct cw_out_ctx *ctx,
                                struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_flush`

```

static CURLcode cw_out_flush_chain(struct cw_out_ctx *ctx,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_flush_chain`

```

static CURLcode cw_out_flush_chain(struct cw_out_ctx *ctx,
                                   struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_init`

```
static void cw_out_close(struct Curl_easy *data, struct Curl_cwriter *writer);
static CURLcode cw_out_init(struct Curl_easy *data,
                   ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_ptr_flush`

```

static CURLcode cw_out_ptr_flush(struct cw_out_ctx *ctx,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_type`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)

### `cw_out_write`

```

static CURLcode cw_out_write(struct Curl_easy *data,
                             struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](cw-out_c_docs.md)

### `cwbuf`

```
{
  struct cw_out_buf *cwbuf = calloc(1, sizeof(*cwbuf));
  if(cwbuf) {
```

[↑ Back to docs](cw-out_c_docs.md)


## D

### `DEBUGASSERT`

```
      else {
        DEBUGASSERT(consumed < Curl_dyn_len(&cwbuf->b));
        result = Curl_dyn_tail(&cwbuf->b, Curl_dyn_len(&cwbuf->b) - consumed);
```

[↑ Back to docs](cw-out_c_docs.md)

### `DESIGN`

```
/**
 * OVERALL DESIGN of this client writer
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `DYN_PAUSE_BUFFER`

```
 *
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
```

[↑ Back to docs](cw-out_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `Data`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `data`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `default`

```
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default should always be to pass data
     * to...
```

[↑ Back to docs](cw-out_c_docs.md)

### `delay`

```
     * the preferred size. The default should always be to pass data
     * to the client as it comes without delay */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `destination`

```
    else if(nwritten != wlen) {
      failf(data, "Failure writing output to destination, "
            "passed %zu returned %zd", wlen, nwritten);
```

[↑ Back to docs](cw-out_c_docs.md)

### `did`

```
    if(consumed < blen) {
      /* did not write all, append the rest */
      result = cw_out_append(ctx, otype, buf + consumed, blen - consumed);
```

[↑ Back to docs](cw-out_c_docs.md)

### `different`

```

  /* if we have buffered data and it is a different type than what
   * we are writing now, try to flush all */
```

[↑ Back to docs](cw-out_c_docs.md)

### `direct`

```
  else {
    /* nothing buffered, try direct write */
    size_t consumed;
```

[↑ Back to docs](cw-out_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cw-out_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `doing`

```
    if(ctx->paused)
      return CURLE_OK;  /* not doing it */

```

[↑ Back to docs](cw-out_c_docs.md)

### `done`

```
           actually only FILE:// just now, and it cannot pause since the
           transfer is not done using the "normal" procedure. */
        fail...
```

[↑ Back to docs](cw-out_c_docs.md)

### `dynbuf`

```
  struct cw_out_buf *next;
  struct dynbuf b;
  cw_out_type type;
```

[↑ Back to docs](cw-out_c_docs.md)


## E

### `ERROR`

```
  if(ctx->errored)
    return CURLE_WRITE_ERROR;

```

[↑ Back to docs](cw-out_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `else`

```
    }
    else if(CURL_WRITEFUNC_ERROR == nwritten) {
      failf(data, "client returned ERROR on write of %zu bytes", wlen);
```

[↑ Back to docs](cw-out_c_docs.md)

### `empty`

```

  /* write the end of the chain until it blocks or gets empty */
  while(cwbuf->next) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `enabled`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `encountering`

```
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
    ctx->errored = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `end`

```
#include "multiif.h"
#include "sendf.h"
#include "cw-out.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `enum`

```
 */
typedef enum {
  CW_OUT_NONE,
```

[↑ Back to docs](cw-out_c_docs.md)

### `error`

```
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `errored`

```
  BIT(paused);
  BIT(errored);
};
```

[↑ Back to docs](cw-out_c_docs.md)

### `ever`

```
    *pmax_write = CURL_MAX_WRITE_SIZE;
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `exactly`

```
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
   * exactly as they came in */
  if(!ctx->buf || (ctx->buf->type != otype) || (...
```

[↑ Back to docs](cw-out_c_docs.md)

### `exceeded`

```
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cw-out_c_docs.md)


## F

### `FALSE`

```
    nwritten = wcb((char *)buf, 1, wlen, wcb_data);
    Curl_set_in_callback(data, FALSE);
    CURL_TRC_WRITE(data, "cw_out, wrote %zu %s bytes -> %zu...
```

[↑ Back to docs](cw-out_c_docs.md)

### `FILE`

```
        /* Protocols that work without network cannot be paused. This is
           actually only FILE:// just now, and it cannot pause since the
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Failure`

```
    else if(nwritten != wlen) {
      failf(data, "Failure writing output to destination, "
            "passed %zu returned %zd", wlen, nwritten);
```

[↑ Back to docs](cw-out_c_docs.md)

### `For`

```
 *
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
```

[↑ Back to docs](cw-out_c_docs.md)

### `failf`

```
           transfer is not done using the "normal" procedure. */
        failf(data, "Write callback asked for PAUSE when not supported");
        ret...
```

[↑ Back to docs](cw-out_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `flags`

```
    if(CURL_WRITEFUNC_PAUSE == nwritten) {
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work wit...
```

[↑ Back to docs](cw-out_c_docs.md)

### `flight`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `flush`

```

static CURLcode cw_out_ptr_flush(struct cw_out_ctx *ctx,
                                 struct Curl_easy *data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `flush_all`

```
                                 cw_out_type otype,
                                 bool flush_all,
                                 const char *buf,...
```

[↑ Back to docs](cw-out_c_docs.md)

### `for`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `free`

```

static void cw_out_buf_free(struct cw_out_buf *cwbuf)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `from`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `functions`

```
 * is to pass BODY and HEADER bytes to the client-installed callback
 * functions.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `fwrite_func`

```
  case CW_OUT_BODY:
    *pwcb = data->set.fwrite_func;
    *pwcb_data = data->set.out;
```

[↑ Back to docs](cw-out_c_docs.md)

### `fwrite_header`

```
  case CW_OUT_HDS:
    *pwcb = data->set.fwrite_header? data->set.fwrite_header :
             (data->set.writeheader? data->set.fwrite_func : NULL);
```

[↑ Back to docs](cw-out_c_docs.md)


## G

### `get`

```
 */
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
```

[↑ Back to docs](cw-out_c_docs.md)

### `gets`

```

  /* write the end of the chain until it blocks or gets empty */
  while(cwbuf->next) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `goto`

```
    if(result)
      goto out;
  }
```

[↑ Back to docs](cw-out_c_docs.md)


## H

### `HEADER`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `had`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `handler`

```
    if(CURL_WRITEFUNC_PAUSE == nwritten) {
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work wit...
```

[↑ Back to docs](cw-out_c_docs.md)

### `happened`

```
 * is "unpaused" by the client, the previous data shall be passed as
 * if nothing happened.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `header`

```
#include "cfilters.h"
#include "headers.h"
#include "multiif.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `headers`

```
#include "cfilters.h"
#include "headers.h"
#include "multiif.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cw-out_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `Its`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cw-out_c_docs.md)

### `include_header`

```
  if((type & CLIENTWRITE_BODY) ||
     ((type & CLIENTWRITE_HEADER) && data->set.include_header)) {
    result = cw_out_do_write(ctx, data, CW_OUT_BOD...
```

[↑ Back to docs](cw-out_c_docs.md)

### `indicate`

```
 *
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
```

[↑ Back to docs](cw-out_c_docs.md)

### `initialized`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `installed`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `invoke`

```

  /* If we errored once, we do not invoke the client callback  again */
  if(ctx->errored)
```

[↑ Back to docs](cw-out_c_docs.md)

### `invoked`

```
  if(result) {
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `issue`

```
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
    ctx->errored = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)


## J

### `just`

```
        /* Protocols that work without network cannot be paused. This is
           actually only FILE:// just now, and it cannot pause since the
    ...
```

[↑ Back to docs](cw-out_c_docs.md)


## K

### `KEEP_RECV_PAUSE`

```
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
      ctx->paused = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `keepon`

```
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
      ctx->paused = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `kept`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `least`

```
 * data had not been written and the whole transfer should stop receiving
 * new data. Or at least, stop calling the functions. When the transfer
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `len`

```

static size_t cw_out_bufs_len(struct cw_out_ctx *ctx)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `less`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `limited`

```
 *
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
```

[↑ Back to docs](cw-out_c_docs.md)

### `list`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)


## M

### `make`

```

  /* if we do not have a buffer, or it is of another type, make a new one.
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
```

[↑ Back to docs](cw-out_c_docs.md)

### `manages`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `mark`

```
      }
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `max_write`

```
                             curl_write_callback *pwcb, void **pwcb_data,
                             size_t *pmax_write, size_t *pmin_write)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cw-out_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `min_write`

```
                             curl_write_callback *pwcb, void **pwcb_data,
                             size_t *pmax_write, size_t *pmin_write)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `multiif`

```
#include "headers.h"
#include "multiif.h"
#include "sendf.h"
```

[↑ Back to docs](cw-out_c_docs.md)


## N

### `NULL`

```
  "cw-out",
  NULL,
  cw_out_init,
```

[↑ Back to docs](cw-out_c_docs.md)

### `NULLed`

```

  /* write callbacks may get NULLed by the client between calls. */
  cw_get_writefunc(data, otype, &wcb, &wcb_data, &max_write, &min_write);
```

[↑ Back to docs](cw-out_c_docs.md)

### `nbytes`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes);
static void cw_out_c...
```

[↑ Back to docs](cw-out_c_docs.md)

### `needs`

```
 * not be written. Data that was already in flight from the server also
 * needs buffering on paused transfer when it arrives.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `network`

```
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work without network cannot be paused. This is
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `new`

```
 * data had not been written and the whole transfer should stop receiving
 * new data. Or at least, stop calling the functions. When the transfer
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `next`

```
struct cw_out_buf {
  struct cw_out_buf *next;
  struct dynbuf b;
```

[↑ Back to docs](cw-out_c_docs.md)

### `normal`

```
           actually only FILE:// just now, and it cannot pause since the
           transfer is not done using the "normal" procedure. */
        fail...
```

[↑ Back to docs](cw-out_c_docs.md)

### `not`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `nothing`

```
 * is "unpaused" by the client, the previous data shall be passed as
 * if nothing happened.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `now`

```
        /* Protocols that work without network cannot be paused. This is
           actually only FILE:// just now, and it cannot pause since the
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `number`

```
 * so client functions are called less often. That is only enabled on a
 * number of conditions.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `nwritten`

```
  size_t max_write, min_write;
  size_t wlen, nwritten;

```

[↑ Back to docs](cw-out_c_docs.md)


## O

### `OVERALL`

```
/**
 * OVERALL DESIGN of this client writer
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `often`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `once`

```

  /* If we errored once, we do not invoke the client callback  again */
  if(ctx->errored)
```

[↑ Back to docs](cw-out_c_docs.md)

### `one`

```
           actually only FILE:// just now, and it cannot pause since the
           transfer is not done using the "normal" procedure. */
        fail...
```

[↑ Back to docs](cw-out_c_docs.md)

### `only`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `otype`

```

static struct cw_out_buf *cw_out_buf_create(cw_out_type otype)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `out`

```
#include "sendf.h"
#include "cw-out.h"

```

[↑ Back to docs](cw-out_c_docs.md)

### `output`

```
    *pmax_write = CURL_MAX_WRITE_SIZE;
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default ...
```

[↑ Back to docs](cw-out_c_docs.md)


## P

### `PAUSE`

```
 *
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
```

[↑ Back to docs](cw-out_c_docs.md)

### `PROTOPT_NONETWORK`

```
    if(CURL_WRITEFUNC_PAUSE == nwritten) {
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work wit...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Protocols`

```
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work without network cannot be paused. This is
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `pass`

```
 * stack. It is always added when that stack is initialized. Its purpose
 * is to pass BODY and HEADER bytes to the client-installed callback
 * funct...
```

[↑ Back to docs](cw-out_c_docs.md)

### `passed`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `pause`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `paused`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `pconsumed`

```
                                 const char *buf, size_t blen,
                                 size_t *pconsumed)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `pcwbuf`

```
                                   struct Curl_easy *data,
                                   struct cw_out_buf **pcwbuf,
                            ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cw-out_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cw-out_c_docs.md)

### `plast`

```
  while(cwbuf->next) {
    struct cw_out_buf **plast = &cwbuf->next;
    while((*plast)->next)
```

[↑ Back to docs](cw-out_c_docs.md)

### `played`

```
 * list may be: [BODY]->[HEADER]->[BODY]->[HEADER]....
 * When unpausing, this list is "played back" to the client callbacks.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `pmax_write`

```
                             curl_write_callback *pwcb, void **pwcb_data,
                             size_t *pmax_write, size_t *pmin_write)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `pmin_write`

```
                             curl_write_callback *pwcb, void **pwcb_data,
                             size_t *pmax_write, size_t *pmin_write)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `preferred`

```
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default should always be to pass data
     * to...
```

[↑ Back to docs](cw-out_c_docs.md)

### `previous`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `procedure`

```
           actually only FILE:// just now, and it cannot pause since the
           transfer is not done using the "normal" procedure. */
        fail...
```

[↑ Back to docs](cw-out_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `purpose`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `pwcb`

```
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `pwcb_data`

```
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
    ...
```

[↑ Back to docs](cw-out_c_docs.md)


## R

### `RECV`

```
      }
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `Return`

```
/**
 * Return the current curl_write_callback and user_data for the buf type
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `receiving`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `replay`

```
  /* if we do not have a buffer, or it is of another type, make a new one.
   * And for CW_OUT_HDS always make a new one, so we "replay" headers
   * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `req`

```
      /* mark the connection as RECV paused */
      data->req.keepon |= KEEP_RECV_PAUSE;
      ctx->paused = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `requested`

```
      ctx->paused = TRUE;
      CURL_TRC_WRITE(data, "cw_out, PAUSE requested by client");
      break;
```

[↑ Back to docs](cw-out_c_docs.md)

### `rest`

```
    if(consumed < blen) {
      /* did not write all, append the rest */
      result = cw_out_append(ctx, otype, buf + consumed, blen - consumed);
```

[↑ Back to docs](cw-out_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;

```

[↑ Back to docs](cw-out_c_docs.md)

### `return`

```
 *
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
```

[↑ Back to docs](cw-out_c_docs.md)

### `returned`

```
 * The amount of bytes being buffered is limited by `DYN_PAUSE_BUFFER`
 * and when that is exceeded `CURLE_TOO_LARGE` is returned as error.
 */
```

[↑ Back to docs](cw-out_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `See`

```
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
    ctx->errored = TRUE;
```

[↑ Back to docs](cw-out_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `second`

```
  if(result) {
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `sendf`

```
#include "multiif.h"
#include "sendf.h"
#include "cw-out.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `server`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](cw-out_c_docs.md)

### `shall`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `since`

```
        /* Protocols that work without network cannot be paused. This is
           actually only FILE:// just now, and it cannot pause since the
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `size`

```
{
  struct cw_out_buf *cwbuf = calloc(1, sizeof(*cwbuf));
  if(cwbuf) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `size_t`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes);
static void cw_out_c...
```

[↑ Back to docs](cw-out_c_docs.md)

### `sizeof`

```
{
  struct cw_out_buf *cwbuf = calloc(1, sizeof(*cwbuf));
  if(cwbuf) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `small`

```
 *
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
```

[↑ Back to docs](cw-out_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `spaused`

```
  ctx = (struct cw_out_ctx *)cw_out;
  CURL_TRC_WRITE(data, "cw-out is%spaused", ctx->paused? "" : " not");
  return ctx->paused;
```

[↑ Back to docs](cw-out_c_docs.md)

### `stack`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `static`

```

static struct cw_out_buf *cw_out_buf_create(cw_out_type otype)
{
```

[↑ Back to docs](cw-out_c_docs.md)

### `still`

```
  if(ctx->buf) {
    /* still have buffered data, append and flush */
    result = cw_out_append(ctx, otype, buf, blen);
```

[↑ Back to docs](cw-out_c_docs.md)

### `stop`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `struct`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)

### `super`

```
struct cw_out_ctx {
  struct Curl_cwriter super;
  struct cw_out_buf *buf;
```

[↑ Back to docs](cw-out_c_docs.md)

### `supported`

```
           transfer is not done using the "normal" procedure. */
        failf(data, "Write callback asked for PAUSE when not supported");
        ret...
```

[↑ Back to docs](cw-out_c_docs.md)

### `supposed`

```
 *
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
```

[↑ Back to docs](cw-out_c_docs.md)

### `switch`

```
{
  switch(otype) {
  case CW_OUT_BODY:
```

[↑ Back to docs](cw-out_c_docs.md)


## T

### `TRUE`

```
    wlen = max_write? CURLMIN(blen, max_write) : blen;
    Curl_set_in_callback(data, TRUE);
    nwritten = wcb((char *)buf, 1, wlen, wcb_data);
```

[↑ Back to docs](cw-out_c_docs.md)

### `That`

```
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
 * number ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `These`

```
 *
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
```

[↑ Back to docs](cw-out_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `than`

```

  /* if we have buffered data and it is a different type than what
   * we are writing now, try to flush all */
```

[↑ Back to docs](cw-out_c_docs.md)

### `that`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `them`

```
    *pwcb_data = data->set.writeheader;
    *pmax_write = 0; /* do not chunk-write headers, write them as they are */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `therefore`

```
 *
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
```

[↑ Back to docs](cw-out_c_docs.md)

### `they`

```
    *pwcb_data = data->set.writeheader;
    *pmax_write = 0; /* do not chunk-write headers, write them as they are */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)

### `time`

```
  if(result) {
    /* We do not want to invoked client callbacks a second time after
     * encountering an error. See issue #13337 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `transfer`

```
 *
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
```

[↑ Back to docs](cw-out_c_docs.md)

### `transfers`

```
 *
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
```

[↑ Back to docs](cw-out_c_docs.md)

### `try`

```
  /* if we have buffered data and it is a different type than what
   * we are writing now, try to flush all */
  if(ctx->buf && ctx->buf->type != oty...
```

[↑ Back to docs](cw-out_c_docs.md)

### `type`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)

### `typedef`

```
 */
typedef enum {
  CW_OUT_NONE,
```

[↑ Back to docs](cw-out_c_docs.md)

### `types`

```
 * HEADER and BODY data may arrive in any order. For paused transfers,
 * a list of `struct cw_out_buf` is kept for `cw_out_type` types. The
 * list m...
```

[↑ Back to docs](cw-out_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `unpause`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `unpaused`

```
 * new data. Or at least, stop calling the functions. When the transfer
 * is "unpaused" by the client, the previous data shall be passed as
 * if not...
```

[↑ Back to docs](cw-out_c_docs.md)

### `unpausing`

```
 * list may be: [BODY]->[HEADER]->[BODY]->[HEADER]....
 * When unpausing, this list is "played back" to the client callbacks.
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `until`

```

  /* write the end of the chain until it blocks or gets empty */
  while(cwbuf->next) {
```

[↑ Back to docs](cw-out_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](cw-out_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `user_data`

```
/**
 * Return the current curl_write_callback and user_data for the buf type
 */
```

[↑ Back to docs](cw-out_c_docs.md)

### `using`

```
 * list may be: [BODY]->[HEADER]->[BODY]->[HEADER]....
 * When unpausing, this list is "played back" to the client callbacks.
 *
```

[↑ Back to docs](cw-out_c_docs.md)


## V

### `void`

```

static void cw_out_buf_free(struct cw_out_buf *cwbuf)
{
```

[↑ Back to docs](cw-out_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cw-out_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cw-out_c_docs.md)

### `When`

```
 * data had not been written and the whole transfer should stop receiving
 * new data. Or at least, stop calling the functions. When the transfer
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `Write`

```
           transfer is not done using the "normal" procedure. */
        failf(data, "Write callback asked for PAUSE when not supported");
        ret...
```

[↑ Back to docs](cw-out_c_docs.md)

### `want`

```
    *pmax_write = CURL_MAX_WRITE_SIZE;
    /* if we ever want buffering of BODY output, we can set `min_write`
     * the preferred size. The default ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `was`

```
 * The `cw-out` writer therefore manages buffers for bytes that could
 * not be written. Data that was already in flight from the server also
 * needs...
```

[↑ Back to docs](cw-out_c_docs.md)

### `wcb`

```
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `wcb_data`

```
static void cw_get_writefunc(struct Curl_easy *data, cw_out_type otype,
                             curl_write_callback *pwcb, void **pwcb_data,
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `what`

```

  /* if we have buffered data and it is a different type than what
   * we are writing now, try to flush all */
```

[↑ Back to docs](cw-out_c_docs.md)

### `when`

```
 * The 'cw-out' writer is supposed to be the last writer in a transfer's
 * stack. It is always added when that stack is initialized. Its purpose
 * i...
```

[↑ Back to docs](cw-out_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cw-out_c_docs.md)

### `while`

```
{
  while(ctx->buf) {
    struct cw_out_buf *next = ctx->buf->next;
```

[↑ Back to docs](cw-out_c_docs.md)

### `whole`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cw-out_c_docs.md)

### `without`

```
     * the preferred size. The default should always be to pass data
     * to the client as it comes without delay */
    *pmin_write = 0;
```

[↑ Back to docs](cw-out_c_docs.md)

### `wlen`

```
  size_t max_write, min_write;
  size_t wlen, nwritten;

```

[↑ Back to docs](cw-out_c_docs.md)

### `work`

```
      if(data->conn && data->conn->handler->flags & PROTOPT_NONETWORK) {
        /* Protocols that work without network cannot be paused. This is
    ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `write`

```
/**
 * OVERALL DESIGN of this client writer
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `writeheader`

```
    *pwcb = data->set.fwrite_header? data->set.fwrite_header :
             (data->set.writeheader? data->set.fwrite_func : NULL);
    *pwcb_data = da...
```

[↑ Back to docs](cw-out_c_docs.md)

### `writer`

```
/**
 * OVERALL DESIGN of this client writer
 *
```

[↑ Back to docs](cw-out_c_docs.md)

### `writes`

```
 *
 * In addition, the writer allows buffering of "small" body writes,
 * so client functions are called less often. That is only enabled on a
```

[↑ Back to docs](cw-out_c_docs.md)

### `writing`

```
    else if(nwritten != wlen) {
      failf(data, "Failure writing output to destination, "
            "passed %zu returned %zd", wlen, nwritten);
```

[↑ Back to docs](cw-out_c_docs.md)

### `written`

```
 * These callback may return `CURL_WRITEFUNC_PAUSE` to indicate that the
 * data had not been written and the whole transfer should stop receiving
 * ...
```

[↑ Back to docs](cw-out_c_docs.md)

### `wrote`

```
    Curl_set_in_callback(data, FALSE);
    CURL_TRC_WRITE(data, "cw_out, wrote %zu %s bytes -> %zu",
                   wlen, (otype == CW_OUT_BODY)? ...
```

[↑ Back to docs](cw-out_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cw-out_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cw-out_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
