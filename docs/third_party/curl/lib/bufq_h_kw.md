# Keywords Index: bufq.h

**Source:** `third_party/curl/lib/bufq.h`
**Total Keywords:** 337

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_h_docs.md)

### `All`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `after`

```
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* one after last written byte */
  union {
```

[↑ Back to docs](bufq_h_docs.md)

### `alignment`

```
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
  } x;
```

[↑ Back to docs](bufq_h_docs.md)

### `all`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `allocated`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `allocations`

```
 * be expected to be written successfully to the bufq,
 * providing no memory allocations fail.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `allow`

```
 * as reading from an empty bufq.
 * With `BUFQ_OPT_SOFT_LIMIT` set, a bufq will allow writing becond this
 * limit and use more than `max_chunks`. Ho...
```

[↑ Back to docs](bufq_h_docs.md)

### `allows`

```
 * Make `max_chunks` a "soft" limit. A bufq will report that it is "full"
 * when `max_chunks` are used, but allows writing beyond this limit.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `amount`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `any`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `append`

```
/**
 * Read date and append it to the end of the buffer queue until the
 * reader returns blocking or the queue is full. A reader returns
```

[↑ Back to docs](bufq_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `around`

```
 * Reset the buffer queue to be empty. Will keep any allocated buffer
 * chunks around.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `attempts`

```
/**
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
```

[↑ Back to docs](bufq_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)


## B

### `BUFQ_OPT_`

```
 * e.g. when the head chunk is partially read. `len` may also become
 * larger than the max when option `BUFQ_OPT_SOFT_LIMIT` is used.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `BUFQ_OPT_NONE`

```
 * -1, CURLE_AGAIN. */
#define BUFQ_OPT_NONE        (0)
/**
```

[↑ Back to docs](bufq_h_docs.md)

### `BUFQ_OPT_NO_SPARES`

```
 * By default and without a pool, a bufq will keep chunks that read
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and...
```

[↑ Back to docs](bufq_h_docs.md)

### `BUFQ_OPT_SOFT_LIMIT`

```
 * e.g. when the head chunk is partially read. `len` may also become
 * larger than the max when option `BUFQ_OPT_SOFT_LIMIT` is used.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_h_docs.md)

### `become`

```
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
 * larger ...
```

[↑ Back to docs](bufq_h_docs.md)

### `becond`

```
 * as reading from an empty bufq.
 * With `BUFQ_OPT_SOFT_LIMIT` set, a bufq will allow writing becond this
 * limit and use more than `max_chunks`. Ho...
```

[↑ Back to docs](bufq_h_docs.md)

### `been`

```
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been written and
 * the buffer queue will h...
```

[↑ Back to docs](bufq_h_docs.md)

### `before`

```
 * Note that in case of a -1 chunks may have been written and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `behaviour`

```
/**
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
```

[↑ Back to docs](bufq_h_docs.md)

### `below`

```
  size_t chunk_size;            /* size of chunks to manage */
  int opts;                     /* options for handling queue, see below */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `besides`

```
 * Read *once* up to `max_len` bytes and append it to the buffer.
 * if `max_len` is 0, no limit is imposed besides the chunk space.
 * Returns the to...
```

[↑ Back to docs](bufq_h_docs.md)

### `beyond`

```
 * Make `max_chunks` a "soft" limit. A bufq will report that it is "full"
 * when `max_chunks` are used, but allows writing beyond this limit.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `blocking`

```
 * the amount of buf written. A writer may return -1 and CURLE_AGAIN
 * to indicate blocking at which point the queue will stop and return
 * the amou...
```

[↑ Back to docs](bufq_h_docs.md)

### `bool`

```
 */
bool Curl_bufq_is_empty(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `buf`

```
 */
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
```

[↑ Back to docs](bufq_h_docs.md)

### `buf_chunk`

```
 */
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
```

[↑ Back to docs](bufq_h_docs.md)

### `bufc_pool`

```
 */
struct bufc_pool {
  struct buf_chunk *spare;  /* list of available spare chunks */
```

[↑ Back to docs](bufq_h_docs.md)

### `buffer`

```
  union {
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
```

[↑ Back to docs](bufq_h_docs.md)

### `buffered`

```
 * Tell the buffer queue to discard `amount` buf bytes at the head
 * of the queue. Skipping more buf than is currently buffered will
 * just empty th...
```

[↑ Back to docs](bufq_h_docs.md)

### `buffers`

```
/**
 * Initialize a buffer queue that can hold up to `max_chunks` buffers
 * each of size `chunk_size`. The bufq will not allow writing of
```

[↑ Back to docs](bufq_h_docs.md)

### `bufq`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `bufqs`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `byte`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `bytes`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `CURLE_AGAIN`

```
 *
 * By default, writing to a full bufq will return (-1, CURLE_AGAIN). Same
 * as reading from an empty bufq.
```

[↑ Back to docs](bufq_h_docs.md)

### `CURLcode`

```
                        const unsigned char *buf, size_t len,
                        CURLcode *err);

```

[↑ Back to docs](bufq_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufcp_free`

```

void Curl_bufcp_free(struct bufc_pool *pool);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufcp_init`

```

void Curl_bufcp_init(struct bufc_pool *pool,
                     size_t chunk_size, size_t spare_max);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_cread`

```

CURLcode Curl_bufq_cread(struct bufq *q, char *buf, size_t len,
                         size_t *pnread);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_cwrite`

```

CURLcode Curl_bufq_cwrite(struct bufq *q,
                         const char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_free`

```
 */
void Curl_bufq_free(struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_init`

```
 */
void Curl_bufq_init(struct bufq *q, size_t chunk_size, size_t max_chunks);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_init2`

```
 */
void Curl_bufq_init2(struct bufq *q, size_t chunk_size,
                     size_t max_chunks, int opts);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_initp`

```

void Curl_bufq_initp(struct bufq *q, struct bufc_pool *pool,
                     size_t max_chunks, int opts);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_is_empty`

```
 */
bool Curl_bufq_is_empty(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_is_full`

```
 */
bool Curl_bufq_is_full(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_len`

```
 */
size_t Curl_bufq_len(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_pass`

```
 */
ssize_t Curl_bufq_pass(struct bufq *q, Curl_bufq_writer *writer,
                       void *writer_ctx, CURLcode *err);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_peek`

```
 */
bool Curl_bufq_peek(struct bufq *q,
                    const unsigned char **pbuf, size_t *plen);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_peek_at`

```

bool Curl_bufq_peek_at(struct bufq *q, size_t offset,
                       const unsigned char **pbuf, size_t *plen);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_read`

```
 */
ssize_t Curl_bufq_read(struct bufq *q, unsigned char *buf, size_t len,
                        CURLcode *err);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_reader`

```

typedef ssize_t Curl_bufq_reader(void *reader_ctx,
                                 unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_reset`

```
 */
void Curl_bufq_reset(struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_sipn`

```
 */
ssize_t Curl_bufq_sipn(struct bufq *q, size_t max_len,
                       Curl_bufq_reader *reader, void *reader_ctx,
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_skip`

```
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_slurp`

```
 */
ssize_t Curl_bufq_slurp(struct bufq *q, Curl_bufq_reader *reader,
                        void *reader_ctx, CURLcode *err);
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_space`

```
 */
size_t Curl_bufq_space(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_write`

```
 */
ssize_t Curl_bufq_write(struct bufq *q,
                        const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_write_pass`

```
 */
ssize_t Curl_bufq_write_pass(struct bufq *q,
                             const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `Curl_bufq_writer`

```

typedef ssize_t Curl_bufq_writer(void *writer_ctx,
                                 const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `callback`

```
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf' might get passed directly
 * on or is place...
```

[↑ Back to docs](bufq_h_docs.md)

### `calls`

```
 * to 0 when no bytes are available.
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
```

[↑ Back to docs](bufq_h_docs.md)

### `can`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `case`

```
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been written and
 * the buffer queue will h...
```

[↑ Back to docs](bufq_h_docs.md)

### `cause`

```
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is returned if the buffer queue is full.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `char`

```
  union {
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
```

[↑ Back to docs](bufq_h_docs.md)

### `chunk`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `chunk_count`

```
  struct bufc_pool *pool;       /* optional pool for free chunks */
  size_t chunk_count;           /* current number of chunks in `head+spare` */
  s...
```

[↑ Back to docs](bufq_h_docs.md)

### `chunk_size`

```
  struct buf_chunk *spare;  /* list of available spare chunks */
  size_t chunk_size;        /* the size of chunks in this pool */
  size_t spare_coun...
```

[↑ Back to docs](bufq_h_docs.md)

### `chunks`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `code`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `const`

```
 */
size_t Curl_bufq_len(const struct bufq *q);

```

[↑ Back to docs](bufq_h_docs.md)

### `content`

```
 * The size is fixed a creation with read and write offset
 * for where unread content is.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `copied`

```
/**
 * Write buf to the end of the buffer queue. The buf is copied
 * and the amount of copied bytes is returned.
```

[↑ Back to docs](bufq_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `creation`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](bufq_h_docs.md)

### `current`

```
  size_t chunk_size;        /* the size of chunks in this pool */
  size_t spare_count;       /* current number of spare chunks in list */
  size_t sp...
```

[↑ Back to docs](bufq_h_docs.md)

### `currently`

```
 * Tell the buffer queue to discard `amount` buf bytes at the head
 * of the queue. Skipping more buf than is currently buffered will
 * just empty th...
```

[↑ Back to docs](bufq_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Default`

```
/**
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
```

[↑ Back to docs](bufq_h_docs.md)

### `Does`

```
 * Peek at the head chunk in the buffer queue. Returns a pointer to
 * the chunk buf (at the current offset) and its length. Does not
 * modify the bu...
```

[↑ Back to docs](bufq_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `data`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `date`

```
/**
 * Read date and append it to the end of the buffer queue until the
 * reader returns blocking or the queue is full. A reader returns
```

[↑ Back to docs](bufq_h_docs.md)

### `default`

```
 *
 * By default, a bufq can hold up to `max_chunks * chunk_size` number
 * of bytes. When `max_chunks` are used (in the `head` list) and the
```

[↑ Back to docs](bufq_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_BUFQ_H
#define HEADER_CURL_BUFQ_H
/***************************************************************************
```

[↑ Back to docs](bufq_h_docs.md)

### `delegated`

```
 * When providing a pool to a bufq, all chunk creation and spare handling
 * will be delegated to that pool.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `depending`

```
 * callback when it sees fit. 'buf' might get passed directly
 * on or is placed into the buffer, depending on `len` and current
 * amount buffered, c...
```

[↑ Back to docs](bufq_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `different`

```
 * Note that in case of a -1 chunks may have been written and
 * the buffer queue will have different length than before.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `directly`

```
 * Write buf to the end of the buffer queue.
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf...
```

[↑ Back to docs](bufq_h_docs.md)

### `disable`

```
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and free chunks once they become empty.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `discard`

```
/**
 * Tell the buffer queue to discard `amount` buf bytes at the head
 * of the queue. Skipping more buf than is currently buffered will
```

[↑ Back to docs](bufq_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `dlen`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `done`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `dummy`

```
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
  } x;
```

[↑ Back to docs](bufq_h_docs.md)


## E

### `each`

```
 * Initialize a buffer queue that can hold up to `max_chunks` buffers
 * each of size `chunk_size`. The bufq will not allow writing of
 * more bytes t...
```

[↑ Back to docs](bufq_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `empty`

```
 *
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
```

[↑ Back to docs](bufq_h_docs.md)

### `end`

```
/**
 * Write buf to the end of the buffer queue. The buf is copied
 * and the amount of copied bytes is returned.
```

[↑ Back to docs](bufq_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_BUFQ_H */

```

[↑ Back to docs](bufq_h_docs.md)

### `err`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `error`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `errors`

```
 * the amount of buf passed so far.
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been wr...
```

[↑ Back to docs](bufq_h_docs.md)

### `etc`

```
 * on or is placed into the buffer, depending on `len` and current
 * amount buffered, chunk size, etc.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `except`

```
 * is full nevertheless. This is provided for situation where writes
 * preferably never fail (except for memory exhaustion).
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `exhaustion`

```
 * is full nevertheless. This is provided for situation where writes
 * preferably never fail (except for memory exhaustion).
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `expected`

```
 * The returned length is the number of bytes that can
 * be expected to be written successfully to the bufq,
 * providing no memory allocations fail.
```

[↑ Back to docs](bufq_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_h_docs.md)


## F

### `For`

```
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Free`

```
/**
 * Free all resources held by the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `fail`

```
 * is full nevertheless. This is provided for situation where writes
 * preferably never fail (except for memory exhaustion).
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `far`

```
 * to indicate blocking at which point the queue will stop and return
 * the amount of buf passed so far.
 * -1 is returned on any other errors report...
```

[↑ Back to docs](bufq_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `first`

```
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* on...
```

[↑ Back to docs](bufq_h_docs.md)

### `fit`

```
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf' might get passed directly
 * on or is place...
```

[↑ Back to docs](bufq_h_docs.md)

### `fixed`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `for`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `free`

```

void Curl_bufcp_free(struct bufc_pool *pool);

```

[↑ Back to docs](bufq_h_docs.md)

### `from`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `full`

```
 *
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
```

[↑ Back to docs](bufq_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufq_h_docs.md)


## G

### `get`

```
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf' might get passed directly
 * on or is place...
```

[↑ Back to docs](bufq_h_docs.md)

### `given`

```
 * Initialize a buffer queue that can hold up to `max_chunks` buffers
 * each of size `chunk_size` with the given options. See `BUFQ_OPT_*`.
 */
```

[↑ Back to docs](bufq_h_docs.md)


## H

### `HEADER_CURL_BUFQ_H`

```
#ifndef HEADER_CURL_BUFQ_H
#define HEADER_CURL_BUFQ_H
```

[↑ Back to docs](bufq_h_docs.md)

### `However`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `handling`

```
 *
 * When providing a pool to a bufq, all chunk creation and spare handling
 * will be delegated to that pool.
```

[↑ Back to docs](bufq_h_docs.md)

### `hard`

```
/**
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
```

[↑ Back to docs](bufq_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `head`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `held`

```
 * each of size `chunk_size`. The bufq will not allow writing of
 * more bytes than can be held in `max_chunks`.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `hold`

```
 *
 * By default, a bufq can hold up to `max_chunks * chunk_size` number
 * of bytes. When `max_chunks` are used (in the `head` list) and the
```

[↑ Back to docs](bufq_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](bufq_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Initialize`

```
/**
 * Initialize a buffer queue that can hold up to `max_chunks` buffers
 * each of size `chunk_size`. The bufq will not allow writing of
```

[↑ Back to docs](bufq_h_docs.md)

### `Its`

```
 *
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
```

[↑ Back to docs](bufq_h_docs.md)

### `iff`

```
/**
 * Returns TRUE iff there is no data in the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_BUFQ_H
#define HEADER_CURL_BUFQ_H
```

[↑ Back to docs](bufq_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `imposed`

```
 * Read *once* up to `max_len` bytes and append it to the buffer.
 * if `max_len` is 0, no limit is imposed besides the chunk space.
 * Returns the to...
```

[↑ Back to docs](bufq_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](bufq_h_docs.md)

### `indicate`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `indicates`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `information`

```
 * to 0 when no bytes are available.
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
```

[↑ Back to docs](bufq_h_docs.md)

### `instances`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `int`

```
  size_t chunk_size;            /* size of chunks to manage */
  int opts;                     /* options for handling queue, see below */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `into`

```
 * callback when it sees fit. 'buf' might get passed directly
 * on or is placed into the buffer, depending on `len` and current
 * amount buffered, c...
```

[↑ Back to docs](bufq_h_docs.md)

### `its`

```
 * By default and without a pool, a bufq will keep chunks that read
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and...
```

[↑ Back to docs](bufq_h_docs.md)


## J

### `just`

```
 * of the queue. Skipping more buf than is currently buffered will
 * just empty the queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `keep`

```
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
```

[↑ Back to docs](bufq_h_docs.md)

### `keeping`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `larger`

```
 * e.g. when the head chunk is partially read. `len` may also become
 * larger than the max when option `BUFQ_OPT_SOFT_LIMIT` is used.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `last`

```
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* one after last written byte */
  union {
```

[↑ Back to docs](bufq_h_docs.md)

### `left`

```
/**
 * Returns TRUE iff there is no space left in the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `len`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `length`

```
 * Return the total amount of free space in the queue.
 * The returned length is the number of bytes that can
 * be expected to be written successfull...
```

[↑ Back to docs](bufq_h_docs.md)

### `less`

```
 *
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
```

[↑ Back to docs](bufq_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `limit`

```
 * With `BUFQ_OPT_SOFT_LIMIT` set, a bufq will allow writing becond this
 * limit and use more than `max_chunks`. However it will report that it
 * is...
```

[↑ Back to docs](bufq_h_docs.md)

### `list`

```
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
```

[↑ Back to docs](bufq_h_docs.md)


## M

### `Make`

```
/**
 * Make `max_chunks` a "soft" limit. A bufq will report that it is "full"
 * when `max_chunks` are used, but allows writing beyond this limit.
```

[↑ Back to docs](bufq_h_docs.md)

### `manage`

```
  size_t max_chunks;            /* max `head` chunks to use */
  size_t chunk_size;            /* size of chunks to manage */
  int opts;             ...
```

[↑ Back to docs](bufq_h_docs.md)

### `many`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `max`

```
  size_t spare_count;       /* current number of spare chunks in list */
  size_t spare_max;         /* max number of spares to keep */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `max_chunks`

```
 *
 * By default, a bufq can hold up to `max_chunks * chunk_size` number
 * of bytes. When `max_chunks` are used (in the `head` list) and the
```

[↑ Back to docs](bufq_h_docs.md)

### `max_len`

```
/**
 * Read *once* up to `max_len` bytes and append it to the buffer.
 * if `max_len` is 0, no limit is imposed besides the chunk space.
```

[↑ Back to docs](bufq_h_docs.md)

### `maximum`

```
 *
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
```

[↑ Back to docs](bufq_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `meaning`

```
/**
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
```

[↑ Back to docs](bufq_h_docs.md)

### `memory`

```
 * is full nevertheless. This is provided for situation where writes
 * preferably never fail (except for memory exhaustion).
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `might`

```
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf' might get passed directly
 * on or is place...
```

[↑ Back to docs](bufq_h_docs.md)

### `modified`

```
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `more`

```
 * With `BUFQ_OPT_SOFT_LIMIT` set, a bufq will allow writing becond this
 * limit and use more than `max_chunks`. However it will report that it
 * is...
```

[↑ Back to docs](bufq_h_docs.md)


## N

### `NULL`

```
 * modify the buffer queue.
 * Returns TRUE iff bytes are available. Sets `pbuf` to NULL and `plen`
 * to 0 when no bytes are available.
```

[↑ Back to docs](bufq_h_docs.md)

### `Note`

```
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been written and
 * the buffer queue will h...
```

[↑ Back to docs](bufq_h_docs.md)

### `neither`

```
 *
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
```

[↑ Back to docs](bufq_h_docs.md)

### `never`

```
 * limit and use more than `max_chunks`. However it will report that it
 * is full nevertheless. This is provided for situation where writes
 * prefer...
```

[↑ Back to docs](bufq_h_docs.md)

### `nevertheless`

```
 * limit and use more than `max_chunks`. However it will report that it
 * is full nevertheless. This is provided for situation where writes
 * prefer...
```

[↑ Back to docs](bufq_h_docs.md)

### `next`

```
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
```

[↑ Back to docs](bufq_h_docs.md)

### `not`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `number`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)


## O

### `Option`

```
 * By default and without a pool, a bufq will keep chunks that read
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and...
```

[↑ Back to docs](bufq_h_docs.md)

### `offset`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `once`

```
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and free chunks once they become empty.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `one`

```
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* one after last written byte */
  union {
```

[↑ Back to docs](bufq_h_docs.md)

### `operate`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `option`

```
 * e.g. when the head chunk is partially read. `len` may also become
 * larger than the max when option `BUFQ_OPT_SOFT_LIMIT` is used.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `optional`

```
  struct buf_chunk *spare;      /* list of free chunks, unless `pool` */
  struct bufc_pool *pool;       /* optional pool for free chunks */
  size_t ...
```

[↑ Back to docs](bufq_h_docs.md)

### `options`

```
  size_t chunk_size;            /* size of chunks to manage */
  int opts;                     /* options for handling queue, see below */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `opts`

```
  size_t chunk_size;            /* size of chunks to manage */
  int opts;                     /* options for handling queue, see below */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `other`

```
 * the amount of buf passed so far.
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been wr...
```

[↑ Back to docs](bufq_h_docs.md)


## P

### `Passes`

```
/**
 * Passes the chunks in the buffer queue to the writer and returns
 * the amount of buf written. A writer may return -1 and CURLE_AGAIN
```

[↑ Back to docs](bufq_h_docs.md)

### `Peek`

```
/**
 * Peek at the head chunk in the buffer queue. Returns a pointer to
 * the chunk buf (at the current offset) and its length. Does not
```

[↑ Back to docs](bufq_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](bufq_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `partially`

```
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
 * larger ...
```

[↑ Back to docs](bufq_h_docs.md)

### `passed`

```
 * to indicate blocking at which point the queue will stop and return
 * the amount of buf passed so far.
 * -1 is returned on any other errors report...
```

[↑ Back to docs](bufq_h_docs.md)

### `pbuf`

```
 * modify the buffer queue.
 * Returns TRUE iff bytes are available. Sets `pbuf` to NULL and `plen`
 * to 0 when no bytes are available.
```

[↑ Back to docs](bufq_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_h_docs.md)

### `placed`

```
 * callback when it sees fit. 'buf' might get passed directly
 * on or is placed into the buffer, depending on `len` and current
 * amount buffered, c...
```

[↑ Back to docs](bufq_h_docs.md)

### `plen`

```
 * modify the buffer queue.
 * Returns TRUE iff bytes are available. Sets `pbuf` to NULL and `plen`
 * to 0 when no bytes are available.
```

[↑ Back to docs](bufq_h_docs.md)

### `pnread`

```
CURLcode Curl_bufq_cread(struct bufq *q, char *buf, size_t len,
                         size_t *pnread);

```

[↑ Back to docs](bufq_h_docs.md)

### `pnwritten`

```
                         const char *buf, size_t len,
                         size_t *pnwritten);

```

[↑ Back to docs](bufq_h_docs.md)

### `point`

```
/**
 * Peek at the head chunk in the buffer queue. Returns a pointer to
 * the chunk buf (at the current offset) and its length. Does not
```

[↑ Back to docs](bufq_h_docs.md)

### `pointer`

```
/**
 * Peek at the head chunk in the buffer queue. Returns a pointer to
 * the chunk buf (at the current offset) and its length. Does not
```

[↑ Back to docs](bufq_h_docs.md)

### `pool`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `preferably`

```
 * is full nevertheless. This is provided for situation where writes
 * preferably never fail (except for memory exhaustion).
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `provided`

```
 * limit and use more than `max_chunks`. However it will report that it
 * is full nevertheless. This is provided for situation where writes
 * prefer...
```

[↑ Back to docs](bufq_h_docs.md)

### `providing`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)


## Q

### `queue`

```
/**
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
```

[↑ Back to docs](bufq_h_docs.md)


## R

### `Read`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Reading`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Repeated`

```
 * to 0 when no bytes are available.
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
```

[↑ Back to docs](bufq_h_docs.md)

### `Reset`

```
/**
 * Reset the buffer queue to be empty. Will keep any allocated buffer
 * chunks around.
```

[↑ Back to docs](bufq_h_docs.md)

### `Return`

```
/**
 * Return the total amount of data in the queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `Returns`

```
/**
 * Returns TRUE iff there is no data in the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `r_offset`

```
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* on...
```

[↑ Back to docs](bufq_h_docs.md)

### `read`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `reader`

```

typedef ssize_t Curl_bufq_reader(void *reader_ctx,
                                 unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `reader_ctx`

```

typedef ssize_t Curl_bufq_reader(void *reader_ctx,
                                 unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `reading`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `refused`

```
 * Default behaviour: chunk limit is "hard", meaning attempts to write
 * more bytes than can be hold in `max_chunks` is refused and will return
 * -1...
```

[↑ Back to docs](bufq_h_docs.md)

### `report`

```
 * of bytes. When `max_chunks` are used (in the `head` list) and the
 * `tail` chunk is full, the bufq will report that it is full.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `reported`

```
 * the amount of buf passed so far.
 * -1 is returned on any other errors reported by the writer.
 * Note that in case of a -1 chunks may have been wr...
```

[↑ Back to docs](bufq_h_docs.md)

### `resources`

```
/**
 * Free all resources held by the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `return`

```
 *
 * By default, writing to a full bufq will return (-1, CURLE_AGAIN). Same
 * as reading from an empty bufq.
```

[↑ Back to docs](bufq_h_docs.md)

### `returned`

```
 * Return the total amount of free space in the queue.
 * The returned length is the number of bytes that can
 * be expected to be written successfull...
```

[↑ Back to docs](bufq_h_docs.md)

### `returns`

```
/**
 * Passes the chunks in the buffer queue to the writer and returns
 * the amount of buf written. A writer may return -1 and CURLE_AGAIN
```

[↑ Back to docs](bufq_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `Same`

```
 *
 * By default, writing to a full bufq will return (-1, CURLE_AGAIN). Same
 * as reading from an empty bufq.
```

[↑ Back to docs](bufq_h_docs.md)

### `See`

```
 * Initialize a buffer queue that can hold up to `max_chunks` buffers
 * each of size `chunk_size` with the given options. See `BUFQ_OPT_*`.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `Sets`

```
 * modify the buffer queue.
 * Returns TRUE iff bytes are available. Sets `pbuf` to NULL and `plen`
 * to 0 when no bytes are available.
```

[↑ Back to docs](bufq_h_docs.md)

### `Skipping`

```
 * Tell the buffer queue to discard `amount` buf bytes at the head
 * of the queue. Skipping more buf than is currently buffered will
 * just empty th...
```

[↑ Back to docs](bufq_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `safe`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `same`

```
/**
 * A pool for providing/keeping a number of chunks of the same size
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `see`

```
  size_t chunk_size;            /* size of chunks to manage */
  int opts;                     /* options for handling queue, see below */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `sees`

```
 * Will write bufq content or passed `buf` directly using the `writer`
 * callback when it sees fit. 'buf' might get passed directly
 * on or is place...
```

[↑ Back to docs](bufq_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `set`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](bufq_h_docs.md)

### `setting`

```
 * and the amount of copied bytes is returned.
 * A return code of -1 indicates an error, setting `err` to the
 * cause. An err of CURLE_AGAIN is retu...
```

[↑ Back to docs](bufq_h_docs.md)

### `shared`

```
 *
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
```

[↑ Back to docs](bufq_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `situation`

```
 * limit and use more than `max_chunks`. However it will report that it
 * is full nevertheless. This is provided for situation where writes
 * prefer...
```

[↑ Back to docs](bufq_h_docs.md)

### `size`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `size_t`

```
  struct buf_chunk *next;  /* to keep it in a list */
  size_t dlen;             /* the amount of allocated x.data[] */
  size_t r_offset;         /* ...
```

[↑ Back to docs](bufq_h_docs.md)

### `soft`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `space`

```
/**
 * Return the total amount of free space in the queue.
 * The returned length is the number of bytes that can
```

[↑ Back to docs](bufq_h_docs.md)

### `spare`

```
struct bufc_pool {
  struct buf_chunk *spare;  /* list of available spare chunks */
  size_t chunk_size;        /* the size of chunks in this pool */
```

[↑ Back to docs](bufq_h_docs.md)

### `spare_count`

```
  size_t chunk_size;        /* the size of chunks in this pool */
  size_t spare_count;       /* current number of spare chunks in list */
  size_t sp...
```

[↑ Back to docs](bufq_h_docs.md)

### `spare_max`

```
  size_t spare_count;       /* current number of spare chunks in list */
  size_t spare_max;         /* max number of spares to keep */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `spares`

```
  size_t spare_count;       /* current number of spare chunks in list */
  size_t spare_max;         /* max number of spares to keep */
};
```

[↑ Back to docs](bufq_h_docs.md)

### `ssize_t`

```
 */
ssize_t Curl_bufq_write(struct bufq *q,
                        const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `start`

```
/**
 * Read buf from the start of the buffer queue. The buf is copied
 * and the amount of copied bytes is returned.
```

[↑ Back to docs](bufq_h_docs.md)

### `stop`

```
 * the amount of buf written. A writer may return -1 and CURLE_AGAIN
 * to indicate blocking at which point the queue will stop and return
 * the amou...
```

[↑ Back to docs](bufq_h_docs.md)

### `struct`

```
 */
struct buf_chunk {
  struct buf_chunk *next;  /* to keep it in a list */
```

[↑ Back to docs](bufq_h_docs.md)

### `successfully`

```
 * The returned length is the number of bytes that can
 * be expected to be written successfully to the bufq,
 * providing no memory allocations fail.
```

[↑ Back to docs](bufq_h_docs.md)

### `supposed`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)


## T

### `TRUE`

```
/**
 * Returns TRUE iff there is no data in the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `Tell`

```
/**
 * Tell the buffer queue to discard `amount` buf bytes at the head
 * of the queue. Skipping more buf than is currently buffered will
```

[↑ Back to docs](bufq_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `tail`

```
 * A queue of byte chunks for reading and writing.
 * Reading is done from `head`, writing is done to `tail`.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `than`

```
 *
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
```

[↑ Back to docs](bufq_h_docs.md)

### `that`

```
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `there`

```
/**
 * Returns TRUE iff there is no data in the buffer queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `they`

```
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
 * disable that and free chunks once they become empty.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)

### `thread`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)

### `total`

```
/**
 * Return the total amount of data in the queue.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `typedef`

```

typedef ssize_t Curl_bufq_writer(void *writer_ctx,
                                 const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)


## U

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `union`

```
  size_t w_offset;         /* one after last written byte */
  union {
    unsigned char data[1]; /* the buffer for `dlen` bytes */
```

[↑ Back to docs](bufq_h_docs.md)

### `unless`

```
  struct buf_chunk *tail;       /* chunk to write to */
  struct buf_chunk *spare;      /* list of free chunks, unless `pool` */
  struct bufc_pool *p...
```

[↑ Back to docs](bufq_h_docs.md)

### `unread`

```
 * The size is fixed a creation with read and write offset
 * for where unread content is.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `unsigned`

```
  union {
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
```

[↑ Back to docs](bufq_h_docs.md)

### `until`

```
 * to 0 when no bytes are available.
 * Repeated calls return the same information until the buffer queue
 * is modified, see `Curl_bufq_skip()``
```

[↑ Back to docs](bufq_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `used`

```
 * By default, a bufq can hold up to `max_chunks * chunk_size` number
 * of bytes. When `max_chunks` are used (in the `head` list) and the
 * `tail` c...
```

[↑ Back to docs](bufq_h_docs.md)

### `using`

```
 * The same pool can be shared by many `bufq` instances. However, a pool
 * is not thread safe. All bufqs using it are supposed to operate in the
 * s...
```

[↑ Back to docs](bufq_h_docs.md)


## V

### `void`

```
    unsigned char data[1]; /* the buffer for `dlen` bytes */
    void *dummy;           /* alignment */
  } x;
```

[↑ Back to docs](bufq_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](bufq_h_docs.md)

### `When`

```
 * By default, a bufq can hold up to `max_chunks * chunk_size` number
 * of bytes. When `max_chunks` are used (in the `head` list) and the
 * `tail` c...
```

[↑ Back to docs](bufq_h_docs.md)

### `Will`

```
/**
 * Reset the buffer queue to be empty. Will keep any allocated buffer
 * chunks around.
```

[↑ Back to docs](bufq_h_docs.md)

### `With`

```
 * as reading from an empty bufq.
 * With `BUFQ_OPT_SOFT_LIMIT` set, a bufq will allow writing becond this
 * limit and use more than `max_chunks`. Ho...
```

[↑ Back to docs](bufq_h_docs.md)

### `Write`

```
/**
 * Write buf to the end of the buffer queue. The buf is copied
 * and the amount of copied bytes is returned.
```

[↑ Back to docs](bufq_h_docs.md)

### `w_offset`

```
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* one after last written byte */
  union {
```

[↑ Back to docs](bufq_h_docs.md)

### `when`

```
 * On a full bufq, `len` may be less than the maximum number of bytes,
 * e.g. when the head chunk is partially read. `len` may also become
 * larger ...
```

[↑ Back to docs](bufq_h_docs.md)

### `where`

```
 * The size is fixed a creation with read and write offset
 * for where unread content is.
 */
```

[↑ Back to docs](bufq_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](bufq_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](bufq_h_docs.md)

### `will`

```
 * `bufq`s can be empty or full or neither. Its `len` is the number
 * of bytes that can be read. For an empty bufq, `len` will be 0.
 *
```

[↑ Back to docs](bufq_h_docs.md)

### `with`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `without`

```
 *
 * By default and without a pool, a bufq will keep chunks that read
 * empty in its `spare` list. Option `BUFQ_OPT_NO_SPARES` will
```

[↑ Back to docs](bufq_h_docs.md)

### `write`

```
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
 * for where unread content is.
```

[↑ Back to docs](bufq_h_docs.md)

### `writer`

```

typedef ssize_t Curl_bufq_writer(void *writer_ctx,
                                 const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `writer_ctx`

```

typedef ssize_t Curl_bufq_writer(void *writer_ctx,
                                 const unsigned char *buf, size_t len,
```

[↑ Back to docs](bufq_h_docs.md)

### `writes`

```
 * limit and use more than `max_chunks`. However it will report that it
 * is full nevertheless. This is provided for situation where writes
 * prefer...
```

[↑ Back to docs](bufq_h_docs.md)

### `writing`

```
/**
 * A chunk of bytes for reading and writing.
 * The size is fixed a creation with read and write offset
```

[↑ Back to docs](bufq_h_docs.md)

### `written`

```
  size_t r_offset;         /* first unread bytes */
  size_t w_offset;         /* one after last written byte */
  union {
```

[↑ Back to docs](bufq_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](bufq_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](bufq_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
