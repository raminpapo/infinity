# Keywords Index: cram.c

**Source:** `third_party/curl/lib/vauth/cram.c`
**Total Keywords:** 134

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cram_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `aprintf`

```
  /* Generate the response */
  response = aprintf(
    "%s %02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x%02x",
```

[↑ Back to docs](cram_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `authentication`

```
 *
 * RFC2195 CRAM-MD5 authentication
 *
```

[↑ Back to docs](cram_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cram_c_docs.md)

### `bufref`

```
 */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
```

[↑ Back to docs](cram_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `CRAM`

```
 *
 * RFC2195 CRAM-MD5 authentication
 *
```

[↑ Back to docs](cram_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cram_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctxt)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](cram_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#ifndef CURL_DISABLE_DIGEST_AUTH

```

[↑ Back to docs](cram_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
```

[↑ Back to docs](cram_c_docs.md)

### `Compute`

```

  /* Compute the digest using the password as the key */
  ctxt = Curl_HMAC_init(Curl_HMAC_MD5,
```

[↑ Back to docs](cram_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_HMAC_MD5`

```
  /* Compute the digest using the password as the key */
  ctxt = Curl_HMAC_init(Curl_HMAC_MD5,
                        (const unsigned char *) passwd...
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_HMAC_final`

```
  /* Finalise the digest */
  Curl_HMAC_final(ctxt, digest);

```

[↑ Back to docs](cram_c_docs.md)

### `Curl_HMAC_init`

```
  /* Compute the digest using the password as the key */
  ctxt = Curl_HMAC_init(Curl_HMAC_MD5,
                        (const unsigned char *) passwd...
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_HMAC_update`

```
  if(Curl_bufref_len(chlg))
    Curl_HMAC_update(ctxt, Curl_bufref_ptr(chlg),
                     curlx_uztoui(Curl_bufref_len(chlg)));
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_auth_create_cram_md5_message`

```
/*
 * Curl_auth_create_cram_md5_message()
 *
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_bufref_len`

```
  /* Update the digest with the given challenge */
  if(Curl_bufref_len(chlg))
    Curl_HMAC_update(ctxt, Curl_bufref_ptr(chlg),
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_bufref_ptr`

```
  if(Curl_bufref_len(chlg))
    Curl_HMAC_update(ctxt, Curl_bufref_ptr(chlg),
                     curlx_uztoui(Curl_bufref_len(chlg)));
```

[↑ Back to docs](cram_c_docs.md)

### `Curl_bufref_set`

```

  Curl_bufref_set(out, response, strlen(response), curl_free);
  return CURLE_OK;
```

[↑ Back to docs](cram_c_docs.md)

### `challenge`

```
 *
 * chlg    [in]     - The challenge.
 * userp   [in]     - The username.
```

[↑ Back to docs](cram_c_docs.md)

### `char`

```
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
                  ...
```

[↑ Back to docs](cram_c_docs.md)

### `chlg`

```
 *
 * chlg    [in]     - The challenge.
 * userp   [in]     - The username.
```

[↑ Back to docs](cram_c_docs.md)

### `const`

```
 */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
```

[↑ Back to docs](cram_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cram_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `ctxt`

```
{
  struct HMAC_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
```

[↑ Back to docs](cram_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `curl_free`

```

  Curl_bufref_set(out, response, strlen(response), curl_free);
  return CURLE_OK;
```

[↑ Back to docs](cram_c_docs.md)

### `curl_hmac`

```
#include "vauth/vauth.h"
#include "curl_hmac.h"
#include "curl_md5.h"
```

[↑ Back to docs](cram_c_docs.md)

### `curl_md5`

```
#include "curl_hmac.h"
#include "curl_md5.h"
#include "warnless.h"
```

[↑ Back to docs](cram_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](cram_c_docs.md)

### `curl_printf`

```
#include "warnless.h"
#include "curl_printf.h"

```

[↑ Back to docs](cram_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](cram_c_docs.md)

### `curlx_uztoui`

```
                        (const unsigned char *) passwdp,
                        curlx_uztoui(strlen(passwdp)));
  if(!ctxt)
```

[↑ Back to docs](cram_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `digest`

```
  struct HMAC_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
  char *response;
```

[↑ Back to docs](cram_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cram_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `endif`

```

#endif /* !CURL_DISABLE_DIGEST_AUTH */

```

[↑ Back to docs](cram_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cram_c_docs.md)


## F

### `Finalise`

```

  /* Finalise the digest */
  Curl_HMAC_final(ctxt, digest);
```

[↑ Back to docs](cram_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](cram_c_docs.md)

### `for`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cram_c_docs.md)


## G

### `Generate`

```

  /* Generate the response */
  response = aprintf(
```

[↑ Back to docs](cram_c_docs.md)

### `generate`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `given`

```

  /* Update the digest with the given challenge */
  if(Curl_bufref_len(chlg))
```

[↑ Back to docs](cram_c_docs.md)


## H

### `HMAC_context`

```
{
  struct HMAC_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
```

[↑ Back to docs](cram_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cram_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cram_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_DIGEST_AUTH

```

[↑ Back to docs](cram_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](cram_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `key`

```

  /* Compute the digest using the password as the key */
  ctxt = Curl_HMAC_init(Curl_HMAC_MD5,
```

[↑ Back to docs](cram_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cram_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](cram_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)


## M

### `MD5`

```
 *
 * RFC2195 CRAM-MD5 authentication
 *
```

[↑ Back to docs](cram_c_docs.md)

### `MD5_DIGEST_LEN`

```
  struct HMAC_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
  char *response;
```

[↑ Back to docs](cram_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](cram_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_cram_md5_message()
 *
```

[↑ Back to docs](cram_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `out`

```
 * passwdp [in]     - The user's password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cram_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters:
 *
```

[↑ Back to docs](cram_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cram_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `passwdp`

```
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
 * out     [out]    - The result storage.
```

[↑ Back to docs](cram_c_docs.md)

### `password`

```
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
 * out     [out]    - The result storage.
```

[↑ Back to docs](cram_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cram_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cram_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)


## R

### `RFC2195`

```
 *
 * RFC2195 CRAM-MD5 authentication
 *
```

[↑ Back to docs](cram_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cram_c_docs.md)

### `ready`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `recipient`

```
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `response`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `result`

```
 * passwdp [in]     - The user's password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `return`

```
  if(!ctxt)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](cram_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cram_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cram_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `sending`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `storage`

```
 * passwdp [in]     - The user's password.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `strlen`

```
                        (const unsigned char *) passwdp,
                        curlx_uztoui(strlen(passwdp)));
  if(!ctxt)
```

[↑ Back to docs](cram_c_docs.md)

### `struct`

```
 */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
```

[↑ Back to docs](cram_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](cram_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)


## U

### `Update`

```

  /* Update the digest with the given challenge */
  if(Curl_bufref_len(chlg))
```

[↑ Back to docs](cram_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cram_c_docs.md)

### `unsigned`

```
  struct HMAC_context *ctxt;
  unsigned char digest[MD5_DIGEST_LEN];
  char *response;
```

[↑ Back to docs](cram_c_docs.md)

### `urldata`

```
#include <curl/curl.h>
#include "urldata.h"

```

[↑ Back to docs](cram_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `used`

```
 *
 * This is used to generate a CRAM-MD5 response message ready for sending to
 * the recipient.
```

[↑ Back to docs](cram_c_docs.md)

### `user`

```
 * chlg    [in]     - The challenge.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](cram_c_docs.md)

### `username`

```
 * chlg    [in]     - The challenge.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](cram_c_docs.md)

### `userp`

```
 * chlg    [in]     - The challenge.
 * userp   [in]     - The username.
 * passwdp [in]     - The user's password.
```

[↑ Back to docs](cram_c_docs.md)

### `using`

```

  /* Compute the digest using the password as the key */
  ctxt = Curl_HMAC_init(Curl_HMAC_MD5,
```

[↑ Back to docs](cram_c_docs.md)


## V

### `vauth`

```

#include "vauth/vauth.h"
#include "curl_hmac.h"
```

[↑ Back to docs](cram_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cram_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cram_c_docs.md)

### `warnless`

```
#include "curl_md5.h"
#include "warnless.h"
#include "curl_printf.h"
```

[↑ Back to docs](cram_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cram_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cram_c_docs.md)

### `with`

```

  /* Update the digest with the given challenge */
  if(Curl_bufref_len(chlg))
```

[↑ Back to docs](cram_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cram_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cram_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
