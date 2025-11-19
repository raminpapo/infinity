# Keywords Index: sendf.h

**Source:** `third_party/curl/lib/sendf.h`
**Total Keywords:** 461

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_h_docs.md)

### `Adds`

```
/**
 * Adds a writer to the transfer's writer chain.
 * The writers `phase` determines where in the chain it is inserted.
```

[↑ Back to docs](sendf_h_docs.md)

### `Ask`

```
/**
 * Ask the installed reader at phase CURL_CR_CLIENT to start
 * reading from the given offset. On success, this will reduce
```

[↑ Back to docs](sendf_h_docs.md)

### `add`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `added`

```
 * the order of adding writers of the same phase matters, but writers for
 * different phases may be added in any order.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `adding`

```
 *
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
```

[↑ Back to docs](sendf_h_docs.md)

### `additional`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `after`

```
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
  CURL_CW_PROTOCOL, /* after transfer, but before content decoding */
  CURL_CW_CONTENT_DEC...
```

[↑ Back to docs](sendf_h_docs.md)

### `alias`

```
  const char *name;        /* writer name. */
  const char *alias;       /* writer name alias, maybe NULL. */
  CURLcode (*do_init)(struct Curl_easy *...
```

[↑ Back to docs](sendf_h_docs.md)

### `alignment`

```
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
 * for the alignment problems that arise otherwise.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `all`

```
/**
 * Free all resources related to client writing.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `allocated`

```
                   struct Curl_cwriter *writer);
  size_t cwriter_size;  /* sizeof() allocated struct Curl_cwriter */
};
```

[↑ Back to docs](sendf_h_docs.md)

### `allocation`

```
/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is su...
```

[↑ Back to docs](sendf_h_docs.md)

### `allows`

```
 * for a request, depending if other, encoding readers are also installed.
 * However it allows for rough estimation of the overall length.
 * @return...
```

[↑ Back to docs](sendf_h_docs.md)

### `already`

```
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
 * by all...
```

[↑ Back to docs](sendf_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `amount`

```
 * @param buf     the memory location to read to
 * @param blen    the amount of memory at `buf`
 * @param nread   on return the number of bytes read ...
```

[↑ Back to docs](sendf_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `anew`

```
 * as the new first reader. Discard any installed readers and init
 * the reader chain anew.
 * The function takes ownership of `r`.
```

[↑ Back to docs](sendf_h_docs.md)

### `answers`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `any`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `application`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `arise`

```
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
 * for the alignment problems that arise otherwise.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)


## B

### `BODY`

```
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
 * - META data is either INFO or H...
```

[↑ Back to docs](sendf_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_h_docs.md)

### `before`

```
typedef enum {
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `being`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `bits`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `blen`

```
  CURLcode (*do_read)(struct Curl_easy *data, struct Curl_creader *reader,
                      char *buf, size_t blen, size_t *nread, bool *eos);
  ...
```

[↑ Back to docs](sendf_h_docs.md)

### `bool`

```
 */
bool Curl_cwriter_is_paused(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `buf`

```
                       struct Curl_cwriter *writer, int type,
                       const char *buf, size_t nbytes);
  void (*do_close)(struct Curl_e...
```

[↑ Back to docs](sendf_h_docs.md)

### `buffered`

```
/**
 * Unpause client writer and flush any buffered date to the client.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `bytes`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)


## C

### `CLIENTWRITE_1XX`

```
#define CLIENTWRITE_CONNECT (1<<4) /* a CONNECT related HEADER */
#define CLIENTWRITE_1XX     (1<<5) /* a 1xx response related HEADER */
#define CLIEN...
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_BODY`

```
 */
#define CLIENTWRITE_BODY    (1<<0) /* non-meta information, BODY */
#define CLIENTWRITE_INFO    (1<<1) /* meta information, not a HEADER */
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_CONNECT`

```
#define CLIENTWRITE_STATUS  (1<<3) /* a special status HEADER */
#define CLIENTWRITE_CONNECT (1<<4) /* a CONNECT related HEADER */
#define CLIENTWRITE...
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_EOS`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_HEADER`

```
#define CLIENTWRITE_INFO    (1<<1) /* meta information, not a HEADER */
#define CLIENTWRITE_HEADER  (1<<2) /* meta information, HEADER */
#define CLIE...
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_INFO`

```
#define CLIENTWRITE_BODY    (1<<0) /* non-meta information, BODY */
#define CLIENTWRITE_INFO    (1<<1) /* meta information, not a HEADER */
#define CL...
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_STATUS`

```
#define CLIENTWRITE_HEADER  (1<<2) /* meta information, HEADER */
#define CLIENTWRITE_STATUS  (1<<3) /* a special status HEADER */
#define CLIENTWRITE...
```

[↑ Back to docs](sendf_h_docs.md)

### `CLIENTWRITE_TRAILER`

```
#define CLIENTWRITE_1XX     (1<<5) /* a 1xx response related HEADER */
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_E...
```

[↑ Back to docs](sendf_h_docs.md)

### `CONNECT`

```
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header ...
```

[↑ Back to docs](sendf_h_docs.md)

### `CONTENT_DECODE`

```
 * Writers which do modify the BODY data written are expected to be of
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `COPIED`

```
/**
 * Set the client reader the reads from the supplied buf (NOT COPIED).
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `CURLE_OK`

```
 * @param eos     TRUE iff bytes are the end of data from client
 * @return CURLE_OK on successful read (even 0 length) or error
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `CURLE_PARTIAL_FILE`

```
 *                          of offset larger then total length
 *         CURLE_PARTIAL_FILE if offset led to 0 total length
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `CURLE_READ_ERROR`

```
 * @return CURLE_OK if offset could be set
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of o...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CR_CLIENT`

```
  CURL_CR_CONTENT_ENCODE, /* add content-encodings */
  CURL_CR_CLIENT  /* data read from client */
} Curl_creader_phase;
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CR_CONTENT_ENCODE`

```
  CURL_CR_PROTOCOL, /* before transfer, but after content decoding */
  CURL_CR_CONTENT_ENCODE, /* add content-encodings */
  CURL_CR_CLIENT  /* data ...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CR_NET`

```
typedef enum {
  CURL_CR_NET,  /* data send to the network (connection filters) */
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CR_PROTOCOL`

```
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
  CURL_CR_PROTOCOL, /* before transfer, but after content decoding */
  CURL_CR_CONTENT_ENCODE...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CR_TRANSFER_ENCODE`

```
  CURL_CR_NET,  /* data send to the network (connection filters) */
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
  CURL_CR_PROTOCOL, /* bef...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CW_CLIENT`

```
  CURL_CW_CONTENT_DECODE, /* remove content-encodings */
  CURL_CW_CLIENT  /* data written to client */
} Curl_cwriter_phase;
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CW_CONTENT_DECODE`

```
  CURL_CW_PROTOCOL, /* after transfer, but before content decoding */
  CURL_CW_CONTENT_DECODE, /* remove content-encodings */
  CURL_CW_CLIENT  /* da...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CW_PROTOCOL`

```
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed by any in CURL_CW_PROTOCOL, etc.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CW_RAW`

```
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed ...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURL_CW_TRANSFER_DECODE`

```
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed ...
```

[↑ Back to docs](sendf_h_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `Client`

```
/**
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
```

[↑ Back to docs](sendf_h_docs.md)

### `Convenience`

```
/**
 * Convenience method for calling `writer->do_write()` that
 * checks for NULL writer.
```

[↑ Back to docs](sendf_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `Count`

```
/**
 * Count the number of writers installed of the given phase.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `Create`

```
/**
 * Create a new cwriter instance with given type and phase. Is not
 * inserted into the writer chain by this call.
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_client_cleanup`

```
 */
void Curl_client_cleanup(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_client_read`

```
 */
CURLcode Curl_client_read(struct Curl_easy *data, char *buf, size_t blen,
                          size_t *nread, bool *eos) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_client_reset`

```
 */
void Curl_client_reset(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_client_start`

```
 */
CURLcode Curl_client_start(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_client_write`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader`

```
  const char *name;        /* writer name. */
  CURLcode (*do_init)(struct Curl_easy *data, struct Curl_creader *reader);
  CURLcode (*do_read)(struct...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_add`

```
 */
CURLcode Curl_creader_add(struct Curl_easy *data,
                          struct Curl_creader *reader);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_client_length`

```
 */
curl_off_t Curl_creader_client_length(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_create`

```
 */
CURLcode Curl_creader_create(struct Curl_creader **preader,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_close`

```
                               struct Curl_creader *reader);
void Curl_creader_def_close(struct Curl_easy *data,
                            struct Cu...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_done`

```
                                struct Curl_creader *reader);
void Curl_creader_def_done(struct Curl_easy *data,
                           struct Cur...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_init`

```
 */
CURLcode Curl_creader_def_init(struct Curl_easy *data,
                               struct Curl_creader *reader);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_is_paused`

```
                                  struct Curl_creader *reader);
bool Curl_creader_def_is_paused(struct Curl_easy *data,
                              ...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_needs_rewind`

```
                               size_t *nread, bool *eos);
bool Curl_creader_def_needs_rewind(struct Curl_easy *data,
                                 ...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_read`

```
                            struct Curl_creader *reader);
CURLcode Curl_creader_def_read(struct Curl_easy *data,
                               struct...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_resume_from`

```
                                         struct Curl_creader *reader);
CURLcode Curl_creader_def_resume_from(struct Curl_easy *data,
                 ...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_rewind`

```
                                      curl_off_t offset);
CURLcode Curl_creader_def_rewind(struct Curl_easy *data,
                                 st...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_total_length`

```
                                   struct Curl_creader *reader);
curl_off_t Curl_creader_def_total_length(struct Curl_easy *data,
                    ...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_def_unpause`

```
                                 struct Curl_creader *reader);
CURLcode Curl_creader_def_unpause(struct Curl_easy *data,
                             ...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_done`

```
 */
void Curl_creader_done(struct Curl_easy *data, int premature);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_free`

```
 */
void Curl_creader_free(struct Curl_easy *data, struct Curl_creader *reader);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_get_by_type`

```
 */
struct Curl_creader *Curl_creader_get_by_type(struct Curl_easy *data,
                                              const struct Curl_crtype *crt)...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_is_paused`

```
 */
bool Curl_creader_is_paused(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_needs_rewind`

```
 */
bool Curl_creader_needs_rewind(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_phase`

```
  CURL_CR_CLIENT  /* data read from client */
} Curl_creader_phase;

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_read`

```
 */
CURLcode Curl_creader_read(struct Curl_easy *data,
                           struct Curl_creader *reader,
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_resume_from`

```
 */
CURLcode Curl_creader_resume_from(struct Curl_easy *data, curl_off_t offset);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_set`

```
 */
CURLcode Curl_creader_set(struct Curl_easy *data, struct Curl_creader *r);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_set_buf`

```
 */
CURLcode Curl_creader_set_buf(struct Curl_easy *data,
                              const char *buf, size_t blen);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_set_fread`

```
 */
CURLcode Curl_creader_set_fread(struct Curl_easy *data, curl_off_t len);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_set_null`

```
 */
CURLcode Curl_creader_set_null(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_set_rewind`

```
 */
void Curl_creader_set_rewind(struct Curl_easy *data, bool enable);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_total_length`

```
 */
curl_off_t Curl_creader_total_length(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_unpause`

```
 */
CURLcode Curl_creader_unpause(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_creader_will_rewind`

```
 */
bool Curl_creader_will_rewind(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_crtype`

```
/* Client Reader Type, provides the implementation */
struct Curl_crtype {
  const char *name;        /* writer name. */
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter`

```
  CURL_CW_CLIENT  /* data written to client */
} Curl_cwriter_phase;

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_add`

```
 */
CURLcode Curl_cwriter_add(struct Curl_easy *data,
                          struct Curl_cwriter *writer);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_count`

```
 */
size_t Curl_cwriter_count(struct Curl_easy *data, Curl_cwriter_phase phase);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_create`

```
 */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_def_close`

```
                                const char *buf, size_t nbytes);
void Curl_cwriter_def_close(struct Curl_easy *data,
                            struc...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_def_init`

```
 */
CURLcode Curl_cwriter_def_init(struct Curl_easy *data,
                               struct Curl_cwriter *writer);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_def_write`

```
                               struct Curl_cwriter *writer);
CURLcode Curl_cwriter_def_write(struct Curl_easy *data,
                                s...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_free`

```
 */
void Curl_cwriter_free(struct Curl_easy *data,
                       struct Curl_cwriter *writer);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_get_by_name`

```

struct Curl_cwriter *Curl_cwriter_get_by_name(struct Curl_easy *data,
                                              const char *name);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_get_by_type`

```
 */
struct Curl_cwriter *Curl_cwriter_get_by_type(struct Curl_easy *data,
                                              const struct Curl_cwtype *cwt)...
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_is_paused`

```
 */
bool Curl_cwriter_is_paused(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_phase`

```
  CURL_CW_CLIENT  /* data written to client */
} Curl_cwriter_phase;

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_remove_by_name`

```

void Curl_cwriter_remove_by_name(struct Curl_easy *data,
                                 const char *name);
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_unpause`

```
 */
CURLcode Curl_cwriter_unpause(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwriter_write`

```
 */
CURLcode Curl_cwriter_write(struct Curl_easy *data,
                            struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_cwtype`

```
/* Client Writer Type, provides the implementation */
struct Curl_cwtype {
  const char *name;        /* writer name. */
```

[↑ Back to docs](sendf_h_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `calculated`

```
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
 * by all...
```

[↑ Back to docs](sendf_h_docs.md)

### `call`

```
 * Create a new cwriter instance with given type and phase. Is not
 * inserted into the writer chain by this call.
 * Invokes `writer->do_init()`.
```

[↑ Back to docs](sendf_h_docs.md)

### `callback`

```
/**
 * Set the client reader the reads from fread callback.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `calling`

```
/**
 * Convenience method for calling `writer->do_write()` that
 * checks for NULL writer.
```

[↑ Back to docs](sendf_h_docs.md)

### `can`

```
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
 * - META data is either INFO or H...
```

[↑ Back to docs](sendf_h_docs.md)

### `cannot`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `ce_handler`

```
                             struct Curl_easy *data,
                             const struct Curl_cwtype *ce_handler,
                             C...
```

[↑ Back to docs](sendf_h_docs.md)

### `chain`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `chains`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `char`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `checks`

```
 * Convenience method for calling `writer->do_write()` that
 * checks for NULL writer.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `chunked`

```
 * This is independent of the amount already delivered and is calculated
 * by all readers in the stack. If a reader like "chunked" or
 * "crlf conver...
```

[↑ Back to docs](sendf_h_docs.md)

### `client`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `code`

```
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRA...
```

[↑ Back to docs](sendf_h_docs.md)

### `com`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `come`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `confusion`

```
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion on how to interpret/format/convert the data.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `connection`

```
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header ...
```

[↑ Back to docs](sendf_h_docs.md)

### `const`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `content`

```
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
  CURL_CW_PROTOCOL, /* after transfer, but before content decoding */
  CURL_CW_CONTENT_DEC...
```

[↑ Back to docs](sendf_h_docs.md)

### `conversion`

```
 * by all readers in the stack. If a reader like "chunked" or
 * "crlf conversion" is installed, the returned length will be -1.
 * @return -1 if leng...
```

[↑ Back to docs](sendf_h_docs.md)

### `convert`

```
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion on how to interpret/format/convert the data.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `could`

```
 *                values will be ignored.
 * @return CURLE_OK if offset could be set
 *         CURLE_READ_ERROR if not supported by reader or seek/re...
```

[↑ Back to docs](sendf_h_docs.md)

### `cr_handler`

```
                             struct Curl_easy *data,
                             const struct Curl_crtype *cr_handler,
                             C...
```

[↑ Back to docs](sendf_h_docs.md)

### `creader`

```
  const char *name;        /* writer name. */
  CURLcode (*do_init)(struct Curl_easy *data, struct Curl_creader *reader);
  CURLcode (*do_read)(struct...
```

[↑ Back to docs](sendf_h_docs.md)

### `creader_size`

```
               struct Curl_creader *reader, int premature);
  size_t creader_size;  /* sizeof() allocated struct Curl_creader */
};
```

[↑ Back to docs](sendf_h_docs.md)

### `creation`

```

/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
```

[↑ Back to docs](sendf_h_docs.md)

### `crlf`

```
 * by all readers in the stack. If a reader like "chunked" or
 * "crlf conversion" is installed, the returned length will be -1.
 * @return -1 if leng...
```

[↑ Back to docs](sendf_h_docs.md)

### `crt`

```
/* Client Reader Type, provides the implementation */
struct Curl_crtype {
  const char *name;        /* writer name. */
```

[↑ Back to docs](sendf_h_docs.md)

### `ctx`

```
/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is su...
```

[↑ Back to docs](sendf_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `curl_off_t`

```
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
  curl_off_t (*total_length)(struct Curl_easy *data,
                    ...
```

[↑ Back to docs](sendf_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](sendf_h_docs.md)

### `curl_trc`

```

#include "curl_trc.h"

```

[↑ Back to docs](sendf_h_docs.md)

### `cwriter`

```
  CURL_CW_CLIENT  /* data written to client */
} Curl_cwriter_phase;

```

[↑ Back to docs](sendf_h_docs.md)

### `cwriter_size`

```
                   struct Curl_cwriter *writer);
  size_t cwriter_size;  /* sizeof() allocated struct Curl_cwriter */
};
```

[↑ Back to docs](sendf_h_docs.md)

### `cwt`

```
/* Client Writer Type, provides the implementation */
struct Curl_cwtype {
  const char *name;        /* writer name. */
```

[↑ Back to docs](sendf_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `Default`

```
/**
 * Default implementations for do_init, do_write, do_close that
 * do nothing and pass the data through.
```

[↑ Back to docs](sendf_h_docs.md)

### `Discard`

```
 * Set the given reader, which needs to be of type CURL_CR_CLIENT,
 * as the new first reader. Discard any installed readers and init
 * the reader ch...
```

[↑ Back to docs](sendf_h_docs.md)

### `Downstream`

```
  const struct Curl_cwtype *cwt;  /* type implementation */
  struct Curl_cwriter *next;  /* Downstream writer. */
  void *ctx;                  /* al...
```

[↑ Back to docs](sendf_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `data`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `date`

```
 * for monitoring writers. Which do *not* modify the data but gather
 * statistics or update progress reporting.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `decoding`

```
typedef enum {
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SENDF_H
#define HEADER_CURL_SENDF_H
/***************************************************************************
```

[↑ Back to docs](sendf_h_docs.md)

### `delivered`

```
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
 * by all...
```

[↑ Back to docs](sendf_h_docs.md)

### `depending`

```
 * CURL_CR_CLIENT. This may not match the amount of bytes read
 * for a request, depending if other, encoding readers are also installed.
 * However i...
```

[↑ Back to docs](sendf_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `determines`

```
 * Adds a writer to the transfer's writer chain.
 * The writers `phase` determines where in the chain it is inserted.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `different`

```
 * the order of adding writers of the same phase matters, but writers for
 * different phases may be added in any order.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `disable`

```
/**
 * En-/disable rewind of client reader at next start.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `do_close`

```
                       const char *buf, size_t nbytes);
  void (*do_close)(struct Curl_easy *data,
                   struct Curl_cwriter *writer);
```

[↑ Back to docs](sendf_h_docs.md)

### `do_init`

```
  const char *alias;       /* writer name alias, maybe NULL. */
  CURLcode (*do_init)(struct Curl_easy *data,
                      struct Curl_cwrite...
```

[↑ Back to docs](sendf_h_docs.md)

### `do_read`

```
  CURLcode (*do_init)(struct Curl_easy *data, struct Curl_creader *reader);
  CURLcode (*do_read)(struct Curl_easy *data, struct Curl_creader *reader,...
```

[↑ Back to docs](sendf_h_docs.md)

### `do_write`

```
                      struct Curl_cwriter *writer);
  CURLcode (*do_write)(struct Curl_easy *data,
                       struct Curl_cwriter *writer,...
```

[↑ Back to docs](sendf_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `done`

```
  bool (*is_paused)(struct Curl_easy *data, struct Curl_creader *reader);
  void (*done)(struct Curl_easy *data,
               struct Curl_creader *r...
```

[↑ Back to docs](sendf_h_docs.md)

### `downcasting`

```
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers impleme...
```

[↑ Back to docs](sendf_h_docs.md)

### `download`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `during`

```
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header ...
```

[↑ Back to docs](sendf_h_docs.md)


## E

### `EOS`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `End`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `Example`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `enable`

```
 */
void Curl_creader_set_rewind(struct Curl_easy *data, bool enable);

```

[↑ Back to docs](sendf_h_docs.md)

### `encoding`

```
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
  CURL_CW_PROTOCOL, /* after tr...
```

[↑ Back to docs](sendf_h_docs.md)

### `encodings`

```
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
  CURL_CW_PROTOCOL, /* after tr...
```

[↑ Back to docs](sendf_h_docs.md)

### `end`

```
 * Writers which do modify the BODY data written are expected to be of
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `endif`

```

#endif /* HEADER_CURL_SENDF_H */

```

[↑ Back to docs](sendf_h_docs.md)

### `enum`

```
/* Phase a writer operates at. */
typedef enum {
  CURL_CW_RAW,  /* raw data written, before any decoding */
```

[↑ Back to docs](sendf_h_docs.md)

### `eos`

```
  CURLcode (*do_read)(struct Curl_easy *data, struct Curl_creader *reader,
                      char *buf, size_t blen, size_t *nread, bool *eos);
  ...
```

[↑ Back to docs](sendf_h_docs.md)

### `error`

```
 * @param eos     TRUE iff bytes are the end of data from client
 * @return CURLE_OK on successful read (even 0 length) or error
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `estimation`

```
 * for a request, depending if other, encoding readers are also installed.
 * However it allows for rough estimation of the overall length.
 * @return...
```

[↑ Back to docs](sendf_h_docs.md)

### `etc`

```
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed by any in CURL_CW_PROTOCOL, etc.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `even`

```
 * @param eos     TRUE iff bytes are the end of data from client
 * @return CURLE_OK on successful read (even 0 length) or error
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `expected`

```
 *
 * Writers which do modify the BODY data written are expected to be of
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
```

[↑ Back to docs](sendf_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_h_docs.md)


## F

### `FTP`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `First`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `Free`

```
/**
 * Free all resources related to client writing.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `failed`

```
 * @return CURLE_OK if offset could be set
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of o...
```

[↑ Back to docs](sendf_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `filters`

```
typedef enum {
  CURL_CR_NET,  /* data send to the network (connection filters) */
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `first`

```
 *
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
```

[↑ Back to docs](sendf_h_docs.md)

### `flush`

```
/**
 * Unpause client writer and flush any buffered date to the client.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `followed`

```
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed ...
```

[↑ Back to docs](sendf_h_docs.md)

### `for`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `format`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `fread`

```
/**
 * Set the client reader the reads from fread callback.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `from`

```
/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is su...
```

[↑ Back to docs](sendf_h_docs.md)

### `function`

```
 * the reader chain anew.
 * The function takes ownership of `r`.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sendf_h_docs.md)


## G

### `Get`

```
/**
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
```

[↑ Back to docs](sendf_h_docs.md)

### `gather`

```
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * for monitoring writers. Which do *not* modify the data but gather
 * sta...
```

[↑ Back to docs](sendf_h_docs.md)

### `github`

```
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
...
```

[↑ Back to docs](sendf_h_docs.md)

### `given`

```
/**
 * Create a new cwriter instance with given type and phase. Is not
 * inserted into the writer chain by this call.
```

[↑ Back to docs](sendf_h_docs.md)


## H

### `HEADER`

```
#ifndef HEADER_CURL_SENDF_H
#define HEADER_CURL_SENDF_H
```

[↑ Back to docs](sendf_h_docs.md)

### `HEADER_CURL_SENDF_H`

```
#ifndef HEADER_CURL_SENDF_H
#define HEADER_CURL_SENDF_H
```

[↑ Back to docs](sendf_h_docs.md)

### `HTTP`

```
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was r...
```

[↑ Back to docs](sendf_h_docs.md)

### `However`

```
 * for a request, depending if other, encoding readers are also installed.
 * However it allows for rough estimation of the overall length.
 * @return...
```

[↑ Back to docs](sendf_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `header`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `headers`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `how`

```
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion on how to interpret/format/convert the data.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sendf_h_docs.md)


## I

### `IMAP`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `INFO`

```
 * - data written can be either BODY or META data
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be...
```

[↑ Back to docs](sendf_h_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `Invokes`

```
 * inserted into the writer chain by this call.
 * Invokes `writer->do_init()`.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `iff`

```
 * the order of adding writers of the same phase matters, but writers for
 * different phases may be added in any order.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SENDF_H
#define HEADER_CURL_SENDF_H
```

[↑ Back to docs](sendf_h_docs.md)

### `ignored`

```
 * @param offset  the offset where to start reads from, negative
 *                values will be ignored.
 * @return CURLE_OK if offset could be set
```

[↑ Back to docs](sendf_h_docs.md)

### `immediate`

```
/**
 * Set the client reader to provide 0 bytes, immediate EOS.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `implementation`

```

/* Client Writer Type, provides the implementation */
struct Curl_cwtype {
```

[↑ Back to docs](sendf_h_docs.md)

### `implementations`

```
/**
 * Default implementations for do_init, do_write, do_close that
 * do nothing and pass the data through.
```

[↑ Back to docs](sendf_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](sendf_h_docs.md)

### `independent`

```
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
 * by all...
```

[↑ Back to docs](sendf_h_docs.md)

### `indeterminate`

```
 * "crlf conversion" is installed, the returned length will be -1.
 * @return -1 if length is indeterminate
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `indicates`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `information`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `init`

```
  const char *alias;       /* writer name alias, maybe NULL. */
  CURLcode (*do_init)(struct Curl_easy *data,
                      struct Curl_cwrite...
```

[↑ Back to docs](sendf_h_docs.md)

### `inserted`

```
 *
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
```

[↑ Back to docs](sendf_h_docs.md)

### `installed`

```
/**
 * Count the number of writers installed of the given phase.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `instance`

```

/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
```

[↑ Back to docs](sendf_h_docs.md)

### `int`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `intended`

```
 * Writers which do modify the BODY data written are expected to be of
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `intermediate`

```
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRA...
```

[↑ Back to docs](sendf_h_docs.md)

### `interpret`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `interpreted`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `into`

```
 * Create a new cwriter instance with given type and phase. Is not
 * inserted into the writer chain by this call.
 * Invokes `writer->do_init()`.
```

[↑ Back to docs](sendf_h_docs.md)

### `is_paused`

```
 */
bool Curl_cwriter_is_paused(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `its`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `itself`

```
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers impleme...
```

[↑ Back to docs](sendf_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `keep`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `kind`

```
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
 */
```

[↑ Back to docs](sendf_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `Look`

```
/**
 * Look up an installed client writer on `data` by its type.
 * @return first writer with that type or NULL
```

[↑ Back to docs](sendf_h_docs.md)

### `larger`

```
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of offset larger then total length
 *         C...
```

[↑ Back to docs](sendf_h_docs.md)

### `lead`

```
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion o...
```

[↑ Back to docs](sendf_h_docs.md)

### `led`

```
/**
 * Count the number of writers installed of the given phase.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `len`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `length`

```
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
  curl_off_t (*total_length)(struct Curl_easy *data,
                    ...
```

[↑ Back to docs](sendf_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `like`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `line`

```
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was r...
```

[↑ Back to docs](sendf_h_docs.md)

### `location`

```
/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is su...
```

[↑ Back to docs](sendf_h_docs.md)


## M

### `META`

```
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
 * - META data is either INFO or H...
```

[↑ Back to docs](sendf_h_docs.md)

### `Main`

```
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
 * Other uses: monitoring of dow...
```

[↑ Back to docs](sendf_h_docs.md)

### `match`

```
 * Get the total length of bytes provided by the reader at phase
 * CURL_CR_CLIENT. This may not match the amount of bytes read
 * for a request, depe...
```

[↑ Back to docs](sendf_h_docs.md)

### `matters`

```
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
 *...
```

[↑ Back to docs](sendf_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `maybe`

```
  const char *name;        /* writer name. */
  const char *alias;       /* writer name alias, maybe NULL. */
  CURLcode (*do_init)(struct Curl_easy *...
```

[↑ Back to docs](sendf_h_docs.md)

### `means`

```
 *
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
```

[↑ Back to docs](sendf_h_docs.md)

### `memory`

```
 * @param data    the transfer to read client bytes for
 * @param buf     the memory location to read to
 * @param blen    the amount of memory at `bu...
```

[↑ Back to docs](sendf_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `meta`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `method`

```
/**
 * Convenience method for calling `writer->do_write()` that
 * checks for NULL writer.
```

[↑ Back to docs](sendf_h_docs.md)

### `mixed`

```
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion o...
```

[↑ Back to docs](sendf_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `monitoring`

```
 * Main application: HTTP and related protocols
 * Other uses: monitoring of download progress
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `more`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `most`

```
/**
 * Read at most `blen` bytes at `buf` from the client.
 * @param data    the transfer to read client bytes for
```

[↑ Back to docs](sendf_h_docs.md)


## N

### `NOT`

```
/**
 * Set the client reader the reads from the supplied buf (NOT COPIED).
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `NULL`

```
  const char *name;        /* writer name. */
  const char *alias;       /* writer name alias, maybe NULL. */
  CURLcode (*do_init)(struct Curl_easy *...
```

[↑ Back to docs](sendf_h_docs.md)

### `name`

```
struct Curl_cwtype {
  const char *name;        /* writer name. */
  const char *alias;       /* writer name alias, maybe NULL. */
```

[↑ Back to docs](sendf_h_docs.md)

### `nbytes`

```
                       struct Curl_cwriter *writer, int type,
                       const char *buf, size_t nbytes);
  void (*do_close)(struct Curl_e...
```

[↑ Back to docs](sendf_h_docs.md)

### `necessary`

```
 * Reset readers and writer chains, keep rewind information
 * when necessary.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `needed`

```
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `needs`

```
  void (*do_close)(struct Curl_easy *data, struct Curl_creader *reader);
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
...
```

[↑ Back to docs](sendf_h_docs.md)

### `needs_rewind`

```
  void (*do_close)(struct Curl_easy *data, struct Curl_creader *reader);
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
...
```

[↑ Back to docs](sendf_h_docs.md)

### `negative`

```
 * @param data    the transfer to read client bytes for
 * @param offset  the offset where to start reads from, negative
 *                values will...
```

[↑ Back to docs](sendf_h_docs.md)

### `network`

```
typedef enum {
  CURL_CR_NET,  /* data send to the network (connection filters) */
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `new`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `next`

```
  const struct Curl_cwtype *cwt;  /* type implementation */
  struct Curl_cwriter *next;  /* Downstream writer. */
  void *ctx;                  /* al...
```

[↑ Back to docs](sendf_h_docs.md)

### `non`

```
 */
#define CLIENTWRITE_BODY    (1<<0) /* non-meta information, BODY */
#define CLIENTWRITE_INFO    (1<<1) /* meta information, not a HEADER */
```

[↑ Back to docs](sendf_h_docs.md)

### `not`

```
 * - META data is either INFO or HEADER
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Exampl...
```

[↑ Back to docs](sendf_h_docs.md)

### `nothing`

```
 * Default implementations for do_init, do_write, do_close that
 * do nothing and pass the data through.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `nread`

```
  CURLcode (*do_read)(struct Curl_easy *data, struct Curl_creader *reader,
                      char *buf, size_t blen, size_t *nread, bool *eos);
  ...
```

[↑ Back to docs](sendf_h_docs.md)

### `number`

```
/**
 * Count the number of writers installed of the given phase.
 */
```

[↑ Back to docs](sendf_h_docs.md)


## O

### `Other`

```
 * Main application: HTTP and related protocols
 * Other uses: monitoring of download progress
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `offset`

```
  CURLcode (*resume_from)(struct Curl_easy *data,
                          struct Curl_creader *reader, curl_off_t offset);
  CURLcode (*rewind)(stru...
```

[↑ Back to docs](sendf_h_docs.md)

### `one`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `operates`

```

/* Phase a writer operates at. */
typedef enum {
```

[↑ Back to docs](sendf_h_docs.md)

### `ops`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `order`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `other`

```
 * Writers which do modify the BODY data written are expected to be of
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `otherwise`

```
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
 * for the alignment problems that arise otherwise.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `overall`

```
 * for a request, depending if other, encoding readers are also installed.
 * However it allows for rough estimation of the overall length.
 * @return...
```

[↑ Back to docs](sendf_h_docs.md)

### `ownership`

```
 * the reader chain anew.
 * The function takes ownership of `r`.
 */
```

[↑ Back to docs](sendf_h_docs.md)


## P

### `Phase`

```

/* Phase a writer operates at. */
typedef enum {
```

[↑ Back to docs](sendf_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](sendf_h_docs.md)

### `param`

```
 * Read at most `blen` bytes at `buf` from the client.
 * @param data    the transfer to read client bytes for
 * @param buf     the memory location t...
```

[↑ Back to docs](sendf_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `pass`

```
/**
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
```

[↑ Back to docs](sendf_h_docs.md)

### `passing`

```
/**
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
```

[↑ Back to docs](sendf_h_docs.md)

### `paused`

```
/**
 * Return TRUE iff client writer is paused.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `perform`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `phase`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `phases`

```
 * the order of adding writers of the same phase matters, but writers for
 * different phases may be added in any order.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `pingpong`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `pointer`

```
/* Client writer instance, allocated on creation.
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is su...
```

[↑ Back to docs](sendf_h_docs.md)

### `preader`

```
 */
CURLcode Curl_creader_create(struct Curl_creader **preader,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_h_docs.md)

### `premature`

```
  void (*done)(struct Curl_easy *data,
               struct Curl_creader *reader, int premature);
  size_t creader_size;  /* sizeof() allocated struc...
```

[↑ Back to docs](sendf_h_docs.md)

### `previous`

```
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `problems`

```
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
 * for the alignment problems that arise otherwise.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `progress`

```
 * Main application: HTTP and related protocols
 * Other uses: monitoring of download progress
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `protocols`

```
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
 * Other uses: monitoring of dow...
```

[↑ Back to docs](sendf_h_docs.md)

### `provide`

```

/* Client Writer Type, provides the implementation */
struct Curl_cwtype {
```

[↑ Back to docs](sendf_h_docs.md)

### `provided`

```
/**
 * Get the total length of bytes provided by the installed readers.
 * This is independent of the amount already delivered and is calculated
```

[↑ Back to docs](sendf_h_docs.md)

### `provides`

```

/* Client Writer Type, provides the implementation */
struct Curl_cwtype {
```

[↑ Back to docs](sendf_h_docs.md)

### `proxying`

```
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header ...
```

[↑ Back to docs](sendf_h_docs.md)

### `prt`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `ptr`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `pull`

```
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
...
```

[↑ Back to docs](sendf_h_docs.md)

### `pwriter`

```
 */
CURLcode Curl_cwriter_create(struct Curl_cwriter **pwriter,
                             struct Curl_easy *data,
```

[↑ Back to docs](sendf_h_docs.md)


## R

### `Read`

```

/* Client Reader Type, provides the implementation */
struct Curl_crtype {
```

[↑ Back to docs](sendf_h_docs.md)

### `Reader`

```

/* Client Reader Type, provides the implementation */
struct Curl_crtype {
```

[↑ Back to docs](sendf_h_docs.md)

### `Reset`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `Return`

```
/**
 * Return TRUE iff client writer is paused.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `raw`

```
typedef enum {
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `read`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `reader`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `readers`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `reading`

```
 * Ask the installed reader at phase CURL_CR_CLIENT to start
 * reading from the given offset. On success, this will reduce
 * the `total_length()` by...
```

[↑ Back to docs](sendf_h_docs.md)

### `reads`

```
 * @param data    the transfer to read client bytes for
 * @param offset  the offset where to start reads from, negative
 *                values will...
```

[↑ Back to docs](sendf_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `reduce`

```
 * Ask the installed reader at phase CURL_CR_CLIENT to start
 * reading from the given offset. On success, this will reduce
 * the `total_length()` by...
```

[↑ Back to docs](sendf_h_docs.md)

### `related`

```
#define CLIENTWRITE_STATUS  (1<<3) /* a special status HEADER */
#define CLIENTWRITE_CONNECT (1<<4) /* a CONNECT related HEADER */
#define CLIENTWRITE...
```

[↑ Back to docs](sendf_h_docs.md)

### `remove`

```
  CURL_CW_RAW,  /* raw data written, before any decoding */
  CURL_CW_TRANSFER_DECODE, /* remove transfer-encodings */
  CURL_CW_PROTOCOL, /* after tr...
```

[↑ Back to docs](sendf_h_docs.md)

### `reporting`

```
 * for monitoring writers. Which do *not* modify the data but gather
 * statistics or update progress reporting.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `request`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `resources`

```
/**
 * Free all resources related to client writing.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `response`

```
 * - INFO is meta information, e.g. not BODY, that cannot be interpreted
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER...
```

[↑ Back to docs](sendf_h_docs.md)

### `resume_from`

```
                             struct Curl_creader *reader);
  CURLcode (*resume_from)(struct Curl_easy *data,
                          struct Curl_cre...
```

[↑ Back to docs](sendf_h_docs.md)

### `retry`

```
 * TRUE iff client reader needs rewing before it can be used for
 * a retry request.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `return`

```
 * Look up an installed client writer on `data` by its type.
 * @return first writer with that type or NULL
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `returned`

```
 * by all readers in the stack. If a reader like "chunked" or
 * "crlf conversion" is installed, the returned length will be -1.
 * @return -1 if leng...
```

[↑ Back to docs](sendf_h_docs.md)

### `rewind`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `rewinding`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `rewing`

```
/**
 * TRUE iff client reader needs rewing before it can be used for
 * a retry request.
```

[↑ Back to docs](sendf_h_docs.md)

### `rough`

```
 * Default implementations for do_init, do_write, do_close that
 * do nothing and pass the data through.
 */
```

[↑ Back to docs](sendf_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `STATUS`

```
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was r...
```

[↑ Back to docs](sendf_h_docs.md)

### `See`

```
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers implementation. See https://github.com/curl/curl/pull/13054
...
```

[↑ Back to docs](sendf_h_docs.md)

### `Set`

```
/**
 * Set the given reader, which needs to be of type CURL_CR_CLIENT,
 * as the new first reader. Discard any installed readers and init
```

[↑ Back to docs](sendf_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `Stream`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `same`

```
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
 *...
```

[↑ Back to docs](sendf_h_docs.md)

### `seek`

```
 * @return CURLE_OK if offset could be set
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of o...
```

[↑ Back to docs](sendf_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `send`

```
typedef enum {
  CURL_CR_NET,  /* data send to the network (connection filters) */
  CURL_CR_TRANSFER_ENCODE, /* add transfer-encodings */
```

[↑ Back to docs](sendf_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](sendf_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `size_t`

```
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;

```

[↑ Back to docs](sendf_h_docs.md)

### `sizeof`

```
                   struct Curl_cwriter *writer);
  size_t cwriter_size;  /* sizeof() allocated struct Curl_cwriter */
};
```

[↑ Back to docs](sendf_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `special`

```
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was r...
```

[↑ Back to docs](sendf_h_docs.md)

### `stack`

```
 * This is independent of the amount already delivered and is calculated
 * by all readers in the stack. If a reader like "chunked" or
 * "crlf conver...
```

[↑ Back to docs](sendf_h_docs.md)

### `start`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `starting`

```
/**
 * A new request is starting, perform any ops like rewinding
 * previous readers when needed.
```

[↑ Back to docs](sendf_h_docs.md)

### `statistics`

```
 * for monitoring writers. Which do *not* modify the data but gather
 * statistics or update progress reporting.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `status`

```
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was r...
```

[↑ Back to docs](sendf_h_docs.md)

### `struct`

```
 */
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;
```

[↑ Back to docs](sendf_h_docs.md)

### `success`

```
 * @param eos     TRUE iff bytes are the end of data from client
 * @return CURLE_OK on successful read (even 0 length) or error
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `successful`

```
 * @param eos     TRUE iff bytes are the end of data from client
 * @return CURLE_OK on successful read (even 0 length) or error
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `suitable`

```
 * `void *ctx` is the pointer from the allocation of
 * the `struct Curl_cwriter` itself. This is suitable for "downcasting"
 * by the writers impleme...
```

[↑ Back to docs](sendf_h_docs.md)

### `supplied`

```
/**
 * Set the client reader the reads from the supplied buf (NOT COPIED).
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `supported`

```
 * @return CURLE_OK if offset could be set
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of o...
```

[↑ Back to docs](sendf_h_docs.md)


## T

### `TRAILER`

```
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY,...
```

[↑ Back to docs](sendf_h_docs.md)

### `TRANSFER_DECODE`

```
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed ...
```

[↑ Back to docs](sendf_h_docs.md)

### `TRUE`

```
/**
 * Return TRUE iff client writer is paused.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `Tell`

```
/**
 * Tell all client readers that they are done.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `Type`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `takes`

```
 * the reader chain anew.
 * The function takes ownership of `r`.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `than`

```
 *   as headers of a response. Example FTP/IMAP pingpong answers.
 * - HEADER can have additional bits set (more than one)
 *   - STATUS special "head...
```

[↑ Back to docs](sendf_h_docs.md)

### `that`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `their`

```
 *
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
```

[↑ Back to docs](sendf_h_docs.md)

### `then`

```
 *         CURLE_READ_ERROR if not supported by reader or seek/read failed
 *                          of offset larger then total length
 *         C...
```

[↑ Back to docs](sendf_h_docs.md)

### `they`

```
/**
 * Tell all client readers that they are done.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)

### `through`

```
 * Default implementations for do_init, do_write, do_close that
 * do nothing and pass the data through.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `total`

```
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
  curl_off_t (*total_length)(struct Curl_easy *data,
                    ...
```

[↑ Back to docs](sendf_h_docs.md)

### `total_length`

```
  bool (*needs_rewind)(struct Curl_easy *data, struct Curl_creader *reader);
  curl_off_t (*total_length)(struct Curl_easy *data,
                    ...
```

[↑ Back to docs](sendf_h_docs.md)

### `trailer`

```
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY,...
```

[↑ Back to docs](sendf_h_docs.md)

### `trailers`

```
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY,...
```

[↑ Back to docs](sendf_h_docs.md)

### `trailing`

```
 *   - 1XX header is part of an intermediate response, e.g. HTTP 1xx code
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY,...
```

[↑ Back to docs](sendf_h_docs.md)

### `transfer`

```
#define CLIENTWRITE_TRAILER (1<<6) /* a trailer HEADER */
#define CLIENTWRITE_EOS     (1<<7) /* End Of transfer download Stream */

```

[↑ Back to docs](sendf_h_docs.md)

### `type`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `typedef`

```
/* Phase a writer operates at. */
typedef enum {
  CURL_CW_RAW,  /* raw data written, before any decoding */
```

[↑ Back to docs](sendf_h_docs.md)


## U

### `Unpause`

```
/**
 * Unpause client writer and flush any buffered date to the client.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sendf_h_docs.md)

### `unpause`

```
 */
CURLcode Curl_cwriter_unpause(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)

### `update`

```
 * for monitoring writers. Which do *not* modify the data but gather
 * statistics or update progress reporting.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `used`

```
/**
 * Return TRUE iff client writer is paused.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `uses`

```
 * Main application: HTTP and related protocols
 * Other uses: monitoring of download progress
 *
```

[↑ Back to docs](sendf_h_docs.md)


## V

### `values`

```
 * @param offset  the offset where to start reads from, negative
 *                values will be ignored.
 * @return CURLE_OK if offset could be set
```

[↑ Back to docs](sendf_h_docs.md)

### `void`

```
 */
void Curl_client_cleanup(struct Curl_easy *data);

```

[↑ Back to docs](sendf_h_docs.md)


## W

### `WARN_UNUSED_RESULT`

```
CURLcode Curl_client_write(struct Curl_easy *data, int type, const char *ptr,
                           size_t len) WARN_UNUSED_RESULT;

```

[↑ Back to docs](sendf_h_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sendf_h_docs.md)

### `When`

```
 *
 * When adding a writer, it is inserted as first in its phase. This means
 * the order of adding writers of the same phase matters, but writers for
```

[↑ Back to docs](sendf_h_docs.md)

### `Which`

```
 * phases TRANSFER_DECODE or CONTENT_DECODE. The other phases are intended
 * for monitoring writers. Which do *not* modify the data but gather
 * sta...
```

[↑ Back to docs](sendf_h_docs.md)

### `Write`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `Writer`

```
/**
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
```

[↑ Back to docs](sendf_h_docs.md)

### `Writers`

```
/**
 * Client Writers - a chain passing transfer BODY data to the client.
 * Main application: HTTP and related protocols
```

[↑ Back to docs](sendf_h_docs.md)

### `was`

```
 *   - STATUS special "header", e.g. response status line in HTTP
 *   - CONNECT header was received during proxying the connection
 *   - 1XX header ...
```

[↑ Back to docs](sendf_h_docs.md)

### `what`

```
/**
 * Write `len` bytes at `prt` to the client. `type` indicates what
 * kind of data is being written.
```

[↑ Back to docs](sendf_h_docs.md)

### `when`

```
 * Reset readers and writer chains, keep rewind information
 * when necessary.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `where`

```
 * Adds a writer to the transfer's writer chain.
 * The writers `phase` determines where in the chain it is inserted.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sendf_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sendf_h_docs.md)

### `will`

```
/**
 * TRUE iff client reader will rewind at next start
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `with`

```
/**
 * Create a new cwriter instance with given type and phase. Is not
 * inserted into the writer chain by this call.
```

[↑ Back to docs](sendf_h_docs.md)

### `would`

```
 *   - TRAILER header is trailing response data, e.g. HTTP trailers
 * BODY, INFO and HEADER should not be mixed, as this would lead to
 * confusion o...
```

[↑ Back to docs](sendf_h_docs.md)

### `writer`

```
/**
 * Reset readers and writer chains, keep rewind information
 * when necessary.
```

[↑ Back to docs](sendf_h_docs.md)

### `writers`

```
 * Writers in the chain are order by their `phase`. First come all
 * writers in CURL_CW_RAW, followed by any in CURL_CW_TRANSFER_DECODE,
 * followed ...
```

[↑ Back to docs](sendf_h_docs.md)

### `writing`

```
/**
 * Free all resources related to client writing.
 */
```

[↑ Back to docs](sendf_h_docs.md)

### `written`

```
/**
 * Type of data that is being written to the client (application)
 * - data written can be either BODY or META data
```

[↑ Back to docs](sendf_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sendf_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sendf_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
