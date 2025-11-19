# Keywords Index: curl_hmac.h

**Source:** `third_party/curl/lib/curl_hmac.h`
**Total Keywords:** 131

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `bytes`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `CURL_DISABLE_AWS`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
  ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
  ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `CURLcode`

```

typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Context`

```
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Curl_HMAC_final`

```
                     unsigned int len);
int Curl_HMAC_final(struct HMAC_context *context, unsigned char *result);

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Curl_HMAC_init`

```
/* Prototypes. */
struct HMAC_context *Curl_HMAC_init(const struct HMAC_params *hashparams,
                                    const unsigned char *k...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Curl_HMAC_update`

```
                                    unsigned int keylen);
int Curl_HMAC_update(struct HMAC_context *context,
                     const unsigned char ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Curl_hmacit`

```

CURLcode Curl_hmacit(const struct HMAC_params *hashparams,
                     const unsigned char *key, const size_t keylen,
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `char`

```
typedef void    (* HMAC_hupdate_func)(void *context,
                                      const unsigned char *data,
                                ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `computation`

```

/* HMAC computation context. */
struct HMAC_context {
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `const`

```
typedef void    (* HMAC_hupdate_func)(void *context,
                                      const unsigned char *data,
                                ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `context`

```

typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `data`

```
typedef void    (* HMAC_hupdate_func)(void *context,
                                      const unsigned char *data,
                                ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `datalen`

```
                     const unsigned char *key, const size_t keylen,
                     const unsigned char *data, const size_t datalen,
            ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_HMAC_H
#define HEADER_CURL_HMAC_H
/***************************************************************************
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `defined`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `definition`

```
struct HMAC_context {
  const struct HMAC_params *hmac_hash; /* Hash function definition. */
  void *hmac_hashctxt1;         /* Hash function context ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `final`

```
                                      unsigned int len);
typedef void    (* HMAC_hfinal_func)(unsigned char *result, void *context);

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `function`

```

/* Per-hash function HMAC parameters. */
struct HMAC_params {
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## G

### `Get`

```
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  un...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## H

### `HEADER_CURL_HMAC_H`

```
#ifndef HEADER_CURL_HMAC_H
#define HEADER_CURL_HMAC_H
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC`

```
#ifndef HEADER_CURL_HMAC_H
#define HEADER_CURL_HMAC_H
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_MD5_LENGTH`

```

#define HMAC_MD5_LENGTH 16

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_context`

```
/* HMAC computation context. */
struct HMAC_context {
  const struct HMAC_params *hmac_hash; /* Hash function definition. */
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_hfinal_func`

```
                                      unsigned int len);
typedef void    (* HMAC_hfinal_func)(unsigned char *result, void *context);

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_hinit_func`

```

typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_hupdate_func`

```
typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
                                      const ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `HMAC_params`

```
/* Per-hash function HMAC parameters. */
struct HMAC_params {
  HMAC_hinit_func
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Hash`

```
struct HMAC_context {
  const struct HMAC_params *hmac_hash; /* Hash function definition. */
  void *hmac_hashctxt1;         /* Hash function context ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hash`

```

/* Per-hash function HMAC parameters. */
struct HMAC_params {
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hashparams`

```
/* Prototypes. */
struct HMAC_context *Curl_HMAC_init(const struct HMAC_params *hashparams,
                                    const unsigned char *k...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_ctxtsize`

```
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hash`

```
struct HMAC_context {
  const struct HMAC_params *hmac_hash; /* Hash function definition. */
  void *hmac_hashctxt1;         /* Hash function context ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hashctxt1`

```
  const struct HMAC_params *hmac_hash; /* Hash function definition. */
  void *hmac_hashctxt1;         /* Hash function context 1. */
  void *hmac_has...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hashctxt2`

```
  void *hmac_hashctxt1;         /* Hash function context 1. */
  void *hmac_hashctxt2;         /* Hash function context 2. */
};
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hfinal`

```
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  un...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hinit`

```
  HMAC_hinit_func
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_hupdate`

```
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
  HMAC_hfinal_func      ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_maxkeylen`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `hmac_resultlen`

```
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsigned int          hmac_resultlen; /* Result length (bytes). */
};
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Initialize`

```
  HMAC_hinit_func
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_HMAC_H
#define HEADER_CURL_HMAC_H
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `include`

```

#include <curl/curl.h>

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `int`

```
                                      const unsigned char *data,
                                      unsigned int len);
typedef void    (* HMAC_hfin...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `key`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `keylen`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `len`

```
                                      const unsigned char *data,
                                      unsigned int len);
typedef void    (* HMAC_hfin...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `length`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)


## M

### `Maximum`

```
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `output`

```
                     const unsigned char *data, const size_t datalen,
                     unsigned char *output);

```

[↑ Back to docs](curl_hmac_h_docs.md)


## P

### `Per`

```

/* Per-hash function HMAC parameters. */
struct HMAC_params {
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Prototypes`

```

/* Prototypes. */
struct HMAC_context *Curl_HMAC_init(const struct HMAC_params *hashparams,
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `parameters`

```

/* Per-hash function HMAC parameters. */
struct HMAC_params {
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `procedure`

```
  HMAC_hinit_func
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)


## R

### `Result`

```
  unsigned int          hmac_maxkeylen; /* Maximum key length (bytes). */
  unsigned int          hmac_resultlen; /* Result length (bytes). */
};
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `result`

```
                                      unsigned int len);
typedef void    (* HMAC_hfinal_func)(unsigned char *result, void *context);

```

[↑ Back to docs](curl_hmac_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `size`

```
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `size_t`

```
CURLcode Curl_hmacit(const struct HMAC_params *hashparams,
                     const unsigned char *key, const size_t keylen,
                     co...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `struct`

```
/* Per-hash function HMAC parameters. */
struct HMAC_params {
  HMAC_hinit_func
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `structure`

```
  HMAC_hfinal_func      hmac_hfinal;    /* Get final result procedure. */
  unsigned int          hmac_ctxtsize;  /* Context structure size. */
  unsi...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `typedef`

```

typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
```

[↑ Back to docs](curl_hmac_h_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `USE_LIBSSH2`

```
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
  || defined(USE_LIBSSH2)

```

[↑ Back to docs](curl_hmac_h_docs.md)

### `USE_WINDOWS_SSPI`

```

#if (defined(USE_CURL_NTLM_CORE) && !defined(USE_WINDOWS_SSPI))         \
  || !defined(CURL_DISABLE_AWS) || !defined(CURL_DISABLE_DIGEST_AUTH)   \
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `Update`

```
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
  HMAC_hfinal_func      ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `unsigned`

```
typedef void    (* HMAC_hupdate_func)(void *context,
                                      const unsigned char *data,
                                ...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)


## V

### `void`

```

typedef CURLcode (* HMAC_hinit_func)(void *context);
typedef void    (* HMAC_hupdate_func)(void *context,
```

[↑ Back to docs](curl_hmac_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `with`

```
  hmac_hinit;     /* Initialize context procedure. */
  HMAC_hupdate_func     hmac_hupdate;   /* Update context with data. */
  HMAC_hfinal_func      ...
```

[↑ Back to docs](curl_hmac_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_hmac_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_hmac_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
