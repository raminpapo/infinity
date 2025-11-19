# Keywords Index: base64.c

**Source:** `third_party/curl/lib/base64.c`
**Total Keywords:** 231

---


## A

### `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`

```
static const char base64encdec[]=
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/=";

```

[↑ Back to docs](base64_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](base64_c_docs.md)

### `Allocate`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `allocated`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `allowed`

```
    padding++;
    /* A maximum of two = padding characters is allowed */
    if(padding > 2)
```

[↑ Back to docs](base64_c_docs.md)

### `alphabet`

```

/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
```

[↑ Back to docs](base64_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `area`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)


## B

### `BUILDING_CURL`

```
  !defined(CURL_DISABLE_DIGEST_AUTH) || \
  !defined(CURL_DISABLE_DOH) || defined(USE_SSL) || defined(BUILDING_CURL)
#include "curl/curl.h"
```

[↑ Back to docs](base64_c_docs.md)

### `BUILDING_LIBCURL`

```
/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](base64_c_docs.md)

### `Base`

```

/* Base64 encoding/decoding */

```

[↑ Back to docs](base64_c_docs.md)

### `Base64`

```

/* Base64 encoding/decoding */

```

[↑ Back to docs](base64_c_docs.md)

### `bad`

```
      val = lookup[(unsigned char)*src++];
      if(val == 0xff) /* bad symbol */
        goto bad;
```

[↑ Back to docs](base64_c_docs.md)

### `badly`

```
        if(++padc > padding)
          /* this is a badly placed '=' symbol! */
          goto bad;
```

[↑ Back to docs](base64_c_docs.md)

### `base64`

```
#include "warnless.h"
#include "curl_base64.h"

```

[↑ Back to docs](base64_c_docs.md)

### `base64_encode`

```

static CURLcode base64_encode(const char *table64,
                              const char *inputbuff, size_t insize,
```

[↑ Back to docs](base64_c_docs.md)

### `base64data`

```
  char *output;
  char *base64data;
  const unsigned char *in = (unsigned char *)inputbuff;
```

[↑ Back to docs](base64_c_docs.md)

### `base64encdec`

```
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz012345678...
```

[↑ Back to docs](base64_c_docs.md)

### `base64url`

```
   section 5 */
static const char base64url[]=
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_";
```

[↑ Back to docs](base64_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](base64_c_docs.md)

### `bits`

```
  if(padding) {
    /* this means either 8 or 16 bits output */
    unsigned char val;
```

[↑ Back to docs](base64_c_docs.md)

### `buffer`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `bytes`

```
  if(insize) {
    /* this is only one or two bytes now */
    *output++ = table64[ in[0] >> 2 ];
```

[↑ Back to docs](base64_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
  if(!srclen || srclen % 4)
    return CURLE_BAD_CONTENT_ENCODING;

```

[↑ Back to docs](base64_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!newstr)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
  !defined(CURL_DISABLE_IMAP) || \
  !defined(CURL_DISABLE_DIGEST_AUTH) || \
  !defined(CURL_DISABLE_DOH) || defined(USE_SSL) || defined(BUILDING_CURL...
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_DOH`

```
  !defined(CURL_DISABLE_DIGEST_AUTH) || \
  !defined(CURL_DISABLE_DOH) || defined(USE_SSL) || defined(BUILDING_CURL)
#include "curl/curl.h"
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_HTTP_AUTH`

```

#if !defined(CURL_DISABLE_HTTP_AUTH) || defined(USE_SSH) || \
  !defined(CURL_DISABLE_LDAP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_IMAP`

```
  !defined(CURL_DISABLE_POP3) || \
  !defined(CURL_DISABLE_IMAP) || \
  !defined(CURL_DISABLE_DIGEST_AUTH) || \
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_LDAP`

```
#if !defined(CURL_DISABLE_HTTP_AUTH) || defined(USE_SSH) || \
  !defined(CURL_DISABLE_LDAP) || \
  !defined(CURL_DISABLE_SMTP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_POP3`

```
  !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
  !defined(CURL_DISABLE_IMAP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `CURL_DISABLE_SMTP`

```
  !defined(CURL_DISABLE_LDAP) || \
  !defined(CURL_DISABLE_SMTP) || \
  !defined(CURL_DISABLE_POP3) || \
```

[↑ Back to docs](base64_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_base64_decode(const char *src,
                            unsigned char **outptr, size_t *outlen)
```

[↑ Back to docs](base64_c_docs.md)

### `Calculate`

```

  /* Calculate the number of quantums */
  numQuantums = srclen / 4;
```

[↑ Back to docs](base64_c_docs.md)

### `Check`

```

  /* Check the length of the input string is valid */
  if(!srclen || srclen % 4)
```

[↑ Back to docs](base64_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Curl_base64_decode`

```
/*
 * Curl_base64_decode()
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Curl_base64_encode`

```
/*
 * Curl_base64_encode()
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Curl_base64url_encode`

```
/*
 * Curl_base64url_encode()
 *
```

[↑ Back to docs](base64_c_docs.md)

### `char`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `character`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `characters`

```
  while(src[srclen - 1 - padding] == '=') {
    /* count padding characters */
    padding++;
```

[↑ Back to docs](base64_c_docs.md)

### `code`

```

static const unsigned char decodetable[] =
{ 62, 255, 255, 255, 63, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 255, 255, 255,
```

[↑ Back to docs](base64_c_docs.md)

### `complete`

```

  /* Decode the complete quantums first */
  for(i = 0; i < fullQuantums; i++) {
```

[↑ Back to docs](base64_c_docs.md)

### `considered`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `const`

```
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz012345678...
```

[↑ Back to docs](base64_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](base64_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `count`

```
  while(src[srclen - 1 - padding] == '=') {
    /* count padding characters */
    padding++;
```

[↑ Back to docs](base64_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `curl_base64`

```
#include "warnless.h"
#include "curl_base64.h"

```

[↑ Back to docs](base64_c_docs.md)

### `curl_memory`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](base64_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](base64_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Decode`

```

  /* Decode the complete quantums first */
  for(i = 0; i < fullQuantums; i++) {
```

[↑ Back to docs](base64_c_docs.md)

### `Decoding`

```

/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
```

[↑ Back to docs](base64_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `data`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `decode`

```

static const unsigned char decodetable[] =
{ 62, 255, 255, 255, 63, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 255, 255, 255,
```

[↑ Back to docs](base64_c_docs.md)

### `decoded`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `decodetable`

```

static const unsigned char decodetable[] =
{ 62, 255, 255, 255, 63, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 255, 255, 255,
```

[↑ Back to docs](base64_c_docs.md)

### `decoding`

```

/* Base64 encoding/decoding */

```

[↑ Back to docs](base64_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_HTTP_AUTH) || defined(USE_SSH) || \
  !defined(CURL_DISABLE_LDAP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `disabled`

```

#endif /* no users so disabled */

```

[↑ Back to docs](base64_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](base64_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)


## E

### `Encoding`

```

/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
```

[↑ Back to docs](base64_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `else`

```
      }
      else {
        val = lookup[(unsigned char)*src++];
```

[↑ Back to docs](base64_c_docs.md)

### `encode`

```

static CURLcode base64_encode(const char *table64,
                              const char *inputbuff, size_t insize,
```

[↑ Back to docs](base64_c_docs.md)

### `encoded`

```
 * return a pointer in *outptr to a newly allocated memory area holding
 * encoded data. Size of encoded data is returned in variable pointed by
 * ou...
```

[↑ Back to docs](base64_c_docs.md)

### `encoding`

```

/* Base64 encoding/decoding */

```

[↑ Back to docs](base64_c_docs.md)

### `endif`

```
#include "curl_memory.h"
#endif
#include "memdebug.h"
```

[↑ Back to docs](base64_c_docs.md)

### `error`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](base64_c_docs.md)


## F

### `Function`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `filename`

```

/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
```

[↑ Back to docs](base64_c_docs.md)

### `files`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](base64_c_docs.md)

### `first`

```

  /* Decode the complete quantums first */
  for(i = 0; i < fullQuantums; i++) {
```

[↑ Back to docs](base64_c_docs.md)

### `for`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `free`

```
bad:
  free(newstr);
  return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](base64_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](base64_c_docs.md)


## G

### `Given`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `goto`

```
      if(val == 0xff) /* bad symbol */
        goto bad;
      x = (x << 6) | val;
```

[↑ Back to docs](base64_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `here`

```

  /* srclen is at least 4 here */
  while(src[srclen - 1 - padding] == '=') {
```

[↑ Back to docs](base64_c_docs.md)

### `holding`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `holds`

```
 *
 * Input length of 0 indicates input buffer holds a NUL-terminated string.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](base64_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Input`

```
 *
 * Input length of 0 indicates input buffer holds a NUL-terminated string.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `ifdef`

```
/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
```

[↑ Back to docs](base64_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](base64_c_docs.md)

### `including`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `indicates`

```
 *
 * Input length of 0 indicates input buffer holds a NUL-terminated string.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `input`

```

  /* Check the length of the input string is valid */
  if(!srclen || srclen % 4)
```

[↑ Back to docs](base64_c_docs.md)

### `inputbuff`

```
static CURLcode base64_encode(const char *table64,
                              const char *inputbuff, size_t insize,
                              c...
```

[↑ Back to docs](base64_c_docs.md)

### `insize`

```
static CURLcode base64_encode(const char *table64,
                              const char *inputbuff, size_t insize,
                              c...
```

[↑ Back to docs](base64_c_docs.md)

### `int`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](base64_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](base64_c_docs.md)

### `last`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](base64_c_docs.md)

### `least`

```

  /* srclen is at least 4 here */
  while(src[srclen - 1 - padding] == '=') {
```

[↑ Back to docs](base64_c_docs.md)

### `length`

```
 *
 * When decoded data length is 0, returns NULL in *outptr.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `lookup`

```
  unsigned char *newstr;
  unsigned char lookup[256];

```

[↑ Back to docs](base64_c_docs.md)


## M

### `malloc`

```
  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
  if(!newstr)
```

[↑ Back to docs](base64_c_docs.md)

### `maximum`

```
    padding++;
    /* A maximum of two = padding characters is allowed */
    if(padding > 2)
```

[↑ Back to docs](base64_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `means`

```
  if(padding) {
    /* this means either 8 or 16 bits output */
    unsigned char val;
```

[↑ Back to docs](base64_c_docs.md)

### `memcpy`

```
  memset(lookup, 0xff, sizeof(lookup));
  memcpy(&lookup['+'], decodetable, sizeof(decodetable));
  /* replaces
```

[↑ Back to docs](base64_c_docs.md)

### `memdebug`

```
#endif
#include "memdebug.h"

```

[↑ Back to docs](base64_c_docs.md)

### `memory`

```
#ifdef BUILDING_LIBCURL
#include "curl_memory.h"
#endif
```

[↑ Back to docs](base64_c_docs.md)

### `memset`

```

  memset(lookup, 0xff, sizeof(lookup));
  memcpy(&lookup['+'], decodetable, sizeof(decodetable));
```

[↑ Back to docs](base64_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)


## N

### `NUL`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `NULL`

```
 *
 * When decoded data length is 0, returns NULL in *outptr.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `new`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `newly`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `newstr`

```
  unsigned char *pos;
  unsigned char *newstr;
  unsigned char lookup[256];
```

[↑ Back to docs](base64_c_docs.md)

### `not`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `now`

```
  if(insize) {
    /* this is only one or two bytes now */
    *output++ = table64[ in[0] >> 2 ];
```

[↑ Back to docs](base64_c_docs.md)

### `null`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `number`

```

  /* Calculate the number of quantums */
  numQuantums = srclen / 4;
```

[↑ Back to docs](base64_c_docs.md)


## O

### `offset`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `one`

```
  if(insize) {
    /* this is only one or two bytes now */
    *output++ = table64[ in[0] >> 2 ];
```

[↑ Back to docs](base64_c_docs.md)

### `only`

```
  if(insize) {
    /* this is only one or two bytes now */
    *output++ = table64[ in[0] >> 2 ];
```

[↑ Back to docs](base64_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `order`

```

/* The last 2 #include files should be in this order */
#ifdef BUILDING_LIBCURL
```

[↑ Back to docs](base64_c_docs.md)

### `otherwise`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `our`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `outlen`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `outptr`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `output`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)


## P

### `Padding`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `Point`

```
  const unsigned char *in = (unsigned char *)inputbuff;
  const char *padstr = &table64[64];    /* Point to padding string. */

```

[↑ Back to docs](base64_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](base64_c_docs.md)

### `padc`

```
    int j;
    size_t padc = 0;
    for(j = 0; j < 4; j++) {
```

[↑ Back to docs](base64_c_docs.md)

### `padding`

```
  size_t srclen = 0;
  size_t padding = 0;
  size_t i;
```

[↑ Back to docs](base64_c_docs.md)

### `padstr`

```
  const unsigned char *in = (unsigned char *)inputbuff;
  const char *padstr = &table64[64];    /* Point to padding string. */

```

[↑ Back to docs](base64_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](base64_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](base64_c_docs.md)

### `placed`

```
        if(++padc > padding)
          /* this is a badly placed '=' symbol! */
          goto bad;
```

[↑ Back to docs](base64_c_docs.md)

### `pointed`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `pointer`

```
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data....
```

[↑ Back to docs](base64_c_docs.md)

### `pos`

```
  size_t rawlen = 0;
  unsigned char *pos;
  unsigned char *newstr;
```

[↑ Back to docs](base64_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)


## Q

### `quantums`

```

  /* Calculate the number of quantums */
  numQuantums = srclen / 4;
```

[↑ Back to docs](base64_c_docs.md)


## R

### `RFC`

```

/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
```

[↑ Back to docs](base64_c_docs.md)

### `Return`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `Returns`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `rawlen`

```
  size_t fullQuantums;
  size_t rawlen = 0;
  unsigned char *pos;
```

[↑ Back to docs](base64_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `replaces`

```
  memcpy(&lookup['+'], decodetable, sizeof(decodetable));
  /* replaces
  {
```

[↑ Back to docs](base64_c_docs.md)

### `return`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `returned`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `returns`

```
 *
 * When decoded data length is 0, returns NULL in *outptr.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `room`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)


## S

### `SIZEOF_SIZE_T`

```

#if SIZEOF_SIZE_T == 4
  if(insize > UINT_MAX/4)
```

[↑ Back to docs](base64_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Size`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](base64_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `safe`

```

/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
```

[↑ Back to docs](base64_c_docs.md)

### `section`

```
/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
static const char base64url[]=
```

[↑ Back to docs](base64_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `shall`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `size`

```
CURLcode Curl_base64_decode(const char *src,
                            unsigned char **outptr, size_t *outlen)
{
```

[↑ Back to docs](base64_c_docs.md)

### `size_t`

```
CURLcode Curl_base64_decode(const char *src,
                            unsigned char **outptr, size_t *outlen)
{
```

[↑ Back to docs](base64_c_docs.md)

### `sizeof`

```

  memset(lookup, 0xff, sizeof(lookup));
  memcpy(&lookup['+'], decodetable, sizeof(decodetable));
```

[↑ Back to docs](base64_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `specific`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `src`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `srclen`

```
{
  size_t srclen = 0;
  size_t padding = 0;
```

[↑ Back to docs](base64_c_docs.md)

### `starts`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `static`

```
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz012345678...
```

[↑ Back to docs](base64_c_docs.md)

### `string`

```
/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
static const char base64encdec[]=
```

[↑ Back to docs](base64_c_docs.md)

### `strlen`

```
  *outlen = 0;
  srclen = strlen(src);

```

[↑ Back to docs](base64_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
```

[↑ Back to docs](base64_c_docs.md)

### `symbol`

```
      val = lookup[(unsigned char)*src++];
      if(val == 0xff) /* bad symbol */
        goto bad;
```

[↑ Back to docs](base64_c_docs.md)


## T

### `Table`

```

/* ---- Base64 Encoding/Decoding Table --- */
/* Padding character string starts at offset 64. */
```

[↑ Back to docs](base64_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `table64`

```

static CURLcode base64_encode(const char *table64,
                              const char *inputbuff, size_t insize,
```

[↑ Back to docs](base64_c_docs.md)

### `terminate`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `terminated`

```
 *
 * Given a base64 NUL-terminated string at src, decode it and return a
 * pointer in *outptr to a newly allocated memory area holding decoded
```

[↑ Back to docs](base64_c_docs.md)

### `terminator`

```

  /* Allocate our buffer including room for a null-terminator */
  newstr = malloc(rawlen + 1);
```

[↑ Back to docs](base64_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)

### `two`

```
    padding++;
    /* A maximum of two = padding characters is allowed */
    if(padding > 2)
```

[↑ Back to docs](base64_c_docs.md)


## U

### `UINT_MAX`

```
#if SIZEOF_SIZE_T == 4
  if(insize > UINT_MAX/4)
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](base64_c_docs.md)

### `URL`

```

#if !defined(CURL_DISABLE_HTTP_AUTH) || defined(USE_SSH) || \
  !defined(CURL_DISABLE_LDAP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `USE_SSH`

```

#if !defined(CURL_DISABLE_HTTP_AUTH) || defined(USE_SSH) || \
  !defined(CURL_DISABLE_LDAP) || \
```

[↑ Back to docs](base64_c_docs.md)

### `USE_SSL`

```
  !defined(CURL_DISABLE_DIGEST_AUTH) || \
  !defined(CURL_DISABLE_DOH) || defined(USE_SSL) || defined(BUILDING_CURL)
#include "curl/curl.h"
```

[↑ Back to docs](base64_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1302
 */
```

[↑ Back to docs](base64_c_docs.md)

### `unless`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `unsigned`

```

static const unsigned char decodetable[] =
{ 62, 255, 255, 255, 63, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 255, 255, 255,
```

[↑ Back to docs](base64_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `users`

```

#endif /* no users so disabled */

```

[↑ Back to docs](base64_c_docs.md)


## V

### `val`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `valid`

```
 * Returns CURLE_OK on success, otherwise specific error code. Function
 * output shall not be considered valid unless CURLE_OK is returned.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `variable`

```
 * pointer in *outptr to a newly allocated memory area holding decoded
 * data. Size of decoded data is returned in variable pointed by outlen.
 *
```

[↑ Back to docs](base64_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](base64_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](base64_c_docs.md)

### `When`

```
 *
 * When decoded data length is 0, returns NULL in *outptr.
 *
```

[↑ Back to docs](base64_c_docs.md)

### `warnless`

```
#include "curl/curl.h"
#include "warnless.h"
#include "curl_base64.h"
```

[↑ Back to docs](base64_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](base64_c_docs.md)

### `while`

```
  /* srclen is at least 4 here */
  while(src[srclen - 1 - padding] == '=') {
    /* count padding characters */
```

[↑ Back to docs](base64_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](base64_c_docs.md)

### `with`

```

/* The Base 64 encoding with a URL and filename safe alphabet, RFC 4648
   section 5 */
```

[↑ Back to docs](base64_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](base64_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](base64_c_docs.md)


## Z

### `Zero`

```

  /* Zero terminate */
  *pos = '\0';
```

[↑ Back to docs](base64_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
