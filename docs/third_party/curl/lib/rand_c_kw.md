# Keywords Index: rand.c

**Source:** `third_party/curl/lib/rand.c`
**Total Keywords:** 262

---


## A

### `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`

```
static const char alnum[] =
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";

```

[↑ Back to docs](rand_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rand_c_docs.md)

### `API`

```
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "weak"
...
```

[↑ Back to docs](rand_c_docs.md)

### `about`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `accessing`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `advapi32`

```
#  ifdef _MSC_VER
#    pragma comment(lib, "advapi32.lib")
#  endif
```

[↑ Back to docs](rand_c_docs.md)

### `alnum`

```
/*
 * Curl_rand_alnum() fills the 'rnd' buffer with a given 'num' size with random
 * alphanumerical chars PLUS a null-terminating byte.
```

[↑ Back to docs](rand_c_docs.md)

### `alnumspace`

```
  CURLcode result = CURLE_OK;
  const unsigned int alnumspace = sizeof(alnum) - 1;
  unsigned int r;
```

[↑ Back to docs](rand_c_docs.md)

### `alphanumerical`

```
 * Curl_rand_alnum() fills the 'rnd' buffer with a given 'num' size with random
 * alphanumerical chars PLUS a null-terminating byte.
 */
```

[↑ Back to docs](rand_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `arc4random`

```
  if(!seeded) {
    *rnd = (unsigned int)arc4random();
    return CURLE_OK;
```

[↑ Back to docs](rand_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](rand_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)


## B

### `BCRYPT_USE_SYSTEM_PREFERRED_RNG`

```
#  endif
#  ifndef BCRYPT_USE_SYSTEM_PREFERRED_RNG
#  define BCRYPT_USE_SYSTEM_PREFERRED_RNG 0x00000002
```

[↑ Back to docs](rand_c_docs.md)

### `BCryptGenRandom`

```
#if defined(HAVE_WIN_BCRYPTGENRANDOM)
  if(BCryptGenRandom(NULL, entropy, (ULONG)length,
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STAT...
```

[↑ Back to docs](rand_c_docs.md)

### `backend`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rand_c_docs.md)

### `bcrypt`

```
#  define HAVE_WIN_BCRYPTGENRANDOM
#  include <bcrypt.h>
#  ifdef _MSC_VER
```

[↑ Back to docs](rand_c_docs.md)

### `bit`

```
    unsigned int r;
    /* Return an unsigned 32-bit pseudo-random number. */
    r = randseed = randseed * 1103515245 + 12345;
```

[↑ Back to docs](rand_c_docs.md)

### `bool`

```
  static unsigned int randseed;
  static bool seeded = FALSE;

```

[↑ Back to docs](rand_c_docs.md)

### `buffer`

```
/*
 * Curl_rand() stores 'num' number of random unsigned characters in the buffer
 * 'rnd' points to.
```

[↑ Back to docs](rand_c_docs.md)

### `build`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `built`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `byte`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `CRYPT_SILENT`

```
    if(!CryptAcquireContext(&hCryptProv, NULL, NULL, PROV_RSA_FULL,
                            CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
      return CURL...
```

[↑ Back to docs](rand_c_docs.md)

### `CRYPT_VERIFYCONTEXT`

```
    if(!CryptAcquireContext(&hCryptProv, NULL, NULL, PROV_RSA_FULL,
                            CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
      return CURL...
```

[↑ Back to docs](rand_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
{
  CURLcode result = CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](rand_c_docs.md)

### `CURLE_FAILED_INIT`

```
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STATUS_SUCCESS)
    return CURLE_FAILED_INIT;

```

[↑ Back to docs](rand_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else
  return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](rand_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
#elif defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](rand_c_docs.md)

### `CURL_ENTROPY`

```
#ifdef DEBUGBUILD
  char *force_entropy = getenv("CURL_ENTROPY");
  if(force_entropy) {
```

[↑ Back to docs](rand_c_docs.md)

### `CURL_WINDOWS_APP`

```
#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600 && \
  !defined(CURL_WINDOWS_APP)
#  define HAVE_WIN_BCRYPTGENRANDOM
```

[↑ Back to docs](rand_c_docs.md)

### `CURLcode`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `CryptAcquireContext`

```

    if(!CryptAcquireContext(&hCryptProv, NULL, NULL, PROV_RSA_FULL,
                            CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](rand_c_docs.md)

### `CryptGenRandom`

```
#if defined(HAVE_WIN_BCRYPTGENRANDOM)
  if(BCryptGenRandom(NULL, entropy, (ULONG)length,
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STAT...
```

[↑ Back to docs](rand_c_docs.md)

### `CryptReleaseContext`

```
    if(!CryptGenRandom(hCryptProv, (DWORD)length, entropy)) {
      CryptReleaseContext(hCryptProv, 0UL);
      return CURLE_FAILED_INIT;
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_easy`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_hexencode`

```

  Curl_hexencode(buffer, num/2, rnd, num + 1);
  return result;
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_now`

```
  if(!seeded) {
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_rand`

```
/*
 * Curl_rand() stores 'num' number of random unsigned characters in the buffer
 * 'rnd' points to.
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_rand_alnum`

```
/*
 * Curl_rand_alnum() fills the 'rnd' buffer with a given 'num' size with random
 * alphanumerical chars PLUS a null-terminating byte.
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_rand_hex`

```
/*
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd...
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_ssl_random`

```
  /* data may be NULL! */
  result = Curl_ssl_random(data, (unsigned char *)rnd, sizeof(*rnd));
  if(result != CURLE_NOT_BUILT_IN)
```

[↑ Back to docs](rand_c_docs.md)

### `Curl_win32_random`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `cannot`

```
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `char`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `characters`

```
/*
 * Curl_rand() stores 'num' number of random unsigned characters in the buffer
 * 'rnd' points to.
```

[↑ Back to docs](rand_c_docs.md)

### `chars`

```
 * Curl_rand_alnum() fills the 'rnd' buffer with a given 'num' size with random
 * alphanumerical chars PLUS a null-terminating byte.
 */
```

[↑ Back to docs](rand_c_docs.md)

### `clen`

```
      size_t elen = strlen(force_entropy);
      size_t clen = sizeof(seed);
      size_t min = elen < clen ? elen : clen;
```

[↑ Back to docs](rand_c_docs.md)

### `close`

```
        seeded = TRUE;
      close(fd);
    }
```

[↑ Back to docs](rand_c_docs.md)

### `coming`

```
 *
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
```

[↑ Back to docs](rand_c_docs.md)

### `comment`

```
#  ifdef _MSC_VER
#    pragma comment(lib, "bcrypt.lib")
#  endif
```

[↑ Back to docs](rand_c_docs.md)

### `const`

```

static const char alnum[] =
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
```

[↑ Back to docs](rand_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rand_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `crypto`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `cryptographic`

```

  /* ---- non-cryptographic version following ---- */

```

[↑ Back to docs](rand_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](rand_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](rand_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](rand_c_docs.md)

### `curltime`

```
  if(!seeded) {
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
```

[↑ Back to docs](rand_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(num);

```

[↑ Back to docs](rand_c_docs.md)

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  char *force_entropy = getenv("CURL_ENTROPY");
```

[↑ Back to docs](rand_c_docs.md)

### `DEBUGF`

```
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "invalid buffer size with Curl_rand_hex"));
    r...
```

[↑ Back to docs](rand_c_docs.md)

### `DWORD`

```

    if(!CryptGenRandom(hCryptProv, (DWORD)length, entropy)) {
      CryptReleaseContext(hCryptProv, 0UL);
```

[↑ Back to docs](rand_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `data`

```
#include <curl/curl.h>
#include "urldata.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](rand_c_docs.md)

### `define`

```

#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600 && \
  !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](rand_c_docs.md)

### `defined`

```

#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600 && \
  !defined(CURL_WINDOWS_APP)
```

[↑ Back to docs](rand_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `digits`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rand_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)


## E

### `easy`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `elen`

```
      unsigned int seed = 0;
      size_t elen = strlen(force_entropy);
      size_t clen = sizeof(seed);
```

[↑ Back to docs](rand_c_docs.md)

### `elif`

```
#  endif
#elif defined(USE_WIN32_CRYPTO)
#  include <wincrypt.h>
```

[↑ Back to docs](rand_c_docs.md)

### `else`

```
  return CURLE_OK;
#else
  return CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](rand_c_docs.md)

### `endif`

```
#include <fcntl.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](rand_c_docs.md)

### `entropy`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `error`

```
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `escape`

```
#include "rand.h"
#include "escape.h"

```

[↑ Back to docs](rand_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `external`

```
 *
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
```

[↑ Back to docs](rand_c_docs.md)


## F

### `FALSE`

```
  static unsigned int randseed;
  static bool seeded = FALSE;

```

[↑ Back to docs](rand_c_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](rand_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rand_c_docs.md)

### `fills`

```
/*
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd...
```

[↑ Back to docs](rand_c_docs.md)

### `fits`

```
  if((num/2 >= sizeof(buffer)) || !(num&1)) {
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "in...
```

[↑ Back to docs](rand_c_docs.md)

### `following`

```

  /* ---- non-cryptographic version following ---- */

```

[↑ Back to docs](rand_c_docs.md)

### `for`

```
#ifdef DEBUGBUILD
  char *force_entropy = getenv("CURL_ENTROPY");
  if(force_entropy) {
```

[↑ Back to docs](rand_c_docs.md)

### `force_entropy`

```
#ifdef DEBUGBUILD
  char *force_entropy = getenv("CURL_ENTROPY");
  if(force_entropy) {
```

[↑ Back to docs](rand_c_docs.md)

### `from`

```
  if(!seeded) {
    /* if there is a random file to read a seed from, use it */
    int fd = open(RANDOM_FILE, O_RDONLY);
```

[↑ Back to docs](rand_c_docs.md)

### `function`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rand_c_docs.md)


## G

### `getenv`

```
#ifdef DEBUGBUILD
  char *force_entropy = getenv("CURL_ENTROPY");
  if(force_entropy) {
```

[↑ Back to docs](rand_c_docs.md)

### `given`

```
/*
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd...
```

[↑ Back to docs](rand_c_docs.md)


## H

### `HAVE_ARC4RANDOM`

```

#if defined(HAVE_ARC4RANDOM) && !defined(USE_OPENSSL)
  if(!seeded) {
```

[↑ Back to docs](rand_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](rand_c_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](rand_c_docs.md)

### `HAVE_WIN_BCRYPTGENRANDOM`

```
  !defined(CURL_WINDOWS_APP)
#  define HAVE_WIN_BCRYPTGENRANDOM
#  include <bcrypt.h>
```

[↑ Back to docs](rand_c_docs.md)

### `HCRYPTPROV`

```
  {
    HCRYPTPROV hCryptProv = 0;

```

[↑ Back to docs](rand_c_docs.md)

### `handle`

```
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
 *
```

[↑ Back to docs](rand_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `hexadecimal`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rand_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rand_c_docs.md)

### `ifdef`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](rand_c_docs.md)

### `ifndef`

```
#  endif
#  ifndef BCRYPT_USE_SYSTEM_PREFERRED_RNG
#  define BCRYPT_USE_SYSTEM_PREFERRED_RNG 0x00000002
```

[↑ Back to docs](rand_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `in`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](rand_c_docs.md)

### `inet`

```
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
#endif
```

[↑ Back to docs](rand_c_docs.md)

### `infof`

```
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)no...
```

[↑ Back to docs](rand_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](rand_c_docs.md)

### `into`

```
    if(fd > -1) {
      /* read random data into the randseed variable */
      ssize_t nread = read(fd, &randseed, sizeof(randseed));
```

[↑ Back to docs](rand_c_docs.md)

### `invalid`

```
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "invalid buffer size with Curl_rand_hex"));
    r...
```

[↑ Back to docs](rand_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rand_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rand_c_docs.md)

### `lacks`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rand_c_docs.md)

### `left`

```
    unsigned int r;
    size_t left = num < sizeof(unsigned int) ? num : sizeof(unsigned int);

```

[↑ Back to docs](rand_c_docs.md)

### `length`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `lib`

```
#  ifdef _MSC_VER
#    pragma comment(lib, "bcrypt.lib")
#  endif
```

[↑ Back to docs](rand_c_docs.md)

### `libcurl`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](rand_c_docs.md)

### `local`

```
  if((num/2 >= sizeof(buffer)) || !(num&1)) {
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "in...
```

[↑ Back to docs](rand_c_docs.md)


## M

### `make`

```
  if((num/2 >= sizeof(buffer)) || !(num&1)) {
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "in...
```

[↑ Back to docs](rand_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `memcpy`

```
      size_t min = elen < clen ? elen : clen;
      memcpy((char *)&seed, force_entropy, min);
      randseed = ntohl(seed);
```

[↑ Back to docs](rand_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](rand_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](rand_c_docs.md)

### `memset`

```
{
  memset(entropy, 0, length);

```

[↑ Back to docs](rand_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `min`

```
      size_t clen = sizeof(seed);
      size_t min = elen < clen ? elen : clen;
      memcpy((char *)&seed, force_entropy, min);
```

[↑ Back to docs](rand_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `must`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)


## N

### `NOTE`

```
 *
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
```

[↑ Back to docs](rand_c_docs.md)

### `NTSTATUS`

```
#  ifndef STATUS_SUCCESS
#  define STATUS_SUCCESS ((NTSTATUS)0x00000000L)
#  endif
```

[↑ Back to docs](rand_c_docs.md)

### `NULL`

```
#if defined(HAVE_WIN_BCRYPTGENRANDOM)
  if(BCryptGenRandom(NULL, entropy, (ULONG)length,
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STAT...
```

[↑ Back to docs](rand_c_docs.md)

### `non`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `now`

```
  if(!seeded) {
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
```

[↑ Back to docs](rand_c_docs.md)

### `nread`

```
      /* read random data into the randseed variable */
      ssize_t nread = read(fd, &randseed, sizeof(randseed));
      if(nread == sizeof(randseed...
```

[↑ Back to docs](rand_c_docs.md)

### `ntohl`

```
      memcpy((char *)&seed, force_entropy, min);
      randseed = ntohl(seed);
      seeded = TRUE;
```

[↑ Back to docs](rand_c_docs.md)

### `null`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `num`

```
    unsigned int r;
    /* Return an unsigned 32-bit pseudo-random number. */
    r = randseed = randseed * 1103515245 + 12345;
```

[↑ Back to docs](rand_c_docs.md)

### `number`

```
    unsigned int r;
    /* Return an unsigned 32-bit pseudo-random number. */
    r = randseed = randseed * 1103515245 + 12345;
```

[↑ Back to docs](rand_c_docs.md)


## O

### `O_RDONLY`

```
    /* if there is a random file to read a seed from, use it */
    int fd = open(RANDOM_FILE, O_RDONLY);
    if(fd > -1) {
```

[↑ Back to docs](rand_c_docs.md)

### `odd`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `offers`

```
 *
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
```

[↑ Back to docs](rand_c_docs.md)

### `one`

```

  num--; /* save one for null-termination */

```

[↑ Back to docs](rand_c_docs.md)

### `only`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `open`

```
    /* if there is a random file to read a seed from, use it */
    int fd = open(RANDOM_FILE, O_RDONLY);
    if(fd > -1) {
```

[↑ Back to docs](rand_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rand_c_docs.md)

### `otherwise`

```
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return result */
    return result;
```

[↑ Back to docs](rand_c_docs.md)


## P

### `PLUS`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `PROV_RSA_FULL`

```

    if(!CryptAcquireContext(&hCryptProv, NULL, NULL, PROV_RSA_FULL,
                            CRYPT_VERIFYCONTEXT | CRYPT_SILENT))
```

[↑ Back to docs](rand_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](rand_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `passed`

```
 *
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
```

[↑ Back to docs](rand_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rand_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rand_c_docs.md)

### `points`

```
 * Curl_rand() stores 'num' number of random unsigned characters in the buffer
 * 'rnd' points to.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `pragma`

```
#  ifdef _MSC_VER
#    pragma comment(lib, "bcrypt.lib")
#  endif
```

[↑ Back to docs](rand_c_docs.md)

### `proper`

```
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "weak"
...
```

[↑ Back to docs](rand_c_docs.md)

### `provide`

```
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `pseudo`

```
    unsigned int r;
    /* Return an unsigned 32-bit pseudo-random number. */
    r = randseed = randseed * 1103515245 + 12345;
```

[↑ Back to docs](rand_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)


## R

### `RANDOM_FILE`

```

#if defined(RANDOM_FILE) && !defined(_WIN32)
  if(!seeded) {
```

[↑ Back to docs](rand_c_docs.md)

### `Return`

```
    unsigned int r;
    /* Return an unsigned 32-bit pseudo-random number. */
    r = randseed = randseed * 1103515245 + 12345;
```

[↑ Back to docs](rand_c_docs.md)

### `rand`

```
#include "timeval.h"
#include "rand.h"
#include "escape.h"
```

[↑ Back to docs](rand_c_docs.md)

### `randit`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `random`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `randseed`

```
  CURLcode result = CURLE_OK;
  static unsigned int randseed;
  static bool seeded = FALSE;
```

[↑ Back to docs](rand_c_docs.md)

### `read`

```
  if(!seeded) {
    /* if there is a random file to read a seed from, use it */
    int fd = open(RANDOM_FILE, O_RDONLY);
```

[↑ Back to docs](rand_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  static unsigned int randseed;
```

[↑ Back to docs](rand_c_docs.md)

### `return`

```
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STATUS_SUCCESS)
    return CURLE_FAILED_INIT;

```

[↑ Back to docs](rand_c_docs.md)

### `rnd`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `rustls`

```
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "weak"
...
```

[↑ Back to docs](rand_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rand_c_docs.md)

### `STATUS_SUCCESS`

```
#  endif
#  ifndef STATUS_SUCCESS
#  define STATUS_SUCCESS ((NTSTATUS)0x00000000L)
```

[↑ Back to docs](rand_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rand_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `save`

```

  num--; /* save one for null-termination */

```

[↑ Back to docs](rand_c_docs.md)

### `scan`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `seed`

```
  CURLcode result = CURLE_OK;
  static unsigned int randseed;
  static bool seeded = FALSE;
```

[↑ Back to docs](rand_c_docs.md)

### `seeded`

```
  static unsigned int randseed;
  static bool seeded = FALSE;

```

[↑ Back to docs](rand_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `sendf`

```
#include "vtls/vtls.h"
#include "sendf.h"
#include "timeval.h"
```

[↑ Back to docs](rand_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `silences`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `size`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `size_t`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `sizeof`

```
      size_t elen = strlen(force_entropy);
      size_t clen = sizeof(seed);
      size_t min = elen < clen ? elen : clen;
```

[↑ Back to docs](rand_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `ssize_t`

```
      /* read random data into the randseed variable */
      ssize_t nread = read(fd, &randseed, sizeof(randseed));
      if(nread == sizeof(randseed...
```

[↑ Back to docs](rand_c_docs.md)

### `static`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `stores`

```
/*
 * Curl_rand() stores 'num' number of random unsigned characters in the buffer
 * 'rnd' points to.
```

[↑ Back to docs](rand_c_docs.md)

### `strlen`

```
      unsigned int seed = 0;
      size_t elen = strlen(force_entropy);
      size_t clen = sizeof(seed);
```

[↑ Back to docs](rand_c_docs.md)

### `strong`

```
 *
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
```

[↑ Back to docs](rand_c_docs.md)

### `struct`

```

static CURLcode randit(struct Curl_easy *data, unsigned int *rnd)
{
```

[↑ Back to docs](rand_c_docs.md)

### `support`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `sure`

```
  if((num/2 >= sizeof(buffer)) || !(num&1)) {
    /* make sure it fits in the local buffer and that it is an odd number! */
    DEBUGF(infof(data, "in...
```

[↑ Back to docs](rand_c_docs.md)


## T

### `TLS`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `TRUE`

```
      randseed = ntohl(seed);
      seeded = TRUE;
    }
```

[↑ Back to docs](rand_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `terminating`

```
 * Curl_rand_hex() fills the 'rnd' buffer with a given 'num' size with random
 * hexadecimal digits PLUS a null-terminating byte. It must be an odd nu...
```

[↑ Back to docs](rand_c_docs.md)

### `termination`

```

  num--; /* save one for null-termination */

```

[↑ Back to docs](rand_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `that`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `there`

```
  if(result != CURLE_NOT_BUILT_IN)
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return re...
```

[↑ Back to docs](rand_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)

### `timeval`

```
#include "sendf.h"
#include "timeval.h"
#include "rand.h"
```

[↑ Back to docs](rand_c_docs.md)

### `tv_sec`

```
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)now.tv_sec;
    randseed = randseed * 11...
```

[↑ Back to docs](rand_c_docs.md)

### `tv_usec`

```
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)now.tv_sec;
    randseed = randseed * 11...
```

[↑ Back to docs](rand_c_docs.md)


## U

### `UINT_MAX`

```
        return result;
    } while(r >= (UINT_MAX - UINT_MAX % alnumspace));

```

[↑ Back to docs](rand_c_docs.md)

### `ULONG`

```
#if defined(HAVE_WIN_BCRYPTGENRANDOM)
  if(BCryptGenRandom(NULL, entropy, (ULONG)length,
                     BCRYPT_USE_SYSTEM_PREFERRED_RNG) != STAT...
```

[↑ Back to docs](rand_c_docs.md)

### `USE_OPENSSL`

```

#if defined(HAVE_ARC4RANDOM) && !defined(USE_OPENSSL)
  if(!seeded) {
```

[↑ Back to docs](rand_c_docs.md)

### `USE_WIN32_CRYPTO`

```
#  endif
#elif defined(USE_WIN32_CRYPTO)
#  include <wincrypt.h>
```

[↑ Back to docs](rand_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `uninitialized`

```
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
  memset(buffer, 0, sizeof(buffer));
```

[↑ Back to docs](rand_c_docs.md)

### `unsigned`

```

CURLcode Curl_win32_random(unsigned char *entropy, size_t length)
{
```

[↑ Back to docs](rand_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](rand_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `using`

```
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)no...
```

[↑ Back to docs](rand_c_docs.md)


## V

### `values`

```
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
 *
```

[↑ Back to docs](rand_c_docs.md)

### `variable`

```
    if(fd > -1) {
      /* read random data into the randseed variable */
      ssize_t nread = read(fd, &randseed, sizeof(randseed));
```

[↑ Back to docs](rand_c_docs.md)

### `version`

```
    /* only if there is no random function in the TLS backend do the non crypto
       version, otherwise return result */
    return result;
```

[↑ Back to docs](rand_c_docs.md)

### `vtls`

```
#include "urldata.h"
#include "vtls/vtls.h"
#include "sendf.h"
```

[↑ Back to docs](rand_c_docs.md)


## W

### `WARNING`

```
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)no...
```

[↑ Back to docs](rand_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rand_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rand_c_docs.md)

### `When`

```
 *
 * When built *with* TLS support and a backend that offers strong random, it
 * will return error if it cannot provide strong random values.
```

[↑ Back to docs](rand_c_docs.md)

### `warning`

```
#ifdef __clang_analyzer__
  /* This silences a scan-build warning about accessing this buffer with
     uninitialized memory. */
```

[↑ Back to docs](rand_c_docs.md)

### `weak`

```
    struct curltime now = Curl_now();
    infof(data, "WARNING: using weak random seed");
    randseed += (unsigned int)now.tv_usec + (unsigned int)no...
```

[↑ Back to docs](rand_c_docs.md)

### `when`

```
 *
 * NOTE: 'data' may be passed in as NULL when coming from external API without
 * easy handle!
```

[↑ Back to docs](rand_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rand_c_docs.md)

### `while`

```

  while(num) {
    unsigned int r;
```

[↑ Back to docs](rand_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rand_c_docs.md)

### `will`

```
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "weak"
...
```

[↑ Back to docs](rand_c_docs.md)

### `wincrypt`

```
#elif defined(USE_WIN32_CRYPTO)
#  include <wincrypt.h>
#  ifdef _MSC_VER
```

[↑ Back to docs](rand_c_docs.md)

### `with`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)

### `without`

```
 *
 * If libcurl is built without TLS support or with a TLS backend that lacks a
 * proper random API (rustls or mbedTLS), this function will use "wea...
```

[↑ Back to docs](rand_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rand_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rand_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
