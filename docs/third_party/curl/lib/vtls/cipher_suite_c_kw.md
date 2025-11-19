# Keywords Index: cipher_suite.c

**Source:** `third_party/curl/lib/vtls/cipher_suite.c`
**Total Keywords:** 300

---


## A

### `ADH`

```
  "40" "\0"
  "ADH" "\0"
  "AECDH" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `AECDH`

```
  "ADH" "\0"
  "AECDH" "\0"
  "anon" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `AES`

```
  "8" "\0"
  "AES" "\0"
  "AES128" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `AES128`

```
  "AES" "\0"
  "AES128" "\0"
  "AES256" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `AES256`

```
  "AES128" "\0"
  "AES256" "\0"
  "CBC" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ARIA`

```
#if defined(USE_MBEDTLS)
  "ARIA" "\0"
  "ARIA128" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ARIA128`

```
  "ARIA" "\0"
  "ARIA128" "\0"
  "ARIA256" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ARIA256`

```
  "ARIA128" "\0"
  "ARIA256" "\0"
  "CAMELLIA" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `able`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `above`

```
;
/* Indexes of above cs_txt */
enum {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `aliases`

```
#if defined(USE_SECTRANSP)
  /* entries marked bc are backward compatible aliases for old OpenSSL names */
  CS_ENTRY(0x0003, TLS,RSA,EXPORT,WITH,RC4,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `all`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `anon`

```
  "AECDH" "\0"
  "anon" "\0"
  "DES40" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `append`

```

    /* append the part string to the buffer */
    if(i > 0)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## B

### `backends`

```
/*
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `backward`

```
#if defined(USE_SECTRANSP)
  /* entries marked bc are backward compatible aliases for old OpenSSL names */
  CS_ENTRY(0x0003, TLS,RSA,EXPORT,WITH,RC4,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `because`

```
 * convert a string representation to an IANA id, we do not use that
 * because it does not support "standard" OpenSSL cipher suite
 * names, nor IANA...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `below`

```
/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
static const char *cs_txt =
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `binary`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `bits`

```

  /* zip the 8 indexes into 48 bits */
  zip[0] = (uint8_t) (indexes[0] << 2 | (indexes[1] & 0x3F) >> 4);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `bool`

```

static bool cs_is_separator(char c)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `break`

```
      if(elen == len && strncasecompare(entry, cur, len))
        break;
      entry += elen + 1;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `buf`

```
static int cs_zip_to_str(const uint8_t zip[6],
                         char *buf, size_t buf_size)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `buf_size`

```
static int cs_zip_to_str(const uint8_t zip[6],
                         char *buf, size_t buf_size)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `buffer`

```

    /* append the part string to the buffer */
    if(i > 0)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `bytes`

```
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
 */
```

[↑ Back to docs](cipher_suite_c_docs.md)


## C

### `CAMELLIA`

```
  "ARIA256" "\0"
  "CAMELLIA" "\0"
  "CAMELLIA128" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CAMELLIA128`

```
  "CAMELLIA" "\0"
  "CAMELLIA128" "\0"
  "CAMELLIA256" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CAMELLIA256`

```
  "CAMELLIA128" "\0"
  "CAMELLIA256" "\0"
#endif
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CBC`

```
  "AES256" "\0"
  "CBC" "\0"
  "CBC3" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CBC3`

```
  "CBC" "\0"
  "CBC3" "\0"
  "CCM" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CCM`

```
  "CBC3" "\0"
  "CCM" "\0"
  "CCM8" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CCM8`

```
  "CCM" "\0"
  "CCM8" "\0"
  "CHACHA20" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CHACHA20`

```
  "CCM8" "\0"
  "CHACHA20" "\0"
  "DES" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `COMMANOSPACE`

```

/* !checksrc! disable COMMANOSPACE all */
static const struct cs_entry cs_list [] = {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_ENTRY`

```
}
#define CS_ENTRY(id, a, b, c, d, e, f, g, h)  \
{                                             \
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_LIST_LEN`

```
};
#define CS_LIST_LEN (sizeof(cs_list) / sizeof(cs_list[0]))

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_`

```
enum {
  CS_TXT_IDX_,
  CS_TXT_IDX_TLS,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_128`

```
  CS_TXT_IDX_WITH,
  CS_TXT_IDX_128,
  CS_TXT_IDX_256,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_256`

```
  CS_TXT_IDX_128,
  CS_TXT_IDX_256,
  CS_TXT_IDX_3DES,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_3DES`

```
  CS_TXT_IDX_256,
  CS_TXT_IDX_3DES,
  CS_TXT_IDX_8,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_40`

```
#if defined(USE_SECTRANSP)
  CS_TXT_IDX_40,
  CS_TXT_IDX_ADH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_8`

```
  CS_TXT_IDX_3DES,
  CS_TXT_IDX_8,
  CS_TXT_IDX_AES,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ADH`

```
  CS_TXT_IDX_40,
  CS_TXT_IDX_ADH,
  CS_TXT_IDX_AECDH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_AECDH`

```
  CS_TXT_IDX_ADH,
  CS_TXT_IDX_AECDH,
  CS_TXT_IDX_anon,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_AES`

```
  CS_TXT_IDX_8,
  CS_TXT_IDX_AES,
  CS_TXT_IDX_AES128,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_AES128`

```
  CS_TXT_IDX_AES,
  CS_TXT_IDX_AES128,
  CS_TXT_IDX_AES256,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_AES256`

```
  CS_TXT_IDX_AES128,
  CS_TXT_IDX_AES256,
  CS_TXT_IDX_CBC,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ARIA`

```
#if defined(USE_MBEDTLS)
  CS_TXT_IDX_ARIA,
  CS_TXT_IDX_ARIA128,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ARIA128`

```
  CS_TXT_IDX_ARIA,
  CS_TXT_IDX_ARIA128,
  CS_TXT_IDX_ARIA256,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ARIA256`

```
  CS_TXT_IDX_ARIA128,
  CS_TXT_IDX_ARIA256,
  CS_TXT_IDX_CAMELLIA,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CAMELLIA`

```
  CS_TXT_IDX_ARIA256,
  CS_TXT_IDX_CAMELLIA,
  CS_TXT_IDX_CAMELLIA128,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CAMELLIA128`

```
  CS_TXT_IDX_CAMELLIA,
  CS_TXT_IDX_CAMELLIA128,
  CS_TXT_IDX_CAMELLIA256,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CAMELLIA256`

```
  CS_TXT_IDX_CAMELLIA128,
  CS_TXT_IDX_CAMELLIA256,
#endif
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CBC`

```
  CS_TXT_IDX_AES256,
  CS_TXT_IDX_CBC,
  CS_TXT_IDX_CBC3,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CBC3`

```
  CS_TXT_IDX_CBC,
  CS_TXT_IDX_CBC3,
  CS_TXT_IDX_CCM,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CCM`

```
  CS_TXT_IDX_CBC3,
  CS_TXT_IDX_CCM,
  CS_TXT_IDX_CCM8,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CCM8`

```
  CS_TXT_IDX_CCM,
  CS_TXT_IDX_CCM8,
  CS_TXT_IDX_CHACHA20,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_CHACHA20`

```
  CS_TXT_IDX_CCM8,
  CS_TXT_IDX_CHACHA20,
  CS_TXT_IDX_DES,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_DES`

```
  CS_TXT_IDX_CHACHA20,
  CS_TXT_IDX_DES,
  CS_TXT_IDX_DHE,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_DES40`

```
  CS_TXT_IDX_anon,
  CS_TXT_IDX_DES40,
  CS_TXT_IDX_DH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_DH`

```
  CS_TXT_IDX_DES,
  CS_TXT_IDX_DHE,
  CS_TXT_IDX_ECDH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_DHE`

```
  CS_TXT_IDX_DES,
  CS_TXT_IDX_DHE,
  CS_TXT_IDX_ECDH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_DSS`

```
  CS_TXT_IDX_DH,
  CS_TXT_IDX_DSS,
  CS_TXT_IDX_EDH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ECDH`

```
  CS_TXT_IDX_DHE,
  CS_TXT_IDX_ECDH,
  CS_TXT_IDX_ECDHE,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ECDHE`

```
  CS_TXT_IDX_ECDH,
  CS_TXT_IDX_ECDHE,
  CS_TXT_IDX_ECDSA,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_ECDSA`

```
  CS_TXT_IDX_ECDHE,
  CS_TXT_IDX_ECDSA,
  CS_TXT_IDX_EDE,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_EDE`

```
  CS_TXT_IDX_ECDSA,
  CS_TXT_IDX_EDE,
  CS_TXT_IDX_GCM,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_EDH`

```
  CS_TXT_IDX_DSS,
  CS_TXT_IDX_EDH,
  CS_TXT_IDX_EXP,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_EXP`

```
  CS_TXT_IDX_EDH,
  CS_TXT_IDX_EXP,
  CS_TXT_IDX_EXPORT,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_EXPORT`

```
  CS_TXT_IDX_EXP,
  CS_TXT_IDX_EXPORT,
  CS_TXT_IDX_IDEA,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_GCM`

```
  CS_TXT_IDX_EDE,
  CS_TXT_IDX_GCM,
  CS_TXT_IDX_MD5,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_IDEA`

```
  CS_TXT_IDX_EXPORT,
  CS_TXT_IDX_IDEA,
  CS_TXT_IDX_RC2,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_MD5`

```
  CS_TXT_IDX_GCM,
  CS_TXT_IDX_MD5,
  CS_TXT_IDX_NULL,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_NULL`

```
  CS_TXT_IDX_MD5,
  CS_TXT_IDX_NULL,
  CS_TXT_IDX_POLY1305,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_POLY1305`

```
  CS_TXT_IDX_NULL,
  CS_TXT_IDX_POLY1305,
  CS_TXT_IDX_PSK,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_PSK`

```
  CS_TXT_IDX_POLY1305,
  CS_TXT_IDX_PSK,
  CS_TXT_IDX_RSA,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_RC2`

```
  CS_TXT_IDX_IDEA,
  CS_TXT_IDX_RC2,
  CS_TXT_IDX_RC4,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_RC4`

```
  CS_TXT_IDX_RC2,
  CS_TXT_IDX_RC4,
#endif
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_RSA`

```
  CS_TXT_IDX_PSK,
  CS_TXT_IDX_RSA,
  CS_TXT_IDX_SHA,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_SHA`

```
  CS_TXT_IDX_RSA,
  CS_TXT_IDX_SHA,
  CS_TXT_IDX_SHA256,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_SHA256`

```
  CS_TXT_IDX_SHA,
  CS_TXT_IDX_SHA256,
  CS_TXT_IDX_SHA384,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_SHA384`

```
  CS_TXT_IDX_SHA256,
  CS_TXT_IDX_SHA384,
#if defined(USE_MBEDTLS)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_TLS`

```
  CS_TXT_IDX_,
  CS_TXT_IDX_TLS,
  CS_TXT_IDX_WITH,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_WITH`

```
  CS_TXT_IDX_TLS,
  CS_TXT_IDX_WITH,
  CS_TXT_IDX_128,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_IDX_anon`

```
  CS_TXT_IDX_AECDH,
  CS_TXT_IDX_anon,
  CS_TXT_IDX_DES40,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_TXT_LEN`

```
#endif
  CS_TXT_LEN,
};
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CS_ZIP_IDX`

```

#define CS_ZIP_IDX(a, b, c, d, e, f, g, h)    \
{                                             \
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `CURLOPT_SSL_CIPHER_LIST`

```
/*
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Curl_cipher_suite_get_str`

```

int Curl_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size,
                              bool prefer_rfc)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Curl_cipher_suite_lookup_id`

```

uint16_t Curl_cipher_suite_lookup_id(const char *cs_str, size_t cs_len)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Curl_cipher_suite_walk_str`

```

uint16_t Curl_cipher_suite_walk_str(const char **str, const char **end)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `case`

```
#include "curl_printf.h"
#include "strcase.h"
#include <string.h>
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `char`

```
   keep indexes below in sync with this! */
static const char *cs_txt =
  "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `checksrc`

```

/* !checksrc! disable COMMANOSPACE all */
static const struct cs_entry cs_list [] = {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cipher`

```
#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
#include "curl_printf.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cipher_suite`

```
#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
#include "curl_printf.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `compatible`

```
#if defined(USE_SECTRANSP)
  /* entries marked bc are backward compatible aliases for old OpenSSL names */
  CS_ENTRY(0x0003, TLS,RSA,EXPORT,WITH,RC4,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `compress`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `const`

```
   keep indexes below in sync with this! */
static const char *cs_txt =
  "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `continue`

```
    if(cs_list[i].id != id)
      continue;
    if((cs_list[i].zip[0] >> 2 != CS_TXT_IDX_TLS) == !prefer_rfc) {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `convert`

```
 * mbedTLS NOTE: mbedTLS has mbedtls_ssl_get_ciphersuite_id() to
 * convert a string representation to an IANA id, we do not use that
 * because it do...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_entry`

```

struct cs_entry {
  uint16_t id;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_is_separator`

```

static bool cs_is_separator(char c)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_len`

```

static int cs_str_to_zip(const char *cs_str, size_t cs_len,
                         uint8_t zip[6])
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_list`

```
/* !checksrc! disable COMMANOSPACE all */
static const struct cs_entry cs_list [] = {
  CS_ENTRY(0x002F, TLS,RSA,WITH,AES,128,CBC,SHA,),
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_str`

```

static int cs_str_to_zip(const char *cs_str, size_t cs_len,
                         uint8_t zip[6])
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_str_to_zip`

```

static int cs_str_to_zip(const char *cs_str, size_t cs_len,
                         uint8_t zip[6])
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_txt`

```
   keep indexes below in sync with this! */
static const char *cs_txt =
  "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cs_zip_to_str`

```

static int cs_zip_to_str(const uint8_t zip[6],
                         char *buf, size_t buf_size)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `cur`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `curl_printf`

```
#include "cipher_suite.h"
#include "curl_printf.h"
#include "strcase.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cipher_suite_c_docs.md)


## D

### `DES`

```
  "256" "\0"
  "3DES" "\0"
  "8" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `DES40`

```
  "anon" "\0"
  "DES40" "\0"
  "DH" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `DHE`

```
  "DES" "\0"
  "DHE" "\0"
  "ECDH" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `DSS`

```
  "DH" "\0"
  "DSS" "\0"
  "EDH" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `default`

```
      return true;
    default:;
  }
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `define`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `defined`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `determine`

```

    /* determine the length of the part */
    cur = nxt;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `disable`

```

/* !checksrc! disable COMMANOSPACE all */
static const struct cs_entry cs_list [] = {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `does`

```
 * convert a string representation to an IANA id, we do not use that
 * because it does not support "standard" OpenSSL cipher suite
 * names, nor IANA...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `down`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)


## E

### `ECDH`

```
  "DHE" "\0"
  "ECDH" "\0"
  "ECDHE" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ECDHE`

```
  "ECDH" "\0"
  "ECDHE" "\0"
  "ECDSA" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ECDSA`

```
  "ECDHE" "\0"
  "ECDSA" "\0"
  "EDE" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `EDE`

```
  "ECDSA" "\0"
  "EDE" "\0"
  "GCM" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `EDH`

```
  "DSS" "\0"
  "EDH" "\0"
  "EXP" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `EXP`

```
  "EDH" "\0"
  "EXP" "\0"
  "EXPORT" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `EXPORT`

```
  "EXP" "\0"
  "EXPORT" "\0"
  "IDEA" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `each`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `elen`

```
    for(idx = 1, entry = cs_txt + 1; idx < CS_TXT_LEN; idx++) {
      size_t elen = strlen(entry);
      if(elen == len && strncasecompare(entry, cur,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `else`

```
      r = msnprintf(&buf[len], buf_size - len, "%c%s", separator, entry);
    else
      r = msnprintf(&buf[len], buf_size - len, "%s", entry);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `empty`

```

    /* lookup index for the part (skip empty string at 0) */
    for(idx = 1, entry = cs_txt + 1; idx < CS_TXT_LEN; idx++) {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `end`

```
/*
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `endif`

```
  "CAMELLIA256" "\0"
#endif
#if defined(USE_SECTRANSP)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `entries`

```

/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `entry`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `enum`

```
/* Indexes of above cs_txt */
enum {
  CS_TXT_IDX_,
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## F

### `false`

```
  }
  return false;
}
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `first`

```
{
  /* move string pointer to first non-separator or end of string */
  for(; cs_is_separator(*str[0]); (*str)++);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `for`

```

/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## G

### `GCM`

```
  "EDE" "\0"
  "GCM" "\0"
  "MD5" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)


## H

### `has`

```
/*
 * mbedTLS NOTE: mbedTLS has mbedtls_ssl_get_ciphersuite_id() to
 * convert a string representation to an IANA id, we do not use that
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## I

### `IANA`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `IDEA`

```
  "EXPORT" "\0"
  "IDEA" "\0"
  "RC2" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Indexes`

```
;
/* Indexes of above cs_txt */
enum {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `ids`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `idx`

```
  char separator = '-';
  int idx, i = 0;
  size_t len;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `index`

```
/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
static const char *cs_txt =
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `indexes`

```
/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
static const char *cs_txt =
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `int`

```
#include "cipher_suite.h"
#include "curl_printf.h"
#include "strcase.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `into`

```

  /* zip the 8 indexes into 48 bits */
  zip[0] = (uint8_t) (indexes[0] << 2 | (indexes[1] & 0x3F) >> 4);
```

[↑ Back to docs](cipher_suite_c_docs.md)


## J

### `Jan`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `jan`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `keep`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `len`

```

static int cs_str_to_zip(const char *cs_str, size_t cs_len,
                         uint8_t zip[6])
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `length`

```

    /* determine the length of the part */
    cur = nxt;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `list`

```
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
 * IANA ids, we ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `look`

```
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and IANA) to be able to look up the IANA ids.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `lookup`

```

    /* lookup index for the part (skip empty string at 0) */
    for(idx = 1, entry = cs_txt + 1; idx < CS_TXT_LEN; idx++) {
```

[↑ Back to docs](cipher_suite_c_docs.md)


## M

### `MD5`

```
  "GCM" "\0"
  "MD5" "\0"
  "NULL" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `marked`

```
#if defined(USE_SECTRANSP)
  /* entries marked bc are backward compatible aliases for old OpenSSL names */
  CS_ENTRY(0x0003, TLS,RSA,EXPORT,WITH,RC4,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `max`

```

/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `mbedtls_ssl_get_ciphersuite_id`

```
/*
 * mbedTLS NOTE: mbedTLS has mbedtls_ssl_get_ciphersuite_id() to
 * convert a string representation to an IANA id, we do not use that
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `memcmp`

```
    for(i = 0; i < CS_LIST_LEN; i++) {
      if(memcmp(cs_list[i].zip, zip, sizeof(zip)) == 0)
        return cs_list[i].id;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `move`

```
{
  /* move string pointer to first non-separator or end of string */
  for(; cs_is_separator(*str[0]); (*str)++);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `msnprintf`

```
    if(i > 0)
      r = msnprintf(&buf[len], buf_size - len, "%c%s", separator, entry);
    else
```

[↑ Back to docs](cipher_suite_c_docs.md)


## N

### `NOTE`

```
/*
 * mbedTLS NOTE: mbedTLS has mbedtls_ssl_get_ciphersuite_id() to
 * convert a string representation to an IANA id, we do not use that
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `NULL`

```
  "MD5" "\0"
  "NULL" "\0"
  "POLY1305" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `names`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `natively`

```
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
 * IANA ids, we ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `need`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `net`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `next`

```

  /* move end pointer to next separator or end of string */
  for(*end = *str; *end[0] != '\0' && !cs_is_separator(*end[0]); (*end)++);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `non`

```
  "AECDH" "\0"
  "anon" "\0"
  "DES40" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `nor`

```
 * because it does not support "standard" OpenSSL cipher suite
 * names, nor IANA names.
 */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `not`

```
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
 * IANA ids, we ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `nxt`

```
  const char *entry, *cur;
  const char *nxt = cs_str;
  const char *end = cs_str + cs_len;
```

[↑ Back to docs](cipher_suite_c_docs.md)


## O

### `OpenSSL`

```
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and IANA) to be able to look up the IANA ids.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `old`

```
#if defined(USE_SECTRANSP)
  /* entries marked bc are backward compatible aliases for old OpenSSL names */
  CS_ENTRY(0x0003, TLS,RSA,EXPORT,WITH,RC4,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `option`

```
/*
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
```

[↑ Back to docs](cipher_suite_c_docs.md)


## P

### `POLY1305`

```
  "NULL" "\0"
  "POLY1305" "\0"
  "PSK" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `PSK`

```
  "POLY1305" "\0"
  "PSK" "\0"
  "RSA" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `parts`

```

/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `pointer`

```
{
  /* move string pointer to first non-separator or end of string */
  for(; cs_is_separator(*str[0]); (*str)++);
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `prefer_rfc`

```
int Curl_cipher_suite_get_str(uint16_t id, char *buf, size_t buf_size,
                              bool prefer_rfc)
{
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `preprocessor`

```
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
 */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)


## R

### `RC2`

```
  "IDEA" "\0"
  "RC2" "\0"
  "RC4" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `RC4`

```
  "RC2" "\0"
  "RC4" "\0"
#endif
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `RSA`

```
  "PSK" "\0"
  "RSA" "\0"
  "SHA" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `representation`

```
 * mbedTLS NOTE: mbedTLS has mbedtls_ssl_get_ciphersuite_id() to
 * convert a string representation to an IANA id, we do not use that
 * because it do...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `return`

```
    if(i == 8)
      return -1;

```

[↑ Back to docs](cipher_suite_c_docs.md)


## S

### `SHA`

```
  "RSA" "\0"
  "SHA" "\0"
  "SHA256" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `SHA256`

```
  "SHA" "\0"
  "SHA256" "\0"
  "SHA384" "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `SHA384`

```
  "SHA256" "\0"
  "SHA384" "\0"
#if defined(USE_MBEDTLS)
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `SSL`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `see`

```

/* NOTE: also see tests/unit/unit3205.c */

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `separator`

```
  const char *end = cs_str + cs_len;
  char separator = '-';
  int idx, i = 0;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `setting`

```
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
 * IANA ids, we ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `size`

```
 *
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `size_t`

```

static int cs_str_to_zip(const char *cs_str, size_t cs_len,
                         uint8_t zip[6])
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `sizeof`

```
};
#define CS_LIST_LEN (sizeof(cs_list) / sizeof(cs_list[0]))

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `skip`

```

    /* lookup index for the part (skip empty string at 0) */
    for(idx = 1, entry = cs_txt + 1; idx < CS_TXT_LEN; idx++) {
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `split`

```

  /* split the cipher string by '-' or '_' */
  if(strncasecompare(cs_str, "TLS", 3))
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `standard`

```
 * convert a string representation to an IANA id, we do not use that
 * because it does not support "standard" OpenSSL cipher suite
 * names, nor IANA...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `static`

```
   keep indexes below in sync with this! */
static const char *cs_txt =
  "\0"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `strcase`

```
#include "curl_printf.h"
#include "strcase.h"
#include <string.h>
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `string`

```
#include "strcase.h"
#include <string.h>

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `strlen`

```
    for(idx = 1, entry = cs_txt + 1; idx < CS_TXT_LEN; idx++) {
      size_t elen = strlen(entry);
      if(elen == len && strncasecompare(entry, cur,...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `strncasecompare`

```
  /* split the cipher string by '-' or '_' */
  if(strncasecompare(cs_str, "TLS", 3))
    separator = '_';
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `struct`

```

struct cs_entry {
  uint16_t id;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `suite`

```
#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
#include "curl_printf.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `support`

```
/*
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `supported`

```
 * that do not support it natively, but do support setting a list of
 * IANA ids, we need a list of all supported cipher suite names
 * (OpenSSL and I...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `switch`

```
{
  switch(c) {
    case ' ':
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `sync`

```
/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
static const char *cs_txt =
```

[↑ Back to docs](cipher_suite_c_docs.md)


## T

### `TLS`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `TLS_UNKNOWN_0x`

```
  if(r < 0)
    msnprintf(buf, buf_size, "TLS_UNKNOWN_0x%04x", id);

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `Text`

```

/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `tests`

```

/* NOTE: also see tests/unit/unit3205.c */

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `that`

```
 * To support the CURLOPT_SSL_CIPHER_LIST option on SSL backends
 * that do not support it natively, but do support setting a list of
 * IANA ids, we ...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `they`

```
#if defined(USE_MBEDTLS)
  /* entries marked ns are "non-standard", they are not in OpenSSL */
  CS_ENTRY(0x0041, TLS,RSA,WITH,CAMELLIA,128,CBC,SHA,),
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `true`

```
    case ';':
      return true;
    default:;
```

[↑ Back to docs](cipher_suite_c_docs.md)


## U

### `USE_BEARSSL`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `USE_MBEDTLS`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `USE_SECTRANSP`

```

#if defined(USE_SECTRANSP) || defined(USE_MBEDTLS) || defined(USE_BEARSSL)
#include "cipher_suite.h"
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `uint16_t`

```
struct cs_entry {
  uint16_t id;
  uint8_t zip[6];
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `uint8_t`

```
{                                             \
  (uint8_t) ((a) << 2 | ((b) & 0x3F) >> 4),   \
  (uint8_t) ((b) << 4 | ((c) & 0x3F) >> 2),   \
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `unit`

```

/* NOTE: also see tests/unit/unit3205.c */

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `unit3205`

```

/* NOTE: also see tests/unit/unit3205.c */

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `unzip`

```

  /* unzip the 8 indexes */
  indexes[0] = zip[0] >> 2;
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `using`

```
 * To keep the binary size of this list down we compress each entry
 * down to 2 + 6 bytes using the C preprocessor.
 */
```

[↑ Back to docs](cipher_suite_c_docs.md)


## V

### `Venekamp`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `venekamp`

```
 *
 * Copyright (C) Jan Venekamp, <jan@venekamp.net>
 *
```

[↑ Back to docs](cipher_suite_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `WITH`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `while`

```
    indexes[i++] = (uint8_t) idx;
  } while(nxt < end && *(nxt++) != '\0');

```

[↑ Back to docs](cipher_suite_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `with`

```
/* Text for cipher suite parts (max 64 entries),
   keep indexes below in sync with this! */
static const char *cs_txt =
```

[↑ Back to docs](cipher_suite_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](cipher_suite_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](cipher_suite_c_docs.md)


## Z

### `zip`

```
  uint16_t id;
  uint8_t zip[6];
};
```

[↑ Back to docs](cipher_suite_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
