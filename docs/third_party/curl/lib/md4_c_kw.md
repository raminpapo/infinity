# Keywords Index: md4.c

**Source:** `third_party/curl/lib/md4.c`
**Total Keywords:** 354

---


## A

### `ABSOLUTELY`

```
 *
 * There is ABSOLUTELY NO WARRANTY, express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md4_c_docs.md)

### `AN_APPLE_OS`

```
              (__IPHONE_OS_VERSION_MIN_REQUIRED < 130000))
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
```

[↑ Back to docs](md4_c_docs.md)

### `Alexander`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Algorithm`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Any`

```

/* Any 32-bit or wider unsigned integer data type will do */
typedef unsigned int MD4_u32plus;
```

[↑ Back to docs](md4_c_docs.md)

### `Author`

```
 *
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
```

[↑ Back to docs](md4_c_docs.md)

### `accesses`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md4_c_docs.md)

### `aligned`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `alignment`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `all`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `any`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)

### `architectures`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md4_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `attempt`

```
 * claimed, and the software is hereby placed in the public domain. In case
 * this attempt to disclaim copyright and place the software in the public...
```

[↑ Back to docs](md4_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `avoid`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md4_c_docs.md)


## B

### `BSD`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md4_c_docs.md)

### `BYTE`

```
{
  CryptHashData(ctx->hHash, (BYTE *)data, (unsigned int) size, 0);
}
```

[↑ Back to docs](md4_c_docs.md)

### `basic`

```
/*
 * The basic MD4 functions.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md4_c_docs.md)

### `been`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `better`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)

### `binary`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `bit`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)

### `block`

```
  unsigned char buffer[64];
  MD4_u32plus block[16];
};
```

[↑ Back to docs](md4_c_docs.md)

### `blocks`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md4_c_docs.md)

### `borrowed`

```
 * F and G are optimized compared to their RFC 1320 definitions, with the
 * optimization for F borrowed from Colin Plumb's MD5 implementation.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `break`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md4_c_docs.md)

### `buffer`

```
  MD4_u32plus a, b, c, d;
  unsigned char buffer[64];
  MD4_u32plus block[16];
```

[↑ Back to docs](md4_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `byte`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `bytes`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)


## C

### `CALG_MD4`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD4, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](md4_c_docs.md)

### `CC_LONG`

```
{
  (void)CC_MD4_Update(ctx, data, (CC_LONG)size);
}
```

[↑ Back to docs](md4_c_docs.md)

### `CC_MD4_CTX`

```
#elif defined(AN_APPLE_OS)
typedef CC_MD4_CTX MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `CC_MD4_Final`

```
{
  (void)CC_MD4_Final(result, ctx);
}
```

[↑ Back to docs](md4_c_docs.md)

### `CC_MD4_Init`

```
{
  return CC_MD4_Init(ctx);
}
```

[↑ Back to docs](md4_c_docs.md)

### `CC_MD4_Update`

```
{
  (void)CC_MD4_Update(ctx, data, (CC_LONG)size);
}
```

[↑ Back to docs](md4_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `CRYPTO`

```
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](md4_c_docs.md)

### `CRYPT_SILENT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return 0;
```

[↑ Back to docs](md4_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
    return 0;
```

[↑ Back to docs](md4_c_docs.md)

### `CURLE_FAILED_INIT`

```
  if(!MD4_Init(&ctx))
    return CURLE_FAILED_INIT;
#endif
```

[↑ Back to docs](md4_c_docs.md)

### `CURLE_OK`

```
  MD4_Final(output, &ctx);
  return CURLE_OK;
}
```

[↑ Back to docs](md4_c_docs.md)

### `CURLcode`

```

CURLcode Curl_md4it(unsigned char *output, const unsigned char *input,
                    const size_t len)
```

[↑ Back to docs](md4_c_docs.md)

### `Colin`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `CommonCrypto`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md4_c_docs.md)

### `CommonDigest`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md4_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Cover`

```
#else
/* Cover also OPENSSL_NO_MD4 configured in openssl */
#include <openssl/opensslconf.h>
```

[↑ Back to docs](md4_c_docs.md)

### `CryptAcquireContext`

```

  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md4_c_docs.md)

### `CryptCreateHash`

```

  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD4, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
```

[↑ Back to docs](md4_c_docs.md)

### `CryptDestroyHash`

```
  if(ctx->hHash)
    CryptDestroyHash(ctx->hHash);

```

[↑ Back to docs](md4_c_docs.md)

### `CryptGetHashParam`

```

  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == MD4_DIGEST_LENGTH)
```

[↑ Back to docs](md4_c_docs.md)

### `CryptHashData`

```
{
  CryptHashData(ctx->hHash, (BYTE *)data, (unsigned int) size, 0);
}
```

[↑ Back to docs](md4_c_docs.md)

### `CryptReleaseContext`

```
  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD4, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
    ctx->hCryptProv = 0;
```

[↑ Back to docs](md4_c_docs.md)

### `Curl_md4it`

```

CURLcode Curl_md4it(unsigned char *output, const unsigned char *input,
                    const size_t len)
```

[↑ Back to docs](md4_c_docs.md)

### `Curl_memdup`

```
  if(!ctx->data) {
    ctx->data = Curl_memdup(data, size);
    if(ctx->data)
```

[↑ Back to docs](md4_c_docs.md)

### `Curl_safefree`

```

    Curl_safefree(ctx->data);
    ctx->size = 0;
```

[↑ Back to docs](md4_c_docs.md)

### `case`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In case...
```

[↑ Back to docs](md4_c_docs.md)

### `char`

```

static void MD4_Final(unsigned char *result, MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `check`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md4_c_docs.md)

### `claimed`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In case...
```

[↑ Back to docs](md4_c_docs.md)

### `code`

```
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
 *
```

[↑ Back to docs](md4_c_docs.md)

### `com`

```
 *
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
```

[↑ Back to docs](md4_c_docs.md)

### `comment`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `compared`

```
 *
 * F and G are optimized compared to their RFC 1320 definitions, with the
 * optimization for F borrowed from Colin Plumb's MD5 implementation.
```

[↑ Back to docs](md4_c_docs.md)

### `compares`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `compatible`

```
 *
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
```

[↑ Back to docs](md4_c_docs.md)

### `compile`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `config`

```
#else
/* Cover also OPENSSL_NO_MD4 configured in openssl */
#include <openssl/opensslconf.h>
```

[↑ Back to docs](md4_c_docs.md)

### `configuration`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md4_c_docs.md)

### `configured`

```
#else
/* Cover also OPENSSL_NO_MD4 configured in openssl */
#include <openssl/opensslconf.h>
```

[↑ Back to docs](md4_c_docs.md)

### `const`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md4_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `counters`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `crypto`

```
#else
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
```

[↑ Back to docs](md4_c_docs.md)

### `ctx`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `curl_md4`

```
#include "strdup.h"
#include "curl_md4.h"
#include "warnless.h"
```

[↑ Back to docs](md4_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](md4_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](md4_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](md4_c_docs.md)

### `curlx_ultouc`

```
  ctx->lo <<= 3;
  ctx->buffer[56] = curlx_ultouc((ctx->lo)&0xff);
  ctx->buffer[57] = curlx_ultouc((ctx->lo >> 8)&0xff);
```

[↑ Back to docs](md4_c_docs.md)

### `curlx_uztoui`

```

  MD4_Update(&ctx, input, curlx_uztoui(len));
  MD4_Final(output, &ctx);
```

[↑ Back to docs](md4_c_docs.md)

### `cut`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md4_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Data`

```
{
  CryptHashData(ctx->hHash, (BYTE *)data, (unsigned int) size, 0);
}
```

[↑ Back to docs](md4_c_docs.md)

### `Designer`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Digest`

```
#define AN_APPLE_OS
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](md4_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `data`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)

### `deemed`

```
 * this attempt to disclaim copyright and place the software in the public
 * domain is deemed null and void, then the software is Copyright (c) 2001
...
```

[↑ Back to docs](md4_c_docs.md)

### `define`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](md4_c_docs.md)

### `defined`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](md4_c_docs.md)

### `definitions`

```
 *
 * F and G are optimized compared to their RFC 1320 definitions, with the
 * optimization for F borrowed from Colin Plumb's MD5 implementation.
```

[↑ Back to docs](md4_c_docs.md)

### `deprecated`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `differs`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `disclaim`

```
 * claimed, and the software is hereby placed in the public domain. In case
 * this attempt to disclaim copyright and place the software in the public...
```

[↑ Back to docs](md4_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md4_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `does`

```
#else
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
```

[↑ Back to docs](md4_c_docs.md)

### `domain`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `down`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md4_c_docs.md)


## E

### `ease`

```
  if(!CryptCreateHash(ctx->hCryptProv, CALG_MD4, 0, 0, &ctx->hHash)) {
    CryptReleaseContext(ctx->hCryptProv, 0);
    ctx->hCryptProv = 0;
```

[↑ Back to docs](md4_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `elif`

```
/* When OpenSSL or wolfSSL is available, we use their MD4 functions. */
#elif defined(USE_WOLFSSL) && !defined(WOLFSSL_NO_MD4)
#include <wolfssl/opens...
```

[↑ Back to docs](md4_c_docs.md)

### `else`

```
#define OPENSSL_NO_MD4
#else
/* Cover also OPENSSL_NO_MD4 configured in openssl */
```

[↑ Back to docs](md4_c_docs.md)

### `endian`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `endianness`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `endif`

```
#include <openssl/opensslconf.h>
#endif
#endif /* USE_OPENSSL */
```

[↑ Back to docs](md4_c_docs.md)

### `exactly`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)


## F

### `fast`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md4_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md4_c_docs.md)

### `following`

```
 * Alexander Peslyak and it is hereby released to the general public under the
 * following terms:
 *
```

[↑ Back to docs](md4_c_docs.md)

### `for`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `forms`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `from`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `function`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `functions`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](md4_c_docs.md)


## G

### `general`

```
 * domain is deemed null and void, then the software is Copyright (c) 2001
 * Alexander Peslyak and it is hereby released to the general public under ...
```

[↑ Back to docs](md4_c_docs.md)

### `goals`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md4_c_docs.md)


## H

### `HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS`

```
   (MBEDTLS_VERSION_NUMBER < 0x03000000)
  #define HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS
#endif
```

[↑ Back to docs](md4_c_docs.md)

### `HCRYPTHASH`

```
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
};
```

[↑ Back to docs](md4_c_docs.md)

### `HCRYPTPROV`

```
struct md4_ctx {
  HCRYPTPROV hCryptProv;
  HCRYPTHASH hHash;
```

[↑ Back to docs](md4_c_docs.md)

### `HP_HASHVAL`

```

  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == MD4_DIGEST_LENGTH)
```

[↑ Back to docs](md4_c_docs.md)

### `Homepage`

```
 *
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
```

[↑ Back to docs](md4_c_docs.md)

### `has`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `heavily`

```
 *
 * (This is a heavily cut-down "BSD license".)
 *
```

[↑ Back to docs](md4_c_docs.md)

### `hereby`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In case...
```

[↑ Back to docs](md4_c_docs.md)

### `host`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](md4_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Inc`

```
 *
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
```

[↑ Back to docs](md4_c_docs.md)

### `ifdef`

```

#ifdef USE_OPENSSL
#include <openssl/opensslv.h>
```

[↑ Back to docs](md4_c_docs.md)

### `implementation`

```
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
 *
```

[↑ Back to docs](md4_c_docs.md)

### `implementations`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](md4_c_docs.md)

### `included`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md4_c_docs.md)

### `independent`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `info`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `input`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](md4_c_docs.md)

### `integer`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)


## J

### `just`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md4_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `known`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)


## L

### `LIBS`

```

#endif /* CRYPTO LIBS */

```

[↑ Back to docs](md4_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md4_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md4_c_docs.md)

### `len`

```
{
  unsigned long length = 0;

```

[↑ Back to docs](md4_c_docs.md)

### `length`

```
{
  unsigned long length = 0;

```

[↑ Back to docs](md4_c_docs.md)

### `library`

```
#else
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
```

[↑ Back to docs](md4_c_docs.md)

### `license`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `little`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `long`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)


## M

### `MBEDTLS_MD4_C`

```
#include <wincrypt.h>
#elif(defined(USE_MBEDTLS) && defined(MBEDTLS_MD4_C))
#include <mbedtls/md4.h>
```

[↑ Back to docs](md4_c_docs.md)

### `MBEDTLS_VERSION_NUMBER`

```
#include <mbedtls/version.h>
#if MBEDTLS_VERSION_NUMBER >= 0x03000000
#include <mbedtls/mbedtls_config.h>
```

[↑ Back to docs](md4_c_docs.md)

### `MD4`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_CTX`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `MD4_DIGEST_LENGTH`

```
  CryptGetHashParam(ctx->hHash, HP_HASHVAL, NULL, &length, 0);
  if(length == MD4_DIGEST_LENGTH)
    CryptGetHashParam(ctx->hHash, HP_HASHVAL, result,...
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_DIGEST_SIZE`

```
{
  md4_digest(ctx, MD4_DIGEST_SIZE, result);
}
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_F`

```

static void MD4_Final(unsigned char *result, MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_Final`

```

static void MD4_Final(unsigned char *result, MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_G`

```
#define MD4_F(x, y, z)                  ((z) ^ ((x) & ((y) ^ (z))))
#define MD4_G(x, y, z)                  (((x) & ((y) | (z))) | ((y) & (z)))
#defin...
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_GET`

```
        (*(MD4_u32plus *)(void *)&ptr[(n) * 4])
#define MD4_GET(n) \
        MD4_SET(n)
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_H`

```
#define MD4_G(x, y, z)                  (((x) & ((y) | (z))) | ((y) & (z)))
#define MD4_H(x, y, z)                  ((x) ^ (y) ^ (z))

```

[↑ Back to docs](md4_c_docs.md)

### `MD4_Init`

```

static int MD4_Init(MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_SET`

```
#if defined(__i386__) || defined(__x86_64__) || defined(__vax__)
#define MD4_SET(n) \
        (*(MD4_u32plus *)(void *)&ptr[(n) * 4])
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_STEP`

```
 */
#define MD4_STEP(f, a, b, c, d, x, s) \
        (a) += f((b), (c), (d)) + (x); \
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_Update`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)

### `MD4_u32plus`

```
/* Any 32-bit or wider unsigned integer data type will do */
typedef unsigned int MD4_u32plus;

```

[↑ Back to docs](md4_c_docs.md)

### `MD5`

```
 * F and G are optimized compared to their RFC 1320 definitions, with the
 * optimization for F borrowed from Colin Plumb's MD5 implementation.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `Message`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
 *
```

[↑ Back to docs](md4_c_docs.md)

### `marks`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `match`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md4_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `mbedtls`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
#if MBEDTLS_VERSION_NUMBER >= 0x03000000
```

[↑ Back to docs](md4_c_docs.md)

### `mbedtls_config`

```
#if MBEDTLS_VERSION_NUMBER >= 0x03000000
#include <mbedtls/mbedtls_config.h>
#else
```

[↑ Back to docs](md4_c_docs.md)

### `mbedtls_md4`

```
#if !defined(HAS_MBEDTLS_RESULT_CODE_BASED_FUNCTIONS)
    mbedtls_md4(ctx->data, ctx->size, result);
#else
```

[↑ Back to docs](md4_c_docs.md)

### `mbedtls_md4_ret`

```
#else
    (void) mbedtls_md4_ret(ctx->data, ctx->size, result);
#endif
```

[↑ Back to docs](md4_c_docs.md)

### `md4`

```
#include "strdup.h"
#include "curl_md4.h"
#include "warnless.h"
```

[↑ Back to docs](md4_c_docs.md)

### `md4_ctx`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `md4_digest`

```
{
  md4_digest(ctx, MD4_DIGEST_SIZE, result);
}
```

[↑ Back to docs](md4_c_docs.md)

### `md4_init`

```
{
  md4_init(ctx);
  return 1;
```

[↑ Back to docs](md4_c_docs.md)

### `md4_update`

```
{
  md4_update(ctx, size, data);
}
```

[↑ Back to docs](md4_c_docs.md)

### `meant`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md4_c_docs.md)

### `memcpy`

```
    if(size < available) {
      memcpy(&ctx->buffer[used], data, size);
      return;
```

[↑ Back to docs](md4_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](md4_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](md4_c_docs.md)

### `memset`

```
  if(available < 8) {
    memset(&ctx->buffer[used], 0, available);
    my_md4_body(ctx, ctx->buffer, 64);
```

[↑ Back to docs](md4_c_docs.md)

### `merely`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `modification`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `more`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md4_c_docs.md)

### `my_md4_body`

```
 */
static const void *my_md4_body(MD4_CTX *ctx,
                               const void *data, unsigned long size)
```

[↑ Back to docs](md4_c_docs.md)


## N

### `NOT`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md4_c_docs.md)

### `NO_MD4`

```
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
#else
```

[↑ Back to docs](md4_c_docs.md)

### `NULL`

```

  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md4_c_docs.md)

### `Nothing`

```
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
 * does not ...
```

[↑ Back to docs](md4_c_docs.md)

### `nettle`

```
#if defined(USE_GNUTLS)
#include <nettle/md4.h>
/* When OpenSSL or wolfSSL is available, we use their MD4 functions. */
```

[↑ Back to docs](md4_c_docs.md)

### `not`

```
#else
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
```

[↑ Back to docs](md4_c_docs.md)

### `null`

```
 * this attempt to disclaim copyright and place the software in the public
 * domain is deemed null and void, then the software is Copyright (c) 2001
...
```

[↑ Back to docs](md4_c_docs.md)


## O

### `OPENSSL_NO_MD4`

```
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
#else
```

[↑ Back to docs](md4_c_docs.md)

### `OPENSSL_VERSION_NUMBER`

```
#include <openssl/opensslv.h>
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecat...
```

[↑ Back to docs](md4_c_docs.md)

### `OpenSSL`

```
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecated */
#define OPENSSL_NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `older`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `one`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md4_c_docs.md)

### `openssl`

```
#ifdef USE_OPENSSL
#include <openssl/opensslv.h>
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
```

[↑ Back to docs](md4_c_docs.md)

### `opensslconf`

```
/* Cover also OPENSSL_NO_MD4 configured in openssl */
#include <openssl/opensslconf.h>
#endif
```

[↑ Back to docs](md4_c_docs.md)

### `opensslv`

```
#ifdef USE_OPENSSL
#include <openssl/opensslv.h>
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
```

[↑ Back to docs](md4_c_docs.md)

### `openwall`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `optimization`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md4_c_docs.md)

### `optimizations`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md4_c_docs.md)

### `optimized`

```
 *
 * F and G are optimized compared to their RFC 1320 definitions, with the
 * optimization for F borrowed from Colin Plumb's MD5 implementation.
```

[↑ Back to docs](md4_c_docs.md)

### `options`

```
#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
#define VOID_MD4_INIT
```

[↑ Back to docs](md4_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](md4_c_docs.md)

### `other`

```
#else
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
```

[↑ Back to docs](md4_c_docs.md)

### `output`

```

CURLcode Curl_md4it(unsigned char *output, const unsigned char *input,
                    const size_t len)
```

[↑ Back to docs](md4_c_docs.md)


## P

### `PROV_RSA_FULL`

```

  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md4_c_docs.md)

### `Peslyak`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Plumb`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](md4_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `people`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md4_c_docs.md)

### `permitted`

```
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md4_c_docs.md)

### `place`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In case...
```

[↑ Back to docs](md4_c_docs.md)

### `placed`

```
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In case...
```

[↑ Back to docs](md4_c_docs.md)

### `portability`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md4_c_docs.md)

### `possible`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md4_c_docs.md)

### `primary`

```
 *
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
```

[↑ Back to docs](md4_c_docs.md)

### `processes`

```
/*
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
```

[↑ Back to docs](md4_c_docs.md)

### `properly`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `properties`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `prototypes`

```
 * unsigned integer data type will do), there is no compile-time endianness
 * configuration, and the function prototypes match OpenSSL's. No code fro...
```

[↑ Back to docs](md4_c_docs.md)

### `ptr`

```
#define MD4_SET(n) \
        (*(MD4_u32plus *)(void *)&ptr[(n) * 4])
#define MD4_GET(n) \
```

[↑ Back to docs](md4_c_docs.md)

### `public`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)


## R

### `RFC`

```
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
 *
```

[↑ Back to docs](md4_c_docs.md)

### `RSA`

```

  if(!CryptAcquireContext(&ctx->hCryptProv, NULL, NULL, PROV_RSA_FULL,
                          CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](md4_c_docs.md)

### `Redistribution`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `Round`

```

/* Round 1 */
    MD4_STEP(MD4_F, a, b, c, d, MD4_SET(0), 3)
```

[↑ Back to docs](md4_c_docs.md)

### `reads`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `reduce`

```
 * It is meant to be fast, but not as fast as possible. Some known
 * optimizations are not included to reduce source code size and avoid
 * compile-t...
```

[↑ Back to docs](md4_c_docs.md)

### `released`

```
 * domain is deemed null and void, then the software is Copyright (c) 2001
 * Alexander Peslyak and it is hereby released to the general public under ...
```

[↑ Back to docs](md4_c_docs.md)

### `required`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)

### `requirements`

```
 * This processes one or more 64-byte data blocks, but does NOT update
 * the bit counters. There are no alignment requirements.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `result`

```

static void MD4_Final(unsigned char *result, MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `return`

```
  md4_init(ctx);
  return 1;
}
```

[↑ Back to docs](md4_c_docs.md)

### `reused`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)

### `rounds`

```
/*
 * The MD4 transformation for all three rounds.
 */
```

[↑ Back to docs](md4_c_docs.md)


## S

### `SET`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Security`

```
 *
 * This is an OpenSSL-compatible implementation of the RSA Data Security, Inc.
 * MD4 Message-Digest Algorithm (RFC 1320).
```

[↑ Back to docs](md4_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md4_c_docs.md)

### `Solar`

```
 * Author:
 * Alexander Peslyak, better known as Solar Designer <solar at openwall.com>
 *
```

[↑ Back to docs](md4_c_docs.md)

### `Some`

```
 * The primary goals of this implementation are portability and ease of use.
 * It is meant to be fast, but not as fast as possible. Some known
 * opt...
```

[↑ Back to docs](md4_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `saved_a`

```
  do {
    MD4_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md4_c_docs.md)

### `saved_b`

```
  do {
    MD4_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md4_c_docs.md)

### `saved_c`

```
  do {
    MD4_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md4_c_docs.md)

### `saved_d`

```
  do {
    MD4_u32plus saved_a, saved_b, saved_c, saved_d;

```

[↑ Back to docs](md4_c_docs.md)

### `saved_lo`

```
{
  MD4_u32plus saved_lo;
  unsigned long used;
```

[↑ Back to docs](md4_c_docs.md)

### `segment`

```
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
 *
```

[↑ Back to docs](md4_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `size`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)

### `size_t`

```
CURLcode Curl_md4it(unsigned char *output, const unsigned char *input,
                    const size_t len)
{
```

[↑ Back to docs](md4_c_docs.md)

### `sizeof`

```

  memset(ctx, 0, sizeof(*ctx));
}
```

[↑ Back to docs](md4_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `solar`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `source`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `static`

```

static int MD4_Init(MD4_CTX *ctx)
{
```

[↑ Back to docs](md4_c_docs.md)

### `stores`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `strdup`

```

#include "strdup.h"
#include "curl_md4.h"
```

[↑ Back to docs](md4_c_docs.md)

### `string`

```

#include <string.h>

```

[↑ Back to docs](md4_c_docs.md)

### `struct`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `support`

```
/* When no other crypto library is available, or the crypto library does not
 * support MD4, we use this code segment this implementation of it
 *
```

[↑ Back to docs](md4_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `There`

```
 *
 * There is ABSOLUTELY NO WARRANTY, express or implied.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `that`

```
 *
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wid...
```

[↑ Back to docs](md4_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `their`

```
#include <nettle/md4.h>
/* When OpenSSL or wolfSSL is available, we use their MD4 functions. */
#elif defined(USE_WOLFSSL) && !defined(WOLFSSL_NO_MD4)
```

[↑ Back to docs](md4_c_docs.md)

### `them`

```
/*
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
```

[↑ Back to docs](md4_c_docs.md)

### `then`

```
 * this attempt to disclaim copyright and place the software in the public
 * domain is deemed null and void, then the software is Copyright (c) 2001
...
```

[↑ Back to docs](md4_c_docs.md)

### `there`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)

### `three`

```
/*
 * The MD4 transformation for all three rounds.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `time`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `tolerate`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md4_c_docs.md)

### `transformation`

```
/*
 * The MD4 transformation for all three rounds.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `two`

```
 * Colin Plumb's implementation has been reused; this comment merely compares
 * the properties of the two independent implementations.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `type`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)

### `typedef`

```

typedef struct md4_ctx MD4_CTX;

```

[↑ Back to docs](md4_c_docs.md)


## U

### `USE_AMISSL`

```
#include <openssl/opensslv.h>
#if (OPENSSL_VERSION_NUMBER >= 0x30000000L) && !defined(USE_AMISSL)
/* OpenSSL 3.0.0 marks the MD4 functions as deprecat...
```

[↑ Back to docs](md4_c_docs.md)

### `USE_CURL_NTLM_CORE`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](md4_c_docs.md)

### `USE_GNUTLS`

```

#if defined(USE_GNUTLS)
#include <nettle/md4.h>
```

[↑ Back to docs](md4_c_docs.md)

### `USE_MBEDTLS`

```

#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
```

[↑ Back to docs](md4_c_docs.md)

### `USE_OPENSSL`

```

#ifdef USE_OPENSSL
#include <openssl/opensslv.h>
```

[↑ Back to docs](md4_c_docs.md)

### `USE_WIN32_CRYPTO`

```
#include <CommonCrypto/CommonDigest.h>
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](md4_c_docs.md)

### `USE_WOLFSSL`

```

#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
```

[↑ Back to docs](md4_c_docs.md)

### `unaligned`

```
 *
 * The check for little-endian architectures that tolerate unaligned
 * memory accesses is just an optimization. Nothing will break if it
```

[↑ Back to docs](md4_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `unsigned`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)

### `update`

```
{
  md4_update(ctx, size, data);
}
```

[↑ Back to docs](md4_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `used`

```
 * configuration, and the function prototypes match OpenSSL's. No code from
 * Colin Plumb's implementation has been reused; this comment merely compa...
```

[↑ Back to docs](md4_c_docs.md)


## V

### `VOID_MD4_INIT`

```
#include <wolfssl/options.h>
#define VOID_MD4_INIT
#ifdef NO_MD4
```

[↑ Back to docs](md4_c_docs.md)

### `version`

```
#ifdef USE_MBEDTLS
#include <mbedtls/version.h>
#if MBEDTLS_VERSION_NUMBER >= 0x03000000
```

[↑ Back to docs](md4_c_docs.md)

### `void`

```

static void MD4_Update(MD4_CTX *ctx, const void *data, unsigned long size)
{
```

[↑ Back to docs](md4_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md4_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](md4_c_docs.md)

### `WOLFSSL_NO_MD4`

```
#ifdef NO_MD4
#define WOLFSSL_NO_MD4
#endif
```

[↑ Back to docs](md4_c_docs.md)

### `When`

```
#include <nettle/md4.h>
/* When OpenSSL or wolfSSL is available, we use their MD4 functions. */
#elif defined(USE_WOLFSSL) && !defined(WOLFSSL_NO_MD4)
```

[↑ Back to docs](md4_c_docs.md)

### `warnless`

```
#include "curl_md4.h"
#include "warnless.h"

```

[↑ Back to docs](md4_c_docs.md)

### `was`

```
 *
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In c...
```

[↑ Back to docs](md4_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](md4_c_docs.md)

### `while`

```
    ptr += 64;
  } while(size -= 64);

```

[↑ Back to docs](md4_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](md4_c_docs.md)

### `wider`

```
 * This differs from Colin Plumb's older public domain implementation in that
 * no exactly 32-bit integer data type is required (any 32-bit or wider
...
```

[↑ Back to docs](md4_c_docs.md)

### `wiki`

```
 * Homepage:
 https://openwall.info/wiki/people/solar/software/public-domain-source-code/md4
 *
```

[↑ Back to docs](md4_c_docs.md)

### `will`

```
 * no exactly 32-bit integer data type is required (any 32-bit or wider
 * unsigned integer data type will do), there is no compile-time endianness
 *...
```

[↑ Back to docs](md4_c_docs.md)

### `wincrypt`

```
#elif defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
#elif(defined(USE_MBEDTLS) && defined(MBEDTLS_MD4_C))
```

[↑ Back to docs](md4_c_docs.md)

### `with`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `without`

```
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted.
```

[↑ Back to docs](md4_c_docs.md)

### `wolfssl`

```
#ifdef USE_WOLFSSL
#include <wolfssl/options.h>
#define VOID_MD4_INIT
```

[↑ Back to docs](md4_c_docs.md)

### `word`

```
 * SET reads 4 input bytes in little-endian byte order and stores them
 * in a properly aligned word in host byte order.
 *
```

[↑ Back to docs](md4_c_docs.md)

### `work`

```
 * memory accesses is just an optimization. Nothing will break if it
 * does not work.
 */
```

[↑ Back to docs](md4_c_docs.md)

### `written`

```
 *
 * This software was written by Alexander Peslyak in 2001. No copyright is
 * claimed, and the software is hereby placed in the public domain. In c...
```

[↑ Back to docs](md4_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](md4_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](md4_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
