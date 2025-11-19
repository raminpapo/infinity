# Keywords Index: http_chunks.h

**Source:** `third_party/curl/lib/http_chunks.h`
**Total Keywords:** 273

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `ASCII`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Add`

```
/**
 * Add a transfer-encoding "chunked" reader to the transfers reader stack
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `accommodate`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `across`

```
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
 * @param buf    the response data
```

[↑ Back to docs](http_chunks_h_docs.md)

### `actual`

```
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
 * header...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `all`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `always`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `amount`

```

  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `await`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)


## B

### `BIT`

```
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data */
};
```

[↑ Back to docs](http_chunks_h_docs.md)

### `BODY`

```
/*
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
```

[↑ Back to docs](http_chunks_h_docs.md)

### `back`

```

  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `bad`

```

  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
```

[↑ Back to docs](http_chunks_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `been`

```

  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `big`

```
     HEX as the CRLF combination marks the end of a chunk. A missing CR is no
     big deal. */
  CHUNK_POSTLF,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `bit`

```
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
 * For 64-bit curl_off_t we support 16 digits. For 32-bit, 8 digits.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `blen`

```
 * @param buf    the response data
 * @param blen   amount of bytes in `buf`
 * @param pconsumed  on successful return, the number of bytes in `buf`
```

[↑ Back to docs](http_chunks_h_docs.md)

### `body`

```
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data */
};
```

[↑ Back to docs](http_chunks_h_docs.md)

### `bool`

```
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                         bool ignore_body);
void Curl_httpchunk_free(struct ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `broadcasted`

```
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
     Otherwise the trailer will be broadcasted via Curl_client_write() and t...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `buf`

```

#include "dynbuf.h"

```

[↑ Back to docs](http_chunks_h_docs.md)

### `buffer`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `bytes`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)


## C

### `CHUNKE_BAD_CHUNK`

```

  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_BAD_ENCODING`

```
  CHUNKE_BAD_CHUNK,
  CHUNKE_BAD_ENCODING,
  CHUNKE_OUT_OF_MEMORY,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_ILLEGAL_HEX`

```
  CHUNKE_TOO_LONG_HEX = 1,
  CHUNKE_ILLEGAL_HEX,
  CHUNKE_BAD_CHUNK,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_OK`

```
typedef enum {
  CHUNKE_OK = 0,
  CHUNKE_TOO_LONG_HEX = 1,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_OUT_OF_MEMORY`

```
  CHUNKE_BAD_ENCODING,
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_PASSTHRU_ERROR`

```
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_STOP`

```
  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
    ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKE_TOO_LONG_HEX`

```
  CHUNKE_OK = 0,
  CHUNKE_TOO_LONG_HEX = 1,
  CHUNKE_ILLEGAL_HEX,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_DATA`

```
     POST_CR state. */
  CHUNK_DATA,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_DONE`

```
  /* Successfully de-chunked everything */
  CHUNK_DONE,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_FAILED`

```
  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
} ChunkyState;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_HEX`

```
     hexadecimal digit. When done, we go CHUNK_LF */
  CHUNK_HEX,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_LF`

```
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
  CHUNK_HEX,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_MAXNUM_LEN`

```
 */
#define CHUNK_MAXNUM_LEN (SIZEOF_CURL_OFF_T * 2)

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_POSTLF`

```
     big deal. */
  CHUNK_POSTLF,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_STOP`

```
     not passed to the client in the end of the last buffer! */
  CHUNK_STOP,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_TRAILER`

```
     is CRLF */
  CHUNK_TRAILER,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_TRAILER_CR`

```
     Next char must be a LF */
  CHUNK_TRAILER_CR,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNK_TRAILER_POSTCR`

```

  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CHUNKcode`

```
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CRLF`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_chunks_h_docs.md)

### `CURLcode`

```
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `ChunkyState`

```
  CHUNK_FAILED
} ChunkyState;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_chunker`

```

struct Curl_chunker {
  curl_off_t datasize;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_client_write`

```
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
     Otherwise the trailer will be broadcasted via Curl_client_write() and t...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_crtype`

```

extern const struct Curl_crtype Curl_httpchunk_encoder;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_cwtype`

```

extern const struct Curl_cwtype Curl_httpchunk_unencoder;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_easy`

```
/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                 ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_add_reader`

```
 */
CURLcode Curl_httpchunk_add_reader(struct Curl_easy *data);

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_encoder`

```

extern const struct Curl_crtype Curl_httpchunk_encoder;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_free`

```
                         bool ignore_body);
void Curl_httpchunk_free(struct Curl_easy *data, struct Curl_chunker *ch);
void Curl_httpchunk_reset(struc...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_init`

```
/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                 ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_is_done`

```
 */
bool Curl_httpchunk_is_done(struct Curl_easy *data, struct Curl_chunker *ch);

```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_read`

```
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_reset`

```
void Curl_httpchunk_free(struct Curl_easy *data, struct Curl_chunker *ch);
void Curl_httpchunk_reset(struct Curl_easy *data, struct Curl_chunker *ch,
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Curl_httpchunk_unencoder`

```

extern const struct Curl_cwtype Curl_httpchunk_unencoder;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `calls`

```
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
 * @param buf    the response data
```

[↑ Back to docs](http_chunks_h_docs.md)

### `can`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `char`

```
  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
  CHUNK_TRAILER_CR,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `chunk`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `chunked`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `chunker`

```

struct Curl_chunker {
  curl_off_t datasize;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `client`

```
     'datasize' field in the struct that will tell how many bytes that were
     not passed to the client in the end of the last buffer! */
  CHUNK_ST...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `combination`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `connectdata`

```

struct connectdata;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `const`

```

extern const struct Curl_cwtype Curl_httpchunk_unencoder;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `consume`

```
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
 * header...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `consumed`

```
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
 * header...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `correctly`

```

  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
```

[↑ Back to docs](http_chunks_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `curl_off_t`

```
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
 * For 64-bit curl_off_t we support 16 digits. For 32-bit, 8 digits.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `data`

```

struct connectdata;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `datasize`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `deal`

```
     HEX as the CRLF combination marks the end of a chunk. A missing CR is no
     big deal. */
  CHUNK_POSTLF,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `decoded`

```
/**
 * @return TRUE iff chunked decoded has finished successfully.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HTTP_CHUNKS_H
#define HEADER_CURL_HTTP_CHUNKS_H
/***************************************************************************
```

[↑ Back to docs](http_chunks_h_docs.md)

### `defined`

```

/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `digit`

```
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
 * For 64-bit curl_off_t we support 16 digits. For 32-bit, 8 digits.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `digits`

```
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
 * For 64-bit curl_off_t we support 16 digits. For 32-bit, 8 digits.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `done`

```
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
  CHUNK_HEX,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `dynbuf`

```

#include "dynbuf.h"

```

[↑ Back to docs](http_chunks_h_docs.md)


## E

### `eat`

```

  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `else`

```

  /* wait for LF, ignore all else */
  CHUNK_LF,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `empty`

```
  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
    ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `encoded`

```
  CHUNKcode last_code;
  struct dynbuf trailer; /* for chunked-encoded trailer */
  unsigned char hexindex;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `encoding`

```
/*
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
```

[↑ Back to docs](http_chunks_h_docs.md)

### `end`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `endif`

```

#endif /* !CURL_DISABLE_HTTP */

```

[↑ Back to docs](http_chunks_h_docs.md)

### `enum`

```

typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
```

[↑ Back to docs](http_chunks_h_docs.md)

### `everything`

```

  /* Successfully de-chunked everything */
  CHUNK_DONE,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `example`

```
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `extern`

```

extern const struct Curl_cwtype Curl_httpchunk_unencoder;

```

[↑ Back to docs](http_chunks_h_docs.md)


## F

### `Failed`

```

  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
```

[↑ Back to docs](http_chunks_h_docs.md)

### `For`

```
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
 * For 64-bit curl_off_t we support 16 digits. For 32-bit, 8 digits.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `field`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `finished`

```
/**
 * @return TRUE iff chunked decoded has finished successfully.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `following`

```

/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `for`

```

  /* wait for LF, ignore all else */
  CHUNK_LF,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `found`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `from`

```
/*
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
```

[↑ Back to docs](http_chunks_h_docs.md)

### `function`

```

/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `functions`

```

/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)


## G

### `game`

```

  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
```

[↑ Back to docs](http_chunks_h_docs.md)

### `get`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)


## H

### `HEADER_CURL_HTTP_CHUNKS_H`

```
#ifndef HEADER_CURL_HTTP_CHUNKS_H
#define HEADER_CURL_HTTP_CHUNKS_H
```

[↑ Back to docs](http_chunks_h_docs.md)

### `HEX`

```
     hexadecimal digit. When done, we go CHUNK_LF */
  CHUNK_HEX,

```

[↑ Back to docs](http_chunks_h_docs.md)

### `HTTP`

```
#ifndef HEADER_CURL_HTTP_CHUNKS_H
#define HEADER_CURL_HTTP_CHUNKS_H
```

[↑ Back to docs](http_chunks_h_docs.md)

### `has`

```

  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `headers`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `hex`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `hexadecimal`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `hexbuffer`

```
  unsigned char hexindex;
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data *...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `hexindex`

```
  struct dynbuf trailer; /* for chunked-encoded trailer */
  unsigned char hexindex;
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `hosts`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `how`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `http_chunks`

```

/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `iff`

```
/**
 * @return TRUE iff chunked decoded has finished successfully.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HTTP_CHUNKS_H
#define HEADER_CURL_HTTP_CHUNKS_H
```

[↑ Back to docs](http_chunks_h_docs.md)

### `ignore`

```

  /* wait for LF, ignore all else */
  CHUNK_LF,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `ignore_body`

```
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data */
};
```

[↑ Back to docs](http_chunks_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `include`

```

#include "dynbuf.h"

```

[↑ Back to docs](http_chunks_h_docs.md)

### `instance`

```
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
 * @param buf    the response data
```

[↑ Back to docs](http_chunks_h_docs.md)

### `instead`

```
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `involved`

```
 * e.g. the last chunk, has been processed.
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
```

[↑ Back to docs](http_chunks_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `keeping`

```
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
 * @param buf    the response data
```

[↑ Back to docs](http_chunks_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `last`

```
     'datasize' field in the struct that will tell how many bytes that were
     not passed to the client in the end of the last buffer! */
  CHUNK_ST...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `last_code`

```
  ChunkyState state;
  CHUNKcode last_code;
  struct dynbuf trailer; /* for chunked-encoded trailer */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `later`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `line`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `longest`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)


## M

### `many`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `mark`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `marks`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `maximum`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `missing`

```
  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `move`

```

  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `must`

```
  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
  CHUNK_TRAILER_CR,
```

[↑ Back to docs](http_chunks_h_docs.md)


## N

### `NOTE`

```

  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Neither`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Next`

```
  /* A trailer CR has been found - next state is CHUNK_TRAILER_POSTCR.
     Next char must be a LF */
  CHUNK_TRAILER_CR,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `never`

```
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data */
};
```

[↑ Back to docs](http_chunks_h_docs.md)

### `next`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `non`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `nor`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `not`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `nothing`

```

  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `now`

```

  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `null`

```
  unsigned char hexindex;
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data *...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `number`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)


## O

### `Otherwise`

```
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
     Otherwise the trailer will be broadcasted via Curl_client_write() and t...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `one`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `optional`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `otherwise`

```

  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `out`

```

  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
```

[↑ Back to docs](http_chunks_h_docs.md)


## P

### `POSTLF`

```

  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `POST_CR`

```
  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
  CHUNK_DATA,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `param`

```
 * e.g. the last chunk, has been processed.
 * @param data   the transfer involved
 * @param ch     the chunker instance keeping state across calls
```

[↑ Back to docs](http_chunks_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `passed`

```
     'datasize' field in the struct that will tell how many bytes that were
     not passed to the client in the end of the last buffer! */
  CHUNK_ST...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `pconsumed`

```
 * @param blen   amount of bytes in `buf`
 * @param pconsumed  on successful return, the number of bytes in `buf`
 *                   consumed
```

[↑ Back to docs](http_chunks_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `point`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `possible`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `processed`

```
 * On success, this will consume all bytes up to the end of the response,
 * e.g. the last chunk, has been processed.
 * @param data   the transfer in...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)


## R

### `RFC2616`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Read`

```
/*
 * Read BODY bytes in HTTP/1.1 chunked encoding from `buf` and return
 * the amount of bytes consumed. The actual response bytes and trailer
```

[↑ Back to docs](http_chunks_h_docs.md)

### `reader`

```
/**
 * Add a transfer-encoding "chunked" reader to the transfers reader stack
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `response`

```
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data */
};
```

[↑ Back to docs](http_chunks_h_docs.md)

### `return`

```
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;
```

[↑ Back to docs](http_chunks_h_docs.md)

### `returns`

```
  CHUNKE_OUT_OF_MEMORY,
  CHUNKE_PASSTHRU_ERROR /* Curl_httpchunk_read() returns a CURLcode to use */
} CHUNKcode;
```

[↑ Back to docs](http_chunks_h_docs.md)


## S

### `SIZEOF_CURL_OFF_T`

```
 */
#define CHUNK_MAXNUM_LEN (SIZEOF_CURL_OFF_T * 2)

```

[↑ Back to docs](http_chunks_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `Successfully`

```

  /* Successfully de-chunked everything */
  CHUNK_DONE,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `seeing`

```

  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
```

[↑ Back to docs](http_chunks_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `signalled`

```
  /* A trailer LF must be found now, otherwise CHUNKE_BAD_CHUNK will be
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
    ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `size`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `size_t`

```
CURLcode Curl_httpchunk_read(struct Curl_easy *data, struct Curl_chunker *ch,
                             char *buf, size_t blen, size_t *pconsumed);...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `specified`

```

  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `specs`

```
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk size.
...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `stack`

```
/**
 * Add a transfer-encoding "chunked" reader to the transfers reader stack
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `state`

```
  /* We eat the amount of data specified. When done, we move on to the
     POST_CR state. */
  CHUNK_DATA,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `struct`

```

struct connectdata;

```

[↑ Back to docs](http_chunks_h_docs.md)

### `success`

```
 * headers are written out to the client.
 * On success, this will consume all bytes up to the end of the response,
 * e.g. the last chunk, has been p...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `successful`

```
 * @param blen   amount of bytes in `buf`
 * @param pconsumed  on successful return, the number of bytes in `buf`
 *                   consumed
```

[↑ Back to docs](http_chunks_h_docs.md)

### `successfully`

```
/**
 * @return TRUE iff chunked decoded has finished successfully.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `support`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)


## T

### `TRUE`

```
/**
 * @return TRUE iff chunked decoded has finished successfully.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `tell`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `terminated`

```

  /* Failed on seeing a bad or not correctly terminated chunk */
  CHUNK_FAILED
```

[↑ Back to docs](http_chunks_h_docs.md)

### `terminator`

```
  unsigned char hexindex;
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator */
  BIT(ignore_body); /* never write response body data *...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `that`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `then`

```

  /* POSTLF should get a CR and then a LF and nothing else, then move back to
     HEX as the CRLF combination marks the end of a chunk. A missing CR...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `there`

```

  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
```

[↑ Back to docs](http_chunks_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `trailer`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `transfer`

```
/*
 * The longest possible hexadecimal number we support in a chunked transfer.
 * Neither RFC2616 nor the later HTTP specs define a maximum chunk siz...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `transfers`

```
/**
 * Add a transfer-encoding "chunked" reader to the transfers reader stack
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `typedef`

```

typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
```

[↑ Back to docs](http_chunks_h_docs.md)


## U

### `Used`

```

  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
```

[↑ Back to docs](http_chunks_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](http_chunks_h_docs.md)

### `unless`

```

  /* At this point optional trailer headers can be found, unless the next line
     is CRLF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `unsigned`

```
  struct dynbuf trailer; /* for chunked-encoded trailer */
  unsigned char hexindex;
  char hexbuffer[CHUNK_MAXNUM_LEN + 1]; /* +1 for null-terminator...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `until`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `used`

```
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
 */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `uses`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)


## V

### `values`

```
 *
 * This function always uses ASCII hex values to accommodate non-ASCII hosts.
 * For example, 0x0d and 0x0a are used instead of '\r' and '\n'.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `via`

```
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
     Otherwise the trailer will be broadcasted via Curl_client_write() and t...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `void`

```
/* The following functions are defined in http_chunks.c */
void Curl_httpchunk_init(struct Curl_easy *data, struct Curl_chunker *ch,
                 ...
```

[↑ Back to docs](http_chunks_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_chunks_h_docs.md)

### `When`

```
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
  CHUNK_HEX,
```

[↑ Back to docs](http_chunks_h_docs.md)

### `wait`

```
typedef enum {
  /* await and buffer all hexadecimal digits until we get one that is not a
     hexadecimal digit. When done, we go CHUNK_LF */
```

[↑ Back to docs](http_chunks_h_docs.md)

### `were`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_chunks_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `will`

```
  /* Used to mark that we are out of the game. NOTE: that there is a
     'datasize' field in the struct that will tell how many bytes that were
     ...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `write`

```
     signalled If this is an empty trailer CHUNKE_STOP will be signalled.
     Otherwise the trailer will be broadcasted via Curl_client_write() and t...
```

[↑ Back to docs](http_chunks_h_docs.md)

### `written`

```
 * the amount of bytes consumed. The actual response bytes and trailer
 * headers are written out to the client.
 * On success, this will consume all ...
```

[↑ Back to docs](http_chunks_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](http_chunks_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](http_chunks_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
