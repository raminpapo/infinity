# Keywords Index: curl_sha512_256.c

**Source:** `third_party/curl/lib/curl_sha512_256.c`
**Total Keywords:** 500

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Assume`

```
#if !defined(MHDX_INLINE)
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `add`

```
 * @param context the calculation context
 * @param data bytes to add to hash
 * @return CURLE_OK if succeed,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `added`

```
  /* Memorise the number of processed bits.
     The padding and other data added here during the postprocessing must
     not change the amount of ha...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `algorithm`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `aligned`

```
  /**
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `all`

```
 * - NetBSD before 9.4
 * - NetBSD 9 all development versions (9.99.x)
 * - NetBSD 10 development versions (10.99.x) before 10.99.11
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `already`

```
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
#  define MHDX_INLINE inline
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `always`

```
 * @param context the calculation context
 * @return always CURLE_OK
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `always_inline`

```
#  if defined(__has_attribute) && defined(__STDC_VERSION__)
#    if __has_attribute(always_inline) && __STDC_VERSION__ >= 199901
#      define MHDX_IN...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `amount`

```
     The padding and other data added here during the postprocessing must
     not change the amount of hashed data. */
  num_bits = ctx->count << 3;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `any`

```
/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
 * as ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `apply`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `argument`

```
/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
 * as ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `around`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `array`

```
    unsigned int t;
    /* K constants array.
       See FIPS PUB 180-4 section 4.2.3 for K values. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `assignment`

```

    /* 'W' generation and assignment for 16 <= t <= 79.
       See FIPS PUB 180-4 section 6.4.2.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `assume`

```
{
  /* Hypothetically the function may fail, but assume it does not */
  (void) Curl_sha512_256_update(context, data, length);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `author`

```
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.          ** *
 * ** The author ported the code to libcurl. The ported code is provided...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `automatically`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## B

### `Base`

```
/**
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `BearSSL`

```
 * * mbedTLS
 * * BearSSL
 * * rustls
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Big`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Bits`

```

/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Buffer`

```
     predefined (0x80). */
  /* Buffer always have space at least for one byte (as full buffers are
     processed when formed). */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `back`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `backend`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `backends`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `before`

```
 * The problematic versions:
 * - NetBSD before 9.4
 * - NetBSD 9 all development versions (9.99.x)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `big`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bin`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `binary`

```

/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bit`

```
static MHDX_INLINE curl_uint64_t
MHDx_rotr64(curl_uint64_t value, unsigned int bits)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bits`

```
static MHDX_INLINE curl_uint64_t
MHDx_rotr64(curl_uint64_t value, unsigned int bits)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `block`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `blocks`

```
  while(SHA512_256_BLOCK_SIZE <= length) {
    /* Process any full blocks of new data directly,
       without copying to the buffer. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `buf`

```
#ifdef NEED_NETBSD_SHA512_256_WORKAROUND
  /* Use a larger buffer to work around a bug in NetBSD:
     https://gnats.netbsd.org/cgi-bin/query-pr-singl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `buffer`

```
#ifdef NEED_NETBSD_SHA512_256_WORKAROUND
  /* Use a larger buffer to work around a bug in NetBSD:
     https://gnats.netbsd.org/cgi-bin/query-pr-singl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `buffers`

```
     predefined (0x80). */
  /* Buffer always have space at least for one byte (as full buffers are
     processed when formed). */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bug`

```
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `byte`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bytes`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bytes_have`

```
{
  unsigned int bytes_have; /**< Number of bytes in the context buffer */
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)conte...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `bytes_left`

```
  if(0 != bytes_have) {
    unsigned int bytes_left = SHA512_256_BLOCK_SIZE - bytes_have;
    if(length >= bytes_left) {
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURLE_FAILED_INIT`

```
  EVP_MD_CTX_destroy(*ctx);
  return CURLE_FAILED_INIT;
}
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURLE_OK`

```
 * @param context the calculation context
 * @return CURLE_OK if succeed,
 *         error code otherwise
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!*ctx)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURLE_SSL_CIPHER`

```
  if(!EVP_DigestUpdate(*ctx, data, length))
    return CURLE_SSL_CIPHER;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH) && !defined(CURL_DISABLE_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURL_DISABLE_SHA512_256`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH) && !defined(CURL_DISABLE_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURL_UINT64_C`

```
   * section 5.3.6 */
  ctx->H[0] = CURL_UINT64_C(0x22312194FC2BF72C);
  ctx->H[1] = CURL_UINT64_C(0x9F555FA3C84C64C2);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `CURLcode`

```
 */
static CURLcode
Curl_sha512_256_init(void *context)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Can`

```
/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Check`

```
  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_C...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Cleanup`

```

  /* Cleanup */
  EVP_MD_CTX_destroy(*ctx);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Combine`

```
    if(length >= bytes_left) {
      /* Combine new data with data in the buffer and process the full
         block. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Compute`

```

  /* Compute and store the intermediate hash.
     See FIPS PUB 180-4 section 6.4.2 step 4. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Context`

```
/**
 * Context type used for SHA-512/256 calculations
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_HMAC_SHA512_256`

```

const struct HMAC_params Curl_HMAC_SHA512_256[] = {
  {
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_ctx`

```
 */
typedef EVP_MD_CTX *Curl_sha512_256_ctx;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_finish`

```
static CURLcode
Curl_sha512_256_finish(unsigned char *digest,
                       void *context)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_finish_v`

```
static void
Curl_sha512_256_finish_v(unsigned char *result,
                         void *context)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_init`

```
static CURLcode
Curl_sha512_256_init(void *context)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_update`

```
static CURLcode
Curl_sha512_256_update(void *context,
                       const unsigned char *data,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256_update_i`

```
static void
Curl_sha512_256_update_i(void *context,
                         const unsigned char *data,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Curl_sha512_256it`

```
CURLcode
Curl_sha512_256it(unsigned char *output, const unsigned char *input,
                  size_t input_size)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `calculation`

```
/**
 * Context type used for SHA-512/256 calculations
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `calculations`

```
/**
 * Context type used for SHA-512/256 calculations
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `call`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `can`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `cgi`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `change`

```
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may change other data as well every time when
   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `char`

```
Curl_sha512_256_update(void *context,
                       const unsigned char *data,
                       size_t length)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `code`

```
 * @return CURLE_OK if succeed,
 *         error code otherwise
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `compiler`

```
    return value;
  /* Defined in a form which modern compiler could optimize. */
  return (value >> bits) | (value << (64 - bits));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `compilers`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `computation`

```

    /* One step of SHA-512/256 computation,
       see FIPS PUB 180-4 section 6.4.2 step 3.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `computing`

```
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `const`

```
{
  Curl_sha512_256_ctx *const ctx = (Curl_sha512_256_ctx *)context;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `constants`

```
    unsigned int t;
    /* K constants array.
       See FIPS PUB 180-4 section 4.2.3 for K values. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `context`

```
 *
 * @param context the calculation context
 * @return CURLE_OK if succeed,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `copying`

```
    /* Process any full blocks of new data directly,
       without copying to the buffer. */
    MHDx_sha512_256_transform(ctx->H, data);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `correct`

```
    DEBUGASSERT(EVP_MD_CTX_size(*ctx) == SHA512_256_DIGEST_SIZE);
    /* Check whether the block size is correct */
    DEBUGASSERT(EVP_MD_CTX_block_s...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `correctly`

```
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
#  define MHDX_INLINE inline
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `could`

```
 * size as each argument is used twice, so if any calculation is used
 * as an argument, the calculation could be done twice. */
static MHDX_INLINE cu...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `count`

```
   */
  curl_uint64_t count;
  /**
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `count_bits_hi`

```
   */
  curl_uint64_t count_bits_hi;
};
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `counts`

```
  /**
   * The number of bits, high part. Unlike lower part, this counts the number
   * of bits, not bytes.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ctx`

```
 */
typedef EVP_MD_CTX *Curl_sha512_256_ctx;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ctx_buf`

```
  /* the void pointer here is required to mute Intel compiler warning */
  void *const ctx_buf = ctx->buffer;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `curl_sha512_256`

```

#include "curl_sha512_256.h"
#include "warnless.h"
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `curl_uint64_t`

```
#define MHDX_GET_64BIT_BE(ptr)                                  \
  ( ((curl_uint64_t)(((const unsigned char*)(ptr))[0]) << 56) | \
    ((curl_uint64_...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `current`

```
    /* During the last 64 steps, before making any calculation on each step,
       current W element is generated from other W elements of the cyclic...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `cyclic`

```

  /* Data buffer, used as a cyclic buffer.
     See FIPS PUB 180-4 section 5.2.2, 6.7, 6.4. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## D

### `DEBUGASSERT`

```
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_CTX_size(*ctx) == SHA512_256_DIGEST_SIZE);
    /* Check w...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Darwin`

```
 * * Schannel SSPI
 * * SecureTransport (Darwin)
 * * mbedTLS
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Data`

```

  /* Data buffer, used as a cyclic buffer.
     See FIPS PUB 180-4 section 5.2.2, 6.7, 6.4. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Defined`

```

/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `During`

```

    /* During first 16 steps, before making any calculation on each step, the
       W element is read from the input data buffer as a big-endian val...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `data`

```
 * @param context the calculation context
 * @param data bytes to add to hash
 * @return CURLE_OK if succeed,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH) && !defined(CURL_DISABLE_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH) && !defined(CURL_DISABLE_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `development`

```
 * - NetBSD before 9.4
 * - NetBSD 9 all development versions (9.99.x)
 * - NetBSD 10 development versions (10.99.x) before 10.99.11
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `digest`

```
/**
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `directly`

```
  while(SHA512_256_BLOCK_SIZE <= length) {
    /* Process any full blocks of new data directly,
       without copying to the buffer. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `does`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `done`

```
 * size as each argument is used twice, so if any calculation is used
 * as an argument, the calculation could be done twice. */
static MHDX_INLINE cu...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `duplicate`

```

/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `during`

```
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## E

### `EVP_DigestFinal_ex`

```
  unsigned char tmp_digest[SHA512_256_DIGEST_SIZE * 2];
  ret = EVP_DigestFinal_ex(*ctx,
                           tmp_digest, NULL) ? CURLE_OK : CUR...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_DigestInit_ex`

```

  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_DigestUpdate`

```

  if(!EVP_DigestUpdate(*ctx, data, length))
    return CURLE_SSL_CIPHER;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_MD_CTX`

```
 */
typedef EVP_MD_CTX *Curl_sha512_256_ctx;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_MD_CTX_block_size`

```
    /* Check whether the block size is correct */
    DEBUGASSERT(EVP_MD_CTX_block_size(*ctx) == SHA512_256_BLOCK_SIZE);

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_MD_CTX_create`

```

  *ctx = EVP_MD_CTX_create();
  if(!*ctx)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_MD_CTX_destroy`

```
  /* Cleanup */
  EVP_MD_CTX_destroy(*ctx);
  return CURLE_FAILED_INIT;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_MD_CTX_size`

```
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_CTX_size(*ctx) == SHA512_256_DIGEST_SIZE);
    /* Check w...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `EVP_sha512_256`

```

  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Erase`

```

  /* Erase potentially sensitive data. */
  memset(ctx, 0, sizeof(struct mhdx_sha512_256ctx));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Evgeny`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `each`

```
/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
 * as ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `element`

```
    /* During first 16 steps, before making any calculation on each step, the
       W element is read from the input data buffer as a big-endian valu...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `elements`

```
       W element is read from the input data buffer as a big-endian value and
       stored in the array of W elements. */
    for(t = 0; t < 16; ++t)...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `elif`

```

#elif defined(USE_GNUTLS_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `else`

```
  explicit_memset(tmp_digest, 0, sizeof(tmp_digest));
#else  /* ! NEED_NETBSD_SHA512_256_WORKAROUND */
  ret = EVP_DigestFinal_ex(*ctx, digest, NULL) ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `endian`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `endif`

```
#          include <string.h>
#        endif
#      endif
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `equals`

```
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the first (vH += SIG1(vE) + Ch(vE,vF,vG) + kt + wt) equ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `error`

```
 * @return CURLE_OK if succeed,
 *         error code otherwise
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `even`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `every`

```
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may change other data as well every time when
   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `evp`

```
#    if !defined(OPENSSL_NO_SHA) && !defined(OPENSSL_NO_SHA512)
#      include <openssl/evp.h>
#      define USE_OPENSSL_SHA512_256          1
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `exactly`

```
       FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may c...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `explicit_memset`

```
    memcpy(digest, tmp_digest, SHA512_256_DIGEST_SIZE);
  explicit_memset(tmp_digest, 0, sizeof(tmp_digest));
#else  /* ! NEED_NETBSD_SHA512_256_WORKA...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## F

### `FIPS`

```

  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Finalise`

```
/**
 * Finalise SHA-512/256 calculation, return digest.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Four`

```

  /* Four 'Sigma' macro functions.
     See FIPS PUB 180-4 formulae 4.10, 4.11, 4.12, 4.13. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Function`

```
  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
   * section 5.3.6 *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `fail`

```
{
  /* Hypothetically the function may fail, but assume it does not */
  (void) Curl_sha512_256_update(context, data, length);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `fast`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `final`

```
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `finally`

```
  /* Input data must be padded with a single bit "1", then with zeros and
     the finally the length of data in bits must be added as the final bytes...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `first`

```
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the first (vH += SIG1(vE) + Ch(vE,vF,vG) + kt + wt) equ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `fixed`

```
 * - NetBSD 10 development versions (10.99.x) before 10.99.11
 * The bug was fixed in NetBSD 9.4 release, NetBSD 10.0 release,
 * NetBSD 10.99.11 deve...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `for`

```
 * The problematic versions:
 * - NetBSD before 9.4
 * - NetBSD 9 all development versions (9.99.x)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `form`

```
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance slightly. */
#        include <sys...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `formed`

```
  /* Buffer always have space at least for one byte (as full buffers are
     processed when formed). */
  ((unsigned char *) ctx_buf)[bytes_have++] =...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `formulae`

```
  /* 'Ch' and 'Maj' macro functions are defined with widely-used optimization.
     See FIPS PUB 180-4 formulae 4.8, 4.9. */
#define Sha512_Ch(x,y,z) ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `from`

```

    /* Get value of W(t) from input data buffer for 0 <= t <= 15,
       See FIPS PUB 180-4 section 6.2.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `full`

```
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
 * @param H     hash values
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `function`

```

/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `functions`

```

/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## G

### `GNU`

```

#if !defined(HAS_SHA512_256_IMPLEMENTATION) && defined(USE_GNUTLS)
#  include <nettle/sha.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Generation`

```
  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
   * section 5.3.6 *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Get`

```
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
 * @param H     hash values
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Gets`

```
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
 * @param H     hash values
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `GnuTLS`

```
 * * OpenSSL
 * * GnuTLS
 * * wolfSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Grin`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `generated`

```
  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
   * section 5.3.6 *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `generation`

```

    /* 'W' generation and assignment for 16 <= t <= 79.
       See FIPS PUB 180-4 section 6.4.2.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `given`

```
/**
 * Compute SHA-512/256 hash for the given data in one function call
 * @param[out] output the pointer to put the hash
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `gnats`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## H

### `HAS_SHA512_256_IMPLEMENTATION`

```
#      define USE_OPENSSL_SHA512_256          1
#      define HAS_SHA512_256_IMPLEMENTATION   1
#      ifdef __NetBSD__
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `HMAC_params`

```

const struct HMAC_params Curl_HMAC_SHA512_256[] = {
  {
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Hash`

```
/**
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Hypothetically`

```
{
  /* Hypothetically the function may fail, but assume it does not */
  (void) Curl_sha512_256_update(context, data, length);
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `has`

```
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `hash`

```
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `hashed`

```
     The padding and other data added here during the postprocessing must
     not change the amount of hashed data. */
  num_bits = ctx->count << 3;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `header`

```
  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_C...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `headers`

```
/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `here`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  /* the void pointer here is required to mute Intel compiler warning *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `high`

```
  /**
   * The number of bits, high part. Unlike lower part, this counts the number
   * of bits, not bytes.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Initial`

```
/**
 * Initialise structure for SHA-512/256 calculation.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Initialise`

```
/**
 * Initialise structure for SHA-512/256 calculation.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Initialize`

```
  {
    /* Initialize context procedure. */
    Curl_sha512_256_init,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Input`

```
       See FIPS PUB 180-4 section 6.2.
       Input data must be read in big-endian bytes order,
       see FIPS PUB 180-4 section 3.1.2. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Intel`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  /* the void pointer here is required to mute Intel compiler warning *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Intermediate`

```
  /**
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ifdef`

```
#      define HAS_SHA512_256_IMPLEMENTATION   1
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `implementation`

```

#else /* No system or TLS backend SHA-512/256 implementation available */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `improved`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `incomplete`

```
  if(0 != length) {
    /* Copy incomplete block of new data (if any)
       to the buffer. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `individual`

```

  /* Data is always processed in form of bytes (not by individual bits),
     therefore position of the first padding bit in byte is always
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `inline`

```
#  if defined(__has_attribute) && defined(__STDC_VERSION__)
#    if __has_attribute(always_inline) && __STDC_VERSION__ >= 199901
#      define MHDX_IN...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `input`

```
  /**
   * SHA-512/256 input data buffer. The buffer is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for b...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `input_size`

```
 * @param[in] input the pointer to the data to process
 * @param input_size the size of the data pointed by @a input
 * @return always #CURLE_OK
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `insertion`

```
/**
 * Size of "length" insertion in bits.
 * See FIPS PUB 180-4 section 5.1.2.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `instruction`

```
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
   * en...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `int`

```
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `intermediate`

```
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `internally`

```
/**
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## J

### `just`

```
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance slightly. */
#        include <sys...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Karlson2k`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `k2k`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `kept`

```
/**
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `key`

```
#if !defined(MHDX_INLINE)
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `keyword`

```
#if !defined(MHDX_INLINE)
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## L

### `LIBRESSL_VERSION_NUMBER`

```
#  include <openssl/opensslv.h>
#  if (!defined(LIBRESSL_VERSION_NUMBER) && \
        defined(OPENSSL_VERSION_NUMBER) && \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Local`

```

#endif /* Local SHA-512/256 code */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `larger`

```
#ifdef NEED_NETBSD_SHA512_256_WORKAROUND
  /* Use a larger buffer to work around a bug in NetBSD:
     https://gnats.netbsd.org/cgi-bin/query-pr-singl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `last`

```
       See FIPS PUB 180-4 section 6.4.2.
       As only the last 16 'W' are used in calculations, it is possible to
       use 16 elements array of W ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `least`

```
     predefined (0x80). */
  /* Buffer always have space at least for one byte (as full buffers are
     processed when formed). */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `leftmost`

```

  /* Put in BE mode the leftmost part of the hash as the final digest.
     See FIPS PUB 180-4 section 6.7. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `length`

```
                       const unsigned char *data,
                       size_t length)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `libcurl`

```
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.          ** *
 * ** The author ported the code to libcurl. The ported code is provided...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `libmicrohttpd`

```
/* ** This implementation of SHA-512/256 hash calculation was originally ** *
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.         ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `license`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `little`

```
   * compilers may automatically use fast load/store instruction for big
   * endian data on little endian machine.
   */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `load`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `local`

```

/* Use local implementation */
#define HAS_SHA512_256_IMPLEMENTATION   1
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `location`

```
     See FIPS PUB 180-4 section 5.1.2. */
  /* Note: the target location is predefined and buffer is always aligned */
  MHDX_PUT_64BIT_BE(((unsigned ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `lower`

```
  /**
   * The number of bytes, lower part
   */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## M

### `MHDX_GET_64BIT_BE`

```

#define MHDX_GET_64BIT_BE(ptr)                                  \
  ( ((curl_uint64_t)(((const unsigned char*)(ptr))[0]) << 56) | \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDX_INLINE`

```
#    if __has_attribute(always_inline) && __STDC_VERSION__ >= 199901
#      define MHDX_INLINE inline __attribute__((always_inline))
#    endif
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDX_PUT_64BIT_BE`

```

#define MHDX_PUT_64BIT_BE(ptr,val) do {                                 \
    ((unsigned char*)(ptr))[7]=(unsigned char)((curl_uint64_t)(val));   \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDx_rotr64`

```
static MHDX_INLINE curl_uint64_t
MHDx_rotr64(curl_uint64_t value, unsigned int bits)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDx_sha512_256_finish`

```
static CURLcode
MHDx_sha512_256_finish(unsigned char *digest,
                       void *context)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDx_sha512_256_init`

```
static CURLcode
MHDx_sha512_256_init(void *context)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDx_sha512_256_transform`

```
static void
MHDx_sha512_256_transform(curl_uint64_t H[SHA512_256_HASH_SIZE_WORDS],
                          const void *data)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `MHDx_sha512_256_update`

```
static CURLcode
MHDx_sha512_256_update(void *context,
                       const unsigned char *data,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Maj`

```

  /* 'Ch' and 'Maj' macro functions are defined with widely-used optimization.
     See FIPS PUB 180-4 formulae 4.8, 4.9. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Map`

```

/* Map to the local implementation */
#define Curl_sha512_256_init    MHDx_sha512_256_init
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Maximum`

```
    sizeof(Curl_sha512_256_ctx),
    /* Maximum key length (bytes). */
    SHA512_256_BLOCK_SIZE,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Memorise`

```

  /* Memorise the number of processed bits.
     The padding and other data added here during the postprocessing must
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `machine`

```
   * compilers may automatically use fast load/store instruction for big
   * endian data on little endian machine.
   */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `macro`

```

/* OpenSSL does not provide macros for SHA-512/256 sizes */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `macros`

```

/* OpenSSL does not provide macros for SHA-512/256 sizes */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `making`

```

    /* During first 16 steps, before making any calculation on each step, the
       W element is read from the input data buffer as a big-endian val...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `manipulation`

```

/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `memcpy`

```
  if(ret == CURLE_OK)
    memcpy(digest, tmp_digest, SHA512_256_DIGEST_SIZE);
  explicit_memset(tmp_digest, 0, sizeof(tmp_digest));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `memset`

```
    memcpy(digest, tmp_digest, SHA512_256_DIGEST_SIZE);
  explicit_memset(tmp_digest, 0, sizeof(tmp_digest));
#else  /* ! NEED_NETBSD_SHA512_256_WORKA...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `message`

```
  if(SHA512_256_BLOCK_SIZE - bytes_have < SHA512_256_SIZE_OF_LEN_ADD) {
    /* No space in the current block to put the total length of message.
     ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `mhdx_sha512_256ctx`

```
 */
struct mhdx_sha512_256ctx
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `minimal`

```
 * ** under curl license.                                                ** *
 * ** This is a minimal version with minimal optimizations. Performance ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `mode`

```
    return value;
  /* Defined in a form which modern compiler could optimize. */
  return (value >> bits) | (value << (64 - bits));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `modern`

```
    return value;
  /* Defined in a form which modern compiler could optimize. */
  return (value >> bits) | (value << (64 - bits));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `moved`

```
/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `must`

```
 * @param context the calculation context
 * @param[out] digest set to the hash, must be #SHA512_256_DIGEST_SIZE bytes
 * @return CURLE_OK if succeed,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `mute`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  /* the void pointer here is required to mute Intel compiler warning *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## N

### `NEED_NETBSD_SHA512_256_WORKAROUND`

```
             __NetBSD_Version__ <  1099001100)
#          define NEED_NETBSD_SHA512_256_WORKAROUND 1
#          include <string.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `NULL`

```

  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `NetBSD`

```
#      define HAS_SHA512_256_IMPLEMENTATION   1
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Note`

```
       see FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the fir...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Number`

```
/**
 * Number of bits in a single SHA-512/256 word.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `narod`

```
 *
 * Copyright (C) Evgeny Grin (Karlson2k), <k2k@narod.ru>.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `netbsd`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `nettle`

```
#if !defined(HAS_SHA512_256_IMPLEMENTATION) && defined(USE_GNUTLS)
#  include <nettle/sha.h>
#  if defined(SHA512_256_DIGEST_SIZE)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `new`

```
    if(length >= bytes_left) {
      /* Combine new data with data in the buffer and process the full
         block. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `not`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `nothing`

```
  if(0 == length)
    return CURLE_OK; /* Shortcut, do nothing */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `num_bits`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  curl_uint64_t num_bits;   /**< Number of processed bits */
  unsigned...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `number`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `numbers`

```
  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_C...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## O

### `OPENSSL_NO_SHA`

```
#    include <openssl/opensslconf.h>
#    if !defined(OPENSSL_NO_SHA) && !defined(OPENSSL_NO_SHA512)
#      include <openssl/evp.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `OPENSSL_NO_SHA512`

```
#    include <openssl/opensslconf.h>
#    if !defined(OPENSSL_NO_SHA) && !defined(OPENSSL_NO_SHA512)
#      include <openssl/evp.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `OPENSSL_VERSION_NUMBER`

```
#  if (!defined(LIBRESSL_VERSION_NUMBER) && \
        defined(OPENSSL_VERSION_NUMBER) && \
        (OPENSSL_VERSION_NUMBER >= 0x10101000L)) || \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `One`

```

    /* One step of SHA-512/256 computation,
       see FIPS PUB 180-4 section 6.4.2 step 3.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `OpenSSL`

```
/* The recommended order of the TLS backends:
 * * OpenSSL
 * * GnuTLS
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `obvious`

```
 * ** can be significantly improved. Big-endian store and load macros    ** *
 * ** are obvious targets for optimization.                             ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `one`

```
 * size as each argument is used twice, so if any calculation is used
 * as an argument, the calculation could be done twice. */
static MHDX_INLINE cu...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `only`

```
       See FIPS PUB 180-4 section 6.4.2.
       As only the last 16 'W' are used in calculations, it is possible to
       use 16 elements array of W ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `openssl`

```
#if defined(USE_OPENSSL)
#  include <openssl/opensslv.h>
#  if (!defined(LIBRESSL_VERSION_NUMBER) && \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `opensslconf`

```
        (LIBRESSL_VERSION_NUMBER >= 0x3080000fL))
#    include <openssl/opensslconf.h>
#    if !defined(OPENSSL_NO_SHA) && !defined(OPENSSL_NO_SHA512)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `opensslv`

```
#if defined(USE_OPENSSL)
#  include <openssl/opensslv.h>
#  if (!defined(LIBRESSL_VERSION_NUMBER) && \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `optimization`

```
 * ** under curl license.                                                ** *
 * ** This is a minimal version with minimal optimizations. Performance ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `optimizations`

```
 * ** under curl license.                                                ** *
 * ** This is a minimal version with minimal optimizations. Performance ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `optimize`

```
    return value;
  /* Defined in a form which modern compiler could optimize. */
  return (value >> bits) | (value << (64 - bits));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `order`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `org`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `originally`

```

/* ** This implementation of SHA-512/256 hash calculation was originally ** *
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.        ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `other`

```
 * @return CURLE_OK if succeed,
 *         error code otherwise
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `otherwise`

```
 * @return CURLE_OK if succeed,
 *         error code otherwise
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `out`

```
 * @param context the calculation context
 * @param[out] digest set to the hash, must be #SHA512_256_DIGEST_SIZE bytes
 * @return CURLE_OK if succeed,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `output`

```
 * Compute SHA-512/256 hash for the given data in one function call
 * @param[out] output the pointer to put the hash
 * @param[in] input the pointer ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## P

### `PUB`

```

  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Pad`

```
    /* No space in the current block to put the total length of message.
       Pad the current block with zeros and process it. */
    if(bytes_have ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Performance`

```
 * ** under curl license.                                                ** *
 * ** This is a minimal version with minimal optimizations. Performance ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Process`

```
/**
 * Process portion of bytes.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Put`

```
         SHA512_256_BLOCK_SIZE - SHA512_256_SIZE_OF_LEN_ADD - bytes_have);
  /* Put high part of number of bits in processed message and then lower
  ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `padded`

```

  /* Input data must be padded with a single bit "1", then with zeros and
     the finally the length of data in bits must be added as the final byte...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `padding`

```
  /* Memorise the number of processed bits.
     The padding and other data added here during the postprocessing must
     not change the amount of ha...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `param`

```
 * the workaround just reduces performance slightly. */
#        include <sys/param.h>
#        if  __NetBSD_Version__ <   904000000 ||  \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `performance`

```
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance slightly. */
#        include <sys...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `place`

```
       see FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the fir...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `pointed`

```
 * @param[in] input the pointer to the data to process
 * @param input_size the size of the data pointed by @a input
 * @return always #CURLE_OK
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `pointer`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  /* the void pointer here is required to mute Intel compiler warning *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ported`

```
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.          ** *
 * ** The author ported the code to libcurl. The ported code is provided...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `portion`

```
/**
 * Process portion of bytes.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `position`

```
  /* Data is always processed in form of bytes (not by individual bits),
     therefore position of the first padding bit in byte is always
     prede...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `possible`

```
       See FIPS PUB 180-4 section 6.4.2.
       As only the last 16 'W' are used in calculations, it is possible to
       use 16 elements array of W ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `postprocessing`

```
  /* Memorise the number of processed bits.
     The padding and other data added here during the postprocessing must
     not change the amount of ha...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `potentially`

```

  /* Erase potentially sensitive data. */
  memset(ctx, 0, sizeof(struct mhdx_sha512_256ctx));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `predefined`

```
     therefore position of the first padding bit in byte is always
     predefined (0x80). */
  /* Buffer always have space at least for one byte (as ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `present`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `problematic`

```
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
 * - NetBSD before 9.4
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `procedure`

```
  {
    /* Initialize context procedure. */
    Curl_sha512_256_init,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `process`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `processed`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  curl_uint64_t num_bits;   /**< Number of processed bits */
  unsigned...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `processing`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `properly`

```
  /**
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `provide`

```

/* OpenSSL does not provide macros for SHA-512/256 sizes */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `provided`

```
 * ** written by Evgeny Grin (Karlson2k) for GNU libmicrohttpd.          ** *
 * ** The author ported the code to libcurl. The ported code is provided...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ptr`

```

#define MHDX_GET_64BIT_BE(ptr)                                  \
  ( ((curl_uint64_t)(((const unsigned char*)(ptr))[0]) << 56) | \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `put`

```
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## Q

### `query`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## R

### `Result`

```
    SHA512_256_BLOCK_SIZE,
    /* Result length (bytes). */
    SHA512_256_DIGEST_SIZE
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `read`

```
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
#  define MHDX_INLINE inline
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `reassigns`

```
    /* One step of SHA-512/256 computation with working variables rotation,
       see FIPS PUB 180-4 section 6.4.2 step 3. This macro version reassig...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `recommended`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `reduces`

```
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance slightly. */
#        include <sys...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `release`

```
 * - NetBSD 10 development versions (10.99.x) before 10.99.11
 * The bug was fixed in NetBSD 9.4 release, NetBSD 10.0 release,
 * NetBSD 10.99.11 deve...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `required`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `rest`

```

  /* Pad the rest of the buffer with zeros. */
  memset(((unsigned char *) ctx_buf) + bytes_have, 0,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `result`

```
/**
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `resulting`

```
/**
 * Size of the SHA-512/256 resulting digest in bytes.
 * This is the final digest size, not intermediate hash.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `ret`

```
 * @param context the calculation context
 * @return CURLE_OK if succeed,
 *         error code otherwise
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `return`

```
 * @param context the calculation context
 * @return CURLE_OK if succeed,
 *         error code otherwise
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `returns`

```

/* Wrapper function, takes 'unsigned int' as length type, returns void */
static void
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `reuse`

```
/* Bits manipulation macros and functions.
   Can be moved to other headers to reuse. */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `rotation`

```
       see FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the fir...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `rustls`

```
 * * BearSSL
 * * rustls
 * Skip the backend if it does not support the required algorithm */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## S

### `SHA`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH) && !defined(CURL_DISABLE_SHA512_256)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA2STEP64`

```
       used. */
#define SHA2STEP64(vA,vB,vC,vD,vE,vF,vG,vH,kt,wt) do {                       \
     (vD) += ((vH) += SIG1((vE)) + Sha512_Ch((vE),(vF),...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA2STEP64RV`

```
       all working variables on each step. */
#define SHA2STEP64RV(vA,vB,vC,vD,vE,vF,vG,vH,kt,wt) do {                \
      curl_uint64_t tmp_h_ = (...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_BLOCK_SIZE`

```
 */
#define SHA512_256_BLOCK_SIZE 128

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_BLOCK_SIZE_BITS`

```
 */
#define SHA512_256_BLOCK_SIZE_BITS 1024

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_BLOCK_SIZE_WORDS`

```
 */
#define SHA512_256_BLOCK_SIZE_WORDS \
  (SHA512_256_BLOCK_SIZE_BITS / SHA512_256_WORD_SIZE_BITS)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_BYTES_IN_WORD`

```
 */
#define SHA512_256_BYTES_IN_WORD (SHA512_256_WORD_SIZE_BITS / 8)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_DIGEST_LENGTH`

```
 */
#define SHA512_256_DIGEST_SIZE SHA512_256_DIGEST_LENGTH

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_DIGEST_SIZE`

```
#  include <nettle/sha.h>
#  if defined(SHA512_256_DIGEST_SIZE)
#    define USE_GNUTLS_SHA512_256           1
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_DIGEST_SIZE_WORDS`

```
 */
#define SHA512_256_DIGEST_SIZE_WORDS (SHA512_256_HASH_SIZE_WORDS  / 2)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_HASH_SIZE_WORDS`

```
 */
#define SHA512_256_HASH_SIZE_WORDS 8

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_SIZE_OF_LEN_ADD`

```
 */
#define SHA512_256_SIZE_OF_LEN_ADD_BITS 128

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_SIZE_OF_LEN_ADD_BITS`

```
 */
#define SHA512_256_SIZE_OF_LEN_ADD_BITS 128

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_256_WORD_SIZE_BITS`

```
 */
#define SHA512_256_WORD_SIZE_BITS 64

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SHA512_GET_W_FROM_DATA`

```
       see FIPS PUB 180-4 section 3.1.2. */
#define SHA512_GET_W_FROM_DATA(buf,t)                                   \
    MHDX_GET_64BIT_BE(          ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SIG0`

```
     See FIPS PUB 180-4 formulae 4.10, 4.11, 4.12, 4.13. */
#define SIG0(x)                                                         \
  ( MHDx_rotr64(...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SIG1`

```
  ( MHDx_rotr64((x), 28) ^ MHDx_rotr64((x), 34) ^ MHDx_rotr64((x), 39) )
#define SIG1(x)                                                         \
  (...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SSPI`

```
 * * wolfSSL
 * * Schannel SSPI
 * * SecureTransport (Darwin)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Schannel`

```
 * * wolfSSL
 * * Schannel SSPI
 * * SecureTransport (Darwin)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `SecureTransport`

```
 * * Schannel SSPI
 * * SecureTransport (Darwin)
 * * mbedTLS
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `See`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Sha512_Ch`

```
     See FIPS PUB 180-4 formulae 4.8, 4.9. */
#define Sha512_Ch(x,y,z)     ( (z) ^ ((x) & ((y) ^ (z))) )
#define Sha512_Maj(x,y,z)    ( ((x) & (y)) ^ ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Sha512_Maj`

```
#define Sha512_Ch(x,y,z)     ( (z) ^ ((x) & ((y) ^ (z))) )
#define Sha512_Maj(x,y,z)    ( ((x) & (y)) ^ ((z) & ((x) ^ (y))) )

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Shortcut`

```
  if(0 == length)
    return CURLE_OK; /* Shortcut, do nothing */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Sigma`

```

  /* Four 'Sigma' macro functions.
     See FIPS PUB 180-4 formulae 4.10, 4.11, 4.12, 4.13. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Size`

```
/**
 * Size of the SHA-512/256 single processing block in bytes.
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Skip`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Smart`

```
  /**
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Some`

```
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Start`

```
    MHDx_sha512_256_transform(ctx->H, ctx->buffer);
    /* Start the new block. */
    bytes_have = 0;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Success`

```

    return CURLE_OK; /* Success */
  }
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `safe`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `same`

```
  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_C...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `second`

```
       FIPS PUB 180-4 section 6.4.2 step 3.
       the second (vH += SIG0(vA) + Maj(vE,vF,vC) equals T1 + T2 in
       FIPS PUB 180-4 section 6.4.2 st...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `section`

```

  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `see`

```

  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sensitive`

```

  /* Erase potentially sensitive data. */
  memset(ctx, 0, sizeof(struct mhdx_sha512_256ctx));
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sha`

```

#include "curl_sha512_256.h"
#include "warnless.h"
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sha512_256_ctx`

```
 */
typedef EVP_MD_CTX *Curl_sha512_256_ctx;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sha512_256_digest`

```

  sha512_256_digest(ctx, (size_t)SHA512_256_DIGEST_SIZE, (uint8_t *)digest);

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sha512_256_init`

```
static CURLcode
Curl_sha512_256_init(void *context)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sha512_256_update`

```
static CURLcode
Curl_sha512_256_update(void *context,
                       const unsigned char *data,
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sig0`

```
  ( MHDx_rotr64((x), 14) ^ MHDx_rotr64((x), 18) ^ MHDx_rotr64((x), 41) )
#define sig0(x)                                                 \
  ( MHDx_ro...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sig1`

```
  ( MHDx_rotr64((x), 1) ^ MHDx_rotr64((x), 8) ^ ((x) >> 7) )
#define sig1(x)                                                 \
  ( MHDx_rotr64((x), 19...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `significantly`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `single`

```
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
 * The problematic versions:
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `size`

```

/* OpenSSL does not provide macros for SHA-512/256 sizes */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `size_t`

```
                       const unsigned char *data,
                       size_t length)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sizeof`

```
    memcpy(digest, tmp_digest, SHA512_256_DIGEST_SIZE);
  explicit_memset(tmp_digest, 0, sizeof(tmp_digest));
#else  /* ! NEED_NETBSD_SHA512_256_WORKA...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sizes`

```

/* OpenSSL does not provide macros for SHA-512/256 sizes */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `slightly`

```
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance slightly. */
#        include <sys...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `space`

```
     predefined (0x80). */
  /* Buffer always have space at least for one byte (as full buffers are
     processed when formed). */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `specific`

```

/* SHA-512/256 specific data */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `static`

```
 */
static CURLcode
Curl_sha512_256_init(void *context)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `step`

```

    /* One step of SHA-512/256 computation,
       see FIPS PUB 180-4 section 6.4.2 step 3.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `steps`

```

    /* During first 16 steps, before making any calculation on each step, the
       W element is read from the input data buffer as a big-endian val...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `store`

```
 * ** This is a minimal version with minimal optimizations. Performance  ** *
 * ** can be significantly improved. Big-endian store and load macros   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `stored`

```
       W element is read from the input data buffer as a big-endian value and
       stored in the array of W elements. */
    for(t = 0; t < 16; ++t)...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `string`

```
#          define NEED_NETBSD_SHA512_256_WORKAROUND 1
#          include <string.h>
#        endif
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `struct`

```
/**
 * Initialise structure for SHA-512/256 calculation.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `structure`

```
/**
 * Initialise structure for SHA-512/256 calculation.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `succeed`

```
 * @param context the calculation context
 * @return CURLE_OK if succeed,
 *         error code otherwise
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `support`

```
 * * rustls
 * Skip the backend if it does not support the required algorithm */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `sys`

```
 * the workaround just reduces performance slightly. */
#        include <sys/param.h>
#        if  __NetBSD_Version__ <   904000000 ||  \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `system`

```

#else /* No system or TLS backend SHA-512/256 implementation available */

```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## T

### `TLS`

```

/* The recommended order of the TLS backends:
 * * OpenSSL
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `takes`

```

/* Wrapper function, takes 'unsigned int' as length type, returns void */
static void
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `target`

```
 * ** can be significantly improved. Big-endian store and load macros    ** *
 * ** are obvious targets for optimization.                             ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `targets`

```
 * ** can be significantly improved. Big-endian store and load macros    ** *
 * ** are obvious targets for optimization.                             ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `that`

```
#if !defined(MHDX_INLINE)
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `then`

```

  /* Input data must be padded with a single bit "1", then with zeros and
     the finally the length of data in bits must be added as the final byte...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `therefore`

```
  /* Data is always processed in form of bytes (not by individual bits),
     therefore position of the first padding bit in byte is always
     prede...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `time`

```
       FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may c...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `tmp_digest`

```
     https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039 */
  unsigned char tmp_digest[SHA512_256_DIGEST_SIZE * 2];
  ret = EVP_DigestFin...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `tmp_h_`

```
#define SHA2STEP64RV(vA,vB,vC,vD,vE,vF,vG,vH,kt,wt) do {                \
      curl_uint64_t tmp_h_ = (vH);                                      \
  ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `total`

```
  if(SHA512_256_BLOCK_SIZE - bytes_have < SHA512_256_SIZE_OF_LEN_ADD) {
    /* No space in the current block to put the total length of message.
     ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `transformation`

```
/**
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `twice`

```
/* Defined as a function. The macro version may duplicate the binary code
 * size as each argument is used twice, so if any calculation is used
 * as ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `type`

```
/**
 * Context type used for SHA-512/256 calculations
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `typedef`

```
 */
typedef EVP_MD_CTX *Curl_sha512_256_ctx;

```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## U

### `USE_GNUTLS`

```

#if !defined(HAS_SHA512_256_IMPLEMENTATION) && defined(USE_GNUTLS)
#  include <nettle/sha.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `USE_GNUTLS_SHA512_256`

```
#  if defined(SHA512_256_DIGEST_SIZE)
#    define USE_GNUTLS_SHA512_256           1
#    define HAS_SHA512_256_IMPLEMENTATION   1
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `USE_OPENSSL`

```

#if defined(USE_OPENSSL)
#  include <openssl/opensslv.h>
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `USE_OPENSSL_SHA512_256`

```
#      include <openssl/evp.h>
#      define USE_OPENSSL_SHA512_256          1
#      define HAS_SHA512_256_IMPLEMENTATION   1
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Unlike`

```
  /**
   * The number of bits, high part. Unlike lower part, this counts the number
   * of bits, not bytes.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Update`

```

  if(!EVP_DigestUpdate(*ctx, data, length))
    return CURLE_SSL_CIPHER;
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Use`

```
#ifdef NEED_NETBSD_SHA512_256_WORKAROUND
  /* Use a larger buffer to work around a bug in NetBSD:
     https://gnats.netbsd.org/cgi-bin/query-pr-singl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `uint8_t`

```

  sha512_256_update(ctx, length, (const uint8_t *)data);

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `unsigned`

```
Curl_sha512_256_update(void *context,
                       const unsigned char *data,
                       size_t length)
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `updates`

```
 * Base of the SHA-512/256 transformation.
 * Gets a full 128 bytes block of data and updates hash values;
 * @param H     hash values
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `used`

```
/**
 * Context type used for SHA-512/256 calculations
 */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## V

### `Value`

```
  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
   * section 5.3.6 *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Values`

```
  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
   * section 5.3.6 *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `val`

```

#define MHDX_PUT_64BIT_BE(ptr,val) do {                                 \
    ((unsigned char*)(ptr))[7]=(unsigned char)((curl_uint64_t)(val));   \
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `value`

```
static MHDX_INLINE curl_uint64_t
MHDx_rotr64(curl_uint64_t value, unsigned int bits)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `values`

```

  /* Initial hash values, see FIPS PUB 180-4 section 5.3.6.2 */
  /* Values generated by "IV Generation Function" as described in
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `variable`

```
  /**
   * Intermediate hash value. The variable is properly aligned. Smart
   * compilers may automatically use fast load/store instruction for big
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `variables`

```
{
  /* Working variables,
     see FIPS PUB 180-4 section 6.7, 6.4. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `version`

```
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `versions`

```
#      ifdef __NetBSD__
/* Some NetBSD versions has a bug in SHA-512/256.
 * See https://gnats.netbsd.org/cgi-bin/query-pr-single.pl?number=58039
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `void`

```
static CURLcode
Curl_sha512_256_init(void *context)
{
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Wgen`

```
       Note: ((t-16) & 15) have same value as (t & 15) */
#define Wgen(w,t)                                                       \
    (curl_uint64_t...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Working`

```
{
  /* Working variables,
     see FIPS PUB 180-4 section 6.7, 6.4. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `Wrapper`

```

/* Wrapper function, takes 'unsigned int' as length type, returns void */
static void
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `warning`

```
  struct mhdx_sha512_256ctx *const ctx = (struct mhdx_sha512_256ctx *)context;
  /* the void pointer here is required to mute Intel compiler warning *...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `warnless`

```
#include "curl_sha512_256.h"
#include "warnless.h"

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `was`

```
 * - NetBSD 10 development versions (10.99.x) before 10.99.11
 * The bug was fixed in NetBSD 9.4 release, NetBSD 10.0 release,
 * NetBSD 10.99.11 deve...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `well`

```
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may change other data as well every time when
   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `when`

```
       * Note: 'wt' must be used exactly one time in this macro as macro for
       'wt' calculation may change other data as well every time when
   ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `whether`

```
  if(EVP_DigestInit_ex(*ctx, EVP_sha512_256(), NULL)) {
    /* Check whether the header and this file use the same numbers */
    DEBUGASSERT(EVP_MD_C...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `while`

```
    ((unsigned char*)(ptr))[0]=(unsigned char)(((curl_uint64_t)(val)) >> 56); \
  } while(0)

```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `widely`

```

  /* 'Ch' and 'Maj' macro functions are defined with widely-used optimization.
     See FIPS PUB 180-4 formulae 4.8, 4.9. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `with`

```
 * ** under curl license.                                                ** *
 * ** This is a minimal version with minimal optimizations. Performance ...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `without`

```
       see FIPS PUB 180-4 section 6.4.2 step 3.
       * Note: this macro updates working variables in-place, without rotation.
       * Note: the fir...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `word`

```
#if !defined(MHDX_INLINE)
   /* Assume that 'inline' keyword works or the
    * macro was already defined correctly. */
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `words`

```
/**
 * Hash is kept internally as 8 64-bit words.
 * This is the intermediate hash size, used during computing the final digest.
```

[↑ Back to docs](curl_sha512_256_c_docs.md)

### `work`

```
 * NetBSD 10.99.11 development.
 * It is safe to apply the workaround even if the bug is not present, as
 * the workaround just reduces performance sl...
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_sha512_256_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
