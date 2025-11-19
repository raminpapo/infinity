# Keywords Index: idn.c

**Source:** `third_party/curl/lib/idn.c`
**Total Keywords:** 245

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](idn_c_docs.md)

### `ASCII`

```
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
    if(!U_FAILURE(err)) {
```

[↑ Back to docs](idn_c_docs.md)

### `allocated`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `any`

```
/*
 * Perform any necessary IDN conversion of hostname
 */
```

[↑ Back to docs](idn_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)


## B

### `bad`

```

  if(!hostname) /* bad input, consider it ASCII! */
    return TRUE;
```

[↑ Back to docs](idn_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](idn_c_docs.md)

### `better`

```
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
```

[↑ Back to docs](idn_c_docs.md)

### `bool`

```
 */
bool Curl_is_ASCII_name(const char *hostname)
{
```

[↑ Back to docs](idn_c_docs.md)

### `buffer`

```
      UIDNAInfo info = UIDNA_INFO_INITIALIZER;
      char buffer[MAX_HOST_LENGTH] = {0};
      (void)uidna_nameToASCII_UTF8(idna, in, -1, buffer,
```

[↑ Back to docs](idn_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    /* a too old libidn2 version */
    result = CURLE_NOT_BUILT_IN;
#elif defined(USE_WIN32_IDN)
```

[↑ Back to docs](idn_c_docs.md)

### `CURLE_OK`

```
        if(*out)
          return CURLE_OK;
        else
```

[↑ Back to docs](idn_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
        else
          return CURLE_OUT_OF_MEMORY;
      }
```

[↑ Back to docs](idn_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  }
  return CURLE_URL_MALFORMAT;
}
```

[↑ Back to docs](idn_c_docs.md)

### `CURLcode`

```

static CURLcode mac_idn_to_ascii(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)

### `Check`

```
#ifdef USE_IDN
  /* Check name for non-ASCII and convert hostname if we can */
  if(!Curl_is_ASCII_name(host->name)) {
```

[↑ Back to docs](idn_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_free_idnconverted_hostname`

```
 */
void Curl_free_idnconverted_hostname(struct hostname *host)
{
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_idn_decode`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_idn_encode`

```

CURLcode Curl_idn_encode(const char *puny, char **output)
{
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_idnconvert_hostname`

```
 */
CURLcode Curl_idnconvert_hostname(struct hostname *host)
{
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_is_ASCII_name`

```
 */
bool Curl_is_ASCII_name(const char *hostname)
{
```

[↑ Back to docs](idn_c_docs.md)

### `Curl_safefree`

```
{
  Curl_safefree(host->encalloc);
}
```

[↑ Back to docs](idn_c_docs.md)

### `can`

```
#ifdef USE_IDN
  /* Check name for non-ASCII and convert hostname if we can */
  if(!Curl_is_ASCII_name(host->name)) {
```

[↑ Back to docs](idn_c_docs.md)

### `char`

```
#define IDN2_LOOKUP(name, host, flags)                          \
  idn2_lookup_ul((const char *)name, (char **)host, flags)
#endif
```

[↑ Back to docs](idn_c_docs.md)

### `characters`

```
    if(chars) {
      /* 'chars' is "the number of characters retrieved" */
      char *mstr = curlx_convert_wchar_to_UTF8(idn);
```

[↑ Back to docs](idn_c_docs.md)

### `chars`

```
    wchar_t punycode[IDN_MAX_LENGTH];
    int chars = IdnToAscii(0, in_w, (int)(wcslen(in_w) + 1), punycode,
                           IDN_MAX_LENGTH...
```

[↑ Back to docs](idn_c_docs.md)

### `compatibility`

```
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
      rc = IDN2_LOOKUP(input, &decoded, IDN2_TRANSITIONAL);
```

[↑ Back to docs](idn_c_docs.md)

### `consider`

```

  if(!hostname) /* bad input, consider it ASCII! */
    return TRUE;
```

[↑ Back to docs](idn_c_docs.md)

### `const`

```
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)name, (uint8_t **)host, flags)
#else
```

[↑ Back to docs](idn_c_docs.md)

### `conversion`

```
 /*
  * IDN conversions
  */
```

[↑ Back to docs](idn_c_docs.md)

### `conversions`

```
 /*
  * IDN conversions
  */
```

[↑ Back to docs](idn_c_docs.md)

### `convert`

```
{
  wchar_t *in_w = curlx_convert_UTF8_to_wchar(in);
  *out = NULL;
```

[↑ Back to docs](idn_c_docs.md)

### `converted`

```
 *
 * CURLE_URL_MALFORMAT - the hostname could not be converted
 * CURLE_OUT_OF_MEMORY - memory problem
```

[↑ Back to docs](idn_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](idn_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `could`

```
 *
 * CURLE_URL_MALFORMAT - the hostname could not be converted
 * CURLE_OUT_OF_MEMORY - memory problem
```

[↑ Back to docs](idn_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](idn_c_docs.md)

### `curl_multibyte`

```
#include "sendf.h"
#include "curl_multibyte.h"
#include "warnless.h"
```

[↑ Back to docs](idn_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](idn_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](idn_c_docs.md)

### `curlx_unicodefree`

```
                           IDN_MAX_LENGTH);
    curlx_unicodefree(in_w);
    if(chars) {
```

[↑ Back to docs](idn_c_docs.md)


## D

### `DWORD`

```
#if !defined(_WIN32_WINNT) || _WIN32_WINNT < 0x600
WINBASEAPI int WINAPI IdnToAscii(DWORD dwFlags,
                                 const WCHAR *lpUni...
```

[↑ Back to docs](idn_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `data`

```
#include "curl_setup.h"
#include "urldata.h"
#include "idn.h"
```

[↑ Back to docs](idn_c_docs.md)

### `decoded`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)

### `define`

```

#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
```

[↑ Back to docs](idn_c_docs.md)

### `defined`

```

#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
```

[↑ Back to docs](idn_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `display`

```
{
  /* set the name we use to display the hostname */
  host->dispname = host->name;
```

[↑ Back to docs](idn_c_docs.md)

### `dispname`

```
  /* set the name we use to display the hostname */
  host->dispname = host->name;

```

[↑ Back to docs](idn_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](idn_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `elif`

```
    result = CURLE_NOT_BUILT_IN;
#elif defined(USE_WIN32_IDN)
  result = win32_idn_to_ascii(input, &decoded);
```

[↑ Back to docs](idn_c_docs.md)

### `else`

```
  idn2_lookup_u8((const uint8_t *)name, (uint8_t **)host, flags)
#else
#define IDN2_LOOKUP(name, host, flags)                          \
```

[↑ Back to docs](idn_c_docs.md)

### `enc`

```

static CURLcode idn_encode(const char *puny, char **output)
{
```

[↑ Back to docs](idn_c_docs.md)

### `encalloc`

```
{
  Curl_safefree(host->encalloc);
}
```

[↑ Back to docs](idn_c_docs.md)

### `endif`

```
  idn2_lookup_ul((const char *)name, (char **)host, flags)
#endif
#endif  /* USE_LIBIDN2 */
```

[↑ Back to docs](idn_c_docs.md)

### `err`

```
  if(inlen < MAX_HOST_LENGTH) {
    UErrorCode err = U_ZERO_ERROR;
    UIDNA* idna = uidna_openUTS46(
```

[↑ Back to docs](idn_c_docs.md)

### `error`

```
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](idn_c_docs.md)


## F

### `FALSE`

```
    if(*ch++ & 0x80)
      return FALSE;
  }
```

[↑ Back to docs](idn_c_docs.md)

### `Frees`

```
/*
 * Frees data allocated by idnconvert_hostname()
 */
```

[↑ Back to docs](idn_c_docs.md)

### `fallback`

```
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
```

[↑ Back to docs](idn_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](idn_c_docs.md)

### `flags`

```
#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)na...
```

[↑ Back to docs](idn_c_docs.md)

### `for`

```

/* for macOS and iOS targets */
#if defined(USE_APPLE_IDN)
```

[↑ Back to docs](idn_c_docs.md)

### `form`

```
#if IDN2_VERSION_NUMBER >= 0x00140000
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perfo...
```

[↑ Back to docs](idn_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](idn_c_docs.md)


## G

### `get`

```

/* for macOS and iOS targets */
#if defined(USE_APPLE_IDN)
```

[↑ Back to docs](idn_c_docs.md)


## H

### `Helpers`

```
/*
 * Helpers for IDNA conversions.
 */
```

[↑ Back to docs](idn_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `host`

```
#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)na...
```

[↑ Back to docs](idn_c_docs.md)

### `hostname`

```
 */
bool Curl_is_ASCII_name(const char *hostname)
{
```

[↑ Back to docs](idn_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](idn_c_docs.md)


## I

### `IDN`

```
 /*
  * IDN conversions
  */
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_LOOKUP`

```
#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)na...
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_NFC_INPUT`

```
  if(idn2_check_version(IDN2_VERSION)) {
    int flags = IDN2_NFC_INPUT
#if IDN2_VERSION_NUMBER >= 0x00140000
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_NONTRANSITIONAL`

```
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
     ...
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_OK`

```
    int rc = IDN2_LOOKUP(input, &decoded, flags);
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_TRANSITIONAL`

```
         compatibility */
      rc = IDN2_LOOKUP(input, &decoded, IDN2_TRANSITIONAL);
    if(rc != IDN2_OK)
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_VERSION`

```
#ifdef USE_LIBIDN2
  if(idn2_check_version(IDN2_VERSION)) {
    int flags = IDN2_NFC_INPUT
```

[↑ Back to docs](idn_c_docs.md)

### `IDN2_VERSION_NUMBER`

```
    int flags = IDN2_NFC_INPUT
#if IDN2_VERSION_NUMBER >= 0x00140000
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
```

[↑ Back to docs](idn_c_docs.md)

### `IDNA`

```
    UErrorCode err = U_ZERO_ERROR;
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
```

[↑ Back to docs](idn_c_docs.md)

### `IDNA2003`

```
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
```

[↑ Back to docs](idn_c_docs.md)

### `IDNA_MALLOC_ERROR`

```
  if(rc != IDNA_SUCCESS)
    return rc == IDNA_MALLOC_ERROR ? CURLE_OUT_OF_MEMORY : CURLE_URL_MALFORMAT;
#elif defined(USE_WIN32_IDN)
```

[↑ Back to docs](idn_c_docs.md)

### `IDNA_SUCCESS`

```
  int rc = idn2_to_unicode_8z8z(puny, &enc, 0);
  if(rc != IDNA_SUCCESS)
    return rc == IDNA_MALLOC_ERROR ? CURLE_OUT_OF_MEMORY : CURLE_URL_MALFORMA...
```

[↑ Back to docs](idn_c_docs.md)

### `IDN_MAX_LENGTH`

```

#define IDN_MAX_LENGTH 255

```

[↑ Back to docs](idn_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](idn_c_docs.md)

### `IdnToAscii`

```
#if !defined(_WIN32_WINNT) || _WIN32_WINNT < 0x600
WINBASEAPI int WINAPI IdnToAscii(DWORD dwFlags,
                                 const WCHAR *lpUni...
```

[↑ Back to docs](idn_c_docs.md)

### `IdnToUnicode`

```
                                 int cchASCIIChar);
WINBASEAPI int WINAPI IdnToUnicode(DWORD dwFlags,
                                   const WCHAR *...
```

[↑ Back to docs](idn_c_docs.md)

### `idn`

```
#include "urldata.h"
#include "idn.h"
#include "sendf.h"
```

[↑ Back to docs](idn_c_docs.md)

### `idn2`

```
#ifdef USE_LIBIDN2
#include <idn2.h>

```

[↑ Back to docs](idn_c_docs.md)

### `idn2_check_version`

```
#ifdef USE_LIBIDN2
  if(idn2_check_version(IDN2_VERSION)) {
    int flags = IDN2_NFC_INPUT
```

[↑ Back to docs](idn_c_docs.md)

### `idn2_free`

```
    char *c = strdup(d);
    idn2_free(d);
    if(c)
```

[↑ Back to docs](idn_c_docs.md)

### `idn2_lookup_u8`

```
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)name, (uint8_t **)host, flags)
#else
```

[↑ Back to docs](idn_c_docs.md)

### `idn2_lookup_ul`

```
#define IDN2_LOOKUP(name, host, flags)                          \
  idn2_lookup_ul((const char *)name, (char **)host, flags)
#endif
```

[↑ Back to docs](idn_c_docs.md)

### `idn2_to_unicode_8z8z`

```
#ifdef USE_LIBIDN2
  int rc = idn2_to_unicode_8z8z(puny, &enc, 0);
  if(rc != IDNA_SUCCESS)
```

[↑ Back to docs](idn_c_docs.md)

### `idn_decode`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)

### `idn_encode`

```

static CURLcode idn_encode(const char *puny, char **output)
{
```

[↑ Back to docs](idn_c_docs.md)

### `idna`

```
#if defined(USE_APPLE_IDN)
#include <unicode/uidna.h>

```

[↑ Back to docs](idn_c_docs.md)

### `idnconvert_hostname`

```
/*
 * Frees data allocated by idnconvert_hostname()
 */
```

[↑ Back to docs](idn_c_docs.md)

### `ifdef`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](idn_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `in_w`

```
{
  wchar_t *in_w = curlx_convert_UTF8_to_wchar(in);
  *out = NULL;
```

[↑ Back to docs](idn_c_docs.md)

### `include`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](idn_c_docs.md)

### `info`

```
    if(!U_FAILURE(err)) {
      UIDNAInfo info = UIDNA_INFO_INITIALIZER;
      char buffer[MAX_HOST_LENGTH] = {0};
```

[↑ Back to docs](idn_c_docs.md)

### `inlen`

```
{
  size_t inlen = strlen(in);
  if(inlen < MAX_HOST_LENGTH) {
```

[↑ Back to docs](idn_c_docs.md)

### `input`

```

  if(!hostname) /* bad input, consider it ASCII! */
    return TRUE;
```

[↑ Back to docs](idn_c_docs.md)

### `int`

```
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)name, (uint8_t **)host, flags)
#else
```

[↑ Back to docs](idn_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `kernel32`

```
#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */

```

[↑ Back to docs](idn_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](idn_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](idn_c_docs.md)

### `libidn2`

```
  else
    /* a too old libidn2 version */
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](idn_c_docs.md)

### `libraries`

```
#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */

```

[↑ Back to docs](idn_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `local`

```
{
  /* get an UNSIGNED local version of the pointer */
  const unsigned char *ch = (const unsigned char *)hostname;
```

[↑ Back to docs](idn_c_docs.md)


## M

### `MAX_HOST_LENGTH`

```

#define MAX_HOST_LENGTH 512

```

[↑ Back to docs](idn_c_docs.md)

### `mac_ascii_to_idn`

```

static CURLcode mac_ascii_to_idn(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)

### `mac_idn_to_ascii`

```

static CURLcode mac_idn_to_ascii(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](idn_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](idn_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `mode`

```
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
```

[↑ Back to docs](idn_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `mstr`

```
    if(chars) {
      char *mstr = curlx_convert_wchar_to_UTF8(punycode);
      if(mstr) {
```

[↑ Back to docs](idn_c_docs.md)


## N

### `NULL`

```
  wchar_t *in_w = curlx_convert_UTF8_to_wchar(in);
  *out = NULL;
  if(in_w) {
```

[↑ Back to docs](idn_c_docs.md)

### `Normalize`

```
#if IDN2_VERSION_NUMBER >= 0x00140000
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perfo...
```

[↑ Back to docs](idn_c_docs.md)

### `name`

```
#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)na...
```

[↑ Back to docs](idn_c_docs.md)

### `necessary`

```
/*
 * Perform any necessary IDN conversion of hostname
 */
```

[↑ Back to docs](idn_c_docs.md)

### `non`

```
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
     ...
```

[↑ Back to docs](idn_c_docs.md)

### `normaliz`

```
#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */

```

[↑ Back to docs](idn_c_docs.md)

### `normalization`

```
#if IDN2_VERSION_NUMBER >= 0x00140000
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perfo...
```

[↑ Back to docs](idn_c_docs.md)

### `not`

```
 *
 * CURLE_URL_MALFORMAT - the hostname could not be converted
 * CURLE_OUT_OF_MEMORY - memory problem
```

[↑ Back to docs](idn_c_docs.md)

### `number`

```
    if(chars) {
      /* 'chars' is "the number of characters retrieved" */
      char *mstr = curlx_convert_wchar_to_UTF8(idn);
```

[↑ Back to docs](idn_c_docs.md)


## O

### `old`

```
  else
    /* a too old libidn2 version */
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](idn_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](idn_c_docs.md)

### `out`

```

static CURLcode mac_idn_to_ascii(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)

### `output`

```

static CURLcode win32_ascii_to_idn(const char *in, char **output)
{
```

[↑ Back to docs](idn_c_docs.md)


## P

### `Perform`

```
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
     ...
```

[↑ Back to docs](idn_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](idn_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](idn_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](idn_c_docs.md)

### `pointer`

```
{
  /* get an UNSIGNED local version of the pointer */
  const unsigned char *ch = (const unsigned char *)hostname;
```

[↑ Back to docs](idn_c_docs.md)

### `possible`

```
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `problem`

```
 * CURLE_URL_MALFORMAT - the hostname could not be converted
 * CURLE_OUT_OF_MEMORY - memory problem
 *
```

[↑ Back to docs](idn_c_docs.md)

### `processing`

```
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
         processing. */
      | IDN2_NONTRANSITIONAL
```

[↑ Back to docs](idn_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `puny`

```
  if(in_w) {
    wchar_t punycode[IDN_MAX_LENGTH];
    int chars = IdnToAscii(0, in_w, (int)(wcslen(in_w) + 1), punycode,
```

[↑ Back to docs](idn_c_docs.md)

### `punycode`

```
  if(in_w) {
    wchar_t punycode[IDN_MAX_LENGTH];
    int chars = IdnToAscii(0, in_w, (int)(wcslen(in_w) + 1), punycode,
```

[↑ Back to docs](idn_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `result`

```
  char *decoded = NULL;
  CURLcode result = CURLE_OK;
#ifdef USE_LIBIDN2
```

[↑ Back to docs](idn_c_docs.md)

### `retrieved`

```
    if(chars) {
      /* 'chars' is "the number of characters retrieved" */
      char *mstr = curlx_convert_wchar_to_UTF8(idn);
```

[↑ Back to docs](idn_c_docs.md)

### `return`

```
        if(*out)
          return CURLE_OK;
        else
```

[↑ Back to docs](idn_c_docs.md)

### `returns`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](idn_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](idn_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `sendf`

```
#include "idn.h"
#include "sendf.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](idn_c_docs.md)

### `set`

```

#include "curl_setup.h"
#include "urldata.h"
```

[↑ Back to docs](idn_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `size_t`

```
{
  size_t inlen = strlen(in);
  if(inlen < MAX_HOST_LENGTH) {
```

[↑ Back to docs](idn_c_docs.md)

### `sizeof`

```
      (void)uidna_nameToASCII_UTF8(idna, in, -1, buffer,
                                   sizeof(buffer) - 1, &info, &err);
      uidna_close(idna);
```

[↑ Back to docs](idn_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `static`

```

static CURLcode mac_idn_to_ascii(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)

### `stores`

```
  if(in_w) {
    WCHAR idn[IDN_MAX_LENGTH]; /* stores a UTF-16 string */
    int chars = IdnToUnicode(0, in_w, (int)(wcslen(in_w) + 1), idn,
```

[↑ Back to docs](idn_c_docs.md)

### `strdup`

```
      if(!U_FAILURE(err)) {
        *out = strdup(buffer);
        if(*out)
```

[↑ Back to docs](idn_c_docs.md)

### `string`

```
  if(in_w) {
    WCHAR idn[IDN_MAX_LENGTH]; /* stores a UTF-16 string */
    int chars = IdnToUnicode(0, in_w, (int)(wcslen(in_w) + 1), idn,
```

[↑ Back to docs](idn_c_docs.md)

### `strlen`

```
{
  size_t inlen = strlen(in);
  if(inlen < MAX_HOST_LENGTH) {
```

[↑ Back to docs](idn_c_docs.md)

### `struct`

```
 */
void Curl_free_idnconverted_hostname(struct hostname *host)
{
```

[↑ Back to docs](idn_c_docs.md)

### `successful`

```
      return result;
    /* successful */
    host->name = host->encalloc = decoded;
```

[↑ Back to docs](idn_c_docs.md)


## T

### `TR46`

```
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
     ...
```

[↑ Back to docs](idn_c_docs.md)

### `TRUE`

```
  if(!hostname) /* bad input, consider it ASCII! */
    return TRUE;

```

[↑ Back to docs](idn_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `Transitional`

```
    if(rc != IDN2_OK)
      /* fallback to TR46 Transitional mode for better IDNA2003
         compatibility */
```

[↑ Back to docs](idn_c_docs.md)

### `targets`

```

/* for macOS and iOS targets */
#if defined(USE_APPLE_IDN)
```

[↑ Back to docs](idn_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)

### `too`

```
  else
    /* a too old libidn2 version */
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](idn_c_docs.md)

### `transitional`

```
      /* IDN2_NFC_INPUT: Normalize input string using normalization form C.
         IDN2_NONTRANSITIONAL: Perform Unicode TR46 non-transitional
     ...
```

[↑ Back to docs](idn_c_docs.md)


## U

### `UErrorCode`

```
  if(inlen < MAX_HOST_LENGTH) {
    UErrorCode err = U_ZERO_ERROR;
    UIDNA* idna = uidna_openUTS46(
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNA`

```
    UErrorCode err = U_ZERO_ERROR;
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNAInfo`

```
    if(!U_FAILURE(err)) {
      UIDNAInfo info = UIDNA_INFO_INITIALIZER;
      char buffer[MAX_HOST_LENGTH] = {0};
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNA_CHECK_BIDI`

```
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
    if(!U_FAILURE(err)) {
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNA_INFO_INITIALIZER`

```
    if(!U_FAILURE(err)) {
      UIDNAInfo info = UIDNA_INFO_INITIALIZER;
      char buffer[MAX_HOST_LENGTH] = {0};
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNA_NONTRANSITIONAL_TO_ASCII`

```
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
    if(!U_FAILURE(err)) {
```

[↑ Back to docs](idn_c_docs.md)

### `UIDNA_NONTRANSITIONAL_TO_UNICODE`

```
    UIDNA* idna = uidna_openUTS46(
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_UNICODE, &err);
    if(!U_FAILURE(err)) {
```

[↑ Back to docs](idn_c_docs.md)

### `UNICODE`

```

#if defined(_WIN32) && defined(UNICODE)
#define IDN2_LOOKUP(name, host, flags)                                  \
```

[↑ Back to docs](idn_c_docs.md)

### `UNSIGNED`

```
{
  /* get an UNSIGNED local version of the pointer */
  const unsigned char *ch = (const unsigned char *)hostname;
```

[↑ Back to docs](idn_c_docs.md)

### `USE_APPLE_IDN`

```
/* for macOS and iOS targets */
#if defined(USE_APPLE_IDN)
#include <unicode/uidna.h>
```

[↑ Back to docs](idn_c_docs.md)

### `USE_IDN`

```

#ifdef USE_IDN
/*
```

[↑ Back to docs](idn_c_docs.md)

### `USE_LIBIDN2`

```

#ifdef USE_LIBIDN2
#include <idn2.h>
```

[↑ Back to docs](idn_c_docs.md)

### `USE_WIN32_IDN`

```

#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */
```

[↑ Back to docs](idn_c_docs.md)

### `UTF`

```
      char buffer[MAX_HOST_LENGTH] = {0};
      (void)uidna_nameToASCII_UTF8(idna, in, -1, buffer,
                                   sizeof(buffer) -...
```

[↑ Back to docs](idn_c_docs.md)

### `U_FAILURE`

```
      UIDNA_CHECK_BIDI|UIDNA_NONTRANSITIONAL_TO_ASCII, &err);
    if(!U_FAILURE(err)) {
      UIDNAInfo info = UIDNA_INFO_INITIALIZER;
```

[↑ Back to docs](idn_c_docs.md)

### `U_ZERO_ERROR`

```
  if(inlen < MAX_HOST_LENGTH) {
    UErrorCode err = U_ZERO_ERROR;
    UIDNA* idna = uidna_openUTS46(
```

[↑ Back to docs](idn_c_docs.md)

### `Unicode`

```
      char buffer[MAX_HOST_LENGTH] = {0};
      (void)uidna_nameToUnicodeUTF8(idna, in, -1, buffer,
                                    sizeof(buffer)...
```

[↑ Back to docs](idn_c_docs.md)

### `uidna`

```
#if defined(USE_APPLE_IDN)
#include <unicode/uidna.h>

```

[↑ Back to docs](idn_c_docs.md)

### `uidna_close`

```
                                   sizeof(buffer) - 1, &info, &err);
      uidna_close(idna);
      if(!U_FAILURE(err)) {
```

[↑ Back to docs](idn_c_docs.md)

### `uint8_t`

```
#define IDN2_LOOKUP(name, host, flags)                                  \
  idn2_lookup_u8((const uint8_t *)name, (uint8_t **)host, flags)
#else
```

[↑ Back to docs](idn_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](idn_c_docs.md)

### `unicode`

```
#if defined(USE_APPLE_IDN)
#include <unicode/uidna.h>

```

[↑ Back to docs](idn_c_docs.md)

### `unsigned`

```
  /* get an UNSIGNED local version of the pointer */
  const unsigned char *ch = (const unsigned char *)hostname;

```

[↑ Back to docs](idn_c_docs.md)

### `urldata`

```
#include "curl_setup.h"
#include "urldata.h"
#include "idn.h"
```

[↑ Back to docs](idn_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `using`

```
#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */

```

[↑ Back to docs](idn_c_docs.md)


## V

### `version`

```
 /*
  * IDN conversions
  */
```

[↑ Back to docs](idn_c_docs.md)

### `void`

```
      char buffer[MAX_HOST_LENGTH] = {0};
      (void)uidna_nameToASCII_UTF8(idna, in, -1, buffer,
                                   sizeof(buffer) -...
```

[↑ Back to docs](idn_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](idn_c_docs.md)

### `WCHAR`

```
WINBASEAPI int WINAPI IdnToAscii(DWORD dwFlags,
                                 const WCHAR *lpUnicodeCharStr,
                                 int c...
```

[↑ Back to docs](idn_c_docs.md)

### `WINAPI`

```
#if !defined(_WIN32_WINNT) || _WIN32_WINNT < 0x600
WINBASEAPI int WINAPI IdnToAscii(DWORD dwFlags,
                                 const WCHAR *lpUni...
```

[↑ Back to docs](idn_c_docs.md)

### `WINBASEAPI`

```
#if !defined(_WIN32_WINNT) || _WIN32_WINNT < 0x600
WINBASEAPI int WINAPI IdnToAscii(DWORD dwFlags,
                                 const WCHAR *lpUni...
```

[↑ Back to docs](idn_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](idn_c_docs.md)

### `Windows`

```
#ifdef USE_WIN32_IDN
/* using Windows kernel32 and normaliz libraries. */

```

[↑ Back to docs](idn_c_docs.md)

### `warnless`

```
#include "curl_multibyte.h"
#include "warnless.h"

```

[↑ Back to docs](idn_c_docs.md)

### `was`

```
/*
 * Curl_idn_decode() returns an allocated IDN decoded string if it was
 * possible. NULL on error.
```

[↑ Back to docs](idn_c_docs.md)

### `wchar_t`

```
{
  wchar_t *in_w = curlx_convert_UTF8_to_wchar(in);
  *out = NULL;
```

[↑ Back to docs](idn_c_docs.md)

### `wcslen`

```
    wchar_t punycode[IDN_MAX_LENGTH];
    int chars = IdnToAscii(0, in_w, (int)(wcslen(in_w) + 1), punycode,
                           IDN_MAX_LENGTH...
```

[↑ Back to docs](idn_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](idn_c_docs.md)

### `while`

```

  while(*ch) {
    if(*ch++ & 0x80)
```

[↑ Back to docs](idn_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](idn_c_docs.md)

### `win32_ascii_to_idn`

```

static CURLcode win32_ascii_to_idn(const char *in, char **output)
{
```

[↑ Back to docs](idn_c_docs.md)

### `win32_idn_to_ascii`

```

static CURLcode win32_idn_to_ascii(const char *in, char **out)
{
```

[↑ Back to docs](idn_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](idn_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](idn_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
