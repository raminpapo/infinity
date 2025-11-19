# Keywords Index: curl_ntlm_core.h

**Source:** `third_party/curl/lib/curl_ntlm_core.h`
**Total Keywords:** 120

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `arguments`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `byte`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `bytes`

```
CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `CURLcode`

```

CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */);
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_hmac_md5`

```

CURLcode Curl_hmac_md5(const unsigned char *key, unsigned int keylen,
                       const unsigned char *data, unsigned int datalen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_lm_resp`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_mk_lm_hash`

```

CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */);
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_mk_lmv2_resp`

```

CURLcode  Curl_ntlm_core_mk_lmv2_resp(unsigned char *ntlmv2hash,
                                      unsigned char *challenge_client,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_mk_nt_hash`

```

CURLcode Curl_ntlm_core_mk_nt_hash(const char *password,
                                   unsigned char *ntbuffer /* 21 bytes */);
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_hash`

```

CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Curl_ntlm_core_mk_ntlmv2_resp`

```

CURLcode  Curl_ntlm_core_mk_ntlmv2_resp(unsigned char *ntlmv2hash,
                                        unsigned char *challenge_client,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `challenge_client`

```
CURLcode  Curl_ntlm_core_mk_ntlmv2_resp(unsigned char *ntlmv2hash,
                                        unsigned char *challenge_client,
          ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `challenge_server`

```
                                      unsigned char *challenge_client,
                                      unsigned char *challenge_server,
        ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `char`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `const`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `data`

```
CURLcode Curl_hmac_md5(const unsigned char *key, unsigned int keylen,
                       const unsigned char *data, unsigned int datalen,
        ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `datalen`

```
CURLcode Curl_hmac_md5(const unsigned char *key, unsigned int keylen,
                       const unsigned char *data, unsigned int datalen,
        ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_NTLM_CORE_H
#define HEADER_CURL_NTLM_CORE_H
/***************************************************************************
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `defined`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `domain`

```
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
   ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `domlen`

```
CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
   ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `endian`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `endif`

```

#endif /* !USE_WINDOWS_SSPI */

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `function`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## G

### `generate`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## H

### `HEADER_CURL_NTLM_CORE_H`

```
#ifndef HEADER_CURL_NTLM_CORE_H
#define HEADER_CURL_NTLM_CORE_H
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Helpers`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_NTLM_CORE_H
#define HEADER_CURL_NTLM_CORE_H
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `int`

```
/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
#define ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `key`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `keylen`

```

CURLcode Curl_hmac_md5(const unsigned char *key, unsigned int keylen,
                       const unsigned char *data, unsigned int datalen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `keys`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## L

### `LONGQUARTET`

```
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
#define LONGQUARTET(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff)), \
  ((int...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `little`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `lmbuffer`

```
CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `lmresp`

```
                                      unsigned char *challenge_server,
                                      unsigned char *lmresp);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## N

### `ntbuffer`

```
CURLcode Curl_ntlm_core_mk_nt_hash(const char *password,
                                   unsigned char *ntbuffer /* 21 bytes */);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntlm`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntlmdata`

```
                                        unsigned char *challenge_client,
                                        struct ntlmdata *ntlm,
              ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntlmhash`

```
                                       const char *domain, size_t domlen,
                                       unsigned char *ntlmhash,
            ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntlmv2hash`

```
                                       unsigned char *ntlmhash,
                                       unsigned char *ntlmv2hash);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntresp`

```
                                        struct ntlmdata *ntlm,
                                        unsigned char **ntresp,
                       ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `ntresp_len`

```
                                        unsigned char **ntresp,
                                        unsigned int *ntresp_len);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `order`

```

/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `output`

```
                       const unsigned char *data, unsigned int datalen,
                       unsigned char *output);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `password`

```

CURLcode Curl_ntlm_core_mk_lm_hash(const char *password,
                                   unsigned char *lmbuffer /* 21 bytes */);
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `plaintext`

```
void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
                            unsigne...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `results`

```
                            const unsigned char *plaintext,
                            unsigned char *results);

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## S

### `SHORTPAIR`

```
/* Helpers to generate function byte arguments in little endian order */
#define SHORTPAIR(x) ((int)((x) & 0xff)), ((int)(((x) >> 8) & 0xff))
#define ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `size_t`

```

CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `struct`

```
                                        unsigned char *challenge_client,
                                        struct ntlmdata *ntlm,
              ...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## U

### `USE_CURL_NTLM_CORE`

```

#if defined(USE_CURL_NTLM_CORE)

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `USE_WINDOWS_SSPI`

```

#if !defined(USE_WINDOWS_SSPI)

```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `unsigned`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `user`

```

CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `userlen`

```

CURLcode Curl_ntlm_core_mk_ntlmv2_hash(const char *user, size_t userlen,
                                       const char *domain, size_t domlen,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## V

### `void`

```

void Curl_ntlm_core_lm_resp(const unsigned char *keys,
                            const unsigned char *plaintext,
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_ntlm_core_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
