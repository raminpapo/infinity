# Keywords Index: http_chunks.c

**Source:** `third_party/curl/lib/http_chunks.c`
**Total Keywords:** 492

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_c_docs.md)

### `aborted`

```
  if(rc != CURL_TRAILERFUNC_OK) {
    failf(data, "operation aborted by trailing headers callback");
    result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `actually`

```
  if(nread) {
    /* actually got bytes, wrap them into the chunkbuf */
    char hd[11] = "";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `add`

```
          size_t trlen;
          result = Curl_dyn_addn(&ch->trailer, (char *)STRCONST("\x0d\x0a"));
          if(result) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `add_chunk`

```

static CURLcode add_chunk(struct Curl_easy *data,
                          struct Curl_creader *reader,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `add_last_chunk`

```

static CURLcode add_last_chunk(struct Curl_easy *data,
                               struct Curl_creader *reader)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `added`

```
  if(!data->set.trailer_callback) {
    CURL_TRC_READ(data, "http_chunk, added last, empty chunk");
    return Curl_bufq_cwrite(&ctx->chunkbuf, STRCON...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `advance`

```
          ch->state = CHUNK_TRAILER_POSTCR;
          break; /* do not advance the pointer */
        }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `after`

```
    case CHUNK_LF:
      /* waiting for the LF after a chunk size */
      if(*buf == 0x0a) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `all`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `allows`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `along`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `already`

```
          if(*buf == 0x0a)
            /* already on the LF */
            break;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `amount`

```
      *pconsumed += piece;
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `another`

```
      if((*buf != 0x0d) && (*buf != 0x0a)) {
        /* not a CR then it must be another header in the trailer */
        ch->state = CHUNK_TRAILER;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `any`

```
   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
   zer...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `anywhere`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `arrive`

```
    case CHUNK_TRAILER_POSTCR:
      /* We enter this state when a CR should arrive so we expect to
         have to first pass a CR before we wait fo...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)


## B

### `BIT`

```
  struct bufq chunkbuf;
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned an EOS */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
  (void)data;
  Curl_bufq_init2(&ctx->chunkbuf, CURL_CHUNKED_MAXLEN, 2, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Bad`

```
  case CHUNKE_BAD_ENCODING:
    return "Bad content-encoding found";
  case CHUNKE_OUT_OF_MEMORY:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Body`

```

       Chunked-Body   = *chunk
                        last-chunk
```

[↑ Back to docs](http_chunks_c_docs.md)

### `back`

```
      if(*buf == 0x0a) {
        /* The last one before we go back to hex state and start all over. */
        Curl_httpchunk_reset(data, ch, ch->igno...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_c_docs.md)

### `because`

```
  }
  /* We may get here, because we are done or because callbacks paused */
  DEBUGASSERT(ctx->eos || !ctx->read_eos);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `before`

```
      if(*buf == 0x0a) {
        /* The last one before we go back to hex state and start all over. */
        Curl_httpchunk_reset(data, ch, ch->igno...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `blen`

```
                                    struct Curl_cwriter *cw_next,
                                    const char *buf, size_t blen,
                  ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `body`

```

   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `bool`

```
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `break`

```
      }
      break;

```

[↑ Back to docs](http_chunks_c_docs.md)

### `buf`

```
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
#include "content_encoding.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `buffer`

```
        }
        ch->hexbuffer[ch->hexindex++] = *buf;
        buf++;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `bufq`

```
  struct Curl_creader super;
  struct bufq chunkbuf;
  BIT(read_eos);  /* we read an EOS from the next reader */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `bytes`

```
          CURL_TRC_WRITE(data, "http_chunked, chunk start of %"
                         CURL_FORMAT_CURL_OFF_T " bytes", ch->datasize);
        }
```

[↑ Back to docs](http_chunks_c_docs.md)


## C

### `CHUNKE_BAD_CHUNK`

```
        ch->state = CHUNK_FAILED;
        ch->last_code = CHUNKE_BAD_CHUNK;
        return CURLE_RECV_ERROR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_BAD_ENCODING`

```
    return "Error writing data to client";
  case CHUNKE_BAD_ENCODING:
    return "Bad content-encoding found";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_ILLEGAL_HEX`

```
          ch->state = CHUNK_FAILED;
          ch->last_code = CHUNKE_ILLEGAL_HEX;
          return CURLE_RECV_ERROR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_OK`

```
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
  Curl_dyn_init(&ch->trailer, DYN_H1_TRAILER);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_OUT_OF_MEMORY`

```
            ch->state = CHUNK_FAILED;
            ch->last_code = CHUNKE_OUT_OF_MEMORY;
            return result;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_PASSTHRU_ERROR`

```
      ch->state = CHUNK_FAILED;
      ch->last_code = CHUNKE_PASSTHRU_ERROR;
      return result;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKE_TOO_LONG_HEX`

```
          ch->state = CHUNK_FAILED;
          ch->last_code = CHUNKE_TOO_LONG_HEX; /* longer than we support */
          return CURLE_RECV_ERROR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_DATA`

```
        else {
          ch->state = CHUNK_DATA;
          CURL_TRC_WRITE(data, "http_chunked, chunk start of %"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_DONE`

```
  (void)data;
  return ch->state == CHUNK_DONE;
}
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_FAILED`

```
    return CURLE_OK;
  if(ch->state == CHUNK_FAILED)
    return CURLE_RECV_ERROR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_HEX`

```
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_LF`

```
        }
        ch->state = CHUNK_LF; /* now wait for the CRLF */
      }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_MAXNUM_LEN`

```
      if(ISXDIGIT(*buf)) {
        if(ch->hexindex >= CHUNK_MAXNUM_LEN) {
          failf(data, "chunk hex-length longer than %d", CHUNK_MAXNUM_LEN);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_POSTLF`

```
        /* end of data this round, we now expect a trailing CRLF */
        ch->state = CHUNK_POSTLF;
      break;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_STOP`

```
      /* now wait for the final LF */
      ch->state = CHUNK_STOP;
      break;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_TRAILER`

```
        if(0 == ch->datasize) {
          ch->state = CHUNK_TRAILER; /* now check for trailers */
        }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_TRAILER_CR`

```
          Curl_dyn_reset(&ch->trailer);
          ch->state = CHUNK_TRAILER_CR;
          if(*buf == 0x0a)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNK_TRAILER_POSTCR`

```
          /* no trailer, we are on the final CRLF pair */
          ch->state = CHUNK_TRAILER_POSTCR;
          break; /* do not advance the pointer *...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CHUNKcode`

```

static const char *Curl_chunked_strerror(CHUNKcode code)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CLIENTWRITE_BODY`

```
    if(cw_next)
      result = Curl_cwriter_write(data, cw_next, CLIENTWRITE_BODY, buf, blen);
    else
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CLIENTWRITE_EOS`

```
  }
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CLIENTWRITE_HEADER`

```
              result = Curl_cwriter_write(data, cw_next,
                                          CLIENTWRITE_HEADER|
                               ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CLIENTWRITE_TRAILER`

```
                                          CLIENTWRITE_HEADER|
                                          CLIENTWRITE_TRAILER,
                         ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CRLF`

```
 *
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    failf(data, "operation aborted by trailing headers callback");
    result = CURLE_ABORTED_BY_CALLBACK;
    goto out;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLE_OK`

```
{
  CURLcode result = CURLE_OK;
  size_t piece;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLE_PARTIAL_FILE`

```
    failf(data, "transfer closed with outstanding read data remaining");
    return CURLE_PARTIAL_FILE;
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLE_READ_ERROR`

```
    if(hdlen <= 0)
      return CURLE_READ_ERROR;
    /* On a soft-limited bufq, we do not need to check that all was written */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLE_RECV_ERROR`

```
  if(ch->state == CHUNK_FAILED)
    return CURLE_RECV_ERROR;

```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLMIN`

```
  DEBUGASSERT(!ctx->read_eos);
  blen = CURLMIN(blen, CURL_CHUNKED_MAXLEN); /* respect our buffer pref */
  if(blen < sizeof(tmp)) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_CHUNKED_MAXLEN`

```
#define CURL_CHUNKED_MINLEN   (1024)
#define CURL_CHUNKED_MAXLEN   (64 * 1024)

```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_CHUNKED_MINLEN`

```
/* max length of an HTTP chunk that we want to generate */
#define CURL_CHUNKED_MINLEN   (1024)
#define CURL_CHUNKED_MAXLEN   (64 * 1024)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_CR_TRANSFER_ENCODE`

```
  result = Curl_creader_create(&reader, data, &Curl_httpchunk_encoder,
                               CURL_CR_TRANSFER_ENCODE);
  if(!result)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
          CURL_TRC_WRITE(data, "http_chunked, chunk start of %"
                         CURL_FORMAT_CURL_OFF_T " bytes", ch->datasize);
        }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_TRAILERFUNC_OK`

```

  if(rc != CURL_TRAILERFUNC_OK) {
    failf(data, "operation aborted by trailing headers callback");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_TRC_READ`

```
  if(!data->set.trailer_callback) {
    CURL_TRC_READ(data, "http_chunk, added last, empty chunk");
    return Curl_bufq_cwrite(&ctx->chunkbuf, STRCON...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURL_TRC_WRITE`

```
          ch->state = CHUNK_DATA;
          CURL_TRC_WRITE(data, "http_chunked, chunk start of %"
                         CURL_FORMAT_CURL_OFF_T " by...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `CURLcode`

```

static CURLcode httpchunk_readwrite(struct Curl_easy *data,
                                    struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Chunk`

```
/*
 * Chunk format (simplified):
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Chunked`

```

       Chunked-Body   = *chunk
                        last-chunk
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_bufq_cread`

```
    if(!Curl_bufq_is_empty(&ctx->chunkbuf)) {
      result = Curl_bufq_cread(&ctx->chunkbuf, buf, blen, pnread);
      if(!result && ctx->read_eos && ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_bufq_cwrite`

```
    CURL_TRC_READ(data, "http_chunk, added last, empty chunk");
    return Curl_bufq_cwrite(&ctx->chunkbuf, STRCONST("0\r\n\r\n"), &n);
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_bufq_free`

```
  (void)data;
  Curl_bufq_free(&ctx->chunkbuf);
}
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_bufq_init2`

```
  (void)data;
  Curl_bufq_init2(&ctx->chunkbuf, CURL_CHUNKED_MAXLEN, 2, BUFQ_OPT_SOFT_LIMIT);
  return CURLE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_bufq_is_empty`

```
  if(!ctx->eos) {
    if(!ctx->read_eos && Curl_bufq_is_empty(&ctx->chunkbuf)) {
      /* Still getting data form the next reader, buffer is empty */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_chunked_strerror`

```

static const char *Curl_chunked_strerror(CHUNKcode code)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_chunker`

```

void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_client_write`

```
    else
      result = Curl_client_write(data, CLIENTWRITE_BODY, (char *)buf, blen);
    if(result) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader`

```
struct chunked_reader {
  struct Curl_creader super;
  struct bufq chunkbuf;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_add`

```
  if(!result)
    result = Curl_creader_add(data, reader);

```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_create`

```

  result = Curl_creader_create(&reader, data, &Curl_httpchunk_encoder,
                               CURL_CR_TRANSFER_ENCODE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_done`

```
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
  sizeof(struct chunked_reader)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_is_paused`

```
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
  Curl_creader_def_done,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_needs_rewind`

```
  cr_chunked_close,
  Curl_creader_def_needs_rewind,
  cr_chunked_total_length,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_resume_from`

```
  cr_chunked_total_length,
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_rewind`

```
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_def_unpause`

```
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_free`

```
  if(result && reader)
    Curl_creader_free(data, reader);
  return result;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_creader_read`

```

  result = Curl_creader_read(data, reader->next, buf, blen, &nread, &eos);
  if(result)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_crtype`

```
/* HTTP chunked Transfer-Encoding encoder */
const struct Curl_crtype Curl_httpchunk_encoder = {
  "chunked",
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_cwriter`

```
                                    struct Curl_chunker *ch,
                                    struct Curl_cwriter *cw_next,
                       ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_cwriter_write`

```
    if(cw_next)
      result = Curl_cwriter_write(data, cw_next, CLIENTWRITE_BODY, buf, blen);
    else
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_cwtype`

```
/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
  "chunked",
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_addn`

```
          size_t trlen;
          result = Curl_dyn_addn(&ch->trailer, (char *)STRCONST("\x0d\x0a"));
          if(result) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_free`

```
  (void)data;
  Curl_dyn_free(&ch->trailer);
}
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_init`

```
  ch->last_code = CHUNKE_OK;
  Curl_dyn_init(&ch->trailer, DYN_H1_TRAILER);
  ch->ignore_body = ignore_body;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_len`

```
          tr = Curl_dyn_ptr(&ch->trailer);
          trlen = Curl_dyn_len(&ch->trailer);
          if(!data->set.http_te_skip) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_ptr`

```
      if((*buf == 0x0d) || (*buf == 0x0a)) {
        char *tr = Curl_dyn_ptr(&ch->trailer);
        /* this is the end of a trailer, but if the traile...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_dyn_reset`

```
  ch->last_code = CHUNKE_OK;
  Curl_dyn_reset(&ch->trailer);
  ch->ignore_body = ignore_body;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_easy`

```

void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_add_reader`

```

CURLcode Curl_httpchunk_add_reader(struct Curl_easy *data)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_encoder`

```
/* HTTP chunked Transfer-Encoding encoder */
const struct Curl_crtype Curl_httpchunk_encoder = {
  "chunked",
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_free`

```

void Curl_httpchunk_free(struct Curl_easy *data, struct Curl_chunker *ch)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_init`

```

void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_is_done`

```

bool Curl_httpchunk_is_done(struct Curl_easy *data, struct Curl_chunker *ch)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_read`

```

CURLcode Curl_httpchunk_read(struct Curl_easy *data,
                             struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_reset`

```

void Curl_httpchunk_reset(struct Curl_easy *data, struct Curl_chunker *ch,
                          bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_httpchunk_unencoder`

```
/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
  "chunked",
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Curl_set_in_callback`

```

  Curl_set_in_callback(data, true);
  rc = data->set.trailer_callback(&trailers, data->set.trailer_data);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `calculate`

```
  /* the original data is written to the client, but we go on with the
     chunk read process, to properly calculate the content length */
  if(data-...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `callback`

```

  if(!data->set.trailer_callback) {
    CURL_TRC_READ(data, "http_chunk, added last, empty chunk");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `callbacks`

```
  }
  /* We may get here, because we are done or because callbacks paused */
  DEBUGASSERT(ctx->eos || !ctx->read_eos);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `can`

```
    case CHUNK_DATA:
      /* We expect 'datasize' of data. We have 'blen' right now, it can be
         more or less than 'datasize'. Get the smalles...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `case`

```
    switch(ch->state) {
    case CHUNK_HEX:
      if(ISXDIGIT(*buf)) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `changes`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `char`

```
                                    struct Curl_cwriter *cw_next,
                                    const char *buf, size_t blen,
                  ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `check`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunk`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunkbuf`

```
  struct Curl_creader super;
  struct bufq chunkbuf;
  BIT(read_eos);  /* we read an EOS from the next reader */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunked`

```

   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunked_reader`

```

struct chunked_reader {
  struct Curl_creader super;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunked_writer`

```

struct chunked_writer {
  struct Curl_cwriter super;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunking`

```
    if(blen) {
      infof(data, "Leftovers after chunking: %zu bytes", blen);
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `chunks`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `client`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `closed`

```
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
    return CURLE_...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `code`

```
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
  Curl_dyn_init(&ch->trailer, DYN_H1_TRAILER);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `come`

```
      if(*buf == 0x0a) {
        /* we are now expecting data to come, unless size was zero! */
        if(0 == ch->datasize) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `coming`

```

  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `complete`

```
        ch->state = CHUNK_DONE;
        CURL_TRC_WRITE(data, "http_chunk, response complete");
        return CURLE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `const`

```
                                    struct Curl_cwriter *cw_next,
                                    const char *buf, size_t blen,
                  ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `consumed`

```
                                    const char *buf, size_t blen,
                                    size_t *pconsumed)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `containing`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `content`

```
#include "dynbuf.h"
#include "content_encoding.h"
#include "http.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `content_encoding`

```
#include "dynbuf.h"
#include "content_encoding.h"
#include "http.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `continue`

```
      infof(data, "Malformatted trailing header, skipping trailer");
      continue;
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `correctly`

```
  for(tr = trailers; tr; tr = tr->next) {
    /* only add correctly formatted trailers */
    char *ptr = strchr(tr->data, ':');
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cr_chunked_close`

```

static void cr_chunked_close(struct Curl_easy *data,
                             struct Curl_creader *reader)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cr_chunked_init`

```

static CURLcode cr_chunked_init(struct Curl_easy *data,
                                struct Curl_creader *reader)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cr_chunked_read`

```

static CURLcode cr_chunked_read(struct Curl_easy *data,
                                struct Curl_creader *reader,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cr_chunked_total_length`

```

static curl_off_t cr_chunked_total_length(struct Curl_easy *data,
                                          struct Curl_creader *reader)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `crlf`

```
    /* larger read, make a chunk that will fit when read back */
    blen -= (8 + 2 + 2); /* deduct max overhead, 8 hex + 2*crlf */
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `ctx`

```
{
  struct chunked_writer *ctx = writer->ctx;

```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_off_t`

```
      piece = blen;
      if(ch->datasize < (curl_off_t)blen)
        piece = curlx_sotouz(ch->datasize);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_printf`

```
#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
#include "curl_trc.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_slist`

```
  struct chunked_reader *ctx = reader->ctx;
  struct curl_slist *trailers = NULL, *tr;
  CURLcode result;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_slist_free_all`

```
out:
  curl_slist_free_all(trailers);
  CURL_TRC_READ(data, "http_chunk, added last chunk with trailers "
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curl_trc`

```
#include "curl_printf.h"
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `curlx_sotouz`

```
      if(ch->datasize < (curl_off_t)blen)
        piece = curlx_sotouz(ch->datasize);

```

[↑ Back to docs](http_chunks_c_docs.md)

### `curlx_strtoofft`

```
        ch->hexbuffer[ch->hexindex] = 0;
        if(curlx_strtoofft(ch->hexbuffer, NULL, 16, &ch->datasize)) {
          failf(data, "chunk hex-length...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cw_chunked_close`

```

static void cw_chunked_close(struct Curl_easy *data,
                             struct Curl_cwriter *writer)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cw_chunked_init`

```

static CURLcode cw_chunked_init(struct Curl_easy *data,
                                struct Curl_cwriter *writer)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cw_chunked_write`

```

static CURLcode cw_chunked_write(struct Curl_easy *data,
                                 struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `cw_next`

```
                                    struct Curl_chunker *ch,
                                    struct Curl_cwriter *cw_next,
                       ...
```

[↑ Back to docs](http_chunks_c_docs.md)


## D

### `DATA`

```
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `DEBUGASSERT`

```

  DEBUGASSERT(!ctx->read_eos);
  blen = CURLMIN(blen, CURL_CHUNKED_MAXLEN); /* respect our buffer pref */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `DYN_H1_TRAILER`

```
  ch->last_code = CHUNKE_OK;
  Curl_dyn_init(&ch->trailer, DYN_H1_TRAILER);
  ch->ignore_body = ignore_body;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `data`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `datasize`

```
        ch->hexbuffer[ch->hexindex] = 0;
        if(curlx_strtoofft(ch->hexbuffer, NULL, 16, &ch->datasize)) {
          failf(data, "chunk hex-length...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `decent`

```
  if(blen < sizeof(tmp)) {
    /* small read, make a chunk of decent size */
    buf = tmp;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `decoder`

```

/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `decrease`

```
      *pconsumed += piece;
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `deduct`

```
    /* larger read, make a chunk that will fit when read back */
    blen -= (8 + 2 + 2); /* deduct max overhead, 8 hex + 2*crlf */
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `default`

```
  switch(code) {
  default:
    return "OK";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `define`

```
/* max length of an HTTP chunk that we want to generate */
#define CURL_CHUNKED_MINLEN   (1024)
#define CURL_CHUNKED_MAXLEN   (64 * 1024)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `depending`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `digit`

```

   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `digits`

```

   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `done`

```

bool Curl_httpchunk_is_done(struct Curl_easy *data, struct Curl_chunker *ch)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `download`

```
  if(CHUNK_DONE == ctx->ch.state) {
    /* chunks read successfully, download is complete */
    data->req.download_done = TRUE;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `download_done`

```
    /* chunks read successfully, download is complete */
    data->req.download_done = TRUE;
    if(blen) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `dynamically`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `dynbuf`

```
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
#include "content_encoding.h"
```

[↑ Back to docs](http_chunks_c_docs.md)


## E

### `EOS`

```
  }
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Encoding`

```

/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Error`

```
  case CHUNKE_PASSTHRU_ERROR:
    return "Error writing data to client";
  case CHUNKE_BAD_ENCODING:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `each`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `else`

```
      result = Curl_cwriter_write(data, cw_next, CLIENTWRITE_BODY, buf, blen);
    else
      result = Curl_client_write(data, CLIENTWRITE_BODY, (char...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `empty`

```
   the chunk. The chunked encoding is ended by any chunk whose size is
   zero, followed by the trailer, which is terminated by an empty line.

```

[↑ Back to docs](http_chunks_c_docs.md)

### `encoded`

```
    if(CHUNKE_PASSTHRU_ERROR == ctx->ch.last_code) {
      failf(data, "Failed reading the chunked-encoded stream");
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `encoder`

```
/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
  "chunked",
```

[↑ Back to docs](http_chunks_c_docs.md)

### `encoding`

```
#include "dynbuf.h"
#include "content_encoding.h"
#include "http.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `end`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `ended`

```
   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
   zer...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `endif`

```

#endif /* CURL_DISABLE_HTTP */

```

[↑ Back to docs](http_chunks_c_docs.md)

### `enter`

```
    case CHUNK_TRAILER_POSTCR:
      /* We enter this state when a CR should arrive so we expect to
         have to first pass a CR before we wait fo...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `entity`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `eos`

```
  struct bufq chunkbuf;
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned an EOS */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `error`

```
        ch->last_code = CHUNKE_BAD_CHUNK;
        CURL_TRC_WRITE(data, "http_chunk error, expected 0x0a, seeing 0x%ux",
                       (unsign...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `even`

```
        /* Record the length of any data left in the end of the buffer
           even if there is no more chunks to read */
        ch->datasize = bl...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `expect`

```
        if(0 == ch->hexindex) {
          /* This is illegal data, we received junk where we expected
             a hexadecimal digit. */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `expected`

```
        if(0 == ch->hexindex) {
          /* This is illegal data, we received junk where we expected
             a hexadecimal digit. */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `expecting`

```
      if(*buf == 0x0a) {
        /* we are now expecting data to come, unless size was zero! */
        if(0 == ch->datasize) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `ext`

```
 *
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
```

[↑ Back to docs](http_chunks_c_docs.md)

### `extension`

```
 *
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
```

[↑ Back to docs](http_chunks_c_docs.md)


## F

### `FALSE`

```
  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
  return CURLE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Failed`

```
    if(CHUNKE_PASSTHRU_ERROR == ctx->ch.last_code) {
      failf(data, "Failed reading the chunked-encoded stream");
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `failf`

```
        if(ch->hexindex >= CHUNK_MAXNUM_LEN) {
          failf(data, "chunk hex-length longer than %d", CHUNK_MAXNUM_LEN);
          ch->state = CHUNK...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `false`

```
  rc = data->set.trailer_callback(&trailers, data->set.trailer_data);
  Curl_set_in_callback(data, false);

```

[↑ Back to docs](http_chunks_c_docs.md)

### `field`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `fields`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `final`

```
        else {
          /* no trailer, we are on the final CRLF pair */
          ch->state = CHUNK_TRAILER_POSTCR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `first`

```
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `fit`

```
  else {
    /* larger read, make a chunk that will fit when read back */
    blen -= (8 + 2 + 2); /* deduct max overhead, 8 hex + 2*crlf */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `followed`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `for`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `form`

```
/*
 * Chunk format (simplified):
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `format`

```
/*
 * Chunk format (simplified):
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `formatted`

```
  for(tr = trailers; tr; tr = tr->next) {
    /* only add correctly formatted trailers */
    char *ptr = strchr(tr->data, ':');
```

[↑ Back to docs](http_chunks_c_docs.md)

### `forward`

```
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
      blen -= piece;   /* dec...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `found`

```
  case CHUNKE_BAD_CHUNK:
    return "Malformed encoding found";
  case CHUNKE_PASSTHRU_ERROR:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `from`

```
 *
 * Highlights from RFC2616 section 3.6 say:

```

[↑ Back to docs](http_chunks_c_docs.md)

### `full`

```
   information necessary for the recipient to verify that it has
   received the full message.

```

[↑ Back to docs](http_chunks_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)


## G

### `Get`

```
      /* We expect 'datasize' of data. We have 'blen' right now, it can be
         more or less than 'datasize'. Get the smallest piece.
      */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `generate`

```

/* max length of an HTTP chunk that we want to generate */
#define CURL_CHUNKED_MINLEN   (1024)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `get`

```
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `getting`

```
    if(!ctx->read_eos && Curl_bufq_is_empty(&ctx->chunkbuf)) {
      /* Still getting data form the next reader, buffer is empty */
      result = add...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `got`

```
  if(result)
    goto out;

```

[↑ Back to docs](http_chunks_c_docs.md)

### `goto`

```
  if(result)
    goto out;

```

[↑ Back to docs](http_chunks_c_docs.md)


## H

### `HEX`

```
 *
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
```

[↑ Back to docs](http_chunks_c_docs.md)

### `HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_chunks_c_docs.md)

### `Highlights`

```
 *
 * Highlights from RFC2616 section 3.6 say:

```

[↑ Back to docs](http_chunks_c_docs.md)

### `has`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `hdlen`

```
    char hd[11] = "";
    int hdlen;
    size_t n;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `header`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `headers`

```
  if(rc != CURL_TRAILERFUNC_OK) {
    failf(data, "operation aborted by trailing headers callback");
    result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `here`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `hex`

```

   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `hexadecimal`

```
          /* This is illegal data, we received junk where we expected
             a hexadecimal digit. */
          failf(data, "chunk hex-length cha...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `hexbuffer`

```
        }
        ch->hexbuffer[ch->hexindex++] = *buf;
        buf++;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `hexindex`

```
  (void)data;
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `http_chunk`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `http_chunked`

```
          ch->state = CHUNK_DATA;
          CURL_TRC_WRITE(data, "http_chunked, chunk start of %"
                         CURL_FORMAT_CURL_OFF_T " by...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `http_chunks`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `http_te_skip`

```
     chunk read process, to properly calculate the content length */
  if(data->set.http_te_skip && !ch->ignore_body) {
    if(cw_next)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `httpchunk_readwrite`

```

static CURLcode httpchunk_readwrite(struct Curl_easy *data,
                                    struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)


## I

### `ISXDIGIT`

```
    case CHUNK_HEX:
      if(ISXDIGIT(*buf)) {
        if(ch->hexindex >= CHUNK_MAXNUM_LEN) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Illegal`

```
  case CHUNKE_ILLEGAL_HEX:
    return "Illegal or missing hexadecimal sequence";
  case CHUNKE_BAD_CHUNK:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_chunks_c_docs.md)

### `ignore_body`

```
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `illegal`

```
        if(0 == ch->hexindex) {
          /* This is illegal data, we received junk where we expected
             a hexadecimal digit. */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `includes`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `indicating`

```

   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `indicator`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `infof`

```
    if(blen) {
      infof(data, "Leftovers after chunking: %zu bytes", blen);
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `information`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `input`

```
{
  /* this reader changes length depending on input */
  (void)data;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `int`

```
#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
#include "curl_trc.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `into`

```
  if(nread) {
    /* actually got bytes, wrap them into the chunkbuf */
    char hd[11] = "";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `its`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)


## J

### `junk`

```
        if(0 == ch->hexindex) {
          /* This is illegal data, we received junk where we expected
             a hexadecimal digit. */
```

[↑ Back to docs](http_chunks_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)


## L

### `Leftovers`

```
    if(blen) {
      infof(data, "Leftovers after chunking: %zu bytes", blen);
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `larger`

```
  else {
    /* larger read, make a chunk that will fit when read back */
    blen -= (8 + 2 + 2); /* deduct max overhead, 8 hex + 2*crlf */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `last_code`

```
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
  Curl_dyn_init(&ch->trailer, DYN_H1_TRAILER);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `left`

```
      *pconsumed += piece;
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `length`

```
  /* the original data is written to the client, but we go on with the
     chunk read process, to properly calculate the content length */
  if(data-...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `less`

```
#include "strtoofft.h"
#include "warnless.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `limited`

```
      return CURLE_READ_ERROR;
    /* On a soft-limited bufq, we do not need to check that all was written */
    result = Curl_bufq_cwrite(&ctx->chun...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `line`

```
   the chunk. The chunked encoding is ended by any chunk whose size is
   zero, followed by the trailer, which is terminated by an empty line.

```

[↑ Back to docs](http_chunks_c_docs.md)

### `long`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `longer`

```
        if(ch->hexindex >= CHUNK_MAXNUM_LEN) {
          failf(data, "chunk hex-length longer than %d", CHUNK_MAXNUM_LEN);
          ch->state = CHUNK...
```

[↑ Back to docs](http_chunks_c_docs.md)


## M

### `Malformatted`

```
    if(!ptr || *(ptr + 1) != ' ') {
      infof(data, "Malformatted trailing header, skipping trailer");
      continue;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Malformed`

```
  case CHUNKE_BAD_CHUNK:
    return "Malformed encoding found";
  case CHUNKE_PASSTHRU_ERROR:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `made`

```
      result = Curl_bufq_cwrite(&ctx->chunkbuf, "\r\n", 2, &n);
    CURL_TRC_READ(data, "http_chunk, made chunk of %zu bytes -> %d",
                 ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `make`

```
  if(blen < sizeof(tmp)) {
    /* small read, make a chunk of decent size */
    buf = tmp;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `max`

```

/* max length of an HTTP chunk that we want to generate */
#define CURL_CHUNKED_MINLEN   (1024)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `message`

```

   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `missing`

```
  case CHUNKE_ILLEGAL_HEX:
    return "Illegal or missing hexadecimal sequence";
  case CHUNKE_BAD_CHUNK:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `modifies`

```

   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `more`

```
      /* We expect 'datasize' of data. We have 'blen' right now, it can be
         more or less than 'datasize'. Get the smallest piece.
      */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `move`

```
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
      blen -= piece;   /* dec...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `msnprintf`

```

    hdlen = msnprintf(hd, sizeof(hd), "%zx\r\n", nread);
    if(hdlen <= 0)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `multiif`

```
#include "http.h"
#include "multiif.h"
#include "strtoofft.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `must`

```
      if((*buf != 0x0d) && (*buf != 0x0a)) {
        /* not a CR then it must be another header in the trailer */
        ch->state = CHUNK_TRAILER;
```

[↑ Back to docs](http_chunks_c_docs.md)


## N

### `NULL`

```
        ch->hexbuffer[ch->hexindex] = 0;
        if(curlx_strtoofft(ch->hexbuffer, NULL, 16, &ch->datasize)) {
          failf(data, "chunk hex-length...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `name`

```

       chunk-extension= *( ";" chunk-ext-name [ "=" chunk-ext-val ] )
       chunk-ext-name = token
```

[↑ Back to docs](http_chunks_c_docs.md)

### `necessary`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `need`

```
      return CURLE_READ_ERROR;
    /* On a soft-limited bufq, we do not need to check that all was written */
    result = Curl_bufq_cwrite(&ctx->chun...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `next`

```
                                    struct Curl_chunker *ch,
                                    struct Curl_cwriter *cw_next,
                       ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `no_body`

```
  }
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `not`

```

  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `nothing`

```

  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `now`

```
        }
        ch->state = CHUNK_LF; /* now wait for the CRLF */
      }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `nread`

```
  char tmp[CURL_CHUNKED_MINLEN];
  size_t nread;
  bool eos;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `number`

```
  case CHUNKE_TOO_LONG_HEX:
    return "Too long hexadecimal number";
  case CHUNKE_ILLEGAL_HEX:
```

[↑ Back to docs](http_chunks_c_docs.md)


## O

### `OCTET`

```
       chunk-ext-val  = token | quoted-string
       chunk-data     = chunk-size(OCTET)
       trailer        = *(entity-header CRLF)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `OPTIONAL`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Out`

```
  case CHUNKE_OUT_OF_MEMORY:
    return "Out of memory";
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `one`

```

bool Curl_httpchunk_is_done(struct Curl_easy *data, struct Curl_chunker *ch)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `only`

```
  for(tr = trailers; tr; tr = tr->next) {
    /* only add correctly formatted trailers */
    char *ptr = strchr(tr->data, ':');
```

[↑ Back to docs](http_chunks_c_docs.md)

### `operation`

```
  if(rc != CURL_TRAILERFUNC_OK) {
    failf(data, "operation aborted by trailing headers callback");
    result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `order`

```

   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `original`

```

  /* the original data is written to the client, but we go on with the
     chunk read process, to properly calculate the content length */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `our`

```

  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `out`

```
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
    return CURLE_...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `outstanding`

```
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
    return CURLE_...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `over`

```
      if(*buf == 0x0a) {
        /* The last one before we go back to hex state and start all over. */
        Curl_httpchunk_reset(data, ch, ch->igno...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `overhead`

```
    /* larger read, make a chunk that will fit when read back */
    blen -= (8 + 2 + 2); /* deduct max overhead, 8 hex + 2*crlf */
  }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `own`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `pair`

```
        else {
          /* no trailer, we are on the final CRLF pair */
          ch->state = CHUNK_TRAILER_POSTCR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `pass`

```
      /* We enter this state when a CR should arrive so we expect to
         have to first pass a CR before we wait for LF */
      if((*buf != 0x0d)...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `paused`

```
  }
  /* We may get here, because we are done or because callbacks paused */
  DEBUGASSERT(ctx->eos || !ctx->read_eos);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `pconsumed`

```
                                    const char *buf, size_t blen,
                                    size_t *pconsumed)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `peos`

```
                                char *buf, size_t blen,
                                size_t *pnread, bool *peos)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `piece`

```
  CURLcode result = CURLE_OK;
  size_t piece;

```

[↑ Back to docs](http_chunks_c_docs.md)

### `pnread`

```
                                char *buf, size_t blen,
                                size_t *pnread, bool *peos)
{
```

[↑ Back to docs](http_chunks_c_docs.md)

### `pointer`

```
      ch->datasize -= piece; /* decrease amount left to expect */
      buf += piece;    /* move read pointer forward */
      blen -= piece;   /* dec...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `portion`

```

      /* Write the data portion available */
      if(!data->set.http_te_skip && !ch->ignore_body) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `pref`

```
  DEBUGASSERT(!ctx->read_eos);
  blen = CURLMIN(blen, CURL_CHUNKED_MAXLEN); /* respect our buffer pref */
  if(blen < sizeof(tmp)) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `process`

```
  /* the original data is written to the client, but we go on with the
     chunk read process, to properly calculate the content length */
  if(data-...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `produced`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `progress`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `properly`

```
  /* the original data is written to the client, but we go on with the
     chunk read process, to properly calculate the content length */
  if(data-...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `ptr`

```
      if((*buf == 0x0d) || (*buf == 0x0a)) {
        char *tr = Curl_dyn_ptr(&ch->trailer);
        /* this is the end of a trailer, but if the traile...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)


## Q

### `quoted`

```
       chunk-ext-name = token
       chunk-ext-val  = token | quoted-string
       chunk-data     = chunk-size(OCTET)
```

[↑ Back to docs](http_chunks_c_docs.md)


## R

### `RFC2616`

```
 *
 * Highlights from RFC2616 section 3.6 say:

```

[↑ Back to docs](http_chunks_c_docs.md)

### `Record`

```
        (*pconsumed)++;
        /* Record the length of any data left in the end of the buffer
           even if there is no more chunks to read */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `read`

```

static CURLcode httpchunk_readwrite(struct Curl_easy *data,
                                    struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `read_eos`

```
  struct bufq chunkbuf;
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned an EOS */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `reader`

```

struct chunked_reader {
  struct Curl_creader super;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `reading`

```
    if(CHUNKE_PASSTHRU_ERROR == ctx->ch.last_code) {
      failf(data, "Failed reading the chunked-encoded stream");
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `recipient`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `remain`

```
      CURL_TRC_WRITE(data, "http_chunked, write %zu body bytes, %"
                     CURL_FORMAT_CURL_OFF_T " bytes in chunk remain",
             ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `remaining`

```
  else if((type & CLIENTWRITE_EOS) && !data->req.no_body) {
    failf(data, "transfer closed with outstanding read data remaining");
    return CURLE_...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `req`

```

  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `respect`

```
  DEBUGASSERT(!ctx->read_eos);
  blen = CURLMIN(blen, CURL_CHUNKED_MAXLEN); /* respect our buffer pref */
  if(blen < sizeof(tmp)) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `response`

```
        ch->state = CHUNK_DONE;
        CURL_TRC_WRITE(data, "http_chunk, response complete");
        return CURLE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  size_t piece;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `return`

```
  (void)data;
  return ch->state == CHUNK_DONE;
}
```

[↑ Back to docs](http_chunks_c_docs.md)

### `returned`

```
  BIT(read_eos);  /* we read an EOS from the next reader */
  BIT(eos);       /* we have returned an EOS */
};
```

[↑ Back to docs](http_chunks_c_docs.md)

### `right`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `round`

```
      buf += piece;    /* move read pointer forward */
      blen -= piece;   /* decrease space left in this round */
      CURL_TRC_WRITE(data, "http...
```

[↑ Back to docs](http_chunks_c_docs.md)


## S

### `SIZE`

```
 *
 * <HEX SIZE>[ chunk extension ] CRLF
 * <DATA> CRLF
```

[↑ Back to docs](http_chunks_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `STRCONST`

```
          size_t trlen;
          result = Curl_dyn_addn(&ch->trailer, (char *)STRCONST("\x0d\x0a"));
          if(result) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Still`

```
    if(!ctx->read_eos && Curl_bufq_is_empty(&ctx->chunkbuf)) {
      /* Still getting data form the next reader, buffer is empty */
      result = add...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `say`

```
 *
 * Highlights from RFC2616 section 3.6 say:

```

[↑ Back to docs](http_chunks_c_docs.md)

### `section`

```
 *
 * Highlights from RFC2616 section 3.6 say:

```

[↑ Back to docs](http_chunks_c_docs.md)

### `seeing`

```
        ch->last_code = CHUNKE_BAD_CHUNK;
        CURL_TRC_WRITE(data, "http_chunk error, expected 0x0a, seeing 0x%ux",
                       (unsign...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `sendf`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `sequence`

```
  case CHUNKE_ILLEGAL_HEX:
    return "Illegal or missing hexadecimal sequence";
  case CHUNKE_BAD_CHUNK:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `series`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `simplified`

```
/*
 * Chunk format (simplified):
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `size`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `size_t`

```
                                    struct Curl_cwriter *cw_next,
                                    const char *buf, size_t blen,
                  ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `sizeof`

```
  cw_chunked_close,
  sizeof(struct chunked_writer)
};
```

[↑ Back to docs](http_chunks_c_docs.md)

### `skip`

```
     chunk read process, to properly calculate the content length */
  if(data->set.http_te_skip && !ch->ignore_body) {
    if(cw_next)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `skipping`

```
    if(!ptr || *(ptr + 1) != ' ') {
      infof(data, "Malformatted trailing header, skipping trailer");
      continue;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `small`

```
      /* We expect 'datasize' of data. We have 'blen' right now, it can be
         more or less than 'datasize'. Get the smallest piece.
      */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `smallest`

```
      /* We expect 'datasize' of data. We have 'blen' right now, it can be
         more or less than 'datasize'. Get the smallest piece.
      */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `soft`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `space`

```
      buf += piece;    /* move read pointer forward */
      blen -= piece;   /* decrease space left in this round */
      CURL_TRC_WRITE(data, "http...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `start`

```
  (void)data;
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `state`

```
  ch->hexindex = 0;      /* start at 0 */
  ch->state = CHUNK_HEX; /* we get hex first! */
  ch->last_code = CHUNKE_OK;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `states`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `static`

```

static CURLcode httpchunk_readwrite(struct Curl_easy *data,
                                    struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_c_docs.md)

### `strchr`

```
    /* only add correctly formatted trailers */
    char *ptr = strchr(tr->data, ':');
    if(!ptr || *(ptr + 1) != ' ') {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `stream`

```
    if(CHUNKE_PASSTHRU_ERROR == ctx->ch.last_code) {
      failf(data, "Failed reading the chunked-encoded stream");
    }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `string`

```
       chunk-ext-name = token
       chunk-ext-val  = token | quoted-string
       chunk-data     = chunk-size(OCTET)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `strlen`

```
    result = Curl_bufq_cwrite(&ctx->chunkbuf, tr->data,
                              strlen(tr->data), &n);
    if(!result)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `strtoofft`

```
#include "multiif.h"
#include "strtoofft.h"
#include "warnless.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `struct`

```

void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `stuff`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `successfully`

```
  if(CHUNK_DONE == ctx->ch.state) {
    /* chunks read successfully, download is complete */
    data->req.download_done = TRUE;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `super`

```
struct chunked_writer {
  struct Curl_cwriter super;
  struct Curl_chunker ch;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `support`

```
          ch->state = CHUNK_FAILED;
          ch->last_code = CHUNKE_TOO_LONG_HEX; /* longer than we support */
          return CURLE_RECV_ERROR;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `switch`

```
  while(blen) {
    switch(ch->state) {
    case CHUNK_HEX:
```

[↑ Back to docs](http_chunks_c_docs.md)


## T

### `TRUE`

```

  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Too`

```
  case CHUNKE_TOO_LONG_HEX:
    return "Too long hexadecimal number";
  case CHUNKE_ILLEGAL_HEX:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Transfer`

```

/* HTTP chunked Transfer-Encoding decoder */
const struct Curl_cwtype Curl_httpchunk_unencoder = {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `terminal`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `terminated`

```
   the chunk. The chunked encoding is ended by any chunk whose size is
   zero, followed by the trailer, which is terminated by an empty line.

```

[↑ Back to docs](http_chunks_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `than`

```
        if(ch->hexindex >= CHUNK_MAXNUM_LEN) {
          failf(data, "chunk hex-length longer than %d", CHUNK_MAXNUM_LEN);
          ch->state = CHUNK...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `that`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `them`

```
  if(nread) {
    /* actually got bytes, wrap them into the chunkbuf */
    char hd[11] = "";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `then`

```
      if((*buf != 0x0d) && (*buf != 0x0a)) {
        /* not a CR then it must be another header in the trailer */
        ch->state = CHUNK_TRAILER;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `there`

```
        /* this is the end of a trailer, but if the trailer was zero bytes
           there was no trailer and we move on */

```

[↑ Back to docs](http_chunks_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `tmp`

```
  CURLcode result;
  char tmp[CURL_CHUNKED_MINLEN];
  size_t nread;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `token`

```
       chunk-extension= *( ";" chunk-ext-name [ "=" chunk-ext-val ] )
       chunk-ext-name = token
       chunk-ext-val  = token | quoted-string
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trailer`

```
   transfer it as a series of chunks, each with its own size indicator,
   followed by an OPTIONAL trailer containing entity-header fields. This
   al...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trailer_callback`

```

  if(!data->set.trailer_callback) {
    CURL_TRC_READ(data, "http_chunk, added last, empty chunk");
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trailer_data`

```
  Curl_set_in_callback(data, true);
  rc = data->set.trailer_callback(&trailers, data->set.trailer_data);
  Curl_set_in_callback(data, false);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trailers`

```
        if(0 == ch->datasize) {
          ch->state = CHUNK_TRAILER; /* now check for trailers */
        }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trailing`

```
      if(0 == ch->datasize)
        /* end of data this round, we now expect a trailing CRLF */
        ch->state = CHUNK_POSTLF;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `transfer`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `transferred`

```
   followed by an OPTIONAL trailer containing entity-header fields. This
   allows dynamically produced content to be transferred along with the
   in...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `trlen`

```
        if(tr) {
          size_t trlen;
          result = Curl_dyn_addn(&ch->trailer, (char *)STRCONST("\x0d\x0a"));
```

[↑ Back to docs](http_chunks_c_docs.md)

### `true`

```

  Curl_set_in_callback(data, true);
  rc = data->set.trailer_callback(&trailers, data->set.trailer_data);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `type`

```
static CURLcode cw_chunked_write(struct Curl_easy *data,
                                 struct Curl_cwriter *writer, int type,
                     ...
```

[↑ Back to docs](http_chunks_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_chunks_c_docs.md)

### `unless`

```
      if(*buf == 0x0a) {
        /* we are now expecting data to come, unless size was zero! */
        if(0 == ch->datasize) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `unmodified`

```

        /* blen and buf are unmodified */
        ch->hexbuffer[ch->hexindex] = 0;
```

[↑ Back to docs](http_chunks_c_docs.md)

### `unsigned`

```
        CURL_TRC_WRITE(data, "http_chunk error, expected 0x0a, seeing 0x%ux",
                       (unsigned int)*buf);
        return CURLE_RECV_ER...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `urldata`

```

#include "urldata.h" /* it includes http_chunks.h */
#include "curl_printf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)


## V

### `val`

```

       chunk-extension= *( ";" chunk-ext-name [ "=" chunk-ext-val ] )
       chunk-ext-name = token
```

[↑ Back to docs](http_chunks_c_docs.md)

### `valid`

```
        if(curlx_strtoofft(ch->hexbuffer, NULL, 16, &ch->datasize)) {
          failf(data, "chunk hex-length not valid: '%s'", ch->hexbuffer);
      ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `verify`

```
   allows dynamically produced content to be transferred along with the
   information necessary for the recipient to verify that it has
   received t...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `void`

```

void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body)
```

[↑ Back to docs](http_chunks_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_c_docs.md)

### `Write`

```

      /* Write the data portion available */
      if(!data->set.http_te_skip && !ch->ignore_body) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `wait`

```
        }
        ch->state = CHUNK_LF; /* now wait for the CRLF */
      }
```

[↑ Back to docs](http_chunks_c_docs.md)

### `waiting`

```
    case CHUNK_LF:
      /* waiting for the LF after a chunk size */
      if(*buf == 0x0a) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `want`

```

/* max length of an HTTP chunk that we want to generate */
#define CURL_CHUNKED_MINLEN   (1024)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `warnless`

```
#include "strtoofft.h"
#include "warnless.h"

```

[↑ Back to docs](http_chunks_c_docs.md)

### `was`

```
      if(*buf == 0x0a) {
        /* we are now expecting data to come, unless size was zero! */
        if(0 == ch->datasize) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `way`

```

  data->req.chunk = TRUE;      /* chunks coming our way. */
  Curl_httpchunk_init(data, &ctx->ch, FALSE);
```

[↑ Back to docs](http_chunks_c_docs.md)

### `when`

```
    case CHUNK_TRAILER_POSTCR:
      /* We enter this state when a CR should arrive so we expect to
         have to first pass a CR before we wait fo...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `where`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_c_docs.md)

### `while`

```

  while(blen) {
    switch(ch->state) {
```

[↑ Back to docs](http_chunks_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `whose`

```
   The chunk-size field is a string of hex digits indicating the size of
   the chunk. The chunked encoding is ended by any chunk whose size is
   zer...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `will`

```
  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
  if(ch->state == CHUNK_DONE)
```

[↑ Back to docs](http_chunks_c_docs.md)

### `with`

```
   The chunked encoding modifies the body of a message in order to
   transfer it as a series of chunks, each with its own size indicator,
   followed...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `wrap`

```
  if(nread) {
    /* actually got bytes, wrap them into the chunkbuf */
    char hd[11] = "";
```

[↑ Back to docs](http_chunks_c_docs.md)

### `write`

```
#include "curl_trc.h"
#include "sendf.h"   /* for the client write stuff */
#include "dynbuf.h"
```

[↑ Back to docs](http_chunks_c_docs.md)

### `writer`

```
                                    struct Curl_chunker *ch,
                                    struct Curl_cwriter *cw_next,
                       ...
```

[↑ Back to docs](http_chunks_c_docs.md)

### `writing`

```
  case CHUNKE_PASSTHRU_ERROR:
    return "Error writing data to client";
  case CHUNKE_BAD_ENCODING:
```

[↑ Back to docs](http_chunks_c_docs.md)

### `written`

```

  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
```

[↑ Back to docs](http_chunks_c_docs.md)


## X

### `x0a`

```
      /* waiting for the LF after a chunk size */
      if(*buf == 0x0a) {
        /* we are now expecting data to come, unless size was zero! */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `x0d`

```
      }
      else if(*buf != 0x0d) {
        ch->state = CHUNK_FAILED;
```

[↑ Back to docs](http_chunks_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_c_docs.md)

### `yet`

```

  *pconsumed = 0; /* nothing's written yet */
  /* first check terminal states that will not progress anywhere */
```

[↑ Back to docs](http_chunks_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_c_docs.md)


## Z

### `zero`

```
   the chunk. The chunked encoding is ended by any chunk whose size is
   zero, followed by the trailer, which is terminated by an empty line.

```

[↑ Back to docs](http_chunks_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
