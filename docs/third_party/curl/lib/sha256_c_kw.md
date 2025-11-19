# Keywords Index: sha256.c

**Source:** `third_party/curl/lib/sha256.c`
**Total Keywords:** 320

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sha256_c_docs.md)

### `AN_APPLE_OS`

```
#include <CommonCrypto/CommonDigest.h>
#define AN_APPLE_OS
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](sha256_c_docs.md)

### `AWS`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `Append`

```

  /* Append the '1' bit */
  md->buf[md->curlen++] = (unsigned char)0x80;
```

[↑ Back to docs](sha256_c_docs.md)

### `above`

```

  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
```

[↑ Back to docs](sha256_c_docs.md)

### `activated`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `append`

```

  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
```

[↑ Back to docs](sha256_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `array`

```

/* The K array */
static const unsigned long K[64] = {
```

[↑ Back to docs](sha256_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)


## B

### `back`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `backend`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `backends`

```
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `based`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sha256_c_docs.md)

### `bit`

```

/* Compress 512-bits */
static int sha256_compress(struct sha256_state *md,
```

[↑ Back to docs](sha256_c_docs.md)

### `bits`

```

/* Compress 512-bits */
static int sha256_compress(struct sha256_state *md,
```

[↑ Back to docs](sha256_c_docs.md)

### `block`

```
/*
   Process a block of memory though the hash
   @param md     The hash state
```

[↑ Back to docs](sha256_c_docs.md)

### `block_size`

```

#define block_size 64
  if(md->curlen > sizeof(md->buf))
```

[↑ Back to docs](sha256_c_docs.md)

### `branch`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `branches`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `buf`

```
  unsigned long state[8], curlen;
  unsigned char buf[64];
};
```

[↑ Back to docs](sha256_c_docs.md)

### `buffer`

```
 *
 * output [in/out] - The output buffer.
 * input  [in]     - The input data.
```

[↑ Back to docs](sha256_c_docs.md)

### `by`

```
/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */

```

[↑ Back to docs](sha256_c_docs.md)

### `bytes`

```
   @param md  The hash state
   @param out [out] The destination of the hash (32 bytes)
   @return 0 if successful
```

[↑ Back to docs](sha256_c_docs.md)


## C

### `CALG_SHA_256`

```

#if !defined(CALG_SHA_256)
#define CALG_SHA_256 0x0000800c
```

[↑ Back to docs](sha256_c_docs.md)

### `CC_SHA256_CTX`

```
#elif defined(AN_APPLE_OS)
typedef CC_SHA256_CTX my_sha256_ctx;

```

[↑ Back to docs](sha256_c_docs.md)

### `CC_SHA256_Final`

```
{
  (void) CC_SHA256_Final(digest, ctx);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `CC_SHA256_Init`

```
{
  (void) CC_SHA256_Init(ctx);
  return CURLE_OK;
```

[↑ Back to docs](sha256_c_docs.md)

### `CC_SHA256_Update`

```
{
  (void) CC_SHA256_Update(ctx, data, length);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `CRYPTO`

```
#define AN_APPLE_OS
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `CRYPT_SILENT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_AES,
                         CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return CURLE_O...
```

[↑ Back to docs](sha256_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_AES,
                         CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return CURLE_O...
```

[↑ Back to docs](sha256_c_docs.md)

### `CURLE_FAILED_INIT`

```
    EVP_MD_CTX_destroy(ctx->openssl_ctx);
    return CURLE_FAILED_INIT;
  }
```

[↑ Back to docs](sha256_c_docs.md)

### `CURLE_OK`

```
  }
  return CURLE_OK;
}
```

[↑ Back to docs](sha256_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctx->openssl_ctx)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](sha256_c_docs.md)

### `CURLMIN`

```
    else {
      n = CURLMIN(inlen, (block_size - md->curlen));
      memcpy(md->buf + md->curlen, in, n);
```

[↑ Back to docs](sha256_c_docs.md)

### `CURLX_FUNCTION_CAST`

```
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_sha256_init),
    /* Hash update function. */
```

[↑ Back to docs](sha256_c_docs.md)

### `CURL_DISABLE_AWS`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `CURLcode`

```

static CURLcode my_sha256_init(my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `CommonCrypto`

```
              (__IPHONE_OS_VERSION_MAX_ALLOWED >= 20000))
#include <CommonCrypto/CommonDigest.h>
#define AN_APPLE_OS
```

[↑ Back to docs](sha256_c_docs.md)

### `CommonDigest`

```
              (__IPHONE_OS_VERSION_MAX_ALLOWED >= 20000))
#include <CommonCrypto/CommonDigest.h>
#define AN_APPLE_OS
```

[↑ Back to docs](sha256_c_docs.md)

### `Compress`

```

/* Compress 512-bits */
static int sha256_compress(struct sha256_state *md,
```

[↑ Back to docs](sha256_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `CryptAcquireContext`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_AES,
                         CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](sha256_c_docs.md)

### `CryptCreateHash`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_SHA_256, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](sha256_c_docs.md)

### `CryptDestroyHash`

```
  if(ctx->hHash)
    CryptDestroyHash(ctx->hHash);

```

[↑ Back to docs](sha256_c_docs.md)

### `CryptGetHashParam`

```

  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == SHA256_DIGEST_LENGTH)
```

[↑ Back to docs](sha256_c_docs.md)

### `CryptHashData`

```
{
  CryptHashData(ctx->hHash, (unsigned char *) data, length, 0);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `CryptReleaseContext`

```
  if(!CryptCreateHash(ctx->hCryptProv, CALG_SHA_256, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
    ctx->hCryptProv = 0;
```

[↑ Back to docs](sha256_c_docs.md)

### `Curl_HMAC_SHA256`

```

const struct HMAC_params Curl_HMAC_SHA256[] = {
  {
```

[↑ Back to docs](sha256_c_docs.md)

### `Curl_sha256it`

```
/*
 * Curl_sha256it()
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `can`

```
  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
   * encoding lik...
```

[↑ Back to docs](sha256_c_docs.md)

### `char`

```
static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
                             unsigned int len...
```

[↑ Back to docs](sha256_c_docs.md)

### `code`

```

static CURLcode my_sha256_init(my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `com`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `compress`

```
/* Compress 512-bits */
static int sha256_compress(struct sha256_state *md,
                           unsigned char *buf)
```

[↑ Back to docs](sha256_c_docs.md)

### `computation`

```
    CURLX_FUNCTION_CAST(HMAC_hupdate_func, my_sha256_update),
    /* Hash computation end function. */
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_sh...
```

[↑ Back to docs](sha256_c_docs.md)

### `const`

```
static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
                             unsigned int len...
```

[↑ Back to docs](sha256_c_docs.md)

### `context`

```

typedef mbedtls_sha256_context my_sha256_ctx;

```

[↑ Back to docs](sha256_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sha256_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `crypto`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](sha256_c_docs.md)

### `ctx`

```

struct sha256_ctx {
  EVP_MD_CTX *openssl_ctx;
```

[↑ Back to docs](sha256_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `curl_hmac`

```
#include "curl_sha256.h"
#include "curl_hmac.h"

```

[↑ Back to docs](sha256_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](sha256_c_docs.md)

### `curl_sha256`

```
#include "warnless.h"
#include "curl_sha256.h"
#include "curl_hmac.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `curlen`

```
#endif
  unsigned long state[8], curlen;
  unsigned char buf[64];
```

[↑ Back to docs](sha256_c_docs.md)

### `curlx_uztoui`

```
  if(!result) {
    my_sha256_update(&ctx, input, curlx_uztoui(length));
    my_sha256_final(output, &ctx);
```

[↑ Back to docs](sha256_c_docs.md)

### `currently`

```

  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
```

[↑ Back to docs](sha256_c_docs.md)


## D

### `DIGEST`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `Daniel`

```
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `Denis`

```
/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */

```

[↑ Back to docs](sha256_c_docs.md)

### `daniel`

```
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `data`

```
static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
                             unsigned int len...
```

[↑ Back to docs](sha256_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)
```

[↑ Back to docs](sha256_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `destination`

```
   @param md  The hash state
   @param out [out] The destination of the hash (32 bytes)
   @return 0 if successful
```

[↑ Back to docs](sha256_c_docs.md)

### `digest`

```

static void my_sha256_final(unsigned char *digest, my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sha256_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `domain`

```
/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */

```

[↑ Back to docs](sha256_c_docs.md)


## E

### `EVP_DigestFinal_ex`

```
{
  EVP_DigestFinal_ex(ctx->openssl_ctx, digest, NULL);
  EVP_MD_CTX_destroy(ctx->openssl_ctx);
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_DigestInit_ex`

```

  if(!EVP_DigestInit_ex(ctx->openssl_ctx, EVP_sha256(), NULL)) {
    EVP_MD_CTX_destroy(ctx->openssl_ctx);
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_DigestUpdate`

```
{
  EVP_DigestUpdate(ctx->openssl_ctx, data, length);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_MD_CTX`

```
struct sha256_ctx {
  EVP_MD_CTX *openssl_ctx;
};
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_MD_CTX_create`

```
{
  ctx->openssl_ctx = EVP_MD_CTX_create();
  if(!ctx->openssl_ctx)
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_MD_CTX_destroy`

```
  if(!EVP_DigestInit_ex(ctx->openssl_ctx, EVP_sha256(), NULL)) {
    EVP_MD_CTX_destroy(ctx->openssl_ctx);
    return CURLE_FAILED_INIT;
```

[↑ Back to docs](sha256_c_docs.md)

### `EVP_sha256`

```

  if(!EVP_DigestInit_ex(ctx->openssl_ctx, EVP_sha256(), NULL)) {
    EVP_MD_CTX_destroy(ctx->openssl_ctx);
```

[↑ Back to docs](sha256_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `elif`

```
#include <openssl/evp.h>
#elif defined(USE_WOLFSSL)
#include <wolfssl/openssl/evp.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `else`

```
  (void) mbedtls_sha256_starts(ctx, 0);
#else
  (void) mbedtls_sha256_starts_ret(ctx, 0);
```

[↑ Back to docs](sha256_c_docs.md)

### `enabled`

```
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `encoding`

```
   * then compress. Then we can fall back to padding zeros and length
   * encoding like normal.
   */
```

[↑ Back to docs](sha256_c_docs.md)

### `end`

```
#define USE_OPENSSL_SHA256
#endif
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `endif`

```
#define USE_OPENSSL_SHA256
#endif
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `ensures`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `even`

```
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `evp`

```
#if defined(USE_OPENSSL)
#include <openssl/evp.h>
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sha256_c_docs.md)


## F

### `Feedback`

```

  /* Feedback */
  for(i = 0; i < 8; i++) {
```

[↑ Back to docs](sha256_c_docs.md)

### `Florin`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `fall`

```
  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
   * encoding lik...
```

[↑ Back to docs](sha256_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `fill`

```
    W[i] = WPA_GET_BE32(buf + (4 * i));
  /* fill W[16..63] */
  for(i = 16; i < 64; i++) {
```

[↑ Back to docs](sha256_c_docs.md)

### `florin`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `for`

```
  /* Copy state into S */
  for(i = 0; i < 8; i++) {
    S[i] = md->state[i];
```

[↑ Back to docs](sha256_c_docs.md)

### `function`

```

/* When OpenSSL or wolfSSL is available we use their SHA256-functions. */
#if defined(USE_OPENSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `functions`

```

/* When OpenSSL or wolfSSL is available we use their SHA256-functions. */
#if defined(USE_OPENSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sha256_c_docs.md)


## G

### `Gamma0`

```
#define Sigma1(x)         (Sha256_S(x, 6) ^ Sha256_S(x, 11) ^ Sha256_S(x, 25))
#define Gamma0(x)         (Sha256_S(x, 7) ^ Sha256_S(x, 18) ^ Sha256_R(...
```

[↑ Back to docs](sha256_c_docs.md)

### `Gamma1`

```
#define Gamma0(x)         (Sha256_S(x, 7) ^ Sha256_S(x, 18) ^ Sha256_R(x, 3))
#define Gamma1(x)         (Sha256_S(x, 17) ^ Sha256_S(x, 19) ^ Sha256_R(...
```

[↑ Back to docs](sha256_c_docs.md)

### `Generates`

```
 *
 * Generates a SHA256 hash for the given input data.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `get`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `gets`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `given`

```
 *
 * Generates a SHA256 hash for the given input data.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `gmail`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)


## H

### `HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS`

```
   (MBEDTLS_VERSION_NUMBER < 0x03000000)
  #define HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `HAVE_LONGLONG`

```

#ifdef HAVE_LONGLONG
#define WPA_PUT_BE64(a, val)                                    \
```

[↑ Back to docs](sha256_c_docs.md)

### `HCRYPTHASH`

```
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
};
```

[↑ Back to docs](sha256_c_docs.md)

### `HCRYPTPROV`

```
struct sha256_ctx {
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
```

[↑ Back to docs](sha256_c_docs.md)

### `HMAC_hfinal_func`

```
    /* Hash computation end function. */
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_sha256_final),
    /* Size of hash context structure. */
```

[↑ Back to docs](sha256_c_docs.md)

### `HMAC_hinit_func`

```
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_sha256_init),
    /* Hash update function. */
```

[↑ Back to docs](sha256_c_docs.md)

### `HMAC_hupdate_func`

```
    /* Hash update function. */
    CURLX_FUNCTION_CAST(HMAC_hupdate_func, my_sha256_update),
    /* Hash computation end function. */
```

[↑ Back to docs](sha256_c_docs.md)

### `HMAC_params`

```

const struct HMAC_params Curl_HMAC_SHA256[] = {
  {
```

[↑ Back to docs](sha256_c_docs.md)

### `HP_HASHVAL`

```

  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == SHA256_DIGEST_LENGTH)
```

[↑ Back to docs](sha256_c_docs.md)

### `Hash`

```
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
};
```

[↑ Back to docs](sha256_c_docs.md)

### `hash`

```

/* Initialize the hash state */
static CURLcode my_sha256_init(struct sha256_state *md)
```

[↑ Back to docs](sha256_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `haxx`

```
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](sha256_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `Increase`

```

  /* Increase the length of the message */
  md->length += md->curlen * 8;
```

[↑ Back to docs](sha256_c_docs.md)

### `Initialize`

```

/* Initialize the hash state */
static CURLcode my_sha256_init(struct sha256_state *md)
```

[↑ Back to docs](sha256_c_docs.md)

### `ifdef`

```

#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `ifndef`

```
#include <wolfssl/options.h>
#ifndef NO_SHA256
#define USE_OPENSSL_SHA256
```

[↑ Back to docs](sha256_c_docs.md)

### `implementation`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](sha256_c_docs.md)

### `initialization`

```
  {
    /* Hash initialization function. */
    CURLX_FUNCTION_CAST(HMAC_hinit_func, my_sha256_init),
```

[↑ Back to docs](sha256_c_docs.md)

### `inlen`

```
   @param in     The data to hash
   @param inlen  The length of the data (octets)
   @return 0 if successful
```

[↑ Back to docs](sha256_c_docs.md)

### `input`

```
 *
 * Generates a SHA256 hash for the given input data.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `into`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `keep`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `key`

```
    sizeof(my_sha256_ctx),
    /* Maximum key length. */
    64,
```

[↑ Back to docs](sha256_c_docs.md)


## L

### `LIBS`

```
#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)

```

[↑ Back to docs](sha256_c_docs.md)

### `LibTomCrypt`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `length`

```
                             const unsigned char *data,
                             unsigned int length)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `library`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](sha256_c_docs.md)

### `libssh2`

```

#endif /* AWS, DIGEST, or libssh2 */

```

[↑ Back to docs](sha256_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `like`

```
   * then compress. Then we can fall back to padding zeros and length
   * encoding like normal.
   */
```

[↑ Back to docs](sha256_c_docs.md)

### `logical`

```

/* Various logical functions */
#define RORc(x, y) \
```

[↑ Back to docs](sha256_c_docs.md)

### `long`

```
{
  unsigned long length = 0;

```

[↑ Back to docs](sha256_c_docs.md)


## M

### `MBEDTLS_VERSION_NUMBER`

```

#if(MBEDTLS_VERSION_NUMBER >= 0x02070000) && \
   (MBEDTLS_VERSION_NUMBER < 0x03000000)
```

[↑ Back to docs](sha256_c_docs.md)

### `Maximum`

```
    sizeof(my_sha256_ctx),
    /* Maximum key length. */
    64,
```

[↑ Back to docs](sha256_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>

```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_context`

```

typedef mbedtls_sha256_context my_sha256_ctx;

```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_finish`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  (void) mbedtls_sha256_finish(ctx, digest);
#else
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_finish_ret`

```
#else
  (void) mbedtls_sha256_finish_ret(ctx, digest);
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_starts`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  (void) mbedtls_sha256_starts(ctx, 0);
#else
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_starts_ret`

```
#else
  (void) mbedtls_sha256_starts_ret(ctx, 0);
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_update`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
  (void) mbedtls_sha256_update(ctx, data, length);
#else
```

[↑ Back to docs](sha256_c_docs.md)

### `mbedtls_sha256_update_ret`

```
#else
  (void) mbedtls_sha256_update_ret(ctx, data, length);
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `memcpy`

```
      n = CURLMIN(inlen, (block_size - md->curlen));
      memcpy(md->buf + md->curlen, in, n);
      md->curlen += n;
```

[↑ Back to docs](sha256_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](sha256_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `message`

```

  /* Increase the length of the message */
  md->length += md->curlen * 8;
```

[↑ Back to docs](sha256_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `multiple`

```
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `my_sha256_ctx`

```
};
typedef struct sha256_ctx my_sha256_ctx;

```

[↑ Back to docs](sha256_c_docs.md)

### `my_sha256_final`

```

static void my_sha256_final(unsigned char *digest, my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `my_sha256_init`

```

static CURLcode my_sha256_init(my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `my_sha256_update`

```

static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
```

[↑ Back to docs](sha256_c_docs.md)


## N

### `NO_SHA256`

```
#include <wolfssl/options.h>
#ifndef NO_SHA256
#define USE_OPENSSL_SHA256
```

[↑ Back to docs](sha256_c_docs.md)

### `NULL`

```

  if(!EVP_DigestInit_ex(ctx->openssl_ctx, EVP_sha256(), NULL)) {
    EVP_MD_CTX_destroy(ctx->openssl_ctx);
```

[↑ Back to docs](sha256_c_docs.md)

### `nettle`

```
#elif defined(USE_GNUTLS)
#include <nettle/sha.h>
#elif defined(USE_MBEDTLS)
```

[↑ Back to docs](sha256_c_docs.md)

### `normal`

```
   * then compress. Then we can fall back to padding zeros and length
   * encoding like normal.
   */
```

[↑ Back to docs](sha256_c_docs.md)


## O

### `OPENSSL_VERSION_NUMBER`

```

#if (OPENSSL_VERSION_NUMBER >= 0x0090800fL)
#define USE_OPENSSL_SHA256
```

[↑ Back to docs](sha256_c_docs.md)

### `OpenSSL`

```

/* When OpenSSL or wolfSSL is available we use their SHA256-functions. */
#if defined(USE_OPENSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `octets`

```
   @param in     The data to hash
   @param inlen  The length of the data (octets)
   @return 0 if successful
```

[↑ Back to docs](sha256_c_docs.md)

### `openssl`

```

#include <openssl/opensslv.h>

```

[↑ Back to docs](sha256_c_docs.md)

### `openssl_ctx`

```
struct sha256_ctx {
  EVP_MD_CTX *openssl_ctx;
};
```

[↑ Back to docs](sha256_c_docs.md)

### `opensslv`

```

#include <openssl/opensslv.h>

```

[↑ Back to docs](sha256_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `options`

```
#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
#ifndef NO_SHA256
```

[↑ Back to docs](sha256_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `other`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](sha256_c_docs.md)

### `out`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `output`

```

  /* Copy output */
  for(i = 0; i < 8; i++)
```

[↑ Back to docs](sha256_c_docs.md)


## P

### `PROV_RSA_AES`

```
{
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_AES,
                         CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](sha256_c_docs.md)

### `Pad`

```

  /* Pad up to 56 bytes of zeroes */
  while(md->curlen < 56) {
```

[↑ Back to docs](sha256_c_docs.md)

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `Petriuc`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `Please`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `Process`

```
/*
   Process a block of memory though the hash
   @param md     The hash state
```

[↑ Back to docs](sha256_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](sha256_c_docs.md)

### `padding`

```
  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
   * encoding lik...
```

[↑ Back to docs](sha256_c_docs.md)

### `param`

```
   Process a block of memory though the hash
   @param md     The hash state
   @param in     The data to hash
```

[↑ Back to docs](sha256_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sha256_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sha256_c_docs.md)

### `petriuc`

```
 *
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](sha256_c_docs.md)

### `public`

```
/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */

```

[↑ Back to docs](sha256_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)


## R

### `RND`

```
  /* Compress */
#define RND(a,b,c,d,e,f,g,h,i)                                           \
  do {                                                    ...
```

[↑ Back to docs](sha256_c_docs.md)

### `RORc`

```
/* Various logical functions */
#define RORc(x, y) \
(((((unsigned long)(x) & 0xFFFFFFFFUL) >> (unsigned long)((y) & 31)) | \
```

[↑ Back to docs](sha256_c_docs.md)

### `Result`

```
    64,
    /* Result size. */
    32
```

[↑ Back to docs](sha256_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `released`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `result`

```
{
  CURLcode result;
  my_sha256_ctx ctx;
```

[↑ Back to docs](sha256_c_docs.md)

### `return`

```
  if(!ctx->openssl_ctx)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](sha256_c_docs.md)


## S

### `SHA256`

```
#include <wolfssl/options.h>
#ifndef NO_SHA256
#define USE_OPENSSL_SHA256
```

[↑ Back to docs](sha256_c_docs.md)

### `SHA256_DIGEST_LENGTH`

```
  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == SHA256_DIGEST_LENGTH)
    CryptGetHashParam(ctx->hHash, HP_HASHVAL, dige...
```

[↑ Back to docs](sha256_c_docs.md)

### `SHA256_DIGEST_SIZE`

```
{
  sha256_digest(ctx, SHA256_DIGEST_SIZE, digest);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `SSL`

```

#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `Sha256_Ch`

```
   ((unsigned long)(x) << (unsigned long)(32 - ((y) & 31)))) & 0xFFFFFFFFUL)
#define Sha256_Ch(x,y,z)  (z ^ (x & (y ^ z)))
#define Sha256_Maj(x,y,z) (...
```

[↑ Back to docs](sha256_c_docs.md)

### `Sha256_Maj`

```
#define Sha256_Ch(x,y,z)  (z ^ (x & (y ^ z)))
#define Sha256_Maj(x,y,z) (((x | y) & z) | (x & y))
#define Sha256_S(x, n)    RORc((x), (n))
```

[↑ Back to docs](sha256_c_docs.md)

### `Sha256_R`

```
#define Sha256_S(x, n)    RORc((x), (n))
#define Sha256_R(x, n)    (((x)&0xFFFFFFFFUL)>>(n))
#define Sigma0(x)         (Sha256_S(x, 2) ^ Sha256_S(x, 1...
```

[↑ Back to docs](sha256_c_docs.md)

### `Sha256_S`

```
#define Sha256_Maj(x,y,z) (((x | y) & z) | (x & y))
#define Sha256_S(x, n)    RORc((x), (n))
#define Sha256_R(x, n)    (((x)&0xFFFFFFFFUL)>>(n))
```

[↑ Back to docs](sha256_c_docs.md)

### `Sigma0`

```
#define Sha256_R(x, n)    (((x)&0xFFFFFFFFUL)>>(n))
#define Sigma0(x)         (Sha256_S(x, 2) ^ Sha256_S(x, 13) ^ Sha256_S(x, 22))
#define Sigma1(x)  ...
```

[↑ Back to docs](sha256_c_docs.md)

### `Sigma1`

```
#define Sigma0(x)         (Sha256_S(x, 2) ^ Sha256_S(x, 13) ^ Sha256_S(x, 22))
#define Sigma1(x)         (Sha256_S(x, 6) ^ Sha256_S(x, 11) ^ Sha256_S(...
```

[↑ Back to docs](sha256_c_docs.md)

### `Size`

```
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_sha256_final),
    /* Size of hash context structure. */
    sizeof(my_sha256_ctx),
```

[↑ Back to docs](sha256_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sha256_c_docs.md)

### `Stenberg`

```
 * Copyright (C) Florin Petriuc, <petriuc.florin@gmail.com>
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `Store`

```

  /* Store length */
  WPA_PUT_BE64(md->buf + 56, md->length);
```

[↑ Back to docs](sha256_c_docs.md)

### `same`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `segment`

```

/* When no other crypto library is available we use this code segment */

```

[↑ Back to docs](sha256_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `sha`

```
#include "warnless.h"
#include "curl_sha256.h"
#include "curl_hmac.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256`

```
#include "warnless.h"
#include "curl_sha256.h"
#include "curl_hmac.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_compress`

```
/* Compress 512-bits */
static int sha256_compress(struct sha256_state *md,
                           unsigned char *buf)
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_ctx`

```

struct sha256_ctx {
  EVP_MD_CTX *openssl_ctx;
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_digest`

```
{
  sha256_digest(ctx, SHA256_DIGEST_SIZE, digest);
}
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_init`

```

static CURLcode my_sha256_init(my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_state`

```

struct sha256_state {
#ifdef HAVE_LONGLONG
```

[↑ Back to docs](sha256_c_docs.md)

### `sha256_update`

```

static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
```

[↑ Back to docs](sha256_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `size`

```

#define block_size 64
  if(md->curlen > sizeof(md->buf))
```

[↑ Back to docs](sha256_c_docs.md)

### `size_t`

```
CURLcode Curl_sha256it(unsigned char *output, const unsigned char *input,
                   const size_t length)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `sizeof`

```
#define block_size 64
  if(md->curlen > sizeof(md->buf))
    return -1;
```

[↑ Back to docs](sha256_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `source`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `specific`

```

/* Please keep the SSL backend-specific #if branches in this order:
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `state`

```

struct sha256_state {
#ifdef HAVE_LONGLONG
```

[↑ Back to docs](sha256_c_docs.md)

### `static`

```

static CURLcode my_sha256_init(my_sha256_ctx *ctx)
{
```

[↑ Back to docs](sha256_c_docs.md)

### `struct`

```

struct sha256_ctx {
  EVP_MD_CTX *openssl_ctx;
```

[↑ Back to docs](sha256_c_docs.md)

### `structure`

```
    CURLX_FUNCTION_CAST(HMAC_hfinal_func, my_sha256_final),
    /* Size of hash context structure. */
    sizeof(my_sha256_ctx),
```

[↑ Back to docs](sha256_c_docs.md)

### `success`

```
   @param inlen  The length of the data (octets)
   @return 0 if successful
*/
```

[↑ Back to docs](sha256_c_docs.md)

### `successful`

```
   @param inlen  The length of the data (octets)
   @return 0 if successful
*/
```

[↑ Back to docs](sha256_c_docs.md)


## T

### `Terminate`

```
/*
   Terminate the hash to get the digest
   @param md  The hash state
```

[↑ Back to docs](sha256_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `Then`

```
  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
   * encoding lik...
```

[↑ Back to docs](sha256_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `Tom`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `that`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `their`

```

/* When OpenSSL or wolfSSL is available we use their SHA256-functions. */
#if defined(USE_OPENSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `then`

```
  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
   * encoding lik...
```

[↑ Back to docs](sha256_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)

### `though`

```
/*
   Process a block of memory though the hash
   @param md     The hash state
```

[↑ Back to docs](sha256_c_docs.md)

### `throughout`

```
 *
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
```

[↑ Back to docs](sha256_c_docs.md)

### `time`

```
 * This ensures that the same SSL branch gets activated throughout this source
 * file even if multiple backends are enabled at the same time.
 */
```

[↑ Back to docs](sha256_c_docs.md)

### `typedef`

```
};
typedef struct sha256_ctx my_sha256_ctx;

```

[↑ Back to docs](sha256_c_docs.md)


## U

### `USE_COMMON_CRYPTO`

```
 * 3. USE_MBEDTLS
 * 4. USE_COMMON_CRYPTO
 * 5. USE_WIN32_CRYPTO
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_GNUTLS`

```

#elif defined(USE_GNUTLS)
#include <nettle/sha.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_LIBSSH2`

```
#if !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH) \
    || defined(USE_LIBSSH2)

```

[↑ Back to docs](sha256_c_docs.md)

### `USE_MBEDTLS`

```

#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_OPENSSL`

```
#ifndef NO_SHA256
#define USE_OPENSSL_SHA256
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_OPENSSL_SHA256`

```
#ifndef NO_SHA256
#define USE_OPENSSL_SHA256
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_WIN32_CRYPTO`

```
#define AN_APPLE_OS
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `USE_WOLFSSL`

```

#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
```

[↑ Back to docs](sha256_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](sha256_c_docs.md)

### `unsigned`

```
static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
                             unsigned int len...
```

[↑ Back to docs](sha256_c_docs.md)

### `update`

```

static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
```

[↑ Back to docs](sha256_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)


## V

### `Various`

```

/* Various logical functions */
#define RORc(x, y) \
```

[↑ Back to docs](sha256_c_docs.md)

### `val`

```
                          ((unsigned long)(a)[3]))
#define WPA_PUT_BE32(a, val)                                        \
do {                         ...
```

[↑ Back to docs](sha256_c_docs.md)

### `version`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>

```

[↑ Back to docs](sha256_c_docs.md)

### `void`

```

static void my_sha256_update(my_sha256_ctx *ctx,
                             const unsigned char *data,
```

[↑ Back to docs](sha256_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sha256_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](sha256_c_docs.md)

### `WPA_GET_BE32`

```

#define WPA_GET_BE32(a) ((((unsigned long)(a)[0]) << 24) | \
                         (((unsigned long)(a)[1]) << 16) | \
```

[↑ Back to docs](sha256_c_docs.md)

### `WPA_PUT_BE32`

```
                          ((unsigned long)(a)[3]))
#define WPA_PUT_BE32(a, val)                                        \
do {                         ...
```

[↑ Back to docs](sha256_c_docs.md)

### `WPA_PUT_BE64`

```
#ifdef HAVE_LONGLONG
#define WPA_PUT_BE64(a, val)                                    \
do {                                                           ...
```

[↑ Back to docs](sha256_c_docs.md)

### `When`

```

/* When OpenSSL or wolfSSL is available we use their SHA256-functions. */
#if defined(USE_OPENSSL)
```

[↑ Back to docs](sha256_c_docs.md)

### `warnless`

```

#include "warnless.h"
#include "curl_sha256.h"
```

[↑ Back to docs](sha256_c_docs.md)

### `was`

```

/* This is based on SHA256 implementation in LibTomCrypt that was released into
 * public domain by Tom St Denis. */
```

[↑ Back to docs](sha256_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](sha256_c_docs.md)

### `while`

```
  (a)[3] = (unsigned char)(((unsigned long) (val)) & 0xff);         \
} while(0)

```

[↑ Back to docs](sha256_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](sha256_c_docs.md)

### `wincrypt`

```
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
#endif
```

[↑ Back to docs](sha256_c_docs.md)

### `wolfssl`

```
#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
#ifndef NO_SHA256
```

[↑ Back to docs](sha256_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](sha256_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](sha256_c_docs.md)


## Z

### `zeroes`

```

  /* Pad up to 56 bytes of zeroes */
  while(md->curlen < 56) {
```

[↑ Back to docs](sha256_c_docs.md)

### `zeros`

```

  /* If the length is currently above 56 bytes we append zeros
   * then compress. Then we can fall back to padding zeros and length
```

[↑ Back to docs](sha256_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
