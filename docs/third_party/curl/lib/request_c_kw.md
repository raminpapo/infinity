# Keywords Index: request.c

**Source:** `third_party/curl/lib/request.c`
**Total Keywords:** 312

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_c_docs.md)

### `Allow`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `abort`

```
CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted)
{
```

[↑ Back to docs](request_c_docs.md)

### `aborted`

```
CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted)
{
```

[↑ Back to docs](request_c_docs.md)

### `add`

```

static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
```

[↑ Back to docs](request_c_docs.md)

### `add_from_client`

```

static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
```

[↑ Back to docs](request_c_docs.md)

### `after`

```
    if(data->req.writebytecount)
      infof(data, "abort upload after having sent %" CURL_FORMAT_CURL_OFF_T
            " bytes", data->req.writebyte...
```

[↑ Back to docs](request_c_docs.md)

### `all`

```
  req->headerbytecount = 0;
  req->allheadercount =  0;
  req->deductheadercount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `allheadercount`

```
  req->headerbytecount = 0;
  req->allheadercount =  0;
  req->deductheadercount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `altsize`

```
    if(p) {
      size_t altsize = (size_t)strtoul(p, NULL, 10);
      if(altsize && altsize < blen)
```

[↑ Back to docs](request_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `as`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `assume`

```
  req->writebytecount = 0;
  req->header = TRUE; /* assume header */
  req->headerline = 0;
```

[↑ Back to docs](request_c_docs.md)

### `authneg`

```
  req->no_body = data->set.opt_no_body;
  req->authneg = FALSE;
  req->shutdown = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)


## B

### `BUFQ_OPT_SOFT_LIMIT`

```
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
                    BUFQ_OPT_SOFT_LIMIT);
    req->sendbuf_init = TRUE;
```

[↑ Back to docs](request_c_docs.md)

### `Buffer`

```
    /* Either we have a request body, or we could not send the complete
     * request in one go. Buffer the remainder and try to add as much
     * b...
```

[↑ Back to docs](request_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_c_docs.md)

### `bit`

```

  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
```

[↑ Back to docs](request_c_docs.md)

### `blen`

```
static CURLcode xfer_send(struct Curl_easy *data,
                          const char *buf, size_t blen,
                          size_t hds_len, si...
```

[↑ Back to docs](request_c_docs.md)

### `blocking`

```
    }
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
```

[↑ Back to docs](request_c_docs.md)

### `body`

```
  req->download_done = FALSE;
  req->ignorebody = FALSE;
  req->shutdown = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `body_bytes`

```
  if(data->set.max_send_speed) {
    size_t body_bytes = blen - hds_len;
    if((curl_off_t)body_bytes > data->set.max_send_speed)
```

[↑ Back to docs](request_c_docs.md)

### `body_len`

```
    if(*pnwritten > hds_len) {
      size_t body_len = *pnwritten - hds_len;
      Curl_debug(data, CURLINFO_DATA_OUT, (char *)buf + hds_len, body_len...
```

[↑ Back to docs](request_c_docs.md)

### `bodywritten`

```
#ifdef USE_HYPER
  req->bodywritten = FALSE;
#endif
```

[↑ Back to docs](request_c_docs.md)

### `bool`

```
CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted)
{
```

[↑ Back to docs](request_c_docs.md)

### `break`

```
    if(result)
      break;

```

[↑ Back to docs](request_c_docs.md)

### `buf`

```
#include "cfilters.h"
#include "dynbuf.h"
#include "doh.h"
```

[↑ Back to docs](request_c_docs.md)

### `buffer`

```
  if(!req->sendbuf_init) {
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
                    BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](request_c_docs.md)

### `buflen`

```
static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
                               CURL...
```

[↑ Back to docs](request_c_docs.md)

### `builds`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `bytecount`

```
  req->shutdown = FALSE;
  req->bytecount = 0;
  req->writebytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `bytes`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `CURLE_AGAIN`

```
    if(!Curl_bufq_is_empty(&data->req.sendbuf)) {
      return CURLE_AGAIN;
    }
```

[↑ Back to docs](request_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!data || !data->conn)
    return CURLE_FAILED_INIT;

```

[↑ Back to docs](request_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](request_c_docs.md)

### `CURLINFO_DATA_OUT`

```
      size_t body_len = *pnwritten - hds_len;
      Curl_debug(data, CURLINFO_DATA_OUT, (char *)buf + hds_len, body_len);
      data->req.writebytecou...
```

[↑ Back to docs](request_c_docs.md)

### `CURLINFO_HEADER_OUT`

```
    if(hds_len)
      Curl_debug(data, CURLINFO_HEADER_OUT, (char *)buf,
                 CURLMIN(hds_len, *pnwritten));
```

[↑ Back to docs](request_c_docs.md)

### `CURLMIN`

```
      Curl_debug(data, CURLINFO_HEADER_OUT, (char *)buf,
                 CURLMIN(hds_len, *pnwritten));
    if(*pnwritten > hds_len) {
```

[↑ Back to docs](request_c_docs.md)

### `CURL_DISABLE_COOKIES`

```
  req->newurl = NULL;
#ifndef CURL_DISABLE_COOKIES
  req->setcookies = 0;
```

[↑ Back to docs](request_c_docs.md)

### `CURL_DISABLE_DOH`

```

#ifndef CURL_DISABLE_DOH
  Curl_doh_close(data);
```

[↑ Back to docs](request_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
    if(data->req.writebytecount)
      infof(data, "abort upload after having sent %" CURL_FORMAT_CURL_OFF_T
            " bytes", data->req.writebyte...
```

[↑ Back to docs](request_c_docs.md)

### `CURL_SMALLREQSEND`

```
     */
    char *p = getenv("CURL_SMALLREQSEND");
    if(p) {
```

[↑ Back to docs](request_c_docs.md)

### `CURLcode`

```

CURLcode Curl_req_soft_reset(struct SingleRequest *req,
                             struct Curl_easy *data)
```

[↑ Back to docs](request_c_docs.md)

### `Can`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_free`

```
    if(data->set.upload_buffer_size != req->sendbuf.chunk_size) {
      Curl_bufq_free(&req->sendbuf);
      Curl_bufq_init2(&req->sendbuf, data->set....
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_init2`

```
  if(!req->sendbuf_init) {
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
                    BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(!Curl_bufq_is_empty(&data->req.sendbuf)) {
    result = req_send_buffer_flush(data);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_is_full`

```
  /* Fill our send buffer if more from client can be read. */
  if(!data->req.eos_read && !Curl_bufq_is_full(&data->req.sendbuf)) {
    ssize_t nread ...
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_peek`

```

  while(Curl_bufq_peek(&data->req.sendbuf, &buf, &blen)) {
    size_t nwritten, hds_len = CURLMIN(data->req.sendbuf_hds_len, blen);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_reset`

```
  else {
    Curl_bufq_reset(&req->sendbuf);
    if(data->set.upload_buffer_size != req->sendbuf.chunk_size) {
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_sipn`

```
  if(!data->req.eos_read && !Curl_bufq_is_full(&data->req.sendbuf)) {
    ssize_t nread = Curl_bufq_sipn(&data->req.sendbuf, 0,
                      ...
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_skip`

```

    Curl_bufq_skip(&data->req.sendbuf, nwritten);
    if(hds_len) {
```

[↑ Back to docs](request_c_docs.md)

### `Curl_bufq_write`

```
  ssize_t n;
  n = Curl_bufq_write(&data->req.sendbuf,
                      (const unsigned char *)buf, blen, &result);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_client_cleanup`

```
    Curl_bufq_free(&req->sendbuf);
  Curl_client_cleanup(data);

```

[↑ Back to docs](request_c_docs.md)

### `Curl_client_read`

```

  *err = Curl_client_read(data, (char *)buf, buflen, &nread, &eos);
  if(*err)
```

[↑ Back to docs](request_c_docs.md)

### `Curl_client_reset`

```
    (void)req_flush(data);
  Curl_client_reset(data);
  return CURLE_OK;
```

[↑ Back to docs](request_c_docs.md)

### `Curl_client_start`

```

  result = Curl_client_start(data);
  if(result)
```

[↑ Back to docs](request_c_docs.md)

### `Curl_creader_done`

```

  Curl_creader_done(data, data->req.upload_aborted);

```

[↑ Back to docs](request_c_docs.md)

### `Curl_creader_total_length`

```
  else if(!data->req.download_done)
    infof(data, Curl_creader_total_length(data)?
                "We are completely uploaded and fine" :
```

[↑ Back to docs](request_c_docs.md)

### `Curl_debug`

```
    if(hds_len)
      Curl_debug(data, CURLINFO_HEADER_OUT, (char *)buf,
                 CURLMIN(hds_len, *pnwritten));
```

[↑ Back to docs](request_c_docs.md)

### `Curl_doh_cleanup`

```
#ifndef CURL_DISABLE_DOH
  Curl_doh_cleanup(data);
#endif
```

[↑ Back to docs](request_c_docs.md)

### `Curl_doh_close`

```
#ifndef CURL_DISABLE_DOH
  Curl_doh_close(data);
#endif
```

[↑ Back to docs](request_c_docs.md)

### `Curl_dyn_len`

```
  buf = Curl_dyn_ptr(req);
  blen = Curl_dyn_len(req);
  if(!Curl_creader_total_length(data)) {
```

[↑ Back to docs](request_c_docs.md)

### `Curl_dyn_ptr`

```

  buf = Curl_dyn_ptr(req);
  blen = Curl_dyn_len(req);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_easy`

```
CURLcode Curl_req_soft_reset(struct SingleRequest *req,
                             struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_now`

```
{
  req->start = Curl_now();
  return Curl_req_soft_reset(req, data);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
      data->req.writebytecount += body_len;
      Curl_pgrsSetUploadCounter(data, data->req.writebytecount);
    }
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_abort_sending`

```

CURLcode Curl_req_abort_sending(struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_done`

```

CURLcode Curl_req_done(struct SingleRequest *req,
                       struct Curl_easy *data, bool aborted)
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_done_sending`

```

bool Curl_req_done_sending(struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_free`

```

void Curl_req_free(struct SingleRequest *req, struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_hard_reset`

```

void Curl_req_hard_reset(struct SingleRequest *req, struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_init`

```

void Curl_req_init(struct SingleRequest *req)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_send`

```

CURLcode Curl_req_send(struct Curl_easy *data, struct dynbuf *req)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_send_more`

```

    return Curl_req_send_more(data);
  }
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_soft_reset`

```

CURLcode Curl_req_soft_reset(struct SingleRequest *req,
                             struct Curl_easy *data)
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_start`

```

CURLcode Curl_req_start(struct SingleRequest *req,
                        struct Curl_easy *data)
```

[↑ Back to docs](request_c_docs.md)

### `Curl_req_want_send`

```

bool Curl_req_want_send(struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `Curl_safefree`

```
   * free this safely without leaks. */
  Curl_safefree(req->p.ftp);
  Curl_safefree(req->newurl);
```

[↑ Back to docs](request_c_docs.md)

### `Curl_xfer_send`

```

  result = Curl_xfer_send(data, buf, blen, pnwritten);
  if(!result && *pnwritten) {
```

[↑ Back to docs](request_c_docs.md)

### `Curl_xfer_send_close`

```

  return Curl_xfer_send_close(data);
}
```

[↑ Back to docs](request_c_docs.md)

### `Curl_xfer_send_shutdown`

```
      bool done;
      result = Curl_xfer_send_shutdown(data, &done);
      if(result)
```

[↑ Back to docs](request_c_docs.md)

### `can`

```

  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
```

[↑ Back to docs](request_c_docs.md)

### `cfilters`

```
#include "urldata.h"
#include "cfilters.h"
#include "dynbuf.h"
```

[↑ Back to docs](request_c_docs.md)

### `char`

```
static CURLcode xfer_send(struct Curl_easy *data,
                          const char *buf, size_t blen,
                          size_t hds_len, si...
```

[↑ Back to docs](request_c_docs.md)

### `chunk`

```
    Curl_bufq_reset(&req->sendbuf);
    if(data->set.upload_buffer_size != req->sendbuf.chunk_size) {
      Curl_bufq_free(&req->sendbuf);
```

[↑ Back to docs](request_c_docs.md)

### `chunk_size`

```
    Curl_bufq_reset(&req->sendbuf);
    if(data->set.upload_buffer_size != req->sendbuf.chunk_size) {
      Curl_bufq_free(&req->sendbuf);
```

[↑ Back to docs](request_c_docs.md)

### `client`

```

  result = Curl_client_start(data);
  if(result)
```

[↑ Back to docs](request_c_docs.md)

### `complete`

```
  else if(data->req.writebytecount)
    infof(data, "upload completely sent off: %" CURL_FORMAT_CURL_OFF_T
          " bytes", data->req.writebytecoun...
```

[↑ Back to docs](request_c_docs.md)

### `completely`

```
  else if(data->req.writebytecount)
    infof(data, "upload completely sent off: %" CURL_FORMAT_CURL_OFF_T
          " bytes", data->req.writebytecoun...
```

[↑ Back to docs](request_c_docs.md)

### `conn`

```

  if(!data || !data->conn)
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](request_c_docs.md)

### `const`

```
static CURLcode xfer_send(struct Curl_easy *data,
                          const char *buf, size_t blen,
                          size_t hds_len, si...
```

[↑ Back to docs](request_c_docs.md)

### `content_range`

```
  req->header = FALSE;
  req->content_range = FALSE;
  req->download_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `could`

```
    }
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
```

[↑ Back to docs](request_c_docs.md)

### `count`

```
  req->shutdown = FALSE;
  req->bytecount = 0;
  req->writebytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](request_c_docs.md)

### `curl_off_t`

```
    size_t body_bytes = blen - hds_len;
    if((curl_off_t)body_bytes > data->set.max_send_speed)
      blen = hds_len + (size_t)data->set.max_send_sp...
```

[↑ Back to docs](request_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](request_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_c_docs.md)

### `curltime`

```
{
  struct curltime t0 = {0, 0};

```

[↑ Back to docs](request_c_docs.md)


## D

### `DEBUGASSERT`

```
{
  DEBUGASSERT(!data->req.upload_done);
  data->req.upload_done = TRUE;
```

[↑ Back to docs](request_c_docs.md)

### `DEBUGBUILD`

```
  *pnwritten = 0;
#ifdef DEBUGBUILD
  {
```

[↑ Back to docs](request_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_c_docs.md)

### `data`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](request_c_docs.md)

### `debug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](request_c_docs.md)

### `deductheadercount`

```
  req->allheadercount =  0;
  req->deductheadercount = 0;

```

[↑ Back to docs](request_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `directly`

```
  if(!Curl_creader_total_length(data)) {
    /* Request without body. Try to send directly from the buf given. */
    data->req.eos_read = TRUE;
```

[↑ Back to docs](request_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `does`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `doh`

```
#include "dynbuf.h"
#include "doh.h"
#include "multiif.h"
```

[↑ Back to docs](request_c_docs.md)

### `done`

```

  req->done = FALSE;
  req->upload_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `download_done`

```
  req->upload_done = FALSE;
  req->download_done = FALSE;
  req->ignorebody = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `dynbuf`

```
#include "cfilters.h"
#include "dynbuf.h"
#include "doh.h"
```

[↑ Back to docs](request_c_docs.md)


## E

### `Either`

```
  if(blen) {
    /* Either we have a request body, or we could not send the complete
     * request in one go. Buffer the remainder and try to add as ...
```

[↑ Back to docs](request_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_c_docs.md)

### `else`

```
  }
  else {
    Curl_bufq_reset(&req->sendbuf);
```

[↑ Back to docs](request_c_docs.md)

### `endif`

```
  Curl_doh_close(data);
#endif
  /* Can no longer memset() this struct as we need to keep some state */
```

[↑ Back to docs](request_c_docs.md)

### `eos`

```
  req->download_done = FALSE;
  req->eos_written = FALSE;
  req->eos_read = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `eos_read`

```
  req->eos_written = FALSE;
  req->eos_read = FALSE;
  req->upload_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `eos_written`

```
  req->download_done = FALSE;
  req->eos_written = FALSE;
  req->eos_read = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `err`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_c_docs.md)


## F

### `FALSE`

```

  req->done = FALSE;
  req->upload_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `Fill`

```

  /* Fill our send buffer if more from client can be read. */
  if(!data->req.eos_read && !Curl_bufq_is_full(&data->req.sendbuf)) {
```

[↑ Back to docs](request_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](request_c_docs.md)

### `fine`

```
    infof(data, Curl_creader_total_length(data)?
                "We are completely uploaded and fine" :
                "Request completely sent off"...
```

[↑ Back to docs](request_c_docs.md)

### `flush`

```

static CURLcode req_flush(struct Curl_easy *data);

```

[↑ Back to docs](request_c_docs.md)

### `force`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `free`

```
    if(data->set.upload_buffer_size != req->sendbuf.chunk_size) {
      Curl_bufq_free(&req->sendbuf);
      Curl_bufq_init2(&req->sendbuf, data->set....
```

[↑ Back to docs](request_c_docs.md)

### `from`

```

static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
```

[↑ Back to docs](request_c_docs.md)

### `ftp`

```
   * free this safely without leaks. */
  Curl_safefree(req->p.ftp);
  Curl_safefree(req->newurl);
```

[↑ Back to docs](request_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](request_c_docs.md)


## G

### `getenv`

```
     */
    char *p = getenv("CURL_SMALLREQSEND");
    if(p) {
```

[↑ Back to docs](request_c_docs.md)

### `getheader`

```
  req->upload_chunky = FALSE;
  req->getheader = FALSE;
  req->no_body = data->set.opt_no_body;
```

[↑ Back to docs](request_c_docs.md)

### `given`

```
  if(!Curl_creader_total_length(data)) {
    /* Request without body. Try to send directly from the buf given. */
    data->req.eos_read = TRUE;
```

[↑ Back to docs](request_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `having`

```
    if(data->req.writebytecount)
      infof(data, "abort upload after having sent %" CURL_FORMAT_CURL_OFF_T
            " bytes", data->req.writebyte...
```

[↑ Back to docs](request_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_c_docs.md)

### `hds_len`

```
                          const char *buf, size_t blen,
                          size_t hds_len, size_t *pnwritten)
{
```

[↑ Back to docs](request_c_docs.md)

### `header`

```
  req->writebytecount = 0;
  req->header = TRUE; /* assume header */
  req->headerline = 0;
```

[↑ Back to docs](request_c_docs.md)

### `headerbytecount`

```
  req->headerline = 0;
  req->headerbytecount = 0;
  req->allheadercount =  0;
```

[↑ Back to docs](request_c_docs.md)

### `headerline`

```
  req->header = TRUE; /* assume header */
  req->headerline = 0;
  req->headerbytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `headers`

```
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
  if(data->set...
```

[↑ Back to docs](request_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `http_bodyless`

```
  req->ignorebody = FALSE;
  req->http_bodyless = FALSE;
  req->chunk = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `httpcode`

```
  req->offset = 0;
  req->httpcode = 0;
  req->keepon = 0;
```

[↑ Back to docs](request_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_c_docs.md)

### `ifdef`

```
  req->shutdown = FALSE;
#ifdef USE_HYPER
  req->bodywritten = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_DOH
  Curl_doh_close(data);
```

[↑ Back to docs](request_c_docs.md)

### `ignore_cl`

```
  req->chunk = FALSE;
  req->ignore_cl = FALSE;
  req->upload_chunky = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `ignorebody`

```
  req->download_done = FALSE;
  req->ignorebody = FALSE;
  req->shutdown = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_c_docs.md)

### `infof`

```
    if(data->req.writebytecount)
      infof(data, "abort upload after having sent %" CURL_FORMAT_CURL_OFF_T
            " bytes", data->req.writebyte...
```

[↑ Back to docs](request_c_docs.md)

### `initial`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)


## K

### `KEEP_SEND`

```
  data->req.upload_done = TRUE;
  data->req.keepon &= ~(KEEP_SEND|KEEP_SEND_TIMED); /* we are done sending */

```

[↑ Back to docs](request_c_docs.md)

### `KEEP_SEND_TIMED`

```
  data->req.upload_done = TRUE;
  data->req.keepon &= ~(KEEP_SEND|KEEP_SEND_TIMED); /* we are done sending */

```

[↑ Back to docs](request_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](request_c_docs.md)

### `keep`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)

### `keepon`

```
  req->httpcode = 0;
  req->keepon = 0;
  req->upgr101 = UPGR101_INIT;
```

[↑ Back to docs](request_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](request_c_docs.md)

### `leaks`

```
  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
  Curl_safefree(req->p.ftp);
```

[↑ Back to docs](request_c_docs.md)

### `leave`

```
    }
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
```

[↑ Back to docs](request_c_docs.md)

### `left`

```
     * request in one go. Buffer the remainder and try to add as much
     * body bytes as room is left in the buffer. Then flush. */
    result = req...
```

[↑ Back to docs](request_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `limits`

```
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
    if(nwritten < blen)
```

[↑ Back to docs](request_c_docs.md)

### `location`

```
  req->timeofdoc = 0;
  req->location = NULL;
  req->newurl = NULL;
```

[↑ Back to docs](request_c_docs.md)

### `logic`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `longer`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)


## M

### `Make`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `Maybe`

```
    }
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
```

[↑ Back to docs](request_c_docs.md)

### `max`

```
  req->size = -1;
  req->maxdownload = -1;
  req->bytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `max_send_speed`

```
     speed says. The headers do not count to the max speed. */
  if(data->set.max_send_speed) {
    size_t body_bytes = blen - hds_len;
```

[↑ Back to docs](request_c_docs.md)

### `maxdownload`

```
  req->size = -1;
  req->maxdownload = -1;
  req->bytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](request_c_docs.md)

### `memset`

```
{
  memset(req, 0, sizeof(*req));
}
```

[↑ Back to docs](request_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `more`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `much`

```
    /* Either we have a request body, or we could not send the complete
     * request in one go. Buffer the remainder and try to add as much
     * b...
```

[↑ Back to docs](request_c_docs.md)

### `multiif`

```
#include "doh.h"
#include "multiif.h"
#include "progress.h"
```

[↑ Back to docs](request_c_docs.md)


## N

### `NULL`

```
  req->timeofdoc = 0;
  req->location = NULL;
  req->newurl = NULL;
```

[↑ Back to docs](request_c_docs.md)

### `need`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)

### `network`

```
    }
    /* leave if we could not send all. Maybe network blocking or
     * speed limits on transfer */
```

[↑ Back to docs](request_c_docs.md)

### `newurl`

```
  Curl_safefree(req->p.ftp);
  Curl_safefree(req->newurl);
  Curl_client_reset(data);
```

[↑ Back to docs](request_c_docs.md)

### `no_body`

```
  req->getheader = FALSE;
  req->no_body = data->set.opt_no_body;
  req->authneg = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `not`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `nread`

```
  struct Curl_easy *data = reader_ctx;
  size_t nread;
  bool eos;
```

[↑ Back to docs](request_c_docs.md)

### `nwritten`

```
                          const char *buf, size_t blen,
                          size_t hds_len, size_t *pnwritten)
{
```

[↑ Back to docs](request_c_docs.md)


## O

### `off`

```
  req->headerline = 0;
  req->offset = 0;
  req->httpcode = 0;
```

[↑ Back to docs](request_c_docs.md)

### `offset`

```
  req->headerline = 0;
  req->offset = 0;
  req->httpcode = 0;
```

[↑ Back to docs](request_c_docs.md)

### `one`

```

  req->done = FALSE;
  req->upload_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `opt_no_body`

```
  req->getheader = FALSE;
  req->no_body = data->set.opt_no_body;
  req->authneg = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](request_c_docs.md)

### `our`

```

  /* Fill our send buffer if more from client can be read. */
  if(!data->req.eos_read && !Curl_bufq_is_full(&data->req.sendbuf)) {
```

[↑ Back to docs](request_c_docs.md)

### `override`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](request_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_c_docs.md)

### `pnwritten`

```
                          const char *buf, size_t blen,
                          size_t hds_len, size_t *pnwritten)
{
```

[↑ Back to docs](request_c_docs.md)

### `progress`

```
#include "multiif.h"
#include "progress.h"
#include "request.h"
```

[↑ Back to docs](request_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)


## R

### `Request`

```

void Curl_req_init(struct SingleRequest *req)
{
```

[↑ Back to docs](request_c_docs.md)

### `read`

```
  req->eos_written = FALSE;
  req->eos_read = FALSE;
  req->upload_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `reader_ctx`

```

static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
```

[↑ Back to docs](request_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `rely`

```
    return result;
  /* We rely on a SOFTLIMIT on sendbuf, so it can take all data in */
  DEBUGASSERT((size_t)n == blen);
```

[↑ Back to docs](request_c_docs.md)

### `remainder`

```
    /* Either we have a request body, or we could not send the complete
     * request in one go. Buffer the remainder and try to add as much
     * b...
```

[↑ Back to docs](request_c_docs.md)

### `req`

```
#include "progress.h"
#include "request.h"
#include "sendf.h"
```

[↑ Back to docs](request_c_docs.md)

### `req_flush`

```

static CURLcode req_flush(struct Curl_easy *data);

```

[↑ Back to docs](request_c_docs.md)

### `req_send_buffer_add`

```

static CURLcode req_send_buffer_add(struct Curl_easy *data,
                                    const char *buf, size_t blen,
```

[↑ Back to docs](request_c_docs.md)

### `req_send_buffer_flush`

```

static CURLcode req_send_buffer_flush(struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `req_set_upload_done`

```

static CURLcode req_set_upload_done(struct Curl_easy *data)
{
```

[↑ Back to docs](request_c_docs.md)

### `request`

```
#include "progress.h"
#include "request.h"
#include "sendf.h"
```

[↑ Back to docs](request_c_docs.md)

### `result`

```
{
  CURLcode result;

```

[↑ Back to docs](request_c_docs.md)

### `return`

```
  if(result)
    return result;

```

[↑ Back to docs](request_c_docs.md)

### `room`

```
     * request in one go. Buffer the remainder and try to add as much
     * body bytes as room is left in the buffer. Then flush. */
    result = req...
```

[↑ Back to docs](request_c_docs.md)


## S

### `SOFTLIMIT`

```
    return result;
  /* We rely on a SOFTLIMIT on sendbuf, so it can take all data in */
  DEBUGASSERT((size_t)n == blen);
```

[↑ Back to docs](request_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](request_c_docs.md)

### `SingleRequest`

```

void Curl_req_init(struct SingleRequest *req)
{
```

[↑ Back to docs](request_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](request_c_docs.md)

### `safely`

```
  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
  Curl_safefree(req->p.ftp);
```

[↑ Back to docs](request_c_docs.md)

### `says`

```
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
  if(data->set...
```

[↑ Back to docs](request_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `send`

```
#include "request.h"
#include "sendf.h"
#include "transfer.h"
```

[↑ Back to docs](request_c_docs.md)

### `sendbuf`

```

  if(!req->sendbuf_init) {
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
```

[↑ Back to docs](request_c_docs.md)

### `sendbuf_hds_len`

```
  while(Curl_bufq_peek(&data->req.sendbuf, &buf, &blen)) {
    size_t nwritten, hds_len = CURLMIN(data->req.sendbuf_hds_len, blen);
    result = xfer_...
```

[↑ Back to docs](request_c_docs.md)

### `sendbuf_init`

```

  if(!req->sendbuf_init) {
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
```

[↑ Back to docs](request_c_docs.md)

### `sendf`

```
#include "request.h"
#include "sendf.h"
#include "transfer.h"
```

[↑ Back to docs](request_c_docs.md)

### `sending`

```
  data->req.upload_done = TRUE;
  data->req.keepon &= ~(KEEP_SEND|KEEP_SEND_TIMED); /* we are done sending */

```

[↑ Back to docs](request_c_docs.md)

### `sends`

```
    /* Allow debug builds to override this logic to force short initial
       sends
     */
```

[↑ Back to docs](request_c_docs.md)

### `sent`

```
    if(data->req.writebytecount)
      infof(data, "abort upload after having sent %" CURL_FORMAT_CURL_OFF_T
            " bytes", data->req.writebyte...
```

[↑ Back to docs](request_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](request_c_docs.md)

### `setcookies`

```
#ifndef CURL_DISABLE_COOKIES
  req->setcookies = 0;
#endif
```

[↑ Back to docs](request_c_docs.md)

### `short`

```
  {
    /* Allow debug builds to override this logic to force short initial
       sends
```

[↑ Back to docs](request_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `shutdown`

```
  req->ignorebody = FALSE;
  req->shutdown = FALSE;
  req->bytecount = 0;
```

[↑ Back to docs](request_c_docs.md)

### `size`

```
{
  memset(req, 0, sizeof(*req));
}
```

[↑ Back to docs](request_c_docs.md)

### `size_t`

```
static CURLcode xfer_send(struct Curl_easy *data,
                          const char *buf, size_t blen,
                          size_t hds_len, si...
```

[↑ Back to docs](request_c_docs.md)

### `sizeof`

```
{
  memset(req, 0, sizeof(*req));
}
```

[↑ Back to docs](request_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `some`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)

### `speed`

```
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
  if(data->set...
```

[↑ Back to docs](request_c_docs.md)

### `ssize_t`

```

static ssize_t add_from_client(void *reader_ctx,
                               unsigned char *buf, size_t buflen,
```

[↑ Back to docs](request_c_docs.md)

### `start`

```

  result = Curl_client_start(data);
  if(result)
```

[↑ Back to docs](request_c_docs.md)

### `state`

```
#endif
  /* Can no longer memset() this struct as we need to keep some state */
  req->size = -1;
```

[↑ Back to docs](request_c_docs.md)

### `static`

```

static CURLcode req_flush(struct Curl_easy *data);

```

[↑ Back to docs](request_c_docs.md)

### `strtoul`

```
    if(p) {
      size_t altsize = (size_t)strtoul(p, NULL, 10);
      if(altsize && altsize < blen)
```

[↑ Back to docs](request_c_docs.md)

### `struct`

```

void Curl_req_init(struct SingleRequest *req)
{
```

[↑ Back to docs](request_c_docs.md)

### `sure`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)


## T

### `TRUE`

```
  req->writebytecount = 0;
  req->header = TRUE; /* assume header */
  req->headerline = 0;
```

[↑ Back to docs](request_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `Then`

```
     * request in one go. Buffer the remainder and try to add as much
     * body bytes as room is left in the buffer. Then flush. */
    result = req...
```

[↑ Back to docs](request_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `Try`

```
  if(!Curl_creader_total_length(data)) {
    /* Request without body. Try to send directly from the buf given. */
    data->req.eos_read = TRUE;
```

[↑ Back to docs](request_c_docs.md)

### `take`

```
    return result;
  /* We rely on a SOFTLIMIT on sendbuf, so it can take all data in */
  DEBUGASSERT((size_t)n == blen);
```

[↑ Back to docs](request_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `than`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)

### `timeofdoc`

```
  req->upgr101 = UPGR101_INIT;
  req->timeofdoc = 0;
  req->location = NULL;
```

[↑ Back to docs](request_c_docs.md)

### `transfer`

```
#include "sendf.h"
#include "transfer.h"
#include "url.h"
```

[↑ Back to docs](request_c_docs.md)

### `try`

```
    /* Either we have a request body, or we could not send the complete
     * request in one go. Buffer the remainder and try to add as much
     * b...
```

[↑ Back to docs](request_c_docs.md)


## U

### `UPGR101_INIT`

```
  req->keepon = 0;
  req->upgr101 = UPGR101_INIT;
  req->timeofdoc = 0;
```

[↑ Back to docs](request_c_docs.md)

### `USE_HYPER`

```
  req->shutdown = FALSE;
#ifdef USE_HYPER
  req->bodywritten = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `ugly`

```

  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
```

[↑ Back to docs](request_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](request_c_docs.md)

### `union`

```

  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
```

[↑ Back to docs](request_c_docs.md)

### `unsigned`

```
  CURLcode result = CURLE_OK;
  const unsigned char *buf;
  size_t blen;
```

[↑ Back to docs](request_c_docs.md)

### `upgr101`

```
  req->keepon = 0;
  req->upgr101 = UPGR101_INIT;
  req->timeofdoc = 0;
```

[↑ Back to docs](request_c_docs.md)

### `upload`

```
  req->done = FALSE;
  req->upload_done = FALSE;
  req->download_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `upload_aborted`

```
  req->upload_done = FALSE;
  req->upload_aborted = FALSE;
  req->ignorebody = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `upload_buffer_size`

```
  if(!req->sendbuf_init) {
    Curl_bufq_init2(&req->sendbuf, data->set.upload_buffer_size, 1,
                    BUFQ_OPT_SOFT_LIMIT);
```

[↑ Back to docs](request_c_docs.md)

### `upload_chunky`

```
  req->ignore_cl = FALSE;
  req->upload_chunky = FALSE;
  req->getheader = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `upload_done`

```
  req->done = FALSE;
  req->upload_done = FALSE;
  req->download_done = FALSE;
```

[↑ Back to docs](request_c_docs.md)

### `uploaded`

```
    infof(data, Curl_creader_total_length(data)?
                "We are completely uploaded and fine" :
                "Request completely sent off"...
```

[↑ Back to docs](request_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](request_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "cfilters.h"
```

[↑ Back to docs](request_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)


## V

### `void`

```

void Curl_req_init(struct SingleRequest *req)
{
```

[↑ Back to docs](request_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](request_c_docs.md)

### `what`

```
#endif
  /* Make sure this does not send more body bytes than what the max send
     speed says. The headers do not count to the max speed. */
```

[↑ Back to docs](request_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](request_c_docs.md)

### `while`

```

  while(Curl_bufq_peek(&data->req.sendbuf, &buf, &blen)) {
    size_t nwritten, hds_len = CURLMIN(data->req.sendbuf_hds_len, blen);
```

[↑ Back to docs](request_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](request_c_docs.md)

### `without`

```
  /* This is a bit ugly. `req->p` is a union and we assume we can
   * free this safely without leaks. */
  Curl_safefree(req->p.ftp);
```

[↑ Back to docs](request_c_docs.md)

### `writebytecount`

```
  req->bytecount = 0;
  req->writebytecount = 0;
  req->header = TRUE; /* assume header */
```

[↑ Back to docs](request_c_docs.md)


## X

### `xfer_send`

```

static CURLcode xfer_send(struct Curl_easy *data,
                          const char *buf, size_t blen,
```

[↑ Back to docs](request_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](request_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](request_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
