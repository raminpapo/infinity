# Keywords Index: md5.c

**Source:** `third_party/curl/lib/md5.c`
**Total Keywords:** 419

---


## A

### `ABSOLUTELY`

```
 *
 * There is ABSOLUTELY NO WARRANTY, express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `AND`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md5_c_docs.md)

### `AN_APPLE_OS`

```
              (__IPHONE_OS_VERSION_MIN_REQUIRED < 130000))
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
```

[↑ Back to docs](md5_c_docs.md)

### `Alexander`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Algorithm`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Any`

```

/* Any 32-bit or wider unsigned integer data type will do */
typedef unsigned int MD5_u32plus;
```

[↑ Back to docs](md5_c_docs.md)

### `Apple`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `Author`

```
 *
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
```

[↑ Back to docs](md5_c_docs.md)

### `accesses`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md5_c_docs.md)

### `aligned`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `alignment`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `all`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `any`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md5_c_docs.md)

### `architectures`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `attempt`

```
 * claimed, and the software is hereby placed in the public domain.
 * In case this attempt to disclaim copyright and place the software in the
 * pub...
```

[↑ Back to docs](md5_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `avoid`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)


## B

### `BSD`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md5_c_docs.md)

### `basic`

```
/*
 * The basic MD5 functions.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md5_c_docs.md)

### `been`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)

### `better`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)

### `binary`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md5_c_docs.md)

### `bit`

```

   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
```

[↑ Back to docs](md5_c_docs.md)

### `block`

```
  unsigned char buffer[64];
  MD5_u32plus block[16];
};
```

[↑ Back to docs](md5_c_docs.md)

### `blocks`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md5_c_docs.md)

### `break`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md5_c_docs.md)

### `buffer`

```
  MD5_u32plus a, b, c, d;
  unsigned char buffer[64];
  MD5_u32plus block[16];
```

[↑ Back to docs](md5_c_docs.md)

### `building`

```
   These functions are available on Tiger and later, as well as iOS 2.0
   and later. If you are building for an older cat, well, sorry.

```

[↑ Back to docs](md5_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `byte`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `bytes`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)


## C

### `CALG_MD5`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD5, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](md5_c_docs.md)

### `CC_MD5_CTX`

```
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define my_md5_ctx CC_MD5_CTX

```

[↑ Back to docs](md5_c_docs.md)

### `CC_MD5_Final`

```
{
  CC_MD5_Final(digest, ctx);
}
```

[↑ Back to docs](md5_c_docs.md)

### `CC_MD5_Init`

```
{
  if(!CC_MD5_Init(ctx))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](md5_c_docs.md)

### `CC_MD5_Update`

```
{
  CC_MD5_Update(ctx, input, inputLen);
}
```

[↑ Back to docs](md5_c_docs.md)

### `COMMON_DIGEST_FOR_OPENSSL`

```
   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define ...
```

[↑ Back to docs](md5_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `CRYPTO`

```
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](md5_c_docs.md)

### `CRYPT_SILENT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return CURLE...
```

[↑ Back to docs](md5_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return CURLE...
```

[↑ Back to docs](md5_c_docs.md)

### `CURLE_FAILED_INIT`

```
    ctx->hCryptProv = 0;
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](md5_c_docs.md)

### `CURLE_OK`

```
  md5_init(ctx);
  return CURLE_OK;
}
```

[↑ Back to docs](md5_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!MD5_Init(ctx))
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](md5_c_docs.md)

### `CURLX_FUNCTION_CAST`

```
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_md5_init),
    /* Hash update function. */
```

[↑ Back to docs](md5_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](md5_c_docs.md)

### `CURLcode`

```

static CURLcode my_md5_init(my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `Colin`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md5_c_docs.md)

### `CommonCrypto`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md5_c_docs.md)

### `CommonDigest`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md5_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Create`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD5, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](md5_c_docs.md)

### `CryptAcquireContext`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md5_c_docs.md)

### `CryptCreateHash`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD5, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](md5_c_docs.md)

### `CryptDestroyHash`

```
  if(ctx->hHash)
    CryptDestroyHash(ctx->hHash);
  if(ctx->hCryptProv)
```

[↑ Back to docs](md5_c_docs.md)

### `CryptGetHashParam`

```
  unsigned long length = 0;
  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == 16)
```

[↑ Back to docs](md5_c_docs.md)

### `CryptHashData`

```
{
  CryptHashData(ctx->hHash, (unsigned char *)input, inputLen, 0);
}
```

[↑ Back to docs](md5_c_docs.md)

### `CryptReleaseContext`

```
  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD5, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
    ctx->hCryptProv = 0;
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_DIGEST_MD5`

```

const struct MD5_params Curl_DIGEST_MD5[] = {
  {
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_HMAC_MD5`

```

const struct HMAC_params Curl_HMAC_MD5[] = {
  {
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_final`

```
    /* Digest computation end function */
    CURLX_FUNCTION_CAST(Curl_MD5_final_func, my_md5_final),
    /* Size of digest context struct */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_final_func`

```
    /* Digest computation end function */
    CURLX_FUNCTION_CAST(Curl_MD5_final_func, my_md5_final),
    /* Size of digest context struct */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_init`

```
    /* Digest initialization function */
    CURLX_FUNCTION_CAST(Curl_MD5_init_func, my_md5_init),
    /* Digest update function */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_init_func`

```
    /* Digest initialization function */
    CURLX_FUNCTION_CAST(Curl_MD5_init_func, my_md5_init),
    /* Digest update function */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_update`

```
    /* Digest update function */
    CURLX_FUNCTION_CAST(Curl_MD5_update_func, my_md5_update),
    /* Digest computation end function */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_MD5_update_func`

```
    /* Digest update function */
    CURLX_FUNCTION_CAST(Curl_MD5_update_func, my_md5_update),
    /* Digest computation end function */
```

[↑ Back to docs](md5_c_docs.md)

### `Curl_md5it`

```
 */
CURLcode Curl_md5it(unsigned char *outbuffer, const unsigned char *input,
                    const size_t len)
```

[↑ Back to docs](md5_c_docs.md)

### `case`

```
 * claimed, and the software is hereby placed in the public domain.
 * In case this attempt to disclaim copyright and place the software in the
 * pub...
```

[↑ Back to docs](md5_c_docs.md)

### `cat`

```
   These functions are available on Tiger and later, as well as iOS 2.0
   and later. If you are building for an older cat, well, sorry.

```

[↑ Back to docs](md5_c_docs.md)

### `cats`

```
   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define ...
```

[↑ Back to docs](md5_c_docs.md)

### `char`

```
static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
                          unsigned int inputLen)
```

[↑ Back to docs](md5_c_docs.md)

### `check`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md5_c_docs.md)

### `claimed`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
 * In c...
```

[↑ Back to docs](md5_c_docs.md)

### `code`

```

static CURLcode my_md5_init(my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `com`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `comment`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)

### `compared`

```
 *
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
```

[↑ Back to docs](md5_c_docs.md)

### `compares`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)

### `compatible`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `compile`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `computation`

```
    CURLX_FUNCTION_CAST(HMAC_hupdate_func, my_md5_update),
    /* Hash computation end function. */
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_md5_f...
```

[↑ Back to docs](md5_c_docs.md)

### `configuration`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md5_c_docs.md)

### `const`

```
static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
                          unsigned int inputLen)
```

[↑ Back to docs](md5_c_docs.md)

### `context`

```

typedef mbedtls_md5_context my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md5_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `counters`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `crypto`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](md5_c_docs.md)

### `ctx`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `ctxt`

```
{
  struct MD5_context *ctxt;

```

[↑ Back to docs](md5_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `curl_hmac`

```
#include "curl_md5.h"
#include "curl_hmac.h"
#include "warnless.h"
```

[↑ Back to docs](md5_c_docs.md)

### `curl_md5`

```

#include "curl_md5.h"
#include "curl_hmac.h"
```

[↑ Back to docs](md5_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](md5_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](md5_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](md5_c_docs.md)

### `curlx_ultouc`

```
  ctx->lo <<= 3;
  ctx->buffer[56] = curlx_ultouc((ctx->lo)&0xff);
  ctx->buffer[57] = curlx_ultouc((ctx->lo >> 8)&0xff);
```

[↑ Back to docs](md5_c_docs.md)

### `curlx_uztoui`

```
  if(!result) {
    my_md5_update(&ctx, input, curlx_uztoui(len));
    my_md5_final(outbuffer, &ctx);
```

[↑ Back to docs](md5_c_docs.md)

### `cut`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md5_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Data`

```
{
  CryptHashData(ctx->hHash, (unsigned char *)input, inputLen, 0);
}
```

[↑ Back to docs](md5_c_docs.md)

### `Declaring`

```

   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
```

[↑ Back to docs](md5_c_docs.md)

### `Designer`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Digest`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md5_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `data`

```
static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *data,
                          unsigned int length)
```

[↑ Back to docs](md5_c_docs.md)

### `deemed`

```
 * In case this attempt to disclaim copyright and place the software in the
 * public domain is deemed null and void, then the software is
 * Copyrigh...
```

[↑ Back to docs](md5_c_docs.md)

### `define`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `defined`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `defining`

```
   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define ...
```

[↑ Back to docs](md5_c_docs.md)

### `definitions`

```
 *
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
```

[↑ Back to docs](md5_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `differs`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md5_c_docs.md)

### `digest`

```

static void my_md5_final(unsigned char *digest, my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `disclaim`

```
 * claimed, and the software is hereby placed in the public domain.
 * In case this attempt to disclaim copyright and place the software in the
 * pub...
```

[↑ Back to docs](md5_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md5_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `does`

```
 * memory accesses is just an optimization. Nothing will break if it
 * does not work.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `domain`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `down`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md5_c_docs.md)


## E

### `ease`

```
  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD5, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
    ctx->hCryptProv = 0;
```

[↑ Back to docs](md5_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `elif`

```
#include <nettle/md5.h>
#elif defined(USE_OPENSSL_MD5)
#include <openssl/md5.h>
```

[↑ Back to docs](md5_c_docs.md)

### `else`

```
    return CURLE_OUT_OF_MEMORY;
#else
  (void)mbedtls_md5_starts(ctx);
```

[↑ Back to docs](md5_c_docs.md)

### `end`

```
  #define HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS
#endif
#endif /* USE_MBEDTLS */
```

[↑ Back to docs](md5_c_docs.md)

### `endian`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `endianness`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `endif`

```
  #define HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS
#endif
#endif /* USE_MBEDTLS */
```

[↑ Back to docs](md5_c_docs.md)

### `exactly`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md5_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)


## F

### `For`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `fast`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md5_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md5_c_docs.md)

### `following`

```
 * Copyright (c) 2001 Alexander Peslyak and it is hereby released to the
 * general public under the following terms:
 *
```

[↑ Back to docs](md5_c_docs.md)

### `for`

```
   These functions are available on Tiger and later, as well as iOS 2.0
   and later. If you are building for an older cat, well, sorry.

```

[↑ Back to docs](md5_c_docs.md)

### `forms`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md5_c_docs.md)

### `four`

```
/*
 * The MD5 transformation for all four rounds.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `free`

```
  if(!ctxt->md5_hashctx) {
    free(ctxt);
    return NULL;
```

[↑ Back to docs](md5_c_docs.md)

### `from`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md5_c_docs.md)

### `function`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `functions`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](md5_c_docs.md)


## G

### `general`

```
 * Copyright (c) 2001 Alexander Peslyak and it is hereby released to the
 * general public under the following terms:
 *
```

[↑ Back to docs](md5_c_docs.md)

### `goals`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md5_c_docs.md)


## H

### `HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS`

```
   (MBEDTLS_VERSION_NUMBER < 0x03000000)
  #define HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS
#endif
```

[↑ Back to docs](md5_c_docs.md)

### `HCRYPTHASH`

```
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
};
```

[↑ Back to docs](md5_c_docs.md)

### `HCRYPTPROV`

```
struct md5_ctx {
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
```

[↑ Back to docs](md5_c_docs.md)

### `HMAC_hfinal_func`

```
    /* Hash computation end function. */
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_md5_final),
    /* Size of hash context structure. */
```

[↑ Back to docs](md5_c_docs.md)

### `HMAC_hinit_func`

```
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_md5_init),
    /* Hash update function. */
```

[↑ Back to docs](md5_c_docs.md)

### `HMAC_hupdate_func`

```
    /* Hash update function. */
    CURLX_FUNCTION_CAST(HMAC_hupdate_func, my_md5_update),
    /* Hash computation end function. */
```

[↑ Back to docs](md5_c_docs.md)

### `HMAC_params`

```

const struct HMAC_params Curl_HMAC_MD5[] = {
  {
```

[↑ Back to docs](md5_c_docs.md)

### `HP_HASHVAL`

```
  unsigned long length = 0;
  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == 16)
```

[↑ Back to docs](md5_c_docs.md)

### `Hash`

```
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
};
```

[↑ Back to docs](md5_c_docs.md)

### `Homepage`

```
 *
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
```

[↑ Back to docs](md5_c_docs.md)

### `has`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `hash`

```
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_md5_final),
    /* Size of hash context structure. */
    sizeof(my_md5_ctx),
```

[↑ Back to docs](md5_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `heavily`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md5_c_docs.md)

### `hereby`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
 * In c...
```

[↑ Back to docs](md5_c_docs.md)

### `host`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md5_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Inc`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `ifdef`

```

#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
```

[↑ Back to docs](md5_c_docs.md)

### `ifndef`

```
  #include <wolfssl/options.h>
  #ifndef NO_MD5
    #define USE_WOLFSSL_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `implementation`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `implementations`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](md5_c_docs.md)

### `included`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)

### `independent`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `info`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `initialization`

```
  {
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_md5_init),
```

[↑ Back to docs](md5_c_docs.md)

### `input`

```
static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
                          unsigned int inputLen)
```

[↑ Back to docs](md5_c_docs.md)

### `instruction`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](md5_c_docs.md)

### `integer`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md5_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)


## J

### `just`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `key`

```
    sizeof(my_md5_ctx),
    /* Maximum key length. */
    64,
```

[↑ Back to docs](md5_c_docs.md)

### `known`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)


## L

### `LIBS`

```

#endif /* CRYPTO LIBS */

```

[↑ Back to docs](md5_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md5_c_docs.md)

### `lack`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md5_c_docs.md)

### `later`

```
/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
   and...
```

[↑ Back to docs](md5_c_docs.md)

### `len`

```
                          const unsigned char *input,
                          unsigned int len)
{
```

[↑ Back to docs](md5_c_docs.md)

### `length`

```
                          const unsigned char *data,
                          unsigned int length)
{
```

[↑ Back to docs](md5_c_docs.md)

### `library`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](md5_c_docs.md)

### `license`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `like`

```

   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
```

[↑ Back to docs](md5_c_docs.md)

### `little`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `long`

```
{
  unsigned long length = 0;
  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
```

[↑ Back to docs](md5_c_docs.md)


## M

### `MBEDTLS_VERSION_NUMBER`

```

#if(MBEDTLS_VERSION_NUMBER >= 0x02070000) && \
   (MBEDTLS_VERSION_NUMBER < 0x03000000)
```

[↑ Back to docs](md5_c_docs.md)

### `MD5`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_CTX`

```

typedef MD5_CTX my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `MD5_F`

```
{
  (void)MD5_Final(digest, ctx);
}
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_Final`

```
{
  (void)MD5_Final(digest, ctx);
}
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_G`

```
#define MD5_F(x, y, z)                  ((z) ^ ((x) & ((y) ^ (z))))
#define MD5_G(x, y, z)                  ((y) ^ ((z) & ((x) ^ (y))))
#define MD5_H(...
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_GET`

```
        (*(MD5_u32plus *)(void *)&ptr[(n) * 4])
#define MD5_GET(n) \
        MD5_SET(n)
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_H`

```
#define MD5_G(x, y, z)                  ((y) ^ ((z) & ((x) ^ (y))))
#define MD5_H(x, y, z)                  (((x) ^ (y)) ^ (z))
#define MD5_H2(x, y, z...
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_H2`

```
#define MD5_H(x, y, z)                  (((x) ^ (y)) ^ (z))
#define MD5_H2(x, y, z)                 ((x) ^ ((y) ^ (z)))
#define MD5_I(x, y, z)        ...
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_I`

```
{
  if(!MD5_Init(ctx))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_Init`

```
{
  if(!MD5_Init(ctx))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_SET`

```
#if defined(__i386__) || defined(__x86_64__) || defined(__vax__)
#define MD5_SET(n) \
        (*(MD5_u32plus *)(void *)&ptr[(n) * 4])
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_STEP`

```
 */
#define MD5_STEP(f, a, b, c, d, x, t, s) \
        (a) += f((b), (c), (d)) + (x) + (t); \
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_Update`

```
{
  (void)MD5_Update(ctx, input, len);
}
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_context`

```

struct MD5_context *Curl_MD5_init(const struct MD5_params *md5params)
{
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_params`

```

const struct MD5_params Curl_DIGEST_MD5[] = {
  {
```

[↑ Back to docs](md5_c_docs.md)

### `MD5_u32plus`

```
/* Any 32-bit or wider unsigned integer data type will do */
typedef unsigned int MD5_u32plus;

```

[↑ Back to docs](md5_c_docs.md)

### `Maximum`

```
    sizeof(my_md5_ctx),
    /* Maximum key length. */
    64,
```

[↑ Back to docs](md5_c_docs.md)

### `Message`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
 *
```

[↑ Back to docs](md5_c_docs.md)

### `malloc`

```
  /* Create MD5 context */
  ctxt = malloc(sizeof(*ctxt));

```

[↑ Back to docs](md5_c_docs.md)

### `match`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md5_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>

```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_context`

```

typedef mbedtls_md5_context my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_finish`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  (void) mbedtls_md5_finish(ctx, digest);
#else
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_finish_ret`

```
#else
  (void) mbedtls_md5_finish_ret(ctx, digest);
#endif
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_starts`

```
#if (MBEDTLS_VERSION_NUMBER >= 0x03000000)
  if(mbedtls_md5_starts(ctx))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_starts_ret`

```
#elif defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  if(mbedtls_md5_starts_ret(ctx))
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_update`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  (void) mbedtls_md5_update(ctx, data, length);
#else
```

[↑ Back to docs](md5_c_docs.md)

### `mbedtls_md5_update_ret`

```
#else
  (void) mbedtls_md5_update_ret(ctx, data, length);
#endif
```

[↑ Back to docs](md5_c_docs.md)

### `md5`

```

#include "curl_md5.h"
#include "curl_hmac.h"
```

[↑ Back to docs](md5_c_docs.md)

### `md5_ctx`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `md5_ctxtsize`

```

  ctxt->md5_hashctx = malloc(md5params->md5_ctxtsize);

```

[↑ Back to docs](md5_c_docs.md)

### `md5_digest`

```
{
  md5_digest(ctx, 16, digest);
}
```

[↑ Back to docs](md5_c_docs.md)

### `md5_final_func`

```
{
  (*context->md5_hash->md5_final_func)(result, context->md5_hashctx);

```

[↑ Back to docs](md5_c_docs.md)

### `md5_hash`

```

  ctxt->md5_hashctx = malloc(md5params->md5_ctxtsize);

```

[↑ Back to docs](md5_c_docs.md)

### `md5_hashctx`

```

  ctxt->md5_hashctx = malloc(md5params->md5_ctxtsize);

```

[↑ Back to docs](md5_c_docs.md)

### `md5_init`

```

static CURLcode my_md5_init(my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `md5_init_func`

```

  if((*md5params->md5_init_func)(ctxt->md5_hashctx)) {
    free(ctxt->md5_hashctx);
```

[↑ Back to docs](md5_c_docs.md)

### `md5_update`

```

static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
```

[↑ Back to docs](md5_c_docs.md)

### `md5_update_func`

```
{
  (*context->md5_hash->md5_update_func)(context->md5_hashctx, data, len);

```

[↑ Back to docs](md5_c_docs.md)

### `md5params`

```

struct MD5_context *Curl_MD5_init(const struct MD5_params *md5params)
{
```

[↑ Back to docs](md5_c_docs.md)

### `meant`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md5_c_docs.md)

### `memcpy`

```
    if(size < available) {
      memcpy(&ctx->buffer[used], data, size);
      return;
```

[↑ Back to docs](md5_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](md5_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](md5_c_docs.md)

### `memset`

```
  if(available < 8) {
    memset(&ctx->buffer[used], 0, available);
    my_md5_body(ctx, ctx->buffer, 64);
```

[↑ Back to docs](md5_c_docs.md)

### `merely`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `modification`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `more`

```

   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
```

[↑ Back to docs](md5_c_docs.md)

### `my_md5_body`

```
 */
static const void *my_md5_body(my_md5_ctx *ctx,
                               const void *data, unsigned long size)
```

[↑ Back to docs](md5_c_docs.md)

### `my_md5_ctx`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `my_md5_final`

```

static void my_md5_final(unsigned char *digest, my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `my_md5_init`

```

static CURLcode my_md5_init(my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `my_md5_update`

```

static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
```

[↑ Back to docs](md5_c_docs.md)


## N

### `NOT`

```
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
 * i...
```

[↑ Back to docs](md5_c_docs.md)

### `NO_MD5`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `NTLM`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `NULL`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md5_c_docs.md)

### `Nothing`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md5_c_docs.md)

### `need`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `nettle`

```
#if defined(USE_GNUTLS)
#include <nettle/md5.h>
#elif defined(USE_OPENSSL_MD5)
```

[↑ Back to docs](md5_c_docs.md)

### `not`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md5_c_docs.md)

### `null`

```
 * In case this attempt to disclaim copyright and place the software in the
 * public domain is deemed null and void, then the software is
 * Copyrigh...
```

[↑ Back to docs](md5_c_docs.md)


## O

### `OPENSSL_NO_DEPRECATED_3_0`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `OPENSSL_NO_MD5`

```
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `OpenSSL`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `older`

```
   These functions are available on Tiger and later, as well as iOS 2.0
   and later. If you are building for an older cat, well, sorry.

```

[↑ Back to docs](md5_c_docs.md)

### `one`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md5_c_docs.md)

### `openssl`

```
#ifdef USE_OPENSSL
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](md5_c_docs.md)

### `opensslconf`

```
#ifdef USE_OPENSSL
  #include <openssl/opensslconf.h>
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
```

[↑ Back to docs](md5_c_docs.md)

### `openwall`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `operating`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `optimization`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)

### `optimizations`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)

### `optimized`

```
 *
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
```

[↑ Back to docs](md5_c_docs.md)

### `options`

```
#ifdef USE_WOLFSSL
  #include <wolfssl/options.h>
  #ifndef NO_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md5_c_docs.md)

### `other`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](md5_c_docs.md)

### `outbuffer`

```
 */
CURLcode Curl_md5it(unsigned char *outbuffer, const unsigned char *input,
                    const size_t len)
```

[↑ Back to docs](md5_c_docs.md)


## P

### `PROV_RSA_FULL`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md5_c_docs.md)

### `Peslyak`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Plumb`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md5_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](md5_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `people`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md5_c_docs.md)

### `permitted`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md5_c_docs.md)

### `place`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
 * In c...
```

[↑ Back to docs](md5_c_docs.md)

### `placed`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
 * In c...
```

[↑ Back to docs](md5_c_docs.md)

### `portability`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md5_c_docs.md)

### `possible`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md5_c_docs.md)

### `primary`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md5_c_docs.md)

### `processes`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md5_c_docs.md)

### `properly`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `properties`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `prototypes`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md5_c_docs.md)

### `ptr`

```
#define MD5_SET(n) \
        (*(MD5_u32plus *)(void *)&ptr[(n) * 4])
#define MD5_GET(n) \
```

[↑ Back to docs](md5_c_docs.md)

### `public`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)


## R

### `RFC`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
 *
```

[↑ Back to docs](md5_c_docs.md)

### `RSA`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md5_c_docs.md)

### `Redistribution`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md5_c_docs.md)

### `Result`

```
    64,
    /* Result size. */
    16
```

[↑ Back to docs](md5_c_docs.md)

### `Returns`

```
 * @unittest: 1601
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `Round`

```

/* Round 1 */
    MD5_STEP(MD5_F, a, b, c, d, MD5_SET(0), 0xd76aa478, 7)
```

[↑ Back to docs](md5_c_docs.md)

### `reads`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `reduce`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)

### `released`

```
 * public domain is deemed null and void, then the software is
 * Copyright (c) 2001 Alexander Peslyak and it is hereby released to the
 * general pub...
```

[↑ Back to docs](md5_c_docs.md)

### `reliable`

```
   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define ...
```

[↑ Back to docs](md5_c_docs.md)

### `required`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md5_c_docs.md)

### `requirements`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `result`

```
                          unsigned long size);
static void my_md5_final(unsigned char *result, my_md5_ctx *ctx);

```

[↑ Back to docs](md5_c_docs.md)

### `return`

```
  md5_init(ctx);
  return CURLE_OK;
}
```

[↑ Back to docs](md5_c_docs.md)

### `reused`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)

### `rounds`

```
/*
 * The MD5 transformation for all four rounds.
 */
```

[↑ Back to docs](md5_c_docs.md)


## S

### `SET`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md5_c_docs.md)

### `SSPI`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `Security`

```
/*
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD5 Message-Digest Algorithm (RFC 1321).
```

[↑ Back to docs](md5_c_docs.md)

### `Size`

```
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_md5_final),
    /* Size of hash context structure. */
    sizeof(my_md5_ctx),
```

[↑ Back to docs](md5_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md5_c_docs.md)

### `Solar`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md5_c_docs.md)

### `Some`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md5_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `saved_a`

```
  do {
    MD5_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md5_c_docs.md)

### `saved_b`

```
  do {
    MD5_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md5_c_docs.md)

### `saved_c`

```
  do {
    MD5_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md5_c_docs.md)

### `saved_d`

```
  do {
    MD5_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md5_c_docs.md)

### `saved_lo`

```
{
  MD5_u32plus saved_lo;
  unsigned long used;
```

[↑ Back to docs](md5_c_docs.md)

### `seems`

```

   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
```

[↑ Back to docs](md5_c_docs.md)

### `segment`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](md5_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `size`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md5_c_docs.md)

### `size_t`

```
CURLcode Curl_md5it(unsigned char *outbuffer, const unsigned char *input,
                    const size_t len)
{
```

[↑ Back to docs](md5_c_docs.md)

### `sizeof`

```

  memset(ctx, 0, sizeof(*ctx));
}
```

[↑ Back to docs](md5_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `solar`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `sorry`

```
   These functions are available on Tiger and later, as well as iOS 2.0
   and later. If you are building for an older cat, well, sorry.

```

[↑ Back to docs](md5_c_docs.md)

### `source`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `static`

```

static CURLcode my_md5_init(my_md5_ctx *ctx)
{
```

[↑ Back to docs](md5_c_docs.md)

### `stores`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `string`

```

#include <string.h>
#include <curl/curl.h>
```

[↑ Back to docs](md5_c_docs.md)

### `struct`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `structure`

```
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_md5_final),
    /* Size of hash context structure. */
    sizeof(my_md5_ctx),
```

[↑ Back to docs](md5_c_docs.md)

### `success`

```
 * @unittest: 1601
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `systems`

```

/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
```

[↑ Back to docs](md5_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `There`

```
 *
 * There is ABSOLUTELY NO WARRANTY, express or implied.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `These`

```
/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
   and...
```

[↑ Back to docs](md5_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `Tiger`

```
/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
   and...
```

[↑ Back to docs](md5_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `than`

```
   Declaring the functions as static like this seems to be a bit more
   reliable than defining COMMON_DIGEST_FOR_OPENSSL on older cats. */
#  define ...
```

[↑ Back to docs](md5_c_docs.md)

### `that`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md5_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `their`

```
 *
 * F and G are optimized compared to their RFC 1321 definitions for
 * architectures that lack an AND-NOT instruction, just like in Colin Plumb's
```

[↑ Back to docs](md5_c_docs.md)

### `them`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md5_c_docs.md)

### `then`

```
 * In case this attempt to disclaim copyright and place the software in the
 * public domain is deemed null and void, then the software is
 * Copyrigh...
```

[↑ Back to docs](md5_c_docs.md)

### `there`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)

### `time`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `tolerate`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md5_c_docs.md)

### `transformation`

```
/*
 * The MD5 transformation for all four rounds.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `two`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `type`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)

### `typedef`

```

typedef struct md5_ctx my_md5_ctx;

```

[↑ Back to docs](md5_c_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `USE_GNUTLS`

```

#if defined(USE_GNUTLS)
#include <nettle/md5.h>
```

[↑ Back to docs](md5_c_docs.md)

### `USE_MBEDTLS`

```

#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
```

[↑ Back to docs](md5_c_docs.md)

### `USE_OPENSSL`

```

#ifdef USE_OPENSSL
  #include <openssl/opensslconf.h>
```

[↑ Back to docs](md5_c_docs.md)

### `USE_OPENSSL_MD5`

```
  #if !defined(OPENSSL_NO_MD5) && !defined(OPENSSL_NO_DEPRECATED_3_0)
    #define USE_OPENSSL_MD5
  #endif
```

[↑ Back to docs](md5_c_docs.md)

### `USE_WIN32_CRYPTO`

```
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](md5_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI)) \
    || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](md5_c_docs.md)

### `USE_WOLFSSL`

```

#ifdef USE_WOLFSSL
  #include <wolfssl/options.h>
```

[↑ Back to docs](md5_c_docs.md)

### `USE_WOLFSSL_MD5`

```
  #ifndef NO_MD5
    #define USE_WOLFSSL_MD5
  #endif
```

[↑ Back to docs](md5_c_docs.md)

### `Using`

```

#endif /* Using NTLM (without SSPI) || Digest */

```

[↑ Back to docs](md5_c_docs.md)

### `unaligned`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md5_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `unittest`

```
/*
 * @unittest: 1601
 * Returns CURLE_OK on success.
```

[↑ Back to docs](md5_c_docs.md)

### `unsigned`

```
static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
                          unsigned int inputLen)
```

[↑ Back to docs](md5_c_docs.md)

### `update`

```

static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
```

[↑ Back to docs](md5_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `used`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md5_c_docs.md)


## V

### `version`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>

```

[↑ Back to docs](md5_c_docs.md)

### `void`

```

static void my_md5_update(my_md5_ctx *ctx,
                          const unsigned char *input,
```

[↑ Back to docs](md5_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md5_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md5_c_docs.md)

### `When`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](md5_c_docs.md)

### `warnless`

```
#include "curl_hmac.h"
#include "warnless.h"

```

[↑ Back to docs](md5_c_docs.md)

### `was`

```
 *
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
```

[↑ Back to docs](md5_c_docs.md)

### `well`

```
/* For Apple operating systems: CommonCrypto has the functions we need.
   These functions are available on Tiger and later, as well as iOS 2.0
   and...
```

[↑ Back to docs](md5_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md5_c_docs.md)

### `while`

```
    ptr += 64;
  } while(size -= 64);

```

[↑ Back to docs](md5_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md5_c_docs.md)

### `wider`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md5_c_docs.md)

### `wiki`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md5
 *
```

[↑ Back to docs](md5_c_docs.md)

### `will`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md5_c_docs.md)

### `wincrypt`

```
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
#endif
```

[↑ Back to docs](md5_c_docs.md)

### `with`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md5_c_docs.md)

### `without`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md5_c_docs.md)

### `wolfssl`

```
#ifdef USE_WOLFSSL
  #include <wolfssl/options.h>
  #ifndef NO_MD5
```

[↑ Back to docs](md5_c_docs.md)

### `word`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md5_c_docs.md)

### `work`

```
 * memory accesses is just an optimization. Nothing will break if it
 * does not work.
 */
```

[↑ Back to docs](md5_c_docs.md)

### `written`

```
 *
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain.
```

[↑ Back to docs](md5_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md5_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md5_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
