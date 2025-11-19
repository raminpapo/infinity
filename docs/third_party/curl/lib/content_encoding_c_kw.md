# Keywords Index: content_encoding.c

**Source:** `third_party/curl/lib/content_encoding.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ASCII_FLAG`

```
/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Also`

```
         * Ignore duplicates. See #13451.
         * Also RFC 9112, ch. 6.1:
         * "A sender MUST NOT apply the chunked transfer coding more than
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Always`

```
    case Z_OK:
      /* Always loop: there may be unflushed latched data in zlib state. */
      done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Append`

```
    }
    /* Append the new block of data to the previous one */
    memcpy(z->next_in + z->avail_in - nbytes, buf, nbytes);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `aborts`

```
       * possible that the memory block we malloc here will never be freed if
       * the transfer abruptly aborts after this point. Since it is unli...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `about`

```
        /* Do not use inflateReset2(): only available since zlib 1.2.3.4. */
        (void) inflateEnd(z);     /* do not care about the return code */...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `abruptly`

```
       * possible that the memory block we malloc here will never be freed if
       * the transfer abruptly aborts after this point. Since it is unli...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `added`

```
      if(cwt && is_chunked && Curl_cwriter_get_by_type(data, cwt)) {
        /* A 'chunked' transfer encoding has already been added.
         * Ignor...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `after`

```
       * possible that the memory block we malloc here will never be freed if
       * the transfer abruptly aborts after this point. Since it is unli...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `afterwards`

```
       * the first place, and it is even more unlikely for a transfer to fail
       * immediately afterwards, it should seldom be a problem.
       *...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `again`

```
  /* We are about to leave this call so the `nread' data bytes will not be seen
     again. If we are in a state that would wrongly allow restart in r...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `alias`

```
      if((strncasecompare(name, ce->name, len) && !ce->name[len]) ||
         (ce->alias && strncasecompare(name, ce->alias, len)
                    ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `all`

```

/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5
```

[↑ Back to docs](content_encoding_c_docs.md)

### `alloc_func`

```
  /* Initialize zlib */
  z->zalloc = (alloc_func) zalloc_cb;
  z->zfree = (free_func) zfree_cb;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `allocate`

```

  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `allow`

```

/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5
```

[↑ Back to docs](content_encoding_c_docs.md)

### `already`

```
        }
        zp->zlib_init = ZLIB_UNINIT;    /* inflateEnd() already called. */
      }
```

[↑ Back to docs](content_encoding_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `always`

```

/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `among`

```
  }
  /* look among the general decoders */
  for(cep = general_unencoders; *cep; cep++) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `any`

```
      /* some servers seem to not generate zlib headers, so this is an attempt
         to fix and continue anyway */
      if(zp->zlib_init == ZLIB_I...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `anymore`

```
  if(nread && zp->zlib_init == ZLIB_INIT)
    zp->zlib_init = started;      /* Cannot restart anymore. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `anyway`

```
      /* some servers seem to not generate zlib headers, so this is an attempt
         to fix and continue anyway */
      if(zp->zlib_init == ZLIB_I...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `applied`

```
        /* RFC 9112, ch. 6.1:
         * "If any transfer coding other than chunked is applied to a
         *  response's content, the sender MUST ei...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `apply`

```
         * Also RFC 9112, ch. 6.1:
         * "A sender MUST NOT apply the chunked transfer coding more than
         *  once to a message body."
```

[↑ Back to docs](content_encoding_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `around`

```
#else
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ascii`

```
/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `assume`

```
     again. If we are in a state that would wrongly allow restart in raw mode
     at the next call, assume output has already started. */
  if(nread ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `attempt`

```
    case Z_DATA_ERROR:
      /* some servers seem to not generate zlib headers, so this is an attempt
         to fix and continue anyway */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `avail_in`

```
  CURLcode result = CURLE_OK;
  uInt len = z->avail_in < zp->trailerlen? z->avail_in: zp->trailerlen;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `avail_out`

```
    z->next_out = (Bytef *) decomp;
    z->avail_out = DSIZ;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `away`

```
#ifndef OLD_ZLIB_SUPPORT
  /* Support for old zlib versions is compiled away and we are running with
     an old version, so return an error. */
```

[↑ Back to docs](content_encoding_c_docs.md)


## B

### `BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES`

```
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2:
  case BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES:
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP`

```
  case BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS:
  case BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP:
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES`

```
    return CURLE_BAD_CONTENT_ENCODING;
  case BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES:
  case BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1`

```
  case BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP:
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1:
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2`

```
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_1:
  case BROTLI_DECODER_ERROR_ALLOC_RING_BUFFER_2:
  case BROTLI_DECODER_ERROR_ALLOC_BLOCK_TYPE_TREES:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS`

```
  case BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MODES:
  case BROTLI_DECODER_ERROR_ALLOC_TREE_GROUPS:
  case BROTLI_DECODER_ERROR_ALLOC_CONTEXT_MAP:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_COMPOUND_DICTIONARY`

```
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_2:
#ifdef BROTLI_DECODER_ERROR_COMPOUND_DICTIONARY
  case BROTLI_DECODER_ERROR_COMPOUND_DICTIONARY:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET`

```
#endif
#ifdef BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET
  case BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1`

```
  case BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT:
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1:
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LEN...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2`

```
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_1:
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2:
  case BROTLI_DECODER_ERROR_FORMAT_TRANSFORM:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_CL_SPACE`

```
  case BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME:
  case BROTLI_DECODER_ERROR_FORMAT_CL_SPACE:
  case BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT`

```
  case BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE:
  case BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT:
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENG...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_DICTIONARY`

```
  case BROTLI_DECODER_ERROR_FORMAT_TRANSFORM:
  case BROTLI_DECODER_ERROR_FORMAT_DICTIONARY:
  case BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE`

```
  case BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE:
  case BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE:
  case BROTLI_DECODER_ERROR_FORMAT_SIMP...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE`

```
  switch(be) {
  case BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_NIBBLE:
  case BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE`

```
  case BROTLI_DECODER_ERROR_FORMAT_CL_SPACE:
  case BROTLI_DECODER_ERROR_FORMAT_HUFFMAN_SPACE:
  case BROTLI_DECODER_ERROR_FORMAT_CONTEXT_MAP_REPEAT:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_PADDING_1`

```
  case BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS:
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_1:
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_2:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_PADDING_2`

```
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_1:
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_2:
#ifdef BROTLI_DECODER_ERROR_COMPOUND_DICTIONARY
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET`

```
  case BROTLI_DECODER_ERROR_FORMAT_EXUBERANT_META_NIBBLE:
  case BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET:
  case BROTLI_DECODER_ERROR_FORM...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME`

```
  case BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_ALPHABET:
  case BROTLI_DECODER_ERROR_FORMAT_SIMPLE_HUFFMAN_SAME:
  case BROTLI_DECODER_ERROR_FORMAT...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_TRANSFORM`

```
  case BROTLI_DECODER_ERROR_FORMAT_BLOCK_LENGTH_2:
  case BROTLI_DECODER_ERROR_FORMAT_TRANSFORM:
  case BROTLI_DECODER_ERROR_FORMAT_DICTIONARY:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS`

```
  case BROTLI_DECODER_ERROR_FORMAT_DICTIONARY:
  case BROTLI_DECODER_ERROR_FORMAT_WINDOW_BITS:
  case BROTLI_DECODER_ERROR_FORMAT_PADDING_1:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_ERROR_INVALID_ARGUMENTS`

```
#endif
  case BROTLI_DECODER_ERROR_INVALID_ARGUMENTS:
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT`

```
    case BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT:
    case BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT:
      break;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT`

```
  CURLcode result = CURLE_OK;
  BrotliDecoderResult r = BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `BROTLI_DECODER_RESULT_SUCCESS`

```
      break;
    case BROTLI_DECODER_RESULT_SUCCESS:
      BrotliDecoderDestroyInstance(bp->br);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Brotli`

```
#ifdef HAVE_BROTLI
/* Brotli writer. */
struct brotli_writer {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderCreateInstance`

```

  bp->br = BrotliDecoderCreateInstance(NULL, NULL, NULL);
  return bp->br? CURLE_OK: CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderDecompressStream`

```
    dstleft = DSIZ;
    r = BrotliDecoderDecompressStream(bp->br,
                                      &nbytes, &src, &dstleft, &dst, NULL);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderDestroyInstance`

```
    case BROTLI_DECODER_RESULT_SUCCESS:
      BrotliDecoderDestroyInstance(bp->br);
      bp->br = NULL;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderErrorCode`

```

static CURLcode brotli_map_error(BrotliDecoderErrorCode be)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderGetErrorCode`

```
    default:
      result = brotli_map_error(BrotliDecoderGetErrorCode(bp->br));
      break;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderResult`

```
  CURLcode result = CURLE_OK;
  BrotliDecoderResult r = BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `BrotliDecoderState`

```
  struct Curl_cwriter super;
  BrotliDecoderState *br;    /* State structure for brotli. */
};
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Bytef`

```
  uInt nread = z->avail_in;
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `because`

```

  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `been`

```
      if(cwt && is_chunked && Curl_cwriter_get_by_type(data, cwt)) {
        /* A 'chunked' transfer encoding has already been added.
         * Ignor...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `being`

```
         */
        failf(data, "Reject response due to 'chunked' not being the last "
              "Transfer-Encoding");
```

[↑ Back to docs](content_encoding_c_docs.md)

### `bigger`

```
   * there still is not enough (this is definitely a worst-case scenario), we
   * make the block bigger, copy the next part in and keep waiting.
   *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `bit`

```
/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `bits`

```
#define COMMENT      0x10 /* bit 4 set: file comment present */
#define RESERVED     0xE0 /* bits 5..7: reserved */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `blen`

```
*/
void Curl_all_content_encodings(char *buf, size_t blen)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `block`

```
   * enough data passed in to skip over the gzip header. If that happens, we
   * malloc a block and copy what we have then wait for the next call. If...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `body`

```
         * "A sender MUST NOT apply the chunked transfer coding more than
         *  once to a message body."
         */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `bool`

```
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `break`

```
          exit_zlib(data, z, &zp->zlib_init, result);
          break;
        }
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_do_close`

```

static void brotli_do_close(struct Curl_easy *data,
                                struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_do_init`

```

static CURLcode brotli_do_init(struct Curl_easy *data,
                                   struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_do_write`

```

static CURLcode brotli_do_write(struct Curl_easy *data,
                                      struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_encoding`

```

static const struct Curl_cwtype brotli_encoding = {
  "br",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_map_error`

```

static CURLcode brotli_map_error(BrotliDecoderErrorCode be)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `brotli_writer`

```
/* Brotli writer. */
struct brotli_writer {
  struct Curl_cwriter super;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `buf`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `buffer`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `builds`

```
#else
/* Stubs for builds without HTTP. */
CURLcode Curl_build_unencoding_stack(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `byte`

```

/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `bytes`

```

  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */
```

[↑ Back to docs](content_encoding_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```

  if(!(type & CLIENTWRITE_BODY) || !nbytes)
    return Curl_cwriter_write(data, writer->next, type, buf, nbytes);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `COMMENT`

```
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT      0x10 /* bit 4 set: file comment present */
#define RESERVED ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CONTENT_ENCODING_DEFAULT`

```

#define CONTENT_ENCODING_DEFAULT  "identity"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CRC`

```
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```

  return CURLE_BAD_CONTENT_ENCODING;
}
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
  (void) is_transfer;
  return CURLE_NOT_BUILT_IN;
}
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLE_OK`

```
  if(*zlib_init != ZLIB_UNINIT) {
    if(inflateEnd(z) != Z_OK && result == CURLE_OK)
      result = process_zlib_error(data, z);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!decomp)
    return exit_zlib(data, z, &zp->zlib_init, CURLE_OUT_OF_MEMORY);

```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLE_WRITE_ERROR`

```
  if(z->avail_in)
    result = CURLE_WRITE_ERROR;
  if(result || !zp->trailerlen)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURL_CW_CONTENT_DECODE`

```
  Curl_cwriter_phase phase = is_transfer?
                             CURL_CW_TRANSFER_DECODE:CURL_CW_CONTENT_DECODE;
  CURLcode result;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURL_CW_TRANSFER_DECODE`

```

  if(phase == CURL_CW_TRANSFER_DECODE) {
    for(cep = transfer_unencoders; *cep; cep++) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURL_MAX_WRITE_SIZE`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURL_TRC_WRITE`

```

      CURL_TRC_WRITE(data, "looking for %s decoder: %.*s",
                     is_transfer? "transfer" : "content", (int)namelen, name);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `CURLcode`

```

static CURLcode
process_zlib_error(struct Curl_easy *data, z_stream *z)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Cannot`

```
  if(nread && zp->zlib_init == ZLIB_INIT)
    zp->zlib_init = started;      /* Cannot restart anymore. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Check`

```

  /* Check state. */
  if(zp->zlib_init != ZLIB_INIT &&
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Comment`

```

/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Consume`

```

  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Content`

```

/* Setup the unencoding stack from the Content-Encoding header value.
 * See RFC 7231 section 3.1.2.2. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_all_content_encodings`

```
*/
void Curl_all_content_encodings(char *buf, size_t blen)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_build_unencoding_stack`

```
 * See RFC 7231 section 3.1.2.2. */
CURLcode Curl_build_unencoding_stack(struct Curl_easy *data,
                                     const char *encl...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_client_write`

```
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
  char *decomp;                 /* Put the decompressed data here....
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter`

```
struct zlib_writer {
  struct Curl_cwriter super;
  zlibInitState zlib_init;   /* zlib init state */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_add`

```

      result = Curl_cwriter_add(data, writer);
      if(result) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_count`

```

      if(Curl_cwriter_count(data, phase) + 1 >= MAX_ENCODE_STACK) {
        failf(data, "Reject response due to more than %u content encodings",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_create`

```

      result = Curl_cwriter_create(&writer, data, cwt, phase);
      CURL_TRC_WRITE(data, "added %s decoder %s -> %d",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_def_close`

```
  Curl_cwriter_def_write,
  Curl_cwriter_def_close,
  sizeof(struct Curl_cwriter)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_def_init`

```
  "none",
  Curl_cwriter_def_init,
  Curl_cwriter_def_write,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_def_write`

```
  Curl_cwriter_def_init,
  Curl_cwriter_def_write,
  Curl_cwriter_def_close,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_free`

```
      if(result) {
        Curl_cwriter_free(data, writer);
        return result;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_get_by_name`

```
      if(is_transfer && !is_chunked &&
         Curl_cwriter_get_by_name(data, "chunked")) {
        /* RFC 9112, ch. 6.1:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_get_by_type`

```
      cwt = find_unencode_writer(name, namelen, phase);
      if(cwt && is_chunked && Curl_cwriter_get_by_type(data, cwt)) {
        /* A 'chunked' tr...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_phase`

```
                                                      size_t len,
                                                      Curl_cwriter_phase phase)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwriter_write`

```
        zp->zlib_init = started;      /* Data started. */
        result = Curl_cwriter_write(data, writer->next, type, decomp,
                      ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_cwtype`

```

static const struct Curl_cwtype deflate_encoding = {
  "deflate",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_easy`

```
static CURLcode
process_zlib_error(struct Curl_easy *data, z_stream *z)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_httpchunk_unencoder`

```
#ifndef CURL_DISABLE_HTTP
  &Curl_httpchunk_unencoder,
#endif
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_safefree`

```
  if(*zlib_init == ZLIB_GZIP_HEADER)
    Curl_safefree(z->next_in);

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Curl_saferealloc`

```
    z->avail_in += (uInt) nbytes;
    z->next_in = Curl_saferealloc(z->next_in, z->avail_in);
    if(!z->next_in) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `call`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `called`

```
        }
        zp->zlib_init = ZLIB_UNINIT;    /* inflateEnd() already called. */
      }
```

[↑ Back to docs](content_encoding_c_docs.md)

### `calloc`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `can`

```
  if(method != Z_DEFLATED || (flags & RESERVED) != 0) {
    /* cannot handle this compression method or unknown flag */
    return GZIP_BAD;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `cannot`

```
  if(method != Z_DEFLATED || (flags & RESERVED) != 0) {
    /* cannot handle this compression method or unknown flag */
    return GZIP_BAD;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `care`

```
        /* Do not use inflateReset2(): only available since zlib 1.2.3.4. */
        (void) inflateEnd(z);     /* do not care about the return code */...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `case`

```
#include "strdup.h"
#include "strcase.h"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `cep`

```
  size_t len = 0;
  const struct Curl_cwtype * const *cep;
  const struct Curl_cwtype *ce;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `chained`

```

/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5
```

[↑ Back to docs](content_encoding_c_docs.md)

### `char`

```
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
  char *decomp;                 /* Put the decompressed data here. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `check_gzip_header`

```

static gzip_status check_gzip_header(unsigned char const *data, ssize_t len,
                                     ssize_t *headerlen)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `chunked`

```
    size_t namelen;
    bool is_chunked = FALSE;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `circumstances`

```
       * the transfer abruptly aborts after this point. Since it is unlikely
       * that circumstances will be right for this code path to be follow...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `client`

```
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
  char *decomp;                 /* Put the decompressed data here....
```

[↑ Back to docs](content_encoding_c_docs.md)

### `closing`

```
         *  response's content, the sender MUST either apply chunked as the
         *  final transfer coding or terminate the message by closing the
...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `code`

```
#endif
#include <brotli/decode.h>
#if defined(__GNUC__)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `coding`

```
#include "http.h"
#include "content_encoding.h"
#include "strdup.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `comma`

```

/* Provide a list of comma-separated names of supported encodings.
*/
```

[↑ Back to docs](content_encoding_c_docs.md)

### `comment`

```
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT      0x10 /* bit 4 set: file comment present */
#define RESERVED ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `compiled`

```
#ifndef OLD_ZLIB_SUPPORT
  /* Support for old zlib versions is compiled away and we are running with
     an old version, so return an error. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `compressed`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `compression`

```

/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5
```

[↑ Back to docs](content_encoding_c_docs.md)

### `connection`

```
         *  final transfer coding or terminate the message by closing the
         *  connection."
         * "chunked" must be the last added to be t...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `const`

```
                                       struct Curl_cwriter *writer, int type,
                                       const char *buf, size_t nbytes)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `content`

```
#include "http.h"
#include "content_encoding.h"
#include "strdup.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `content_encoding`

```
#include "http.h"
#include "content_encoding.h"
#include "strdup.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `continue`

```
      /* some servers seem to not generate zlib headers, so this is an attempt
         to fix and continue anyway */
      if(zp->zlib_init == ZLIB_I...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `count`

```
  zlibInitState zlib_init;   /* zlib init state */
  uInt trailerlen;           /* Remaining trailer byte count. */
  z_stream z;                /* St...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `cwt`

```

static const struct Curl_cwtype deflate_encoding = {
  "deflate",
```

[↑ Back to docs](content_encoding_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(buf);
  DEBUGASSERT(blen);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `DSIZ`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Data`

```
      if(status == Z_OK || status == Z_STREAM_END) {
        zp->zlib_init = started;      /* Data started. */
        result = Curl_cwriter_write(dat...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Defer`

```

/* Deferred error dummy writer. */
static CURLcode error_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Deferred`

```

/* Deferred error dummy writer. */
static CURLcode error_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Deflate`

```

/* Deflate and gzip writer. */
struct zlib_writer {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Dispatch`

```

    /* Dispatch by inflate() status. */
    switch(status) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Dynamically`

```

  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decode`

```
#endif
#include <brotli/decode.h>
#if defined(__GNUC__)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decoder`

```

/* supported general content decoders. */
static const struct Curl_cwtype * const general_unencoders[] = {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decoders`

```

/* supported general content decoders. */
static const struct Curl_cwtype * const general_unencoders[] = {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decoding`

```
                    strncasecompare(name, "chunked", 7));
      /* if we skip the decoding in this phase, do not look further.
       * Exception is "...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decomp`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `decompress`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `decompressed`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `decompressing`

```
  if(strcmp(zlibVersion(), "1.2.0.4") >= 0) {
    /* zlib ver. >= 1.2.0.4 supports transparent gzip decompressing */
    if(inflateInit2(z, MAX_WBITS ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `decompression`

```
    failf(data, "Error while processing content unencoding: "
          "Unknown failure within decompression software.");

```

[↑ Back to docs](content_encoding_c_docs.md)

### `default`

```
      break;
    default:
      result = exit_zlib(data, z, &zp->zlib_init, process_zlib_error(data, z));
```

[↑ Back to docs](content_encoding_c_docs.md)

### `define`

```
#ifdef HAVE_BROTLI
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `defined`

```
#ifdef HAVE_BROTLI
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `definitely`

```
   * malloc a block and copy what we have then wait for the next call. If
   * there still is not enough (this is definitely a worst-case scenario), w...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `deflate`

```
  else {
    /* Only occurs for gzip with zlib < 1.2.0.4 or raw deflate. */
    zp->zlib_init = ZLIB_EXTERNAL_TRAILER;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `deflate_do_close`

```

static void deflate_do_close(struct Curl_easy *data,
                                 struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `deflate_do_init`

```
/* Deflate handler. */
static CURLcode deflate_do_init(struct Curl_easy *data,
                                    struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `deflate_do_write`

```

static CURLcode deflate_do_write(struct Curl_easy *data,
                                       struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `deflate_encoding`

```

static const struct Curl_cwtype deflate_encoding = {
  "deflate",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `diagnostic`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `doing`

```
/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
#define OLD_ZLIB_SUPPORT 1
```

[↑ Back to docs](content_encoding_c_docs.md)

### `done`

```
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `dst`

```
  char *decomp;
  uint8_t *dst;
  size_t dstleft;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `dstleft`

```
  uint8_t *dst;
  size_t dstleft;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `due`

```
      if(Curl_cwriter_count(data, phase) + 1 >= MAX_ENCODE_STACK) {
        failf(data, "Reject response due to more than %u content encodings",
     ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `dummy`

```

/* Deferred error dummy writer. */
static CURLcode error_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `duplicate`

```
        /* A 'chunked' transfer encoding has already been added.
         * Ignore duplicates. See #13451.
         * Also RFC 9112, ch. 6.1:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `duplicates`

```
        /* A 'chunked' transfer encoding has already been added.
         * Ignore duplicates. See #13451.
         * Also RFC 9112, ch. 6.1:
```

[↑ Back to docs](content_encoding_c_docs.md)


## E

### `EXTRA_FIELD`

```
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Encoding`

```

/* Setup the unencoding stack from the Content-Encoding header value.
 * See RFC 7231 section 3.1.2.2. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Error`

```
  if(z->msg)
    failf(data, "Error while processing content unencoding: %s",
          z->msg);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Exception`

```
      /* if we skip the decoding in this phase, do not look further.
       * Exception is "chunked" transfer-encoding which always must happen */
   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `else`

```
          z->msg);
  else
    failf(data, "Error while processing content unencoding: "
```

[↑ Back to docs](content_encoding_c_docs.md)

### `enclist`

```
CURLcode Curl_build_unencoding_stack(struct Curl_easy *data,
                                     const char *enclist, int is_transfer)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `encoding`

```
#include "http.h"
#include "content_encoding.h"
#include "strdup.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `encodings`

```

/* supported content decoders only for transfer encodings */
static const struct Curl_cwtype * const transfer_unencoders[] = {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `end`

```
#include <zlib.h>
#endif

```

[↑ Back to docs](content_encoding_c_docs.md)

### `ended`

```
  if(!bp->br)
    return CURLE_WRITE_ERROR;  /* Stream already ended. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `endif`

```
#include <zlib.h>
#endif

```

[↑ Back to docs](content_encoding_c_docs.md)

### `enough`

```
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happens, w...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `entirely`

```
  if(zp->zlib_init == ZLIB_INIT_GZIP) {
    /* Let zlib handle the gzip decompression entirely */
    z->next_in = (Bytef *) buf;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `enum`

```

typedef enum {
  ZLIB_UNINIT,               /* uninitialized */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `error`

```
static CURLcode
process_zlib_error(struct Curl_easy *data, z_stream *z)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `error_do_close`

```

static void error_do_close(struct Curl_easy *data,
                               struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `error_do_init`

```
/* Deferred error dummy writer. */
static CURLcode error_do_init(struct Curl_easy *data,
                                  struct Curl_cwriter *writer...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `error_do_write`

```

static CURLcode error_do_write(struct Curl_easy *data,
                                     struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `error_writer`

```

static const struct Curl_cwtype error_writer = {
  "ce-error",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `even`

```
       * that circumstances will be right for this code path to be followed in
       * the first place, and it is even more unlikely for a transfer t...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `every`

```

    /* (re)set buffer for decompressed output for every iteration */
    z->next_out = (Bytef *) decomp;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `exhausted`

```

  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `exit`

```
static CURLcode
exit_zlib(struct Curl_easy *data,
          z_stream *z, zlibInitState *zlib_init, CURLcode result)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `exit_zlib`

```
static CURLcode
exit_zlib(struct Curl_easy *data,
          z_stream *z, zlibInitState *zlib_init, CURLcode result)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `expected`

```

  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `external`

```
  ZLIB_INFLATING,            /* inflating started. */
  ZLIB_EXTERNAL_TRAILER,     /* reading external trailer */
  ZLIB_GZIP_HEADER,          /* read...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `extra`

```
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `extra_len`

```
  if(flags & EXTRA_FIELD) {
    ssize_t extra_len;

```

[↑ Back to docs](content_encoding_c_docs.md)


## F

### `FALSE`

```
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Find`

```

/* Find the content encoding by name. */
static const struct Curl_cwtype *find_unencode_writer(const char *name,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Flush`

```

    /* Flush output data if some. */
    if(z->avail_out != DSIZ) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `fail`

```
  if(z->msg)
    failf(data, "Error while processing content unencoding: %s",
          z->msg);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `failf`

```
  if(z->msg)
    failf(data, "Error while processing content unencoding: %s",
          z->msg);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `failure`

```
    failf(data, "Error while processing content unencoding: "
          "Unknown failure within decompression software.");

```

[↑ Back to docs](content_encoding_c_docs.md)

### `fallback`

```
#else
    /* fallback for zlib ver. < 1.2.0.5 */
    status = inflate(z, Z_SYNC_FLUSH);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `field`

```
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `filename`

```
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `final`

```
         *  response's content, the sender MUST either apply chunked as the
         *  final transfer coding or terminate the message by closing the
...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `find`

```
    case GZIP_UNDERFLOW:
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `find_unencode_writer`

```
/* Find the content encoding by name. */
static const struct Curl_cwtype *find_unencode_writer(const char *name,
                                     ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `first`

```
       * that circumstances will be right for this code path to be followed in
       * the first place, and it is even more unlikely for a transfer t...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `fix`

```

  /* because the buffer size is fixed, iteratively decompress and transfer to
     the client via next_write function. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `fixed`

```

  /* because the buffer size is fixed, iteratively decompress and transfer to
     the client via next_write function. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `flag`

```

/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `flags`

```
{
  int method, flags;
  const ssize_t totallen = len;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `flush`

```
    case Z_OK:
      /* Always loop: there may be unflushed latched data in zlib state. */
      done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `follow`

```
  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `followed`

```
       * the transfer abruptly aborts after this point. Since it is unlikely
       * that circumstances will be right for this code path to be follow...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `for`

```

#define DSIZ CURL_MAX_WRITE_SIZE /* buffer size for decompressed data */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `free`

```
static void
zfree_cb(voidpf opaque, voidpf ptr)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `free_func`

```
  z->zalloc = (alloc_func) zalloc_cb;
  z->zfree = (free_func) zfree_cb;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `freed`

```
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc here will never be freed...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `from`

```

/* Setup the unencoding stack from the Content-Encoding header value.
 * See RFC 7231 section 3.1.2.2. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `function`

```
  /* because the buffer size is fixed, iteratively decompress and transfer to
     the client via next_write function. */
  while(!done) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `further`

```
                    strncasecompare(name, "chunked", 7));
      /* if we skip the decoding in this phase, do not look further.
       * Exception is "...
```

[↑ Back to docs](content_encoding_c_docs.md)


## G

### `GCC`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `GZIP_BAD`

```
  GZIP_OK,
  GZIP_BAD,
  GZIP_UNDERFLOW
```

[↑ Back to docs](content_encoding_c_docs.md)

### `GZIP_MAGIC_0`

```

#define GZIP_MAGIC_0 0x1f
#define GZIP_MAGIC_1 0x8b
```

[↑ Back to docs](content_encoding_c_docs.md)

### `GZIP_MAGIC_1`

```
#define GZIP_MAGIC_0 0x1f
#define GZIP_MAGIC_1 0x8b

```

[↑ Back to docs](content_encoding_c_docs.md)

### `GZIP_OK`

```
typedef enum {
  GZIP_OK,
  GZIP_BAD,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `GZIP_UNDERFLOW`

```
  GZIP_BAD,
  GZIP_UNDERFLOW
} gzip_status;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Gzip`

```

/* Gzip handler. */
static CURLcode gzip_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `general`

```

/* supported general content decoders. */
static const struct Curl_cwtype * const general_unencoders[] = {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `general_unencoders`

```
/* supported general content decoders. */
static const struct Curl_cwtype * const general_unencoders[] = {
  &identity_encoding,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `generate`

```
    case Z_DATA_ERROR:
      /* some servers seem to not generate zlib headers, so this is an attempt
         to fix and continue anyway */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `get`

```
#else
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `going`

```

/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip`

```

/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip_do_close`

```

static void gzip_do_close(struct Curl_easy *data,
                              struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip_do_init`

```
/* Gzip handler. */
static CURLcode gzip_do_init(struct Curl_easy *data,
                                 struct Curl_cwriter *writer)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip_do_write`

```

static CURLcode gzip_do_write(struct Curl_easy *data,
                                    struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip_encoding`

```

static const struct Curl_cwtype gzip_encoding = {
  "gzip",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `gzip_status`

```
  GZIP_UNDERFLOW
} gzip_status;

```

[↑ Back to docs](content_encoding_c_docs.md)


## H

### `HAVE_BROTLI`

```

#ifdef HAVE_BROTLI
#if defined(__GNUC__)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `HAVE_LIBZ`

```

#ifdef HAVE_LIBZ
#include <zlib.h>
```

[↑ Back to docs](content_encoding_c_docs.md)

### `HAVE_ZSTD`

```

#ifdef HAVE_ZSTD
#include <zstd.h>
```

[↑ Back to docs](content_encoding_c_docs.md)

### `HEAD_CRC`

```
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](content_encoding_c_docs.md)

### `handle`

```

/* Deflate handler. */
static CURLcode deflate_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `handler`

```

/* Deflate handler. */
static CURLcode deflate_do_init(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `happen`

```
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happens, w...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `happens`

```
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happens, w...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `has`

```
     again. If we are in a state that would wrongly allow restart in raw mode
     at the next call, assume output has already started. */
  if(nread ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `header`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](content_encoding_c_docs.md)

### `headerlen`

```
static gzip_status check_gzip_header(unsigned char const *data, ssize_t len,
                                     ssize_t *headerlen)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `headers`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](content_encoding_c_docs.md)

### `here`

```
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
  char *decomp;                 /* Put the decompressed data here. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `hlen`

```
    /* Initial call state */
    ssize_t hlen;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `hold`

```
  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
  decomp = malloc(DSIZ);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `http_ce_skip`

```
      if((is_transfer && !data->set.http_transfer_encoding && !is_chunked) ||
         (!is_transfer && data->set.http_ce_skip)) {
        /* not requ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `http_transfer_encoding`

```
       * Exception is "chunked" transfer-encoding which always must happen */
      if((is_transfer && !data->set.http_transfer_encoding && !is_chunke...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)


## I

### `ISBLANK`

```
    /* Parse a single encoding name. */
    while(ISBLANK(*enclist) || *enclist == ',')
      enclist++;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ISSPACE`

```
    for(namelen = 0; *enclist && *enclist != ','; enclist++)
      if(!ISSPACE(*enclist))
        namelen = enclist - name + 1;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Identity`

```

/* Identity handler. */
static const struct Curl_cwtype identity_encoding = {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Ignore`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Inflating`

```
      z->avail_in = (uInt) (nbytes - hlen);
      zp->zlib_init = ZLIB_GZIP_INFLATING; /* Inflating stream state */
      break;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Initial`

```

  /* Initialize zlib */
  z->zalloc = (alloc_func) zalloc_cb;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Initialize`

```

  /* Initialize zlib */
  z->zalloc = (alloc_func) zalloc_cb;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Issue`

```
  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `identity`

```

#define CONTENT_ENCODING_DEFAULT  "identity"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `identity_encoding`

```
/* Identity handler. */
static const struct Curl_cwtype identity_encoding = {
  "identity",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ifdef`

```

#ifdef HAVE_LIBZ
#include <zlib.h>
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](content_encoding_c_docs.md)

### `ignore`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
#endif
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ignored`

```
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
#endif
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ignoring`

```
         */
        CURL_TRC_WRITE(data, "ignoring duplicate 'chunked' decoder");
        return CURLE_OK;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `immediately`

```
       * the first place, and it is even more unlikely for a transfer to fail
       * immediately afterwards, it should seldom be a problem.
       *...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `inflate`

```
  if(*zlib_init != ZLIB_UNINIT) {
    if(inflateEnd(z) != Z_OK && result == CURLE_OK)
      result = process_zlib_error(data, z);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `inflate_stream`

```

static CURLcode inflate_stream(struct Curl_easy *data,
                               struct Curl_cwriter *writer, int type,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `inflating`

```
  ZLIB_INIT,                 /* initialized */
  ZLIB_INFLATING,            /* inflating started. */
  ZLIB_EXTERNAL_TRAILER,     /* reading external ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `init`

```
typedef enum {
  ZLIB_UNINIT,               /* uninitialized */
  ZLIB_INIT,                 /* initialized */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `initialized`

```
typedef enum {
  ZLIB_UNINIT,               /* uninitialized */
  ZLIB_INIT,                 /* initialized */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `input`

```

  /* Set the compressed input when this function is called */
  z->next_in = (Bytef *) buf;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `into`

```
      free(z->next_in);
      /* Do not point into the malloced block since we just freed it */
      z->next_in = (Bytef *) buf + hlen + nbytes - z->...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `is_chunked`

```
    size_t namelen;
    bool is_chunked = FALSE;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `is_transfer`

```
CURLcode Curl_build_unencoding_stack(struct Curl_easy *data,
                                     const char *enclist, int is_transfer)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `items`

```
static voidpf
zalloc_cb(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `iteration`

```

    /* (re)set buffer for decompressed output for every iteration */
    z->next_out = (Bytef *) decomp;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `iteratively`

```

  /* because the buffer size is fixed, iteratively decompress and transfer to
     the client via next_write function. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `its`

```
#define COMMENT      0x10 /* bit 4 set: file comment present */
#define RESERVED     0xE0 /* bits 5..7: reserved */

```

[↑ Back to docs](content_encoding_c_docs.md)


## J

### `just`

```
    case Z_BUF_ERROR:
      /* No more data to flush: just exit loop. */
      break;
```

[↑ Back to docs](content_encoding_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `keep`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](content_encoding_c_docs.md)


## L

### `Let`

```
  if(zp->zlib_init == ZLIB_INIT_GZIP) {
    /* Let zlib handle the gzip decompression entirely */
    z->next_in = (Bytef *) buf;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `large`

```
  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
  decomp = malloc(DSIZ);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `latched`

```
    case Z_OK:
      /* Always loop: there may be unflushed latched data in zlib state. */
      done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `least`

```

/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `leave`

```

  /* We are about to leave this call so the `nread' data bytes will not be seen
     again. If we are in a state that would wrongly allow restart in ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `len`

```
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `libcurl`

```
  failf(data, "Unrecognized content encoding type. "
        "libcurl understands %s content encodings.", all);
  return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `list`

```

/* Provide a list of comma-separated names of supported encodings.
*/
```

[↑ Back to docs](content_encoding_c_docs.md)

### `look`

```
  }
  /* look among the general decoders */
  for(cep = general_unencoders; *cep; cep++) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `looking`

```

      CURL_TRC_WRITE(data, "looking for %s decoder: %.*s",
                     is_transfer? "transfer" : "content", (int)namelen, name);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `loop`

```
    case Z_OK:
      /* Always loop: there may be unflushed latched data in zlib state. */
      done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)


## M

### `MAX_ENCODE_STACK`

```
/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5

```

[↑ Back to docs](content_encoding_c_docs.md)

### `MAX_WBITS`

```
        (void) inflateEnd(z);     /* do not care about the return code */
        if(inflateInit2(z, -MAX_WBITS) == Z_OK) {
          z->next_in = ori...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `MUST`

```
         * Also RFC 9112, ch. 6.1:
         * "A sender MUST NOT apply the chunked transfer coding more than
         *  once to a message body."
```

[↑ Back to docs](content_encoding_c_docs.md)

### `make`

```
   * there still is not enough (this is definitely a worst-case scenario), we
   * make the block bigger, copy the next part in and keep waiting.
   *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `malloc`

```
     large to hold on the stack */
  decomp = malloc(DSIZ);
  if(!decomp)
```

[↑ Back to docs](content_encoding_c_docs.md)

### `malloced`

```
      free(z->next_in);
      /* Do not point into the malloced block since we just freed it */
      z->next_in = (Bytef *) buf + hlen + nbytes - z->...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `memcpy`

```
      }
      memcpy(z->next_in, buf, z->avail_in);
      zp->zlib_init = ZLIB_GZIP_HEADER;  /* Need more gzip header data state */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](content_encoding_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `mess`

```
#else
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `message`

```
         * "A sender MUST NOT apply the chunked transfer coding more than
         *  once to a message body."
         */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `method`

```
{
  int method, flags;
  const ssize_t totallen = len;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `mode`

```
  ZLIB_GZIP_INFLATING,       /* inflating gzip stream */
  ZLIB_INIT_GZIP             /* initialized in transparent gzip mode */
} zlibInitState;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `more`

```

/* allow no more than 5 "chained" compression steps */
#define MAX_ENCODE_STACK 5
```

[↑ Back to docs](content_encoding_c_docs.md)

### `msg`

```
{
  if(z->msg)
    failf(data, "Error while processing content unencoding: %s",
```

[↑ Back to docs](content_encoding_c_docs.md)

### `must`

```
  else {
    /* we must parse the gzip header and trailer ourselves */
    if(inflateInit2(z, -MAX_WBITS) != Z_OK) {
```

[↑ Back to docs](content_encoding_c_docs.md)


## N

### `NOT`

```
#endif
#ifdef BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET
  case BROTLI_DECODER_ERROR_DICTIONARY_NOT_SET:
```

[↑ Back to docs](content_encoding_c_docs.md)

### `NUL`

```
  "deflate",
  NULL,
  deflate_do_init,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `NULL`

```
  "deflate",
  NULL,
  deflate_do_init,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Need`

```
      memcpy(z->next_in, buf, z->avail_in);
      zp->zlib_init = ZLIB_GZIP_HEADER;  /* Need more gzip header data state */
      /* We do not have an...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Now`

```

  /* Now uncompress the data */
  return inflate_stream(data, writer, type, ZLIB_INFLATING);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `name`

```
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `namelen`

```
    const char *name;
    size_t namelen;
    bool is_chunked = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `names`

```

/* Provide a list of comma-separated names of supported encodings.
*/
```

[↑ Back to docs](content_encoding_c_docs.md)

### `nbytes`

```
                                       struct Curl_cwriter *writer, int type,
                                       const char *buf, size_t nbytes)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `need`

```
    case GZIP_UNDERFLOW:
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `never`

```
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc here will never be freed...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `new`

```
   *
   * This is only required with zlib versions < 1.2.0.4 as newer versions
   * can handle the gzip header themselves.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `newer`

```
   *
   * This is only required with zlib versions < 1.2.0.4 as newer versions
   * can handle the gzip header themselves.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `next`

```
  if(*zlib_init == ZLIB_GZIP_HEADER)
    Curl_safefree(z->next_in);

```

[↑ Back to docs](content_encoding_c_docs.md)

### `next_in`

```
  if(*zlib_init == ZLIB_GZIP_HEADER)
    Curl_safefree(z->next_in);

```

[↑ Back to docs](content_encoding_c_docs.md)

### `next_out`

```
    /* (re)set buffer for decompressed output for every iteration */
    z->next_out = (Bytef *) decomp;
    z->avail_out = DSIZ;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `next_write`

```
  /* because the buffer size is fixed, iteratively decompress and transfer to
     the client via next_write function. */
  while(!done) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `none`

```
  "identity",
  "none",
  Curl_cwriter_def_init,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `not`

```
  (void) opaque;
  /* not a typo, keep it calloc() */
  return (voidpf) calloc(items, size);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `now`

```
    failf(data, "Error while processing content unencoding: "
          "Unknown failure within decompression software.");

```

[↑ Back to docs](content_encoding_c_docs.md)

### `nread`

```
  z_stream *z = &zp->z;         /* zlib state structure */
  uInt nread = z->avail_in;
  Bytef *orig_in = z->next_in;
```

[↑ Back to docs](content_encoding_c_docs.md)


## O

### `OLD_ZLIB_SUPPORT`

```
   (doing so will reduce code size slightly). */
#define OLD_ZLIB_SUPPORT 1

```

[↑ Back to docs](content_encoding_c_docs.md)

### `ORIG_NAME`

```
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Only`

```
  else {
    /* Only occurs for gzip with zlib < 1.2.0.4 or raw deflate. */
    zp->zlib_init = ZLIB_EXTERNAL_TRAILER;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `occurs`

```
  else {
    /* Only occurs for gzip with zlib < 1.2.0.4 or raw deflate. */
    zp->zlib_init = ZLIB_EXTERNAL_TRAILER;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `old`

```
  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
  decomp = malloc(DSIZ);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `once`

```
         * "A sender MUST NOT apply the chunked transfer coding more than
         *  once to a message body."
         */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `one`

```
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `only`

```

  /* Dynamically allocate a buffer for decompression because it is uncommonly
     large to hold on the stack */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `opaque`

```
static voidpf
zalloc_cb(voidpf opaque, unsigned int items, unsigned int size)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `orig_in`

```
  uInt nread = z->avail_in;
  Bytef *orig_in = z->next_in;
  bool done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `original`

```
#define EXTRA_FIELD  0x04 /* bit 2 set: extra field present */
#define ORIG_NAME    0x08 /* bit 3 set: original filename present */
#define COMMENT   ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `other`

```
        /* RFC 9112, ch. 6.1:
         * "If any transfer coding other than chunked is applied to a
         *  response's content, the sender MUST ei...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ourselves`

```
  else {
    /* we must parse the gzip header and trailer ourselves */
    if(inflateInit2(z, -MAX_WBITS) != Z_OK) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `out`

```

/* Comment this out if zlib is always going to be at least ver. 1.2.0.4
   (doing so will reduce code size slightly). */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `output`

```

    /* (re)set buffer for decompressed output for every iteration */
    z->next_out = (Bytef *) decomp;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `over`

```
#ifdef OLD_ZLIB_SUPPORT
/* Skip over the gzip header */
typedef enum {
```

[↑ Back to docs](content_encoding_c_docs.md)


## P

### `Parse`

```

    /* Parse a single encoding name. */
    while(ISBLANK(*enclist) || *enclist == ',')
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Provide`

```

/* Provide a list of comma-separated names of supported encodings.
*/
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Put`

```
  CURLcode result = CURLE_OK;   /* Curl_client_write status */
  char *decomp;                 /* Put the decompressed data here. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `parse`

```
  else {
    /* we must parse the gzip header and trailer ourselves */
    if(inflateInit2(z, -MAX_WBITS) != Z_OK) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `parsed`

```

  /* We have parsed the header, now uncompress the data */
  return inflate_stream(data, writer, type, ZLIB_GZIP_INFLATING);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `passed`

```
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happens, w...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `path`

```
       * the transfer abruptly aborts after this point. Since it is unlikely
       * that circumstances will be right for this code path to be follow...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `phase`

```
                                                      size_t len,
                                                      Curl_cwriter_phase phase)
{
```

[↑ Back to docs](content_encoding_c_docs.md)

### `place`

```
       * that circumstances will be right for this code path to be followed in
       * the first place, and it is even more unlikely for a transfer t...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `point`

```
       * possible that the memory block we malloc here will never be freed if
       * the transfer abruptly aborts after this point. Since it is unli...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `pop`

```
#if defined(__GNUC__)
#pragma GCC diagnostic pop
#endif
```

[↑ Back to docs](content_encoding_c_docs.md)

### `pos`

```
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc here will never be freed...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `possible`

```
      /* We need more data so we can find the end of the gzip header. it is
       * possible that the memory block we malloc here will never be freed...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `potential`

```
#else
  /* This next mess is to get around the potential case where there is not
   * enough data passed in to skip over the gzip header. If that happ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `pragma`

```
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wvla"
```

[↑ Back to docs](content_encoding_c_docs.md)

### `present`

```
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
#define EXTRA_FIELD ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `previous`

```

  /* Skip over time, xflags, OS code and all previous bytes */
  len -= 10;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `probably`

```
/* gzip flag byte */
#define ASCII_FLAG   0x01 /* bit 0 set: file probably ascii text */
#define HEAD_CRC     0x02 /* bit 1 set: header CRC present */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `problem`

```
       * the first place, and it is even more unlikely for a transfer to fail
       * immediately afterwards, it should seldom be a problem.
       *...
```

[↑ Back to docs](content_encoding_c_docs.md)


## R

### `RESERVED`

```
#define COMMENT      0x10 /* bit 4 set: file comment present */
#define RESERVED     0xE0 /* bits 5..7: reserved */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `RFC`

```
    }
    zp->trailerlen = 8; /* A CRC-32 and a 32-bit input size (RFC 1952, 2.2) */
    zp->zlib_init = ZLIB_INIT; /* Initial call state */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Reject`

```
      if(Curl_cwriter_count(data, phase) + 1 >= MAX_ENCODE_STACK) {
        failf(data, "Reject response due to more than %u content encodings",
     ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Remaining`

```
  zlibInitState zlib_init;   /* zlib init state */
  uInt trailerlen;           /* Remaining trailer byte count. */
  z_stream z;                /* St...
```

[↑ Back to docs](content_encoding_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `See`

```
/* Setup the unencoding stack from the Content-Encoding header value.
 * See RFC 7231 section 3.1.2.2. */
CURLcode Curl_build_unencoding_stack(struct ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Set`

```

  /* Set the compressed input when this function is called */
  z->next_in = (Bytef *) buf;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Setup`

```

/* Setup the unencoding stack from the Content-Encoding header value.
 * See RFC 7231 section 3.1.2.2. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Since`

```
       * possible that the memory block we malloc here will never be freed if
       * the transfer abruptly aborts after this point. Since it is unli...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Skip`

```
#ifdef OLD_ZLIB_SUPPORT
/* Skip over the gzip header */
typedef enum {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `State`

```
  ZLIB_INIT_GZIP             /* initialized in transparent gzip mode */
} zlibInitState;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Stream`

```
  if(!bp->br)
    return CURLE_WRITE_ERROR;  /* Stream already ended. */

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Stubs`

```
#else
/* Stubs for builds without HTTP. */
CURLcode Curl_build_unencoding_stack(struct Curl_easy *data,
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Support`

```
#ifndef OLD_ZLIB_SUPPORT
  /* Support for old zlib versions is compiled away and we are running with
     an old version, so return an error. */
```

[↑ Back to docs](content_encoding_c_docs.md)


## T

### `TRUE`

```
    int status;                   /* zlib status */
    done = TRUE;

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Terminate`

```

  /* Consume expected trailer bytes. Terminate stream if exhausted.
     Issue an error if unexpected bytes follow. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Tolerate`

```
          zp->zlib_init = ZLIB_INFLATING;
          zp->trailerlen = 4; /* Tolerate up to 4 unknown trailer bytes. */
          done = FALSE;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Transfer`

```
        failf(data, "Reject response due to 'chunked' not being the last "
              "Transfer-Encoding");
        return CURLE_BAD_CONTENT_ENCODI...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Transparent`

```
    }
    zp->zlib_init = ZLIB_INIT_GZIP; /* Transparent gzip decompress state */
  }
```

[↑ Back to docs](content_encoding_c_docs.md)


## U

### `Unknown`

```
    failf(data, "Error while processing content unencoding: "
          "Unknown failure within decompression software.");

```

[↑ Back to docs](content_encoding_c_docs.md)

### `Unrecognized`

```

  failf(data, "Unrecognized content encoding type. "
        "libcurl understands %s content encodings.", all);
```

[↑ Back to docs](content_encoding_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Wvla`

```
#if defined(__GNUC__)
/* Ignore -Wvla warnings in brotli headers */
#pragma GCC diagnostic push
```

[↑ Back to docs](content_encoding_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](content_encoding_c_docs.md)


## Z

### `ZLIB_EXTERNAL_TRAILER`

```
  ZLIB_INFLATING,            /* inflating started. */
  ZLIB_EXTERNAL_TRAILER,     /* reading external trailer */
  ZLIB_GZIP_HEADER,          /* read...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_GZIP_HEADER`

```
  ZLIB_EXTERNAL_TRAILER,     /* reading external trailer */
  ZLIB_GZIP_HEADER,          /* reading gzip header */
  ZLIB_GZIP_INFLATING,       /* inf...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_GZIP_INFLATING`

```
  ZLIB_GZIP_HEADER,          /* reading gzip header */
  ZLIB_GZIP_INFLATING,       /* inflating gzip stream */
  ZLIB_INIT_GZIP             /* initia...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_INFLATING`

```
  ZLIB_INIT,                 /* initialized */
  ZLIB_INFLATING,            /* inflating started. */
  ZLIB_EXTERNAL_TRAILER,     /* reading external ...
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_INIT`

```
  ZLIB_UNINIT,               /* uninitialized */
  ZLIB_INIT,                 /* initialized */
  ZLIB_INFLATING,            /* inflating started. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_INIT_GZIP`

```
  ZLIB_GZIP_INFLATING,       /* inflating gzip stream */
  ZLIB_INIT_GZIP             /* initialized in transparent gzip mode */
} zlibInitState;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZLIB_UNINIT`

```
typedef enum {
  ZLIB_UNINIT,               /* uninitialized */
  ZLIB_INIT,                 /* initialized */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_DStream`

```
  struct Curl_cwriter super;
  ZSTD_DStream *zds;    /* State structure for zstd. */
  void *decomp;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_createDStream`

```

  zp->zds = ZSTD_createDStream();
  zp->decomp = NULL;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_decompressStream`

```

    errorCode = ZSTD_decompressStream(zp->zds, &out, &in);
    if(ZSTD_isError(errorCode)) {
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_freeDStream`

```
  if(zp->zds) {
    ZSTD_freeDStream(zp->zds);
    zp->zds = NULL;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_inBuffer`

```
  struct zstd_writer *zp = (struct zstd_writer *) writer;
  ZSTD_inBuffer in;
  ZSTD_outBuffer out;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_isError`

```
    errorCode = ZSTD_decompressStream(zp->zds, &out, &in);
    if(ZSTD_isError(errorCode)) {
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `ZSTD_outBuffer`

```
  ZSTD_inBuffer in;
  ZSTD_outBuffer out;
  size_t errorCode;
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_BLOCK`

```

#ifdef Z_BLOCK
    /* Z_BLOCK is only available in zlib ver. >= 1.2.0.5 */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_BUF_ERROR`

```
      break;
    case Z_BUF_ERROR:
      /* No more data to flush: just exit loop. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_DATA_ERROR`

```
      break;
    case Z_DATA_ERROR:
      /* some servers seem to not generate zlib headers, so this is an attempt
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_DEFLATED`

```

  if(method != Z_DEFLATED || (flags & RESERVED) != 0) {
    /* cannot handle this compression method or unknown flag */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_OK`

```
  if(*zlib_init != ZLIB_UNINIT) {
    if(inflateEnd(z) != Z_OK && result == CURLE_OK)
      result = process_zlib_error(data, z);
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_STREAM_END`

```
    if(z->avail_out != DSIZ) {
      if(status == Z_OK || status == Z_STREAM_END) {
        zp->zlib_init = started;      /* Data started. */
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Z_SYNC_FLUSH`

```
    /* fallback for zlib ver. < 1.2.0.5 */
    status = inflate(z, Z_SYNC_FLUSH);
#endif
```

[↑ Back to docs](content_encoding_c_docs.md)

### `Zstd`

```
#ifdef HAVE_ZSTD
/* Zstd writer. */
struct zstd_writer {
```

[↑ Back to docs](content_encoding_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
