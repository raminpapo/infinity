# Keywords Index: bufq.c

**Source:** `third_party/curl/lib/bufq.c`
**Total Keywords:** 263

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_c_docs.md)

### `Add`

```

    /* Add whatever is remaining now to bufq */
    n = Curl_bufq_write(q, buf, len, err);
```

[↑ Back to docs](bufq_c_docs.md)

### `added`

```

    /* Maybe only part of `data` has been added, continue to loop */
    buf += (size_t)n;
```

[↑ Back to docs](bufq_c_docs.md)

### `again`

```
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if we are configured
       * to not use sp...
```

[↑ Back to docs](bufq_c_docs.md)

### `allowed`

```
       (q->opts & BUFQ_OPT_NO_SPARES)) {
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if...
```

[↑ Back to docs](bufq_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `amount`

```
  unsigned char *p = &chunk->x.data[chunk->w_offset];
  size_t n = chunk->dlen - chunk->w_offset; /* free amount */
  ssize_t nread;
```

[↑ Back to docs](bufq_c_docs.md)

### `anchor`

```

static void chunk_list_free(struct buf_chunk **anchor)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `append`

```

static size_t chunk_append(struct buf_chunk *chunk,
                           const unsigned char *buf, size_t len)
```

[↑ Back to docs](bufq_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `asked`

```
    }
    /* give up slurping when we get less bytes than we asked for */
    if(q->tail && !chunk_is_full(q->tail))
```

[↑ Back to docs](bufq_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## B

### `BUFQ_OPT_NONE`

```
{
  bufq_init(q, NULL, chunk_size, max_chunks, BUFQ_OPT_NONE);
}
```

[↑ Back to docs](bufq_c_docs.md)

### `BUFQ_OPT_NO_SPARES`

```
    else if((q->chunk_count > q->max_chunks) ||
       (q->opts & BUFQ_OPT_NO_SPARES)) {
      /* SOFT_LIMIT allowed us more than max. free spares unt...
```

[↑ Back to docs](bufq_c_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```

  if(q->chunk_count >= q->max_chunks && (!(q->opts & BUFQ_OPT_SOFT_LIMIT)))
    return NULL;
```

[↑ Back to docs](bufq_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_c_docs.md)

### `been`

```

    /* Maybe only part of `data` has been added, continue to loop */
    buf += (size_t)n;
```

[↑ Back to docs](bufq_c_docs.md)

### `before`

```
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_c_docs.md)

### `behaves`

```
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * ...
```

[↑ Back to docs](bufq_c_docs.md)

### `blen`

```
  const unsigned char *buf;
  size_t blen;
  ssize_t nwritten = 0;
```

[↑ Back to docs](bufq_c_docs.md)

### `block`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `blocked`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `bool`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `break`

```
      }
      break;
    }
```

[↑ Back to docs](bufq_c_docs.md)

### `buf`

```
#include "curl_setup.h"
#include "bufq.h"

```

[↑ Back to docs](bufq_c_docs.md)

### `buf_chunk`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `bufc_pool`

```

void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
```

[↑ Back to docs](bufq_c_docs.md)

### `bufcp_put`

```

static void bufcp_put(struct bufc_pool *pool,
                      struct buf_chunk *chunk)
```

[↑ Back to docs](bufq_c_docs.md)

### `bufcp_take`

```

static CURLcode bufcp_take(struct bufc_pool *pool,
                           struct buf_chunk **pchunk)
```

[↑ Back to docs](bufq_c_docs.md)

### `buffer`

```
/**
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
```

[↑ Back to docs](bufq_c_docs.md)

### `bufq`

```
#include "curl_setup.h"
#include "bufq.h"

```

[↑ Back to docs](bufq_c_docs.md)

### `bufq_init`

```

static void bufq_init(struct bufq *q, struct bufc_pool *pool,
                      size_t chunk_size, size_t max_chunks, int opts)
```

[↑ Back to docs](bufq_c_docs.md)

### `bufq_slurpn`

```
 */
static ssize_t bufq_slurpn(struct bufq *q, size_t max_len,
                           Curl_bufq_reader *reader, void *reader_ctx,
```

[↑ Back to docs](bufq_c_docs.md)

### `bytes`

```
/**
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
```

[↑ Back to docs](bufq_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `CURLE_AGAIN`

```
  if(!n) {
    *err = CURLE_AGAIN;
    return -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `CURLE_OK`

```
    *pchunk = chunk;
    return CURLE_OK;
  }
```

[↑ Back to docs](bufq_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    *pchunk = NULL;
    return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](bufq_c_docs.md)

### `CURLMIN`

```
  if(n) {
    n = CURLMIN(n, len);
    memcpy(p, buf, n);
```

[↑ Back to docs](bufq_c_docs.md)

### `CURLcode`

```
                            Curl_bufq_reader *reader,
                            void *reader_ctx, CURLcode *err)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufcp_free`

```

void Curl_bufcp_free(struct bufc_pool *pool)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufcp_init`

```

void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_cread`

```

CURLcode Curl_bufq_cread(struct bufq *q, char *buf, size_t len,
                         size_t *pnread)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_cwrite`

```

CURLcode Curl_bufq_cwrite(struct bufq *q,
                          const char *buf, size_t len,
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_free`

```

void Curl_bufq_free(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_init`

```

void Curl_bufq_init2(struct bufq *q, size_t chunk_size, size_t max_chunks,
                     int opts)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_init2`

```

void Curl_bufq_init2(struct bufq *q, size_t chunk_size, size_t max_chunks,
                     int opts)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_initp`

```

void Curl_bufq_initp(struct bufq *q, struct bufc_pool *pool,
                     size_t max_chunks, int opts)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_is_empty`

```

bool Curl_bufq_is_empty(const struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_is_full`

```

bool Curl_bufq_is_full(const struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_len`

```

size_t Curl_bufq_len(const struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_pass`

```

ssize_t Curl_bufq_pass(struct bufq *q, Curl_bufq_writer *writer,
                       void *writer_ctx, CURLcode *err)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_peek`

```

bool Curl_bufq_peek(struct bufq *q,
                    const unsigned char **pbuf, size_t *plen)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_peek_at`

```

bool Curl_bufq_peek_at(struct bufq *q, size_t offset,
                       const unsigned char **pbuf, size_t *plen)
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_read`

```
static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
                           ...
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_reader`

```
static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
                           ...
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_reset`

```

void Curl_bufq_reset(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_sipn`

```

ssize_t Curl_bufq_sipn(struct bufq *q, size_t max_len,
                       Curl_bufq_reader *reader, void *reader_ctx,
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_skip`

```

void Curl_bufq_skip(struct bufq *q, size_t amount)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_slurp`

```
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * the same as `Curl_bufq_slurp()`.
 * Returns the total amount of buf read (ma...
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_space`

```

size_t Curl_bufq_space(const struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_write`

```

ssize_t Curl_bufq_write(struct bufq *q,
                        const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_write_pass`

```

ssize_t Curl_bufq_write_pass(struct bufq *q,
                             const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_c_docs.md)

### `Curl_bufq_writer`

```

ssize_t Curl_bufq_pass(struct bufq *q, Curl_bufq_writer *writer,
                       void *writer_ctx, CURLcode *err)
```

[↑ Back to docs](bufq_c_docs.md)

### `call`

```

  chunk = calloc(1, sizeof(*chunk) + pool->chunk_size);
  if(!chunk) {
```

[↑ Back to docs](bufq_c_docs.md)

### `calloc`

```

  chunk = calloc(1, sizeof(*chunk) + pool->chunk_size);
  if(!chunk) {
```

[↑ Back to docs](bufq_c_docs.md)

### `cannot`

```
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
  return chunk_is_full(q->tail);
```

[↑ Back to docs](bufq_c_docs.md)

### `case`

```
    if(Curl_bufq_is_full(q)) {
      /* try to make room in case we are full */
      n = Curl_bufq_pass(q, writer, writer_ctx, err);
```

[↑ Back to docs](bufq_c_docs.md)

### `char`

```
static size_t chunk_append(struct buf_chunk *chunk,
                           const unsigned char *buf, size_t len)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_append`

```

static size_t chunk_append(struct buf_chunk *chunk,
                           const unsigned char *buf, size_t len)
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_count`

```
  q->tail = NULL;
  q->chunk_count = 0;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_is_empty`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_is_full`

```

static bool chunk_is_full(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_len`

```

static size_t chunk_len(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_list_free`

```

static void chunk_list_free(struct buf_chunk **anchor)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_peek`

```

static void chunk_peek(const struct buf_chunk *chunk,
                       const unsigned char **pbuf, size_t *plen)
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_peek_at`

```

static void chunk_peek_at(const struct buf_chunk *chunk, size_t offset,
                          const unsigned char **pbuf, size_t *plen)
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_read`

```

static size_t chunk_read(struct buf_chunk *chunk,
                         unsigned char *buf, size_t len)
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_reset`

```

static void chunk_reset(struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_size`

```
void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_skip`

```

static size_t chunk_skip(struct buf_chunk *chunk, size_t amount)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_slurpn`

```

static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_space`

```

static size_t chunk_space(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `chunk_written`

```
  while(Curl_bufq_peek(q, &buf, &blen)) {
    ssize_t chunk_written;

```

[↑ Back to docs](bufq_c_docs.md)

### `chunks`

```
static void bufq_init(struct bufq *q, struct bufc_pool *pool,
                      size_t chunk_size, size_t max_chunks, int opts)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `clen`

```
  struct buf_chunk *c = q->head;
  size_t clen;

```

[↑ Back to docs](bufq_c_docs.md)

### `configured`

```
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if we are configured
       * to not use sp...
```

[↑ Back to docs](bufq_c_docs.md)

### `const`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `continue`

```
      c = c->next;
      continue;
    }
```

[↑ Back to docs](bufq_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](bufq_c_docs.md)


## D

### `DEBUGASSERT`

```
  size_t n = chunk->dlen - chunk->w_offset;
  DEBUGASSERT(chunk->dlen >= chunk->w_offset);
  if(n) {
```

[↑ Back to docs](bufq_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `data`

```
{
  unsigned char *p = &chunk->x.data[chunk->w_offset];
  size_t n = chunk->dlen - chunk->w_offset;
```

[↑ Back to docs](bufq_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `different`

```
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `dlen`

```
{
  return chunk->w_offset >= chunk->dlen;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## E

### `edge`

```
    }
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
```

[↑ Back to docs](bufq_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `else`

```
  }
  else if(n <= len) {
    memcpy(buf, p, n);
```

[↑ Back to docs](bufq_c_docs.md)

### `end`

```

static size_t chunk_append(struct buf_chunk *chunk,
                           const unsigned char *buf, size_t len)
```

[↑ Back to docs](bufq_c_docs.md)

### `enter`

```
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
    if(n == 0)
```

[↑ Back to docs](bufq_c_docs.md)

### `eof`

```
  DEBUGASSERT(spare_max > 0);
  memset(pool, 0, sizeof(*pool));
  pool->chunk_size = chunk_size;
```

[↑ Back to docs](bufq_c_docs.md)

### `err`

```
                            Curl_bufq_reader *reader,
                            void *reader_ctx, CURLcode *err)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `error`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `errors`

```
 * Returns the total amount of buf read (may be 0) or -1 on other
 * reader errors.
 * Note that even in case of a -1 chunks may have been read and
```

[↑ Back to docs](bufq_c_docs.md)

### `even`

```
 * reader errors.
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
```

[↑ Back to docs](bufq_c_docs.md)

### `exactly`

```
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * ...
```

[↑ Back to docs](bufq_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## F

### `FALSE`

```
  if(!q->tail || q->spare)
    return FALSE;
  if(q->chunk_count < q->max_chunks)
```

[↑ Back to docs](bufq_c_docs.md)

### `fail`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `first`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `for`

```
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_c_docs.md)

### `free`

```
  unsigned char *p = &chunk->x.data[chunk->w_offset];
  size_t n = chunk->dlen - chunk->w_offset; /* free amount */
  ssize_t nread;
```

[↑ Back to docs](bufq_c_docs.md)

### `full`

```

static bool chunk_is_full(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## G

### `get`

```

static struct buf_chunk *get_spare(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `get_non_full_tail`

```

static struct buf_chunk *get_non_full_tail(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `get_spare`

```

static struct buf_chunk *get_spare(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `give`

```
        }
        /* would block, bufq is full, give up */
        break;
```

[↑ Back to docs](bufq_c_docs.md)


## H

### `has`

```

    /* Maybe only part of `data` has been added, continue to loop */
    buf += (size_t)n;
```

[↑ Back to docs](bufq_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `head`

```
{
  chunk_list_free(&q->head);
  chunk_list_free(&q->spare);
```

[↑ Back to docs](bufq_c_docs.md)

### `here`

```
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
    if(n == 0)
```

[↑ Back to docs](bufq_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `imposed`

```
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * ...
```

[↑ Back to docs](bufq_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `infinite`

```
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
    if(n == 0)
```

[↑ Back to docs](bufq_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](bufq_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `len`

```
{
  return chunk->w_offset >= chunk->dlen;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `length`

```
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_c_docs.md)

### `less`

```
    }
    /* give up slurping when we get less bytes than we asked for */
    if(q->tail && !chunk_is_full(q->tail))
```

[↑ Back to docs](bufq_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `limit`

```
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * ...
```

[↑ Back to docs](bufq_c_docs.md)

### `loop`

```
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
    if(n == 0)
```

[↑ Back to docs](bufq_c_docs.md)


## M

### `Maybe`

```

    /* Maybe only part of `data` has been added, continue to loop */
    buf += (size_t)n;
```

[↑ Back to docs](bufq_c_docs.md)

### `make`

```
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
  return chunk_is_full(q->tail);
```

[↑ Back to docs](bufq_c_docs.md)

### `max`

```

static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
```

[↑ Back to docs](bufq_c_docs.md)

### `max_chunks`

```
static void bufq_init(struct bufq *q, struct bufc_pool *pool,
                      size_t chunk_size, size_t max_chunks, int opts)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `max_len`

```

static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
```

[↑ Back to docs](bufq_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `memcpy`

```
    n = CURLMIN(n, len);
    memcpy(p, buf, n);
    chunk->w_offset += n;
```

[↑ Back to docs](bufq_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](bufq_c_docs.md)

### `memset`

```
  DEBUGASSERT(spare_max > 0);
  memset(pool, 0, sizeof(*pool));
  pool->chunk_size = chunk_size;
```

[↑ Back to docs](bufq_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `might`

```
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
    if(n == 0)
```

[↑ Back to docs](bufq_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `more`

```
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
  return chunk_is_full(q->tail);
```

[↑ Back to docs](bufq_c_docs.md)


## N

### `NULL`

```
{
  chunk->next = NULL;
  chunk->r_offset = chunk->w_offset = 0;
```

[↑ Back to docs](bufq_c_docs.md)

### `Note`

```
 * reader errors.
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
```

[↑ Back to docs](bufq_c_docs.md)

### `new`

```
  if(chunk) {
    /* new tail, and possibly new head */
    if(q->tail) {
```

[↑ Back to docs](bufq_c_docs.md)

### `next`

```
{
  chunk->next = NULL;
  chunk->r_offset = chunk->w_offset = 0;
```

[↑ Back to docs](bufq_c_docs.md)

### `not`

```
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
  return chunk_is_full(q->tail);
```

[↑ Back to docs](bufq_c_docs.md)

### `now`

```

    /* Add whatever is remaining now to bufq */
    n = Curl_bufq_write(q, buf, len, err);
```

[↑ Back to docs](bufq_c_docs.md)

### `nread`

```
  size_t n = chunk->dlen - chunk->w_offset; /* free amount */
  ssize_t nread;

```

[↑ Back to docs](bufq_c_docs.md)

### `nwritten`

```
  struct buf_chunk *tail;
  ssize_t nwritten = 0;
  size_t n;
```

[↑ Back to docs](bufq_c_docs.md)


## O

### `offset`

```
{
  return chunk->r_offset >= chunk->w_offset;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `only`

```

    /* Maybe only part of `data` has been added, continue to loop */
    buf += (size_t)n;
```

[↑ Back to docs](bufq_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `opts`

```
static void bufq_init(struct bufq *q, struct bufc_pool *pool,
                      size_t chunk_size, size_t max_chunks, int opts)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](bufq_c_docs.md)

### `other`

```
 * the same as `Curl_bufq_slurp()`.
 * Returns the total amount of buf read (may be 0) or -1 on other
 * reader errors.
```

[↑ Back to docs](bufq_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](bufq_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `pbuf`

```
static void chunk_peek(const struct buf_chunk *chunk,
                       const unsigned char **pbuf, size_t *plen)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `pchunk`

```
static CURLcode bufcp_take(struct bufc_pool *pool,
                           struct buf_chunk **pchunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_c_docs.md)

### `plen`

```
static void chunk_peek(const struct buf_chunk *chunk,
                       const unsigned char **pbuf, size_t *plen)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `pnread`

```
CURLcode Curl_bufq_cread(struct bufq *q, char *buf, size_t len,
                         size_t *pnread)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `pnwritten`

```
                          const char *buf, size_t len,
                          size_t *pnwritten)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `pool`

```

void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
```

[↑ Back to docs](bufq_c_docs.md)

### `possibly`

```
  if(chunk) {
    /* new tail, and possibly new head */
    if(q->tail) {
```

[↑ Back to docs](bufq_c_docs.md)

### `prune_head`

```

static void prune_head(struct bufq *q)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)


## Q

### `queue`

```
/**
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
```

[↑ Back to docs](bufq_c_docs.md)


## R

### `Read`

```
/**
 * Read up to `max_len` bytes and append it to the end of the buffer queue.
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
```

[↑ Back to docs](bufq_c_docs.md)

### `Returns`

```
 * the same as `Curl_bufq_slurp()`.
 * Returns the total amount of buf read (may be 0) or -1 on other
 * reader errors.
```

[↑ Back to docs](bufq_c_docs.md)

### `r_offset`

```
{
  return chunk->r_offset >= chunk->w_offset;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `read`

```

static size_t chunk_read(struct buf_chunk *chunk,
                         unsigned char *buf, size_t len)
```

[↑ Back to docs](bufq_c_docs.md)

### `reader`

```
static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
                           ...
```

[↑ Back to docs](bufq_c_docs.md)

### `reader_ctx`

```
                            Curl_bufq_reader *reader,
                            void *reader_ctx, CURLcode *err)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `real`

```
      if(!nwritten || *err != CURLE_AGAIN) {
        /* blocked on first write or real error, fail */
        nwritten = -1;
```

[↑ Back to docs](bufq_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `remaining`

```

    /* Add whatever is remaining now to bufq */
    n = Curl_bufq_write(q, buf, len, err);
```

[↑ Back to docs](bufq_c_docs.md)

### `result`

```
  ssize_t n;
  CURLcode result;
  n = Curl_bufq_write(q, (const unsigned char *)buf, len, &result);
```

[↑ Back to docs](bufq_c_docs.md)

### `return`

```
{
  return chunk->r_offset >= chunk->w_offset;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `returning`

```
    }
    /* edge case of writer returning 0 (and len is >0)
     * break or we might enter an infinite loop here */
```

[↑ Back to docs](bufq_c_docs.md)

### `room`

```
    if(Curl_bufq_is_full(q)) {
      /* try to make room in case we are full */
      n = Curl_bufq_pass(q, writer, writer_ctx, err);
```

[↑ Back to docs](bufq_c_docs.md)


## S

### `SOFT_LIMIT`

```

  if(q->chunk_count >= q->max_chunks && (!(q->opts & BUFQ_OPT_SOFT_LIMIT)))
    return NULL;
```

[↑ Back to docs](bufq_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `same`

```
 * if `max_len` is 0, no limit is imposed and the call behaves exactly
 * the same as `Curl_bufq_slurp()`.
 * Returns the total amount of buf read (ma...
```

[↑ Back to docs](bufq_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `size_t`

```

static size_t chunk_len(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `sizeof`

```
  DEBUGASSERT(spare_max > 0);
  memset(pool, 0, sizeof(*pool));
  pool->chunk_size = chunk_size;
```

[↑ Back to docs](bufq_c_docs.md)

### `slurping`

```
    }
    /* give up slurping when we get less bytes than we asked for */
    if(q->tail && !chunk_is_full(q->tail))
```

[↑ Back to docs](bufq_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `space`

```

static size_t chunk_space(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `spare`

```
void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `spare_count`

```
    pool->spare = chunk->next;
    --pool->spare_count;
    chunk_reset(chunk);
```

[↑ Back to docs](bufq_c_docs.md)

### `spare_max`

```
void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `spares`

```
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
  return chunk_is_full(q->tail);
```

[↑ Back to docs](bufq_c_docs.md)

### `ssize_t`

```

static ssize_t chunk_slurpn(struct buf_chunk *chunk, size_t max_len,
                            Curl_bufq_reader *reader,
```

[↑ Back to docs](bufq_c_docs.md)

### `static`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `struct`

```

static bool chunk_is_empty(const struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)


## T

### `TRUE`

```
  if(q->chunk_count > q->max_chunks)
    return TRUE;
  /* we have no spares and cannot make more, is the tail full? */
```

[↑ Back to docs](bufq_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `tail`

```
  chunk_list_free(&q->spare);
  q->tail = NULL;
  q->chunk_count = 0;
```

[↑ Back to docs](bufq_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `than`

```
       (q->opts & BUFQ_OPT_NO_SPARES)) {
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if...
```

[↑ Back to docs](bufq_c_docs.md)

### `that`

```
 * reader errors.
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
```

[↑ Back to docs](bufq_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `them`

```
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if we are configured
       * to not use sp...
```

[↑ Back to docs](bufq_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)

### `total`

```
 * the same as `Curl_bufq_slurp()`.
 * Returns the total amount of buf read (may be 0) or -1 on other
 * reader errors.
```

[↑ Back to docs](bufq_c_docs.md)

### `treat`

```
      if(!nwritten) {
        /* treat as blocked */
        *err = CURLE_AGAIN;
```

[↑ Back to docs](bufq_c_docs.md)

### `try`

```
    if(Curl_bufq_is_full(q)) {
      /* try to make room in case we are full */
      n = Curl_bufq_pass(q, writer, writer_ctx, err);
```

[↑ Back to docs](bufq_c_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufq_c_docs.md)

### `unsigned`

```
static size_t chunk_append(struct buf_chunk *chunk,
                           const unsigned char *buf, size_t len)
{
```

[↑ Back to docs](bufq_c_docs.md)

### `until`

```
       (q->opts & BUFQ_OPT_NO_SPARES)) {
      /* SOFT_LIMIT allowed us more than max. free spares until
       * we are at max again. Or free them if...
```

[↑ Back to docs](bufq_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)


## V

### `void`

```

static void chunk_reset(struct buf_chunk *chunk)
{
```

[↑ Back to docs](bufq_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_c_docs.md)

### `w_offset`

```
{
  return chunk->r_offset >= chunk->w_offset;
}
```

[↑ Back to docs](bufq_c_docs.md)

### `whatever`

```

    /* Add whatever is remaining now to bufq */
    n = Curl_bufq_write(q, buf, len, err);
```

[↑ Back to docs](bufq_c_docs.md)

### `when`

```
    }
    /* give up slurping when we get less bytes than we asked for */
    if(q->tail && !chunk_is_full(q->tail))
```

[↑ Back to docs](bufq_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_c_docs.md)

### `while`

```
  struct buf_chunk *chunk;
  while(*anchor) {
    chunk = *anchor;
```

[↑ Back to docs](bufq_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_c_docs.md)

### `will`

```
 * Note that even in case of a -1 chunks may have been read and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_c_docs.md)

### `would`

```
        }
        /* would block, bufq is full, give up */
        break;
```

[↑ Back to docs](bufq_c_docs.md)

### `write`

```

ssize_t Curl_bufq_write(struct bufq *q,
                        const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_c_docs.md)

### `writer`

```

ssize_t Curl_bufq_pass(struct bufq *q, Curl_bufq_writer *writer,
                       void *writer_ctx, CURLcode *err)
```

[↑ Back to docs](bufq_c_docs.md)

### `writer_ctx`

```
ssize_t Curl_bufq_pass(struct bufq *q, Curl_bufq_writer *writer,
                       void *writer_ctx, CURLcode *err)
{
```

[↑ Back to docs](bufq_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
