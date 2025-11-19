# Keywords Index: sendf.c

**Source:** `third_party/curl/lib/sendf.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_c_docs.md)

### `ASCII`

```
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
           bump infilesize f...
```

[↑ Back to docs](sendf_c_docs.md)

### `All`

```

  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
```

[↑ Back to docs](sendf_c_docs.md)

### `aborted`

```
  case CURL_READFUNC_ABORT:
    failf(data, "operation aborted by callback");
    *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `aborts`

```
        /* this checks for greater-than only to make sure that the
           CURL_READFUNC_ABORT return code still aborts */
        failf(data, "Cou...
```

[↑ Back to docs](sendf_c_docs.md)

### `above`

```

    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
```

[↑ Back to docs](sendf_c_docs.md)

### `actually`

```
      /* protocols that work without network cannot be paused. This is
         actually only FILE:// just now, and it cannot pause since the transfer...
```

[↑ Back to docs](sendf_c_docs.md)

### `actuallyread`

```
        curlx_sotouz(offset - passed);
      size_t actuallyread;

```

[↑ Back to docs](sendf_c_docs.md)

### `add`

```
    return result;
  result = Curl_cwriter_add(data, writer);
  if(result) {
```

[↑ Back to docs](sendf_c_docs.md)

### `added`

```
        /* we are here only because FTP is in ASCII mode...
           bump infilesize for the LF we just added */
        data->state.infilesize++;
```

[↑ Back to docs](sendf_c_docs.md)

### `after`

```

  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
```

[↑ Back to docs](sendf_c_docs.md)

### `all`

```

/* Curl_client_write() sends data to the write callback(s)

```

[↑ Back to docs](sendf_c_docs.md)

### `allowed`

```
  if(limit != -1) {
    /* How much more are we allowed to write? */
    curl_off_t remain_diff;
```

[↑ Back to docs](sendf_c_docs.md)

### `allows`

```
   * bytes are passed here.
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */
```

[↑ Back to docs](sendf_c_docs.md)

### `already`

```
  if(data->req.rewind_read) {
    /* already requested */
    CURL_TRC_READ(data, "client_reset, will rewind reader");
```

[↑ Back to docs](sendf_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `although`

```
  if(data->req.no_body && nbytes > 0) {
    /* BODY arrives although we want none, bail out */
    streamclose(data->conn, "ignoring body");
```

[↑ Back to docs](sendf_c_docs.md)

### `anchor`

```
  CURLcode result;
  struct Curl_cwriter **anchor = &data->req.writer_stack;

```

[↑ Back to docs](sendf_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `any`

```

  /* Determine if we see any bytes in excess to what is allowed.
   * We write the allowed bytes and handle excess further below.
```

[↑ Back to docs](sendf_c_docs.md)

### `applied`

```
  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
   * bytes ...
```

[↑ Back to docs](sendf_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)

### `arrives`

```
  if(data->req.no_body && nbytes > 0) {
    /* BODY arrives although we want none, bail out */
    streamclose(data->conn, "ignoring body");
```

[↑ Back to docs](sendf_c_docs.md)

### `asked`

```
         is not done using the "normal" procedure. */
      failf(data, "Read callback asked for PAUSE when not supported");
      return CURLE_READ_E...
```

[↑ Back to docs](sendf_c_docs.md)

### `attempt`

```
    /* If no CURLOPT_READFUNCTION is used, we know that we operate on a
       given FILE * stream and we can actually attempt to rewind that
       o...
```

[↑ Back to docs](sendf_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `away`

```
    if(!nread || !memchr(buf, '\n', nread)) {
      /* nothing to convert, return this right away */
      if(ctx->read_eos)
```

[↑ Back to docs](sendf_c_docs.md)


## B

### `BIT`

```
  struct Curl_cwriter super;
  BIT(started_response);
};
```

[↑ Back to docs](sendf_c_docs.md)

### `BODY`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  (void)data;
  Curl_bufq_init2(&ctx->buf, (16 * 1024), 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](sendf_c_docs.md)

### `Body`

```

   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
```

[↑ Back to docs](sendf_c_docs.md)

### `bail`

```
  if(data->req.no_body && nbytes > 0) {
    /* BODY arrives although we want none, bail out */
    streamclose(data->conn, "ignoring body");
```

[↑ Back to docs](sendf_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_c_docs.md)

### `because`

```
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
           bump infilesize f...
```

[↑ Back to docs](sendf_c_docs.md)

### `been`

```
  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
   * bytes ...
```

[↑ Back to docs](sendf_c_docs.md)

### `before`

```
    if(reader->crt->needs_rewind(data, reader)) {
      CURL_TRC_READ(data, "client reader needs rewind before next request");
      return TRUE;
```

[↑ Back to docs](sendf_c_docs.md)

### `below`

```
  /* Determine if we see any bytes in excess to what is allowed.
   * We write the allowed bytes and handle excess further below.
   * This gives dete...
```

[↑ Back to docs](sendf_c_docs.md)

### `bit`

```

   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
```

[↑ Back to docs](sendf_c_docs.md)

### `blen`

```
CURLcode Curl_client_write(struct Curl_easy *data,
                           int type, const char *buf, size_t blen)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `body`

```

static size_t get_max_body_write_len(struct Curl_easy *data, curl_off_t limit)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `bodywritten`

```
#ifdef USE_HYPER
  data->req.bodywritten = TRUE;
#endif
```

[↑ Back to docs](sendf_c_docs.md)

### `boffset`

```
  struct cr_buf_ctx *ctx = reader->ctx;
  size_t boffset;

```

[↑ Back to docs](sendf_c_docs.md)

### `bool`

```

bool Curl_creader_will_rewind(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `break`

```
    ctx->seen_eos = TRUE;
    break;

```

[↑ Back to docs](sendf_c_docs.md)

### `buf`

```
CURLcode Curl_client_write(struct Curl_easy *data,
                           int type, const char *buf, size_t blen)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `buffer`

```
   * We write the allowed bytes and handle excess further below.
   * This gives deterministic BODY writes on varying buffer receive
   * lengths. */
```

[↑ Back to docs](sendf_c_docs.md)

### `bufq`

```
  struct Curl_creader super;
  struct bufq buf;
  BIT(read_eos);  /* we read an EOS from the next reader */
```

[↑ Back to docs](sendf_c_docs.md)

### `bump`

```
        /* we are here only because FTP is in ASCII mode...
           bump infilesize for the LF we just added */
        data->state.infilesize++;
```

[↑ Back to docs](sendf_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_c_docs.md)

### `bytecount`

```

  data->req.bytecount = 0;
  data->req.headerline = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `bytes`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes)
{
```

[↑ Back to docs](sendf_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `CLIENTWRITE_CONNECT`

```
  size_t nwrite, excess_len = 0;
  bool is_connect = !!(type & CLIENTWRITE_CONNECT);

```

[↑ Back to docs](sendf_c_docs.md)

### `CLIENTWRITE_EOS`

```
  DEBUGASSERT(!(type & CLIENTWRITE_BODY) ||
              ((type & ~(CLIENTWRITE_BODY|CLIENTWRITE_EOS)) == 0));
  /* INFO is only INFO (with optional ...
```

[↑ Back to docs](sendf_c_docs.md)

### `CLIENTWRITE_HEADER`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `CLIENTWRITE_INFO`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    ctx->errored = TRUE;
    ctx->error_result = CURLE_ABORTED_BY_CALLBACK;
    return CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
          data->set.max_filesize, data->req.bytecount);
    return CURLE_FILESIZE_EXCEEDED;
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_OK`

```
    struct Curl_creader *r = data->req.reader_stack;
    CURLcode result = CURLE_OK;

```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  struct Curl_cwriter *writer = NULL;
  CURLcode result = CURLE_OUT_OF_MEMORY;
  void *p;
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
            " bytes missing", data->req.maxdownload - data->req.bytecount);
      return CURLE_PARTIAL_FILE;
    }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_READ_ERROR`

```
  if(!reader)
    return CURLE_READ_ERROR;
  return reader->crt->do_read(data, reader, buf, blen, nread, eos);
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_SEND_FAIL_REWIND`

```
      failf(data, "seek callback returned error %d", (int)err);
      return CURLE_SEND_FAIL_REWIND;
    }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
      return CURLE_OK;
    return CURLE_WEIRD_SERVER_REPLY;
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLE_WRITE_ERROR`

```
  if(!writer)
    return CURLE_WRITE_ERROR;
  return writer->cwt->do_write(data, writer, type, buf, nbytes);
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLINFO_DATA_IN`

```
  if(type & CLIENTWRITE_BODY && data->set.verbose && !data->req.ignorebody) {
    Curl_debug(data, CURLINFO_DATA_IN, (char *)buf, nbytes);
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLIOCMD_RESTARTREAD`

```
    Curl_set_in_callback(data, true);
    err = (data->set.ioctl_func)(data, CURLIOCMD_RESTARTREAD,
                                 data->set.ioctl_c...
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLOPT_READFUNCTION`

```
  else {
    /* If no CURLOPT_READFUNCTION is used, we know that we operate on a
       given FILE * stream and we can actually attempt to rewind that
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_CR_CLIENT`

```
  DEBUGASSERT(r->crt);
  DEBUGASSERT(r->phase == CURL_CR_CLIENT);
  DEBUGASSERT(!data->req.reader_stack);
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_CR_CONTENT_ENCODE`

```
  result = Curl_creader_create(&reader, data, &cr_lc,
                               CURL_CR_CONTENT_ENCODE);
  if(!result)
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_CW_CLIENT`

```
  result = Curl_cwriter_create(&data->req.writer_stack,
                               data, &Curl_cwt_out, CURL_CW_CLIENT);
  if(result)
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_CW_PROTOCOL`

```
};
/* Download client writer in phase CURL_CW_PROTOCOL that
 * sees the "real" download body data. */
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_CW_RAW`

```

/* RAW client writer in phase CURL_CW_RAW that
 * enabled tracing of raw data. */
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_DO_LINEEND_CONV`

```
  if(clen && (data->set.crlf
#ifdef CURL_DO_LINEEND_CONV
     || data->state.prefer_ascii
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
       (data->req.maxdownload > data->req.bytecount)) {
      failf(data, "end of response with %" CURL_FORMAT_CURL_OFF_T
            " bytes missing"...
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_READFUNC_ABORT`

```

  case CURL_READFUNC_ABORT:
    failf(data, "operation aborted by callback");
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_READFUNC_PAUSE`

```

  case CURL_READFUNC_PAUSE:
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_SEEKFUNC_CANTSEEK`

```
  struct cr_in_ctx *ctx = reader->ctx;
  int seekerr = CURL_SEEKFUNC_CANTSEEK;

```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_SEEKFUNC_OK`

```

  if(seekerr != CURL_SEEKFUNC_OK) {
    curl_off_t passed = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_TRC_READ`

```
    /* already requested */
    CURL_TRC_READ(data, "client_reset, will rewind reader");
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `CURL_TRC_WRITE`

```
  result = Curl_cwriter_write(data, data->req.writer_stack, type, buf, blen);
  CURL_TRC_WRITE(data, "client_write(type=%x, len=%zu) -> %d",
         ...
```

[↑ Back to docs](sendf_c_docs.md)

### `CURLcode`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `Could`

```
    if(seekerr != CURL_SEEKFUNC_CANTSEEK) {
      failf(data, "Could not seek stream");
      return CURLE_READ_ERROR;
```

[↑ Back to docs](sendf_c_docs.md)

### `Create`

```

/* Create an unencoding writer stage using the given handler. */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_bufq_cread`

```
  *peos = FALSE;
  result = Curl_bufq_cread(&ctx->buf, buf, blen, pnread);
  if(!result && ctx->read_eos && Curl_bufq_is_empty(&ctx->buf)) {
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_bufq_cwrite`

```
      /* on a soft limit bufq, we do not need to check length */
      result = Curl_bufq_cwrite(&ctx->buf, buf + start, i - start, &n);
      if(!res...
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_bufq_free`

```
  (void)data;
  Curl_bufq_free(&ctx->buf);
}
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_bufq_init2`

```
  (void)data;
  Curl_bufq_init2(&ctx->buf, (16 * 1024), 1, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_bufq_is_empty`

```

  if(Curl_bufq_is_empty(&ctx->buf)) {
    if(ctx->read_eos) {
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_client_cleanup`

```

void Curl_client_cleanup(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_client_read`

```

CURLcode Curl_client_read(struct Curl_easy *data, char *buf, size_t blen,
                          size_t *nread, bool *eos)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_client_reset`

```

void Curl_client_reset(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_client_start`

```

CURLcode Curl_client_start(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_client_write`

```

/* Curl_client_write() sends data to the write callback(s)

```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader`

```
{
  struct Curl_creader *reader = data->req.reader_stack;
  while(reader) {
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_add`

```
  if(!result)
    result = Curl_creader_add(data, reader);

```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_client_length`

```

curl_off_t Curl_creader_client_length(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_create`

```

CURLcode Curl_creader_create(struct Curl_creader **preader,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_close`

```

void Curl_creader_def_close(struct Curl_easy *data,
                            struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_done`

```

void Curl_creader_def_done(struct Curl_easy *data,
                           struct Curl_creader *reader, int premature)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_init`

```

CURLcode Curl_creader_def_init(struct Curl_easy *data,
                               struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_is_paused`

```

bool Curl_creader_def_is_paused(struct Curl_easy *data,
                                struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_needs_rewind`

```

bool Curl_creader_def_needs_rewind(struct Curl_easy *data,
                                   struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_read`

```

CURLcode Curl_creader_def_read(struct Curl_easy *data,
                               struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_resume_from`

```

CURLcode Curl_creader_def_resume_from(struct Curl_easy *data,
                                      struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_rewind`

```

CURLcode Curl_creader_def_rewind(struct Curl_easy *data,
                                 struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_total_length`

```

curl_off_t Curl_creader_def_total_length(struct Curl_easy *data,
                                         struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_def_unpause`

```

CURLcode Curl_creader_def_unpause(struct Curl_easy *data,
                                  struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_done`

```

void Curl_creader_done(struct Curl_easy *data, int premature)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_free`

```

void Curl_creader_free(struct Curl_easy *data, struct Curl_creader *reader)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_get_by_type`

```

struct Curl_creader *Curl_creader_get_by_type(struct Curl_easy *data,
                                              const struct Curl_crtype *crt)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_is_paused`

```

bool Curl_creader_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_needs_rewind`

```

bool Curl_creader_needs_rewind(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_phase`

```
                             const struct Curl_crtype *crt,
                             Curl_creader_phase phase)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_read`

```

CURLcode Curl_creader_read(struct Curl_easy *data,
                           struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_resume_from`

```

CURLcode Curl_creader_resume_from(struct Curl_easy *data, curl_off_t offset)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_set`

```

void Curl_creader_set_rewind(struct Curl_easy *data, bool enable)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_set_buf`

```

CURLcode Curl_creader_set_buf(struct Curl_easy *data,
                               const char *buf, size_t blen)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_set_fread`

```

CURLcode Curl_creader_set_fread(struct Curl_easy *data, curl_off_t len)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_set_null`

```

CURLcode Curl_creader_set_null(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_set_rewind`

```

void Curl_creader_set_rewind(struct Curl_easy *data, bool enable)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_total_length`

```

curl_off_t Curl_creader_total_length(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_unpause`

```

CURLcode Curl_creader_unpause(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_creader_will_rewind`

```

bool Curl_creader_will_rewind(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_crtype`

```

static const struct Curl_crtype cr_in = {
  "cr-in",
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cw_out_is_paused`

```
{
  return Curl_cw_out_is_paused(data);
}
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cw_out_unpause`

```
{
  return Curl_cw_out_unpause(data);
}
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter`

```

  result = Curl_cwriter_write(data, data->req.writer_stack, type, buf, blen);
  CURL_TRC_WRITE(data, "client_write(type=%x, len=%zu) -> %d",
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_add`

```
    return result;
  result = Curl_cwriter_add(data, writer);
  if(result) {
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_count`

```

size_t Curl_cwriter_count(struct Curl_easy *data, Curl_cwriter_phase phase)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_create`

```
/* Create an unencoding writer stage using the given handler. */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
                         ...
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_def_close`

```

void Curl_cwriter_def_close(struct Curl_easy *data,
                            struct Curl_cwriter *writer)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_def_init`

```

CURLcode Curl_cwriter_def_init(struct Curl_easy *data,
                               struct Curl_cwriter *writer)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_def_write`

```

CURLcode Curl_cwriter_def_write(struct Curl_easy *data,
                                struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_free`

```

void Curl_cwriter_free(struct Curl_easy *data,
                             struct Curl_cwriter *writer)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_get_by_name`

```

struct Curl_cwriter *Curl_cwriter_get_by_name(struct Curl_easy *data,
                                              const char *name)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_get_by_type`

```

struct Curl_cwriter *Curl_cwriter_get_by_type(struct Curl_easy *data,
                                              const struct Curl_cwtype *cwt)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_is_paused`

```

bool Curl_cwriter_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_phase`

```
                                   const struct Curl_cwtype *cwt,
                                   Curl_cwriter_phase phase)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_remove_by_name`

```

void Curl_cwriter_remove_by_name(struct Curl_easy *data,
                                 const char *name)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_unpause`

```

CURLcode Curl_cwriter_unpause(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwriter_write`

```

  result = Curl_cwriter_write(data, data->req.writer_stack, type, buf, blen);
  CURL_TRC_WRITE(data, "client_write(type=%x, len=%zu) -> %d",
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwt_out`

```
  result = Curl_cwriter_create(&data->req.writer_stack,
                               data, &Curl_cwt_out, CURL_CW_CLIENT);
  if(result)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_cwtype`

```

static const struct Curl_cwtype cw_download = {
  "protocol",
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_debug`

```
  if(type & CLIENTWRITE_BODY && data->set.verbose && !data->req.ignorebody) {
    Curl_debug(data, CURLINFO_DATA_IN, (char *)buf, nbytes);
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_easy`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_pgrsSetDownloadCounter`

```
#endif
  result = Curl_pgrsSetDownloadCounter(data, data->req.bytecount);
  if(result)
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_pgrsTime`

```
  if(!is_connect && !ctx->started_response) {
    Curl_pgrsTime(data, TIMER_STARTTRANSFER);
    ctx->started_response = TRUE;
```

[↑ Back to docs](sendf_c_docs.md)

### `Curl_set_in_callback`

```
  if(ctx->read_cb && blen) {
    Curl_set_in_callback(data, true);
    nread = ctx->read_cb(buf, 1, blen, ctx->cb_user_data);
```

[↑ Back to docs](sendf_c_docs.md)

### `callback`

```

/* Curl_client_write() sends data to the write callback(s)

```

[↑ Back to docs](sendf_c_docs.md)

### `callbacks`

```

/* Real client reader to installed client callbacks. */
static CURLcode cr_in_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `calloc`

```
  DEBUGASSERT(cwt->cwriter_size >= sizeof(struct Curl_cwriter));
  p = calloc(1, cwt->cwriter_size);
  if(!p)
```

[↑ Back to docs](sendf_c_docs.md)

### `can`

```
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. This is
         actually only...
```

[↑ Back to docs](sendf_c_docs.md)

### `cannot`

```
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. This is
         actually only...
```

[↑ Back to docs](sendf_c_docs.md)

### `case`

```
  switch(nread) {
  case 0:
    if((ctx->total_len >= 0) && (ctx->read_len < ctx->total_len)) {
```

[↑ Back to docs](sendf_c_docs.md)

### `cb_user_data`

```
  curl_read_callback read_cb;
  void *cb_user_data;
  curl_off_t total_len;
```

[↑ Back to docs](sendf_c_docs.md)

### `cfilters`

```
#include "sendf.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `change`

```
        data->state.infilesize++;
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after hav...
```

[↑ Back to docs](sendf_c_docs.md)

### `changes`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](sendf_c_docs.md)

### `char`

```
CURLcode Curl_client_write(struct Curl_easy *data,
                           int type, const char *buf, size_t blen)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `check`

```
   * bytes are passed here.
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */
```

[↑ Back to docs](sendf_c_docs.md)

### `checks`

```
      if((actuallyread == 0) || (actuallyread > readthisamountnow)) {
        /* this checks for greater-than only to make sure that the
           CU...
```

[↑ Back to docs](sendf_c_docs.md)

### `cl_reset_reader`

```

static void cl_reset_reader(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `cl_reset_writer`

```

static void cl_reset_writer(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `clear`

```
  else {
    CURL_TRC_READ(data, "client_reset, clear readers");
    cl_reset_reader(data);
```

[↑ Back to docs](sendf_c_docs.md)

### `clen`

```
  CURLcode result = CURLE_OK;
  curl_off_t clen;

```

[↑ Back to docs](sendf_c_docs.md)

### `client`

```

/* Curl_client_write() sends data to the write callback(s)

```

[↑ Back to docs](sendf_c_docs.md)

### `client_read`

```

CURLcode Curl_client_read(struct Curl_easy *data, char *buf, size_t blen,
                          size_t *nread, bool *eos)
```

[↑ Back to docs](sendf_c_docs.md)

### `client_reset`

```

void Curl_client_reset(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `client_write`

```

/* Curl_client_write() sends data to the write callback(s)

```

[↑ Back to docs](sendf_c_docs.md)

### `code`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `comment`

```
        data->state.infilesize++;
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after hav...
```

[↑ Back to docs](sendf_c_docs.md)

### `completely`

```
    if(ctx->total_len <= 0) {
      failf(data, "File already completely uploaded");
      return CURLE_PARTIAL_FILE;
```

[↑ Back to docs](sendf_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "content_encoding.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `connclose`

```
            data->req.bytecount);
      connclose(data->conn, "excess found in a read");
    }
```

[↑ Back to docs](sendf_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "content_encoding.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `const`

```
CURLcode Curl_client_write(struct Curl_easy *data,
                           int type, const char *buf, size_t blen)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `content`

```
#include "connect.h"
#include "content_encoding.h"
#include "cw-out.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `content_encoding`

```
#include "connect.h"
#include "content_encoding.h"
#include "cw-out.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `continue`

```
      Curl_cwriter_free(data, w);
      continue;
    }
```

[↑ Back to docs](sendf_c_docs.md)

### `conversion`

```

/* client reader doing line end conversions. */
static CURLcode cr_lc_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `conversions`

```

/* client reader doing line end conversions. */
static CURLcode cr_lc_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `convert`

```
    if(!nread || !memchr(buf, '\n', nread)) {
      /* nothing to convert, return this right away */
      if(ctx->read_eos)
```

[↑ Back to docs](sendf_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `could`

```
        data->state.infilesize++;
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after hav...
```

[↑ Back to docs](sendf_c_docs.md)

### `course`

```
   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
 */
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf`

```

struct cr_buf_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf_ctx`

```

struct cr_buf_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf_needs_rewind`

```

static bool cr_buf_needs_rewind(struct Curl_easy *data,
                                struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf_read`

```

static CURLcode cr_buf_read(struct Curl_easy *data,
                            struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf_resume_from`

```

static CURLcode cr_buf_resume_from(struct Curl_easy *data,
                                   struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_buf_total_length`

```

static curl_off_t cr_buf_total_length(struct Curl_easy *data,
                                      struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in`

```

struct cr_in_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_ctx`

```

struct cr_in_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_init`

```

static CURLcode cr_in_init(struct Curl_easy *data, struct Curl_creader *reader)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_is_paused`

```

static bool cr_in_is_paused(struct Curl_easy *data,
                            struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_needs_rewind`

```

static bool cr_in_needs_rewind(struct Curl_easy *data,
                               struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_read`

```
/* Real client reader to installed client callbacks. */
static CURLcode cr_in_read(struct Curl_easy *data,
                           struct Curl_crea...
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_resume_from`

```

static CURLcode cr_in_resume_from(struct Curl_easy *data,
                                  struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_rewind`

```

static CURLcode cr_in_rewind(struct Curl_easy *data,
                             struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_total_length`

```

static curl_off_t cr_in_total_length(struct Curl_easy *data,
                                     struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_in_unpause`

```

static CURLcode cr_in_unpause(struct Curl_easy *data,
                              struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc`

```

struct cr_lc_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_add`

```

static CURLcode cr_lc_add(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_close`

```

static void cr_lc_close(struct Curl_easy *data, struct Curl_creader *reader)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_ctx`

```

struct cr_lc_ctx {
  struct Curl_creader super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_init`

```

static CURLcode cr_lc_init(struct Curl_easy *data, struct Curl_creader *reader)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_read`

```
/* client reader doing line end conversions. */
static CURLcode cr_lc_read(struct Curl_easy *data,
                           struct Curl_creader *rea...
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_lc_total_length`

```

static curl_off_t cr_lc_total_length(struct Curl_easy *data,
                                     struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_null`

```

static CURLcode cr_null_read(struct Curl_easy *data,
                             struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_null_read`

```

static CURLcode cr_null_read(struct Curl_easy *data,
                             struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `cr_null_total_length`

```

static curl_off_t cr_null_total_length(struct Curl_easy *data,
                                       struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `creader_size`

```

  DEBUGASSERT(crt->creader_size >= sizeof(struct Curl_creader));
  p = calloc(1, crt->creader_size);
```

[↑ Back to docs](sendf_c_docs.md)

### `crlf`

```
      start = i + 1;
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
```

[↑ Back to docs](sendf_c_docs.md)

### `crt`

```
    data->req.reader_stack = reader->next;
    reader->crt->do_close(data, reader);
    free(reader);
```

[↑ Back to docs](sendf_c_docs.md)

### `ctx`

```

struct cw_download_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](sendf_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `curl_off_t`

```

static size_t get_max_body_write_len(struct Curl_easy *data, curl_off_t limit)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `curl_read_callback`

```
  struct Curl_creader super;
  curl_read_callback read_cb;
  void *cb_user_data;
```

[↑ Back to docs](sendf_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](sendf_c_docs.md)

### `curlioerr`

```
  else if(data->set.ioctl_func) {
    curlioerr err;

```

[↑ Back to docs](sendf_c_docs.md)

### `curlx_sotouz`

```
        sizeof(scratch) :
        curlx_sotouz(offset - passed);
      size_t actuallyread;
```

[↑ Back to docs](sendf_c_docs.md)

### `cw_download`

```

struct cw_download_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cw_download_ctx`

```

struct cw_download_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](sendf_c_docs.md)

### `cw_download_write`

```
 * sees the "real" download body data. */
static CURLcode cw_download_write(struct Curl_easy *data,
                                  struct Curl_cwri...
```

[↑ Back to docs](sendf_c_docs.md)

### `cw_raw`

```
 * enabled tracing of raw data. */
static CURLcode cw_raw_write(struct Curl_easy *data,
                             struct Curl_cwriter *writer, int ...
```

[↑ Back to docs](sendf_c_docs.md)

### `cw_raw_write`

```
 * enabled tracing of raw data. */
static CURLcode cw_raw_write(struct Curl_easy *data,
                             struct Curl_cwriter *writer, int ...
```

[↑ Back to docs](sendf_c_docs.md)

### `cwriter_size`

```

  DEBUGASSERT(cwt->cwriter_size >= sizeof(struct Curl_cwriter));
  p = calloc(1, cwt->cwriter_size);
```

[↑ Back to docs](sendf_c_docs.md)

### `cwt`

```
    data->req.writer_stack = writer->next;
    writer->cwt->do_close(data, writer);
    free(writer);
```

[↑ Back to docs](sendf_c_docs.md)


## D

### `DEBUGASSERT`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `Determine`

```

  /* Determine if we see any bytes in excess to what is allowed.
   * We write the allowed bytes and handle excess further below.
```

[↑ Back to docs](sendf_c_docs.md)

### `Download`

```
};
/* Download client writer in phase CURL_CW_PROTOCOL that
 * sees the "real" download body data. */
```

[↑ Back to docs](sendf_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `deal`

```

  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
```

[↑ Back to docs](sendf_c_docs.md)

### `decrease`

```

  /* now, decrease the size of the read */
  if(ctx->total_len > 0) {
```

[↑ Back to docs](sendf_c_docs.md)

### `default`

```

  default:
    if(nread > blen) {
```

[↑ Back to docs](sendf_c_docs.md)

### `defined`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `defines`

```

   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
```

[↑ Back to docs](sendf_c_docs.md)

### `depending`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](sendf_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)

### `deterministic`

```
   * We write the allowed bytes and handle excess further below.
   * This gives deterministic BODY writes on varying buffer receive
   * lengths. */
```

[↑ Back to docs](sendf_c_docs.md)

### `did`

```
    CURL_TRC_WRITE(data, "download_write body(type=%x, blen=%zu), "
                   "did not want a BODY", type, nbytes);
    data->req.download_do...
```

[↑ Back to docs](sendf_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_c_docs.md)

### `do_close`

```
    data->req.writer_stack = writer->next;
    writer->cwt->do_close(data, writer);
    free(writer);
```

[↑ Back to docs](sendf_c_docs.md)

### `do_init`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `do_init_reader_stack`

```

static CURLcode do_init_reader_stack(struct Curl_easy *data,
                                     struct Curl_creader *r)
```

[↑ Back to docs](sendf_c_docs.md)

### `do_init_writer_stack`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `do_read`

```
    return CURLE_READ_ERROR;
  return reader->crt->do_read(data, reader, buf, blen, nread, eos);
}
```

[↑ Back to docs](sendf_c_docs.md)

### `do_write`

```
    return CURLE_WRITE_ERROR;
  return writer->cwt->do_write(data, writer, type, buf, nbytes);
}
```

[↑ Back to docs](sendf_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `doing`

```

/* client reader doing line end conversions. */
static CURLcode cr_lc_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `done`

```
                   "did not want a BODY", type, nbytes);
    data->req.download_done = TRUE;
    if(data->info.header_size)
```

[↑ Back to docs](sendf_c_docs.md)

### `download`

```

struct cw_download_ctx {
  struct Curl_cwriter super;
```

[↑ Back to docs](sendf_c_docs.md)

### `download_done`

```
                   "did not want a BODY", type, nbytes);
    data->req.download_done = TRUE;
    if(data->info.header_size)
```

[↑ Back to docs](sendf_c_docs.md)

### `download_write`

```
 * sees the "real" download body data. */
static CURLcode cw_download_write(struct Curl_easy *data,
                                  struct Curl_cwri...
```

[↑ Back to docs](sendf_c_docs.md)


## E

### `EOF`

```
    }
#if SIZEOF_CURL_OFF_T > SIZEOF_SIZE_T
    else if(remain_diff > SSIZE_T_MAX) {
```

[↑ Back to docs](sendf_c_docs.md)

### `EOS`

```
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with optional EOS) */
  DEBUGASSERT(!(type & CLI...
```

[↑ Back to docs](sendf_c_docs.md)

### `Error`

```

  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
```

[↑ Back to docs](sendf_c_docs.md)

### `Exceeded`

```
  else if(nwrite < nbytes) {
    failf(data, "Exceeded the maximum allowed file size "
          "(%" CURL_FORMAT_CURL_OFF_T ") with %"
```

[↑ Back to docs](sendf_c_docs.md)

### `Excess`

```
      infof(data,
            "Excess found writing body:"
            " excess = %zu"
```

[↑ Back to docs](sendf_c_docs.md)

### `easyif`

```
#include "vssh/ssh.h"
#include "easyif.h"
#include "multiif.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `elif`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `else`

```
  }
  else {
    CURL_TRC_READ(data, "client_reset, clear readers");
```

[↑ Back to docs](sendf_c_docs.md)

### `empty`

```

  if(Curl_bufq_is_empty(&ctx->buf)) {
    if(ctx->read_eos) {
```

[↑ Back to docs](sendf_c_docs.md)

### `enable`

```

void Curl_creader_set_rewind(struct Curl_easy *data, bool enable)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `enabled`

```
/* RAW client writer in phase CURL_CW_RAW that
 * enabled tracing of raw data. */
static CURLcode cw_raw_write(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `encodings`

```
  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
   * bytes ...
```

[↑ Back to docs](sendf_c_docs.md)

### `end`

```
#include <netinet/in.h>
#endif

```

[↑ Back to docs](sendf_c_docs.md)

### `endif`

```
#include <netinet/in.h>
#endif

```

[↑ Back to docs](sendf_c_docs.md)

### `eos`

```
                           struct Curl_creader *reader,
                           char *buf, size_t blen, size_t *nread, bool *eos)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `err`

```
#include "multiif.h"
#include "strerror.h"
#include "select.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `errno`

```
      CURL_TRC_READ(data, "cr_in, rewind via fseek -> %d(%d)",
                    (int)err, (int)errno);
      if(-1 != err)
```

[↑ Back to docs](sendf_c_docs.md)

### `error`

```
#include "multiif.h"
#include "strerror.h"
#include "select.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `error_result`

```
  curl_off_t read_len;
  CURLcode error_result;
  BIT(seen_eos);
```

[↑ Back to docs](sendf_c_docs.md)

### `errored`

```
  BIT(seen_eos);
  BIT(errored);
  BIT(has_used_cb);
```

[↑ Back to docs](sendf_c_docs.md)

### `etc`

```
   * bytes are passed here.
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */
```

[↑ Back to docs](sendf_c_docs.md)

### `excess`

```
  CURLcode result;
  size_t nwrite, excess_len = 0;
  bool is_connect = !!(type & CLIENTWRITE_CONNECT);
```

[↑ Back to docs](sendf_c_docs.md)

### `excess_len`

```
  CURLcode result;
  size_t nwrite, excess_len = 0;
  bool is_connect = !!(type & CLIENTWRITE_CONNECT);
```

[↑ Back to docs](sendf_c_docs.md)

### `existing`

```
  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
  while(*anchor && (*anchor)->phase < writer->phase)
```

[↑ Back to docs](sendf_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_c_docs.md)


## F

### `FALSE`

```
    }
    data->req.rewind_read = FALSE;
    cl_reset_reader(data);
```

[↑ Back to docs](sendf_c_docs.md)

### `FILE`

```
            " bytes missing", data->req.maxdownload - data->req.bytecount);
      return CURLE_PARTIAL_FILE;
    }
```

[↑ Back to docs](sendf_c_docs.md)

### `FTP`

```
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
           bump infilesize f...
```

[↑ Back to docs](sendf_c_docs.md)

### `File`

```
    if(ctx->total_len <= 0) {
      failf(data, "File already completely uploaded");
      return CURLE_PARTIAL_FILE;
```

[↑ Back to docs](sendf_c_docs.md)

### `fail`

```
      if(result) {
        failf(data, "rewind of client reader '%s' failed: %d",
              r->crt->name, result);
```

[↑ Back to docs](sendf_c_docs.md)

### `failed`

```
      if(result) {
        failf(data, "rewind of client reader '%s' failed: %d",
              r->crt->name, result);
```

[↑ Back to docs](sendf_c_docs.md)

### `failf`

```
      if(result) {
        failf(data, "rewind of client reader '%s' failed: %d",
              r->crt->name, result);
```

[↑ Back to docs](sendf_c_docs.md)

### `failure`

```

    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
```

[↑ Back to docs](sendf_c_docs.md)

### `false`

```
    nread = ctx->read_cb(buf, 1, blen, ctx->cb_user_data);
    Curl_set_in_callback(data, false);
    ctx->has_used_cb = TRUE;
```

[↑ Back to docs](sendf_c_docs.md)

### `feed`

```
    }
    /* CURL_READFUNC_PAUSE pauses read callbacks that feed socket writes */
    CURL_TRC_READ(data, "cr_in_read, callback returned CURL_READFUNC...
```

[↑ Back to docs](sendf_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `filesize`

```

  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
```

[↑ Back to docs](sendf_c_docs.md)

### `filtering`

```

  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
```

[↑ Back to docs](sendf_c_docs.md)

### `fine`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `first`

```

  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
```

[↑ Back to docs](sendf_c_docs.md)

### `flags`

```
  case CURL_READFUNC_PAUSE:
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. Th...
```

[↑ Back to docs](sendf_c_docs.md)

### `for`

```

  for(w = data->req.writer_stack; w; w = w->next) {
    if(w->phase == phase)
```

[↑ Back to docs](sendf_c_docs.md)

### `forever`

```

  /* Once we have errored, we will return the same error forever */
  if(ctx->errored) {
```

[↑ Back to docs](sendf_c_docs.md)

### `form`

```
    }
    /* Still getting data form the next reader, ctx->buf is empty */
    result = Curl_creader_read(data, reader->next, buf, blen, &nread, &eos)...
```

[↑ Back to docs](sendf_c_docs.md)

### `found`

```
      infof(data,
            "Excess found writing body:"
            " excess = %zu"
```

[↑ Back to docs](sendf_c_docs.md)

### `fread`

```
  (void)data;
  ctx->read_cb = data->state.fread_func;
  ctx->cb_user_data = data->state.in;
```

[↑ Back to docs](sendf_c_docs.md)

### `fread_func`

```
  (void)data;
  ctx->read_cb = data->state.fread_func;
  ctx->cb_user_data = data->state.in;
```

[↑ Back to docs](sendf_c_docs.md)

### `free`

```
    writer->cwt->do_close(data, writer);
    free(writer);
    writer = data->req.writer_stack;
```

[↑ Back to docs](sendf_c_docs.md)

### `from`

```
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */

```

[↑ Back to docs](sendf_c_docs.md)

### `fseek`

```
       given FILE * stream and we can actually attempt to rewind that
       ourselves with fseek() */
    if(data->state.fread_func == (curl_read_cal...
```

[↑ Back to docs](sendf_c_docs.md)

### `function`

```
    if((ctx->total_len >= 0) && (ctx->read_len < ctx->total_len)) {
      failf(data, "client read function EOF fail, "
            "only %"CURL_FORMA...
```

[↑ Back to docs](sendf_c_docs.md)

### `funny`

```
      /* the read function returned a too large value */
      failf(data, "read function returned funny value");
      *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `further`

```
  /* Determine if we see any bytes in excess to what is allowed.
   * We write the allowed bytes and handle excess further below.
   * This gives dete...
```

[↑ Back to docs](sendf_c_docs.md)


## G

### `get_max_body_write_len`

```

static size_t get_max_body_write_len(struct Curl_easy *data, curl_off_t limit)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `getting`

```
    }
    /* Still getting data form the next reader, ctx->buf is empty */
    result = Curl_creader_read(data, reader->next, buf, blen, &nread, &eos)...
```

[↑ Back to docs](sendf_c_docs.md)

### `given`

```

/* Create an unencoding writer stage using the given handler. */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
```

[↑ Back to docs](sendf_c_docs.md)

### `gives`

```
   * We write the allowed bytes and handle excess further below.
   * This gives deterministic BODY writes on varying buffer receive
   * lengths. */
```

[↑ Back to docs](sendf_c_docs.md)

### `goto`

```
  if(!p)
    goto out;

```

[↑ Back to docs](sendf_c_docs.md)

### `greater`

```
      if((actuallyread == 0) || (actuallyread > readthisamountnow)) {
        /* this checks for greater-than only to make sure that the
           CU...
```

[↑ Back to docs](sendf_c_docs.md)


## H

### `HAVE_LINUX_TCP_H`

```

#ifdef HAVE_LINUX_TCP_H
#include <linux/tcp.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `HAVE_NETINET_TCP_H`

```
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
#include <netinet/tcp.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `HTTP`

```
        data->state.infilesize++;
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after hav...
```

[↑ Back to docs](sendf_c_docs.md)

### `Here`

```

  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
```

[↑ Back to docs](sendf_c_docs.md)

### `How`

```
  if(limit != -1) {
    /* How much more are we allowed to write? */
    curl_off_t remain_diff;
```

[↑ Back to docs](sendf_c_docs.md)

### `handle`

```
  /* Determine if we see any bytes in excess to what is allowed.
   * We write the allowed bytes and handle excess further below.
   * This gives dete...
```

[↑ Back to docs](sendf_c_docs.md)

### `handled`

```

  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
```

[↑ Back to docs](sendf_c_docs.md)

### `handler`

```

/* Create an unencoding writer stage using the given handler. */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
```

[↑ Back to docs](sendf_c_docs.md)

### `has_used_cb`

```
  BIT(errored);
  BIT(has_used_cb);
  BIT(is_paused);
```

[↑ Back to docs](sendf_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_c_docs.md)

### `having`

```
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after having started the request... */
    ...
```

[↑ Back to docs](sendf_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `header`

```

   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
```

[↑ Back to docs](sendf_c_docs.md)

### `header_size`

```
    data->req.download_done = TRUE;
    if(data->info.header_size)
      /* if headers have been received, this is fine */
```

[↑ Back to docs](sendf_c_docs.md)

### `headerline`

```
  data->req.bytecount = 0;
  data->req.headerline = 0;
}
```

[↑ Back to docs](sendf_c_docs.md)

### `headers`

```
  if(!(type & CLIENTWRITE_BODY)) {
    if(is_connect && data->set.suppress_connect_headers)
      return CURLE_OK;
```

[↑ Back to docs](sendf_c_docs.md)

### `here`

```
   * encodings have been applied and only the true content, e.g. BODY,
   * bytes are passed here.
   * This allows us to check sizes, update stats, e...
```

[↑ Back to docs](sendf_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `http2`

```
#include "strdup.h"
#include "http2.h"
#include "progress.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_c_docs.md)


## I

### `INFO`

```
  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with option...
```

[↑ Back to docs](sendf_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `Insert`

```

  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
```

[↑ Back to docs](sendf_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](sendf_c_docs.md)

### `ignorebody`

```

  if(!data->req.ignorebody && (nwrite || (type & CLIENTWRITE_EOS))) {
    result = Curl_cwriter_write(data, writer->next, type, buf, nwrite);
```

[↑ Back to docs](sendf_c_docs.md)

### `ignoring`

```
    /* BODY arrives although we want none, bail out */
    streamclose(data->conn, "ignoring body");
    CURL_TRC_WRITE(data, "download_write body(typ...
```

[↑ Back to docs](sendf_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](sendf_c_docs.md)

### `independent`

```
   * bytes are passed here.
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */
```

[↑ Back to docs](sendf_c_docs.md)

### `index`

```
  size_t blen;
  size_t index;
};
```

[↑ Back to docs](sendf_c_docs.md)

### `infilesize`

```
      start = i + 1;
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
```

[↑ Back to docs](sendf_c_docs.md)

### `info`

```
    data->req.download_done = TRUE;
    if(data->info.header_size)
      /* if headers have been received, this is fine */
```

[↑ Back to docs](sendf_c_docs.md)

### `infof`

```
    if(!data->req.ignorebody) {
      infof(data,
            "Excess found writing body:"
```

[↑ Back to docs](sendf_c_docs.md)

### `init`

```

static CURLcode do_init_writer_stack(struct Curl_easy *data);

```

[↑ Back to docs](sendf_c_docs.md)

### `input`

```
        failf(data, "Could only read %" CURL_FORMAT_CURL_OFF_T
              " bytes from the input", passed);
        return CURLE_READ_ERROR;
```

[↑ Back to docs](sendf_c_docs.md)

### `installed`

```

/* Real client reader to installed client callbacks. */
static CURLcode cr_in_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `into`

```

    /* at least one \n needs conversion to '\r\n', place into ctx->buf */
    for(i = start = 0; i < nread; ++i) {
```

[↑ Back to docs](sendf_c_docs.md)

### `invoked`

```

  /* If we never invoked the callback, there is noting to rewind */
  if(!ctx->has_used_cb)
```

[↑ Back to docs](sendf_c_docs.md)

### `ioctl`

```
  }
  else if(data->set.ioctl_func) {
    curlioerr err;
```

[↑ Back to docs](sendf_c_docs.md)

### `ioctl_client`

```
    err = (data->set.ioctl_func)(data, CURLIOCMD_RESTARTREAD,
                                 data->set.ioctl_client);
    Curl_set_in_callback(data,...
```

[↑ Back to docs](sendf_c_docs.md)

### `ioctl_func`

```
  }
  else if(data->set.ioctl_func) {
    curlioerr err;
```

[↑ Back to docs](sendf_c_docs.md)

### `is_connect`

```
  size_t nwrite, excess_len = 0;
  bool is_connect = !!(type & CLIENTWRITE_CONNECT);

```

[↑ Back to docs](sendf_c_docs.md)

### `is_paused`

```

bool Curl_cwriter_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `its`

```

  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
```

[↑ Back to docs](sendf_c_docs.md)


## J

### `just`

```
      /* protocols that work without network cannot be paused. This is
         actually only FILE:// just now, and it cannot pause since the transfer...
```

[↑ Back to docs](sendf_c_docs.md)


## K

### `KEEP_SEND_PAUSE`

```
    ctx->is_paused = TRUE;
    data->req.keepon |= KEEP_SEND_PAUSE; /* mark socket send as paused */
    *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `keepon`

```
    ctx->is_paused = TRUE;
    data->req.keepon |= KEEP_SEND_PAUSE; /* mark socket send as paused */
    *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `know`

```
  else {
    /* If no CURLOPT_READFUNCTION is used, we know that we operate on a
       given FILE * stream and we can actually attempt to rewind that
```

[↑ Back to docs](sendf_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `large`

```

  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
```

[↑ Back to docs](sendf_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `least`

```

  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
```

[↑ Back to docs](sendf_c_docs.md)

### `leftover`

```

    if(start < i) { /* leftover */
      result = Curl_bufq_cwrite(&ctx->buf, buf + start, i - start, &n);
```

[↑ Back to docs](sendf_c_docs.md)

### `len`

```
CURLcode Curl_client_write(struct Curl_easy *data,
                           int type, const char *buf, size_t blen)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `length`

```
   * This gives deterministic BODY writes on varying buffer receive
   * lengths. */
  nwrite = nbytes;
```

[↑ Back to docs](sendf_c_docs.md)

### `lengths`

```
   * This gives deterministic BODY writes on varying buffer receive
   * lengths. */
  nwrite = nbytes;
```

[↑ Back to docs](sendf_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)

### `limit`

```

static size_t get_max_body_write_len(struct Curl_easy *data, curl_off_t limit)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `limitations`

```
  }
  /* respect length limitations */
  if(ctx->total_len >= 0) {
```

[↑ Back to docs](sendf_c_docs.md)

### `line`

```
  data->req.bytecount = 0;
  data->req.headerline = 0;
}
```

[↑ Back to docs](sendf_c_docs.md)

### `lineconv`

```
static const struct Curl_crtype cr_lc = {
  "cr-lineconv",
  cr_lc_init,
```

[↑ Back to docs](sendf_c_docs.md)

### `linux`

```
#ifdef HAVE_LINUX_TCP_H
#include <linux/tcp.h>
#elif defined(HAVE_NETINET_TCP_H)
```

[↑ Back to docs](sendf_c_docs.md)

### `lower`

```
  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
  while(*anchor && (*anchor)->phase < writer->phase)
```

[↑ Back to docs](sendf_c_docs.md)


## M

### `make`

```
      if((actuallyread == 0) || (actuallyread > readthisamountnow)) {
        /* this checks for greater-than only to make sure that the
           CU...
```

[↑ Back to docs](sendf_c_docs.md)

### `makes`

```

    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
```

[↑ Back to docs](sendf_c_docs.md)

### `mark`

```
    ctx->is_paused = TRUE;
    data->req.keepon |= KEEP_SEND_PAUSE; /* mark socket send as paused */
    *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `max_filesize`

```
   * the permitted bytes */
  if(data->set.max_filesize) {
    size_t wmax = get_max_body_write_len(data, data->set.max_filesize);
```

[↑ Back to docs](sendf_c_docs.md)

### `maxdownload`

```
  nwrite = nbytes;
  if(-1 != data->req.maxdownload) {
    size_t wmax = get_max_body_write_len(data, data->req.maxdownload);
```

[↑ Back to docs](sendf_c_docs.md)

### `maximum`

```
  else if(nwrite < nbytes) {
    failf(data, "Exceeded the maximum allowed file size "
          "(%" CURL_FORMAT_CURL_OFF_T ") with %"
```

[↑ Back to docs](sendf_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `memchr`

```

    if(!nread || !memchr(buf, '\n', nread)) {
      /* nothing to convert, return this right away */
```

[↑ Back to docs](sendf_c_docs.md)

### `memcpy`

```
      nread = blen;
    memcpy(buf, ctx->buf + ctx->index, nread);
    *pnread = nread;
```

[↑ Back to docs](sendf_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](sendf_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `might`

```
        data->state.infilesize++;
        /* comment: this might work for FTP, but in HTTP we could not change
         * the content length after hav...
```

[↑ Back to docs](sendf_c_docs.md)

### `missing`

```
      failf(data, "end of response with %" CURL_FORMAT_CURL_OFF_T
            " bytes missing", data->req.maxdownload - data->req.bytecount);
      re...
```

[↑ Back to docs](sendf_c_docs.md)

### `mode`

```
      if(!data->set.crlf && (data->state.infilesize != -1)) {
        /* we are here only because FTP is in ASCII mode...
           bump infilesize f...
```

[↑ Back to docs](sendf_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `more`

```
  if(limit != -1) {
    /* How much more are we allowed to write? */
    curl_off_t remain_diff;
```

[↑ Back to docs](sendf_c_docs.md)

### `much`

```
  if(limit != -1) {
    /* How much more are we allowed to write? */
    curl_off_t remain_diff;
```

[↑ Back to docs](sendf_c_docs.md)

### `multiif`

```
#include "easyif.h"
#include "multiif.h"
#include "strerror.h"
```

[↑ Back to docs](sendf_c_docs.md)


## N

### `NULL`

```
  "protocol",
  NULL,
  Curl_cwriter_def_init,
```

[↑ Back to docs](sendf_c_docs.md)

### `name`

```
        failf(data, "rewind of client reader '%s' failed: %d",
              r->crt->name, result);
        return result;
```

[↑ Back to docs](sendf_c_docs.md)

### `nbytes`

```
                             struct Curl_cwriter *writer, int type,
                             const char *buf, size_t nbytes)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `necessary`

```
    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
    return CURLE_SEND_FAI...
```

[↑ Back to docs](sendf_c_docs.md)

### `need`

```

bool Curl_creader_def_needs_rewind(struct Curl_easy *data,
                                   struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `needed`

```
            "only %"CURL_FORMAT_CURL_OFF_T"/%"CURL_FORMAT_CURL_OFF_T
            " of needed bytes read", ctx->read_len, ctx->total_len);
      return...
```

[↑ Back to docs](sendf_c_docs.md)

### `needs`

```

bool Curl_creader_def_needs_rewind(struct Curl_easy *data,
                                   struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `needs_rewind`

```

bool Curl_creader_def_needs_rewind(struct Curl_easy *data,
                                   struct Curl_creader *reader)
```

[↑ Back to docs](sendf_c_docs.md)

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
#endif
```

[↑ Back to docs](sendf_c_docs.md)

### `network`

```
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. This is
         actually only...
```

[↑ Back to docs](sendf_c_docs.md)

### `never`

```

  /* If we never invoked the callback, there is noting to rewind */
  if(!ctx->has_used_cb)
```

[↑ Back to docs](sendf_c_docs.md)

### `next`

```
  while(writer) {
    data->req.writer_stack = writer->next;
    writer->cwt->do_close(data, writer);
```

[↑ Back to docs](sendf_c_docs.md)

### `no_body`

```

  if(data->req.no_body && nbytes > 0) {
    /* BODY arrives although we want none, bail out */
```

[↑ Back to docs](sendf_c_docs.md)

### `none`

```
  if(data->req.no_body && nbytes > 0) {
    /* BODY arrives although we want none, bail out */
    streamclose(data->conn, "ignoring body");
```

[↑ Back to docs](sendf_c_docs.md)

### `normal`

```
         actually only FILE:// just now, and it cannot pause since the transfer
         is not done using the "normal" procedure. */
      failf(data...
```

[↑ Back to docs](sendf_c_docs.md)

### `not`

```
    CURL_TRC_WRITE(data, "download_write body(type=%x, blen=%zu), "
                   "did not want a BODY", type, nbytes);
    data->req.download_do...
```

[↑ Back to docs](sendf_c_docs.md)

### `nothing`

```
    *peos = FALSE;
    break; /* nothing was read */

```

[↑ Back to docs](sendf_c_docs.md)

### `noting`

```

  /* If we never invoked the callback, there is noting to rewind */
  if(!ctx->has_used_cb)
```

[↑ Back to docs](sendf_c_docs.md)

### `now`

```
      /* protocols that work without network cannot be paused. This is
         actually only FILE:// just now, and it cannot pause since the transfer...
```

[↑ Back to docs](sendf_c_docs.md)

### `nread`

```
                           struct Curl_creader *reader,
                           char *buf, size_t blen, size_t *nread, bool *eos)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `null`

```

static CURLcode cr_null_read(struct Curl_easy *data,
                             struct Curl_creader *reader,
```

[↑ Back to docs](sendf_c_docs.md)

### `nwrite`

```
  CURLcode result;
  size_t nwrite, excess_len = 0;
  bool is_connect = !!(type & CLIENTWRITE_CONNECT);
```

[↑ Back to docs](sendf_c_docs.md)


## O

### `Once`

```

  /* Once we have errored, we will return the same error forever */
  if(ctx->errored) {
```

[↑ Back to docs](sendf_c_docs.md)

### `offset`

```
                                      struct Curl_creader *reader,
                                      curl_off_t offset)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `once`

```

    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
```

[↑ Back to docs](sendf_c_docs.md)

### `one`

```

  /* it is one of those, at least */
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
```

[↑ Back to docs](sendf_c_docs.md)

### `only`

```
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with optional EOS) */
  DEBUGASSERT(!(type & CLI...
```

[↑ Back to docs](sendf_c_docs.md)

### `operate`

```
  else {
    /* If no CURLOPT_READFUNCTION is used, we know that we operate on a
       given FILE * stream and we can actually attempt to rewind that
```

[↑ Back to docs](sendf_c_docs.md)

### `operation`

```
  case CURL_READFUNC_ABORT:
    failf(data, "operation aborted by callback");
    *pnread = 0;
```

[↑ Back to docs](sendf_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `optional`

```
  DEBUGASSERT(type & (CLIENTWRITE_BODY|CLIENTWRITE_HEADER|CLIENTWRITE_INFO));
  /* BODY is only BODY (with optional EOS) */
  DEBUGASSERT(!(type & CLI...
```

[↑ Back to docs](sendf_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `ourselves`

```
       given FILE * stream and we can actually attempt to rewind that
       ourselves with fseek() */
    if(data->state.fread_func == (curl_read_cal...
```

[↑ Back to docs](sendf_c_docs.md)

### `out`

```
#include "content_encoding.h"
#include "cw-out.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](sendf_c_docs.md)


## P

### `PAUSE`

```

  case CURL_READFUNC_PAUSE:
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
```

[↑ Back to docs](sendf_c_docs.md)

### `PROTOPT_NONETWORK`

```
  case CURL_READFUNC_PAUSE:
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. Th...
```

[↑ Back to docs](sendf_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](sendf_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_c_docs.md)

### `passed`

```
   * encodings have been applied and only the true content, e.g. BODY,
   * bytes are passed here.
   * This allows us to check sizes, update stats, e...
```

[↑ Back to docs](sendf_c_docs.md)

### `pattern`

```

   The bit pattern defines to what "streams" to write to. Body and/or header.
   The defines are in sendf.h of course.
```

[↑ Back to docs](sendf_c_docs.md)

### `pause`

```

bool Curl_cwriter_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `paused`

```

bool Curl_cwriter_is_paused(struct Curl_easy *data)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `pauses`

```
    }
    /* CURL_READFUNC_PAUSE pauses read callbacks that feed socket writes */
    CURL_TRC_READ(data, "cr_in_read, callback returned CURL_READFUNC...
```

[↑ Back to docs](sendf_c_docs.md)

### `peos`

```
                           char *buf, size_t blen,
                           size_t *pnread, bool *peos)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_c_docs.md)

### `permitted`

```
  /* Error on too large filesize is handled below, after writing
   * the permitted bytes */
  if(data->set.max_filesize) {
```

[↑ Back to docs](sendf_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_c_docs.md)

### `phase`

```
};
/* Download client writer in phase CURL_CW_PROTOCOL that
 * sees the "real" download body data. */
```

[↑ Back to docs](sendf_c_docs.md)

### `phases`

```
  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
  while(*anchor && (*anchor)->phase < writer->phase)
```

[↑ Back to docs](sendf_c_docs.md)

### `place`

```

    /* at least one \n needs conversion to '\r\n', place into ctx->buf */
    for(i = start = 0; i < nread; ++i) {
```

[↑ Back to docs](sendf_c_docs.md)

### `play`

```
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */

```

[↑ Back to docs](sendf_c_docs.md)

### `pnread`

```
                           char *buf, size_t blen,
                           size_t *pnread, bool *peos)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `possible`

```
    /* no callback set or failure above, makes us fail at once */
    failf(data, "necessary data rewind was not possible");
    return CURLE_SEND_FAI...
```

[↑ Back to docs](sendf_c_docs.md)

### `preader`

```

CURLcode Curl_creader_create(struct Curl_creader **preader,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `prefer_ascii`

```
#ifdef CURL_DO_LINEEND_CONV
     || data->state.prefer_ascii
#endif
```

[↑ Back to docs](sendf_c_docs.md)

### `premature`

```
void Curl_creader_def_done(struct Curl_easy *data,
                           struct Curl_creader *reader, int premature)
{
```

[↑ Back to docs](sendf_c_docs.md)

### `procedure`

```
         actually only FILE:// just now, and it cannot pause since the transfer
         is not done using the "normal" procedure. */
      failf(data...
```

[↑ Back to docs](sendf_c_docs.md)

### `proceed`

```
  }
  /* we have passed, proceed as normal */
  return CURLE_OK;
```

[↑ Back to docs](sendf_c_docs.md)

### `progress`

```
#include "http2.h"
#include "progress.h"
#include "warnless.h"
```

[↑ Back to docs](sendf_c_docs.md)

### `protocol`

```
   * This allows us to check sizes, update stats, etc. independent
   * from the protocol in play. */

```

[↑ Back to docs](sendf_c_docs.md)

### `protocols`

```
    if(data->conn->handler->flags & PROTOPT_NONETWORK) {
      /* protocols that work without network cannot be paused. This is
         actually only...
```

[↑ Back to docs](sendf_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)

### `pwriter`

```
/* Create an unencoding writer stage using the given handler. */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
                         ...
```

[↑ Back to docs](sendf_c_docs.md)


## R

### `RAW`

```

/* RAW client writer in phase CURL_CW_RAW that
 * enabled tracing of raw data. */
```

[↑ Back to docs](sendf_c_docs.md)

### `REAL`

```

  /* Here, we deal with REAL BODY bytes. All filtering and transfer
   * encodings have been applied and only the true content, e.g. BODY,
```

[↑ Back to docs](sendf_c_docs.md)

### `Read`

```
         is not done using the "normal" procedure. */
      failf(data, "Read callback asked for PAUSE when not supported");
      return CURLE_READ_E...
```

[↑ Back to docs](sendf_c_docs.md)

### `Real`

```

/* Real client reader to installed client callbacks. */
static CURLcode cr_in_read(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)

### `raw`

```
/* RAW client writer in phase CURL_CW_RAW that
 * enabled tracing of raw data. */
static CURLcode cw_raw_write(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)


## S

### `SEEK_SET`

```
    Curl_set_in_callback(data, true);
    seekerr = data->set.seek_func(data->set.seek_client, offset, SEEK_SET);
    Curl_set_in_callback(data, false...
```

[↑ Back to docs](sendf_c_docs.md)

### `SIZEOF_CURL_OFF_T`

```
    }
#if SIZEOF_CURL_OFF_T > SIZEOF_SIZE_T
    else if(remain_diff > SSIZE_T_MAX) {
```

[↑ Back to docs](sendf_c_docs.md)

### `SIZEOF_SIZE_T`

```
    }
#if SIZEOF_CURL_OFF_T > SIZEOF_SIZE_T
    else if(remain_diff > SSIZE_T_MAX) {
```

[↑ Back to docs](sendf_c_docs.md)

### `SIZE_T_MAX`

```
#if SIZEOF_CURL_OFF_T > SIZEOF_SIZE_T
    else if(remain_diff > SSIZE_T_MAX) {
      return SIZE_T_MAX;
```

[↑ Back to docs](sendf_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `SSIZE_T_MAX`

```
#if SIZEOF_CURL_OFF_T > SIZEOF_SIZE_T
    else if(remain_diff > SSIZE_T_MAX) {
      return SIZE_T_MAX;
```

[↑ Back to docs](sendf_c_docs.md)

### `STRCONST`

```
      if(!result)
        result = Curl_bufq_cwrite(&ctx->buf, STRCONST("\r\n"), &n);
      if(result)
```

[↑ Back to docs](sendf_c_docs.md)

### `Skip`

```
  /* Insert the writer as first in its phase.
   * Skip existing writers of lower phases. */
  while(*anchor && (*anchor)->phase < writer->phase)
```

[↑ Back to docs](sendf_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_c_docs.md)

### `Still`

```
    }
    /* Still getting data form the next reader, ctx->buf is empty */
    result = Curl_creader_read(data, reader->next, buf, blen, &nread, &eos)...
```

[↑ Back to docs](sendf_c_docs.md)


## T

### `TIMER_STARTTRANSFER`

```
  if(!is_connect && !ctx->started_response) {
    Curl_pgrsTime(data, TIMER_STARTTRANSFER);
    ctx->started_response = TRUE;
```

[↑ Back to docs](sendf_c_docs.md)

### `TRUE`

```
    Curl_pgrsTime(data, TIMER_STARTTRANSFER);
    ctx->started_response = TRUE;
  }
```

[↑ Back to docs](sendf_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_c_docs.md)


## U

### `USE_HYPER`

```
  data->req.bytecount += nwrite;
#ifdef USE_HYPER
  data->req.bodywritten = TRUE;
```

[↑ Back to docs](sendf_c_docs.md)

### `Update`

```
  }
  /* Update stats, write and report progress */
  data->req.bytecount += nwrite;
```

[↑ Back to docs](sendf_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_c_docs.md)

### `Write`

```

/* Write data using an unencoding writer stack. */
CURLcode Curl_cwriter_write(struct Curl_easy *data,
```

[↑ Back to docs](sendf_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
