# Keywords Index: hmac.c

**Source:** `third_party/curl/lib/hmac.c`
**Total Keywords:** 184

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hmac_c_docs.md)

### `AWS`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](hmac_c_docs.md)

### `Authentication`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `algorithm`

```
/*
 * Generic HMAC algorithm.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `any`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## B

### `based`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hmac_c_docs.md)

### `buffer`

```
 * datalen    [in]     - The length of the data.
 * output     [in/out] - The output buffer.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](hmac_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctxt)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](hmac_c_docs.md)

### `CURL_DISABLE_AWS`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](hmac_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](hmac_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_hmacit(const struct HMAC_params *hashparams,
                     const unsigned char *key, const size_t keylen,
```

[↑ Back to docs](hmac_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `Create`

```

  /* Create HMAC context. */
  i = sizeof(*ctxt) + 2 * hashparams->hmac_ctxtsize +
```

[↑ Back to docs](hmac_c_docs.md)

### `Curl_HMAC_MD5`

```
 *
 * hashparams [in]     - The hash function (Curl_HMAC_MD5).
 * key        [in]     - The key to use.
```

[↑ Back to docs](hmac_c_docs.md)

### `Curl_HMAC_final`

```

int Curl_HMAC_final(struct HMAC_context *ctxt, unsigned char *result)
{
```

[↑ Back to docs](hmac_c_docs.md)

### `Curl_HMAC_init`

```
struct HMAC_context *
Curl_HMAC_init(const struct HMAC_params *hashparams,
               const unsigned char *key,
```

[↑ Back to docs](hmac_c_docs.md)

### `Curl_HMAC_update`

```

int Curl_HMAC_update(struct HMAC_context *ctxt,
                     const unsigned char *data,
```

[↑ Back to docs](hmac_c_docs.md)

### `Curl_hmacit`

```
/*
 * Curl_hmacit()
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `calculation`

```
{
  /* Update first hash calculation. */
  (*ctxt->hmac_hash->hmac_hupdate)(ctxt->hmac_hashctxt1, data, len);
```

[↑ Back to docs](hmac_c_docs.md)

### `called`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `challenge`

```

  /* Update the digest with the given challenge */
  Curl_HMAC_update(ctxt, data, curlx_uztoui(datalen));
```

[↑ Back to docs](hmac_c_docs.md)

### `char`

```

static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;
```

[↑ Back to docs](hmac_c_docs.md)

### `computation`

```
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation co...
```

[↑ Back to docs](hmac_c_docs.md)

### `computes`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `computing`

```
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation co...
```

[↑ Back to docs](hmac_c_docs.md)

### `const`

```

static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;
```

[↑ Back to docs](hmac_c_docs.md)

### `context`

```
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation co...
```

[↑ Back to docs](hmac_c_docs.md)

### `contexts`

```

  /* Prime the two hash contexts with the modified key. */
  (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
```

[↑ Back to docs](hmac_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hmac_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `ctxt`

```
  size_t i;
  struct HMAC_context *ctxt;
  unsigned char *hkey;
```

[↑ Back to docs](hmac_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `curl_hmac`

```

#include "curl_hmac.h"
#include "curl_memory.h"
```

[↑ Back to docs](hmac_c_docs.md)

### `curl_memory`

```
#include "curl_hmac.h"
#include "curl_memory.h"
#include "warnless.h"
```

[↑ Back to docs](hmac_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hmac_c_docs.md)

### `curlx_uztoui`

```
  struct HMAC_context *ctxt =
    Curl_HMAC_init(hashparams, key, curlx_uztoui(keylen));

```

[↑ Back to docs](hmac_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `Done`

```

  /* Done, return pointer to HMAC context. */
  return ctxt;
```

[↑ Back to docs](hmac_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `data`

```
int Curl_HMAC_update(struct HMAC_context *ctxt,
                     const unsigned char *data,
                     unsigned int len)
```

[↑ Back to docs](hmac_c_docs.md)

### `datalen`

```
 * data       [in]     - The data to encrypt.
 * datalen    [in]     - The length of the data.
 * output     [in/out] - The output buffer.
```

[↑ Back to docs](hmac_c_docs.md)

### `defined`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](hmac_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `digest`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `digests`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hmac_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `dynamically`

```
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation co...
```

[↑ Back to docs](hmac_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `encrypt`

```
 * keylen     [in]     - The length of the key.
 * data       [in]     - The data to encrypt.
 * datalen    [in]     - The length of the data.
```

[↑ Back to docs](hmac_c_docs.md)

### `endif`

```

#endif /* Using NTLM (without SSPI) or AWS */

```

[↑ Back to docs](hmac_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## F

### `Finalise`

```

  /* Finalise the digest */
  Curl_HMAC_final(ctxt, output);
```

[↑ Back to docs](hmac_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `first`

```
{
  /* Update first hash calculation. */
  (*ctxt->hmac_hash->hmac_hupdate)(ctxt->hmac_hashctxt1, data, len);
```

[↑ Back to docs](hmac_c_docs.md)

### `for`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `free`

```
  (*hashparams->hmac_hfinal)(result, ctxt->hmac_hashctxt2);
  free((char *) ctxt);
  return 0;
```

[↑ Back to docs](hmac_c_docs.md)

### `function`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## G

### `Generic`

```
/*
 * Generic HMAC algorithm.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `generate`

```
 *
 * This is used to generate a HMAC hash, for the specified input data, given
 * the specified hash function and key.
```

[↑ Back to docs](hmac_c_docs.md)

### `get`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `given`

```
 *
 * This is used to generate a HMAC hash, for the specified input data, given
 * the specified hash function and key.
```

[↑ Back to docs](hmac_c_docs.md)


## H

### `HMAC`

```
/*
 * Generic HMAC algorithm.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `HMAC_context`

```

struct HMAC_context *
Curl_HMAC_init(const struct HMAC_params *hashparams,
```

[↑ Back to docs](hmac_c_docs.md)

### `HMAC_params`

```
struct HMAC_context *
Curl_HMAC_init(const struct HMAC_params *hashparams,
               const unsigned char *key,
```

[↑ Back to docs](hmac_c_docs.md)

### `Hashing`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `hash`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `hashparams`

```
struct HMAC_context *
Curl_HMAC_init(const struct HMAC_params *hashparams,
               const unsigned char *key,
```

[↑ Back to docs](hmac_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `hkey`

```
  struct HMAC_context *ctxt;
  unsigned char *hkey;
  unsigned char b;
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_ctxtsize`

```
  /* Create HMAC context. */
  i = sizeof(*ctxt) + 2 * hashparams->hmac_ctxtsize +
    hashparams->hmac_resultlen;
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hash`

```

  ctxt->hmac_hash = hashparams;
  ctxt->hmac_hashctxt1 = (void *) (ctxt + 1);
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hashctxt1`

```
  ctxt->hmac_hash = hashparams;
  ctxt->hmac_hashctxt1 = (void *) (ctxt + 1);
  ctxt->hmac_hashctxt2 = (void *) ((char *) ctxt->hmac_hashctxt1 +
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hashctxt2`

```
  ctxt->hmac_hashctxt1 = (void *) (ctxt + 1);
  ctxt->hmac_hashctxt2 = (void *) ((char *) ctxt->hmac_hashctxt1 +
      hashparams->hmac_ctxtsize);
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hfinal`

```
    hkey = (unsigned char *) ctxt->hmac_hashctxt2 + hashparams->hmac_ctxtsize;
    (*hashparams->hmac_hfinal)(hkey, ctxt->hmac_hashctxt1);
    key = h...
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hinit`

```
  if(keylen > hashparams->hmac_maxkeylen) {
    (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
    (*hashparams->hmac_hupdate)(ctxt->hmac_hashctxt1,...
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_hupdate`

```
    (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
    (*hashparams->hmac_hupdate)(ctxt->hmac_hashctxt1, key, keylen);
    hkey = (unsigned char *) ...
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_ipad`

```

static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_maxkeylen`

```
  /* If the key is too long, replace it by its hash digest. */
  if(keylen > hashparams->hmac_maxkeylen) {
    (*hashparams->hmac_hinit)(ctxt->hmac_ha...
```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_opad`

```
static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;

```

[↑ Back to docs](hmac_c_docs.md)

### `hmac_resultlen`

```
  i = sizeof(*ctxt) + 2 * hashparams->hmac_ctxtsize +
    hashparams->hmac_resultlen;
  ctxt = malloc(i);
```

[↑ Back to docs](hmac_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](hmac_c_docs.md)

### `initialization`

```
 * and computing procedures are setup dynamically at HMAC computation context
 * initialization.
 */
```

[↑ Back to docs](hmac_c_docs.md)

### `input`

```
 *
 * This is used to generate a HMAC hash, for the specified input data, given
 * the specified hash function and key.
```

[↑ Back to docs](hmac_c_docs.md)

### `int`

```
               const unsigned char *key,
               unsigned int keylen)
{
```

[↑ Back to docs](hmac_c_docs.md)

### `its`

```

  /* If the key is too long, replace it by its hash digest. */
  if(keylen > hashparams->hmac_maxkeylen) {
```

[↑ Back to docs](hmac_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `Keyed`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `key`

```
Curl_HMAC_init(const struct HMAC_params *hashparams,
               const unsigned char *key,
               unsigned int keylen)
```

[↑ Back to docs](hmac_c_docs.md)

### `keylen`

```
               const unsigned char *key,
               unsigned int keylen)
{
```

[↑ Back to docs](hmac_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `last`

```

/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](hmac_c_docs.md)

### `len`

```
               const unsigned char *key,
               unsigned int keylen)
{
```

[↑ Back to docs](hmac_c_docs.md)

### `length`

```
 * key        [in]     - The key to use.
 * keylen     [in]     - The length of the key.
 * data       [in]     - The data to encrypt.
```

[↑ Back to docs](hmac_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `long`

```

  /* If the key is too long, replace it by its hash digest. */
  if(keylen > hashparams->hmac_maxkeylen) {
```

[↑ Back to docs](hmac_c_docs.md)


## M

### `Message`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `malloc`

```
    hashparams->hmac_resultlen;
  ctxt = malloc(i);

```

[↑ Back to docs](hmac_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](hmac_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `modified`

```

  /* Prime the two hash contexts with the modified key. */
  (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
```

[↑ Back to docs](hmac_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `module`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)


## N

### `NTLM`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](hmac_c_docs.md)

### `not`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `null`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)


## O

### `only`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `out`

```
 * datalen    [in]     - The length of the data.
 * output     [in/out] - The output buffer.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `output`

```
 * datalen    [in]     - The length of the data.
 * output     [in/out] - The output buffer.
 *
```

[↑ Back to docs](hmac_c_docs.md)


## P

### `Parameters`

```
 *
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation...
```

[↑ Back to docs](hmac_c_docs.md)

### `Prime`

```

  /* Prime the two hash contexts with the modified key. */
  (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
```

[↑ Back to docs](hmac_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](hmac_c_docs.md)

### `parameter`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hmac_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hmac_c_docs.md)

### `pointer`

```

  /* Done, return pointer to HMAC context. */
  return ctxt;
```

[↑ Back to docs](hmac_c_docs.md)

### `procedures`

```
 *   This module computes HMAC digests based on any hash function. Parameters
 * and computing procedures are setup dynamically at HMAC computation co...
```

[↑ Back to docs](hmac_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)


## R

### `RFC2104`

```
 *
 * RFC2104 Keyed-Hashing for Message Authentication
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](hmac_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `release`

```

  /* Do not get result if called with a null parameter: only release
     storage. */
```

[↑ Back to docs](hmac_c_docs.md)

### `replace`

```

  /* If the key is too long, replace it by its hash digest. */
  if(keylen > hashparams->hmac_maxkeylen) {
```

[↑ Back to docs](hmac_c_docs.md)

### `result`

```
  i = sizeof(*ctxt) + 2 * hashparams->hmac_ctxtsize +
    hashparams->hmac_resultlen;
  ctxt = malloc(i);
```

[↑ Back to docs](hmac_c_docs.md)

### `return`

```
  if(!ctxt)
    return ctxt;

```

[↑ Back to docs](hmac_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `SSPI`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](hmac_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hmac_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](hmac_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `size_t`

```
{
  size_t i;
  struct HMAC_context *ctxt;
```

[↑ Back to docs](hmac_c_docs.md)

### `sizeof`

```
  /* Create HMAC context. */
  i = sizeof(*ctxt) + 2 * hashparams->hmac_ctxtsize +
    hashparams->hmac_resultlen;
```

[↑ Back to docs](hmac_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `specified`

```
 *
 * This is used to generate a HMAC hash, for the specified input data, given
 * the specified hash function and key.
```

[↑ Back to docs](hmac_c_docs.md)

### `static`

```

static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;
```

[↑ Back to docs](hmac_c_docs.md)

### `storage`

```
  /* Do not get result if called with a null parameter: only release
     storage. */

```

[↑ Back to docs](hmac_c_docs.md)

### `struct`

```

struct HMAC_context *
Curl_HMAC_init(const struct HMAC_params *hashparams,
```

[↑ Back to docs](hmac_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](hmac_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)

### `too`

```

  /* If the key is too long, replace it by its hash digest. */
  if(keylen > hashparams->hmac_maxkeylen) {
```

[↑ Back to docs](hmac_c_docs.md)

### `two`

```

  /* Prime the two hash contexts with the modified key. */
  (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
```

[↑ Back to docs](hmac_c_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](hmac_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)
```

[↑ Back to docs](hmac_c_docs.md)

### `Update`

```
{
  /* Update first hash calculation. */
  (*ctxt->hmac_hash->hmac_hupdate)(ctxt->hmac_hashctxt1, data, len);
```

[↑ Back to docs](hmac_c_docs.md)

### `Using`

```

#endif /* Using NTLM (without SSPI) or AWS */

```

[↑ Back to docs](hmac_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](hmac_c_docs.md)

### `unsigned`

```

static const unsigned char hmac_ipad = 0x36;
static const unsigned char hmac_opad = 0x5C;
```

[↑ Back to docs](hmac_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `used`

```
 *
 * This is used to generate a HMAC hash, for the specified input data, given
 * the specified hash function and key.
```

[↑ Back to docs](hmac_c_docs.md)


## V

### `void`

```
  ctxt->hmac_hash = hashparams;
  ctxt->hmac_hashctxt1 = (void *) (ctxt + 1);
  ctxt->hmac_hashctxt2 = (void *) ((char *) ctxt->hmac_hashctxt1 +
```

[↑ Back to docs](hmac_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hmac_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](hmac_c_docs.md)

### `warnless`

```
#include "curl_memory.h"
#include "warnless.h"

```

[↑ Back to docs](hmac_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](hmac_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](hmac_c_docs.md)

### `with`

```

  /* Prime the two hash contexts with the modified key. */
  (*hashparams->hmac_hinit)(ctxt->hmac_hashctxt1);
```

[↑ Back to docs](hmac_c_docs.md)

### `without`

```

#endif /* Using NTLM (without SSPI) or AWS */

```

[↑ Back to docs](hmac_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](hmac_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](hmac_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
