# Keywords Index: gsasl.c

**Source:** `third_party/curl/lib/vauth/gsasl.c`
**Total Keywords:** 138

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gsasl_c_docs.md)

### `AUTHID`

```
#endif
    gsasl_property_set(gsasl->client, GSASL_AUTHID, userp);
#if GSASL_VERSION_NUMBER >= 0x010b00
```

[↑ Back to docs](gsasl_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `authentication`

```
 *
 * RFC5802 SCRAM-SHA-1 authentication
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gsasl_c_docs.md)

### `bool`

```

bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
```

[↑ Back to docs](gsasl_c_docs.md)

### `bufref`

```
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
                               const struct bufref *chlg,
                               struct...
```

[↑ Back to docs](gsasl_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
    failf(data, "GSASL step: %s\n", gsasl_strerror(res));
    return CURLE_BAD_CONTENT_ENCODING;
  }
```

[↑ Back to docs](gsasl_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](gsasl_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    failf(data, "setting AUTHID failed: %s\n", gsasl_strerror(res));
    return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](gsasl_c_docs.md)

### `CURLcode`

```

CURLcode Curl_auth_gsasl_start(struct Curl_easy *data,
                               const char *userp,
```

[↑ Back to docs](gsasl_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_auth_gsasl_cleanup`

```

void Curl_auth_gsasl_cleanup(struct gsasldata *gsasl)
{
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_auth_gsasl_is_supported`

```

bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_auth_gsasl_start`

```

CURLcode Curl_auth_gsasl_start(struct Curl_easy *data,
                               const char *userp,
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_auth_gsasl_token`

```

CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
                               const struct bufref *chlg,
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_bufref_len`

```
  res = gsasl_step(gsasl->client,
                   (const char *) Curl_bufref_ptr(chlg), Curl_bufref_len(chlg),
                   &response, &outle...
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_bufref_ptr`

```
  res = gsasl_step(gsasl->client,
                   (const char *) Curl_bufref_ptr(chlg), Curl_bufref_len(chlg),
                   &response, &outle...
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_bufref_set`

```

  Curl_bufref_set(out, response, outlen, gsasl_free);
  return CURLE_OK;
```

[↑ Back to docs](gsasl_c_docs.md)

### `Curl_easy`

```

bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
```

[↑ Back to docs](gsasl_c_docs.md)

### `char`

```
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
                                  struct...
```

[↑ Back to docs](gsasl_c_docs.md)

### `chlg`

```
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
                               const struct bufref *chlg,
                               struct...
```

[↑ Back to docs](gsasl_c_docs.md)

### `client`

```

  res = gsasl_client_start(gsasl->ctx, mech, &gsasl->client);
  if(res != GSASL_OK) {
```

[↑ Back to docs](gsasl_c_docs.md)

### `const`

```
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
                                  struct...
```

[↑ Back to docs](gsasl_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gsasl_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `ctx`

```

  res = gsasl_init(&gsasl->ctx);
  if(res != GSASL_OK) {
```

[↑ Back to docs](gsasl_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](gsasl_c_docs.md)


## D

### `data`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gsasl_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `endif`

```
  res =
#endif
    gsasl_property_set(gsasl->client, GSASL_AUTHID, userp);
```

[↑ Back to docs](gsasl_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## F

### `FALSE`

```
    failf(data, "gsasl init: %s\n", gsasl_strerror(res));
    return FALSE;
  }
```

[↑ Back to docs](gsasl_c_docs.md)

### `failed`

```
  if(res != GSASL_OK) {
    failf(data, "setting AUTHID failed: %s\n", gsasl_strerror(res));
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](gsasl_c_docs.md)

### `failf`

```
  if(res != GSASL_OK) {
    failf(data, "gsasl init: %s\n", gsasl_strerror(res));
    return FALSE;
```

[↑ Back to docs](gsasl_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## G

### `GSASL`

```

#ifdef USE_GSASL

```

[↑ Back to docs](gsasl_c_docs.md)

### `GSASL_AUTHID`

```
#endif
    gsasl_property_set(gsasl->client, GSASL_AUTHID, userp);
#if GSASL_VERSION_NUMBER >= 0x010b00
```

[↑ Back to docs](gsasl_c_docs.md)

### `GSASL_NEEDS_MORE`

```
                   &response, &outlen);
  if(res != GSASL_OK && res != GSASL_NEEDS_MORE) {
    failf(data, "GSASL step: %s\n", gsasl_strerror(res));
```

[↑ Back to docs](gsasl_c_docs.md)

### `GSASL_OK`

```
  res = gsasl_init(&gsasl->ctx);
  if(res != GSASL_OK) {
    failf(data, "gsasl init: %s\n", gsasl_strerror(res));
```

[↑ Back to docs](gsasl_c_docs.md)

### `GSASL_PASSWORD`

```
#endif
    gsasl_property_set(gsasl->client, GSASL_PASSWORD, passwdp);
#if GSASL_VERSION_NUMBER >= 0x010b00
```

[↑ Back to docs](gsasl_c_docs.md)

### `GSASL_VERSION_NUMBER`

```
{
#if GSASL_VERSION_NUMBER >= 0x010b00
  int res;
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl`

```

#include <gsasl.h>

```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_client_start`

```

  res = gsasl_client_start(gsasl->ctx, mech, &gsasl->client);
  if(res != GSASL_OK) {
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_done`

```
  if(res != GSASL_OK) {
    gsasl_done(gsasl->ctx);
    return FALSE;
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_finish`

```
{
  gsasl_finish(gsasl->client);
  gsasl->client = NULL;
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_free`

```

  Curl_bufref_set(out, response, outlen, gsasl_free);
  return CURLE_OK;
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_init`

```

  res = gsasl_init(&gsasl->ctx);
  if(res != GSASL_OK) {
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_property_set`

```
#endif
    gsasl_property_set(gsasl->client, GSASL_AUTHID, userp);
#if GSASL_VERSION_NUMBER >= 0x010b00
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_step`

```

  res = gsasl_step(gsasl->client,
                   (const char *) Curl_bufref_ptr(chlg), Curl_bufref_len(chlg),
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasl_strerror`

```
  if(res != GSASL_OK) {
    failf(data, "gsasl init: %s\n", gsasl_strerror(res));
    return FALSE;
```

[↑ Back to docs](gsasl_c_docs.md)

### `gsasldata`

```
                                  const char *mech,
                                  struct gsasldata *gsasl)
{
```

[↑ Back to docs](gsasl_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `ifdef`

```

#ifdef USE_GSASL

```

[↑ Back to docs](gsasl_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](gsasl_c_docs.md)

### `init`

```

  res = gsasl_init(&gsasl->ctx);
  if(res != GSASL_OK) {
```

[↑ Back to docs](gsasl_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](gsasl_c_docs.md)


## J

### `Josefsson`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `josefsson`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gsasl_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `mech`

```
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
                                  struct...
```

[↑ Back to docs](gsasl_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](gsasl_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)


## N

### `NULL`

```
  gsasl_finish(gsasl->client);
  gsasl->client = NULL;

```

[↑ Back to docs](gsasl_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `org`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `out`

```
                               struct gsasldata *gsasl,
                               struct bufref *out)
{
```

[↑ Back to docs](gsasl_c_docs.md)

### `outlen`

```
  char *response;
  size_t outlen;

```

[↑ Back to docs](gsasl_c_docs.md)


## P

### `PASSWORD`

```
#endif
    gsasl_property_set(gsasl->client, GSASL_PASSWORD, passwdp);
#if GSASL_VERSION_NUMBER >= 0x010b00
```

[↑ Back to docs](gsasl_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](gsasl_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `passwdp`

```
                               const char *userp,
                               const char *passwdp,
                               struct gsasldata ...
```

[↑ Back to docs](gsasl_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gsasl_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gsasl_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)


## R

### `RFC5802`

```
 *
 * RFC5802 SCRAM-SHA-1 authentication
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `response`

```
  int res;
  char *response;
  size_t outlen;
```

[↑ Back to docs](gsasl_c_docs.md)

### `return`

```
    failf(data, "gsasl init: %s\n", gsasl_strerror(res));
    return FALSE;
  }
```

[↑ Back to docs](gsasl_c_docs.md)


## S

### `SCRAM`

```
 *
 * RFC5802 SCRAM-SHA-1 authentication
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `SHA`

```
 *
 * RFC5802 SCRAM-SHA-1 authentication
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `Simon`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gsasl_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"

```

[↑ Back to docs](gsasl_c_docs.md)

### `setting`

```
  if(res != GSASL_OK) {
    failf(data, "setting AUTHID failed: %s\n", gsasl_strerror(res));
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](gsasl_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `simon`

```
 *
 * Copyright (C) Simon Josefsson, <simon@josefsson.org>, et al.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `size_t`

```
  char *response;
  size_t outlen;

```

[↑ Back to docs](gsasl_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `step`

```

  res = gsasl_step(gsasl->client,
                   (const char *) Curl_bufref_ptr(chlg), Curl_bufref_len(chlg),
```

[↑ Back to docs](gsasl_c_docs.md)

### `struct`

```

bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
```

[↑ Back to docs](gsasl_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](gsasl_c_docs.md)


## U

### `USE_GSASL`

```

#ifdef USE_GSASL

```

[↑ Back to docs](gsasl_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gsasl_c_docs.md)

### `urldata`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `userp`

```
CURLcode Curl_auth_gsasl_start(struct Curl_easy *data,
                               const char *userp,
                               const char *pa...
```

[↑ Back to docs](gsasl_c_docs.md)


## V

### `vauth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](gsasl_c_docs.md)

### `void`

```

  (void)data;

```

[↑ Back to docs](gsasl_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gsasl_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gsasl_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gsasl_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gsasl_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gsasl_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gsasl_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
