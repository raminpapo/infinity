# Keywords Index: escape.c

**Source:** `third_party/curl/lib/escape.c`
**Total Keywords:** 235

---


## A

### `ABI`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](escape_c_docs.md)

### `ASCII`

```
 *
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
```

[↑ Back to docs](escape_c_docs.md)

### `accept`

```
 * ctrl options:
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
```

[↑ Back to docs](escape_c_docs.md)

### `alloc`

```
/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */

```

[↑ Back to docs](escape_c_docs.md)

### `allocated`

```
/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */

```

[↑ Back to docs](escape_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `analyzer`

```
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.UndefinedBinaryOperatorResult) */
      *o...
```

[↑ Back to docs](escape_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `app`

```
    if(ISUNRESERVED(in)) {
      /* append this */
      if(Curl_dyn_addn(&d, &in, 1))
```

[↑ Back to docs](escape_c_docs.md)

### `append`

```
    if(ISUNRESERVED(in)) {
      /* append this */
      if(Curl_dyn_addn(&d, &in, 1))
```

[↑ Back to docs](escape_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `assert`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `assumed`

```
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
 *
```

[↑ Back to docs](escape_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](escape_c_docs.md)

### `binary`

```
 *
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
```

[↑ Back to docs](escape_c_docs.md)

### `buffer`

```
void Curl_hexencode(const unsigned char *src, size_t len, /* input length */
                    unsigned char *out, size_t olen) /* output buffer siz...
```

[↑ Back to docs](escape_c_docs.md)

### `byte`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `bytes`

```
 *                the data
 * - REJECT_ZERO: rejects decoded zero bytes
 *
```

[↑ Back to docs](escape_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](escape_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ns)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](escape_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
      Curl_safefree(*ostring);
      return CURLE_URL_MALFORMAT;
    }
```

[↑ Back to docs](escape_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```

  Curl_dyn_init(&d, CURL_MAX_INPUT_LENGTH * 3);

```

[↑ Back to docs](escape_c_docs.md)

### `CURLcode`

```

CURLcode Curl_urldecode(const char *string, size_t length,
                        char **ostring, size_t *olen,
```

[↑ Back to docs](escape_c_docs.md)

### `Converts`

```
 *
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
```

[↑ Back to docs](escape_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_dyn_addn`

```
      /* append this */
      if(Curl_dyn_addn(&d, &in, 1))
        return NULL;
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&d, CURL_MAX_INPUT_LENGTH * 3);

```

[↑ Back to docs](escape_c_docs.md)

### `Curl_dyn_ptr`

```

  return Curl_dyn_ptr(&d);
}
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_easy`

```
 */
char *curl_easy_escape(struct Curl_easy *data, const char *string,
                       int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_hexencode`

```
/*
 * Curl_hexencode()
 *
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_safefree`

```
       ((ctrl == REJECT_ZERO) && (in == 0))) {
      Curl_safefree(*ostring);
      return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](escape_c_docs.md)

### `Curl_urldecode`

```
/*
 * Curl_urldecode() URL decodes the given string.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `char`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `characters`

```
  while(length--) {
    /* treat the characters unsigned */
    unsigned char in = (unsigned char)*string++;
```

[↑ Back to docs](escape_c_docs.md)

### `clang`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)

### `codes`

```
/*
 * Curl_urldecode() URL decodes the given string.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `comment`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)

### `compatibility`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `const`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `control`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](escape_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `core`

```
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.UndefinedBinaryOperatorResult) */
      *o...
```

[↑ Back to docs](escape_c_docs.md)

### `crash`

```
  DEBUGASSERT(string);
  DEBUGASSERT(ctrl >= REJECT_NADA); /* crash on TRUE/FALSE */

```

[↑ Back to docs](escape_c_docs.md)

### `ctrl`

```
 *
 * ctrl options:
 * - REJECT_NADA: accept everything
```

[↑ Back to docs](escape_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `curl_easy_escape`

```
{
  return curl_easy_escape(NULL, string, inlength);
}
```

[↑ Back to docs](escape_c_docs.md)

### `curl_easy_unescape`

```
{
  return curl_easy_unescape(NULL, string, length, NULL);
}
```

[↑ Back to docs](escape_c_docs.md)

### `curl_escape`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `curl_free`

```
   the library's memory system */
void curl_free(void *p)
{
```

[↑ Back to docs](escape_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](escape_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](escape_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](escape_c_docs.md)

### `curl_unescape`

```
/* for ABI-compatibility with previous versions */
char *curl_unescape(const char *string, int length)
{
```

[↑ Back to docs](escape_c_docs.md)

### `curlx_uztosi`

```
      if(outputlen <= (size_t) INT_MAX)
        *olen = curlx_uztosi(outputlen);
      else
```

[↑ Back to docs](escape_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(string);
  DEBUGASSERT(ctrl >= REJECT_NADA); /* crash on TRUE/FALSE */
```

[↑ Back to docs](escape_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `data`

```

#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](escape_c_docs.md)

### `decoded`

```
 *                the data
 * - REJECT_ZERO: rejects decoded zero bytes
 *
```

[↑ Back to docs](escape_c_docs.md)

### `decodes`

```
/*
 * Curl_urldecode() URL decodes the given string.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `define`

```
/* the input is a single hex digit */
#define onehex2dec(x) hextable[x - '0']

```

[↑ Back to docs](escape_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `detect`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `different`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)

### `digit`

```

/* the input is a single hex digit */
#define onehex2dec(x) hextable[x - '0']
```

[↑ Back to docs](escape_c_docs.md)

### `digits`

```
       ISXDIGIT(string[1]) && ISXDIGIT(string[2])) {
      /* this is two hexadecimal digits following a '%' */
      in = (unsigned char)(onehex2dec(...
```

[↑ Back to docs](escape_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](escape_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `dynbuf`

```
  size_t length;
  struct dynbuf d;
  (void)data;
```

[↑ Back to docs](escape_c_docs.md)


## E

### `Escape`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `Escapes`

```

/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
```

[↑ Back to docs](escape_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `else`

```
    }
    else {
      /* encode it */
```

[↑ Back to docs](escape_c_docs.md)

### `encode`

```
    else {
      /* encode it */
      const char hex[] = "0123456789ABCDEF";
```

[↑ Back to docs](escape_c_docs.md)

### `encoded`

```
 *
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
```

[↑ Back to docs](escape_c_docs.md)

### `encoding`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `enum`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `environments`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)

### `error`

```
/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */

```

[↑ Back to docs](escape_c_docs.md)

### `escape`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `escaped`

```

/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
```

[↑ Back to docs](escape_c_docs.md)

### `everything`

```
 * ctrl options:
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
```

[↑ Back to docs](escape_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](escape_c_docs.md)


## F

### `FALSE`

```
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
 */
```

[↑ Back to docs](escape_c_docs.md)

### `For`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)

### `fail`

```
      else
        /* too large to return in an int, fail! */
        Curl_safefree(str);
```

[↑ Back to docs](escape_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `files`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](escape_c_docs.md)

### `following`

```
       ISXDIGIT(string[1]) && ISXDIGIT(string[2])) {
      /* this is two hexadecimal digits following a '%' */
      in = (unsigned char)(onehex2dec(...
```

[↑ Back to docs](escape_c_docs.md)

### `for`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `free`

```
       ((ctrl == REJECT_ZERO) && (in == 0))) {
      Curl_safefree(*ostring);
      return CURLE_URL_MALFORMAT;
```

[↑ Back to docs](escape_c_docs.md)

### `functions`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](escape_c_docs.md)


## G

### `given`

```

/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
```

[↑ Back to docs](escape_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `hex`

```
      /* encode it */
      const char hex[] = "0123456789ABCDEF";
      char out[3]={'%'};
```

[↑ Back to docs](escape_c_docs.md)

### `hexadecimal`

```
       ISXDIGIT(string[1]) && ISXDIGIT(string[2])) {
      /* this is two hexadecimal digits following a '%' */
      in = (unsigned char)(onehex2dec(...
```

[↑ Back to docs](escape_c_docs.md)

### `hextable`

```

static const unsigned char hextable[] = {
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0, 0, 0, 0, 0, 0,       /* 0x30 - 0x3f */
```

[↑ Back to docs](escape_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](escape_c_docs.md)


## I

### `INT_MAX`

```
    if(olen) {
      if(outputlen <= (size_t) INT_MAX)
        *olen = curlx_uztosi(outputlen);
```

[↑ Back to docs](escape_c_docs.md)

### `ISUNRESERVED`

```

    if(ISUNRESERVED(in)) {
      /* append this */
```

[↑ Back to docs](escape_c_docs.md)

### `ISXDIGIT`

```
    if(('%' == in) && (alloc > 2) &&
       ISXDIGIT(string[1]) && ISXDIGIT(string[2])) {
      /* this is two hexadecimal digits following a '%' */
```

[↑ Back to docs](escape_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](escape_c_docs.md)

### `ignored`

```
/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
 */
```

[↑ Back to docs](escape_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](escape_c_docs.md)

### `inlength`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `input`

```

/* the input is a single hex digit */
#define onehex2dec(x) hextable[x - '0']
```

[↑ Back to docs](escape_c_docs.md)

### `inputlen`

```
  if(string && (length >= 0)) {
    size_t inputlen = (size_t)length;
    size_t outputlen;
```

[↑ Back to docs](escape_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](escape_c_docs.md)

### `invokes`

```
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
 */
```

[↑ Back to docs](escape_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](escape_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](escape_c_docs.md)

### `large`

```
      else
        /* too large to return in an int, fail! */
        Curl_safefree(str);
```

[↑ Back to docs](escape_c_docs.md)

### `last`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](escape_c_docs.md)

### `legacy`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `len`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `length`

```
/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
{
```

[↑ Back to docs](escape_c_docs.md)

### `library`

```
/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
   the l...
```

[↑ Back to docs](escape_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `line`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)

### `lower`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `lowercase`

```
 *
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
```

[↑ Back to docs](escape_c_docs.md)


## M

### `make`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `malloc`

```
 *
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
```

[↑ Back to docs](escape_c_docs.md)

### `malloced`

```
 *
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
```

[↑ Back to docs](escape_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](escape_c_docs.md)

### `memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](escape_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)


## N

### `NOLINTNEXTLINE`

```
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.UndefinedBinaryOperatorResult) */
      *o...
```

[↑ Back to docs](escape_c_docs.md)

### `NULL`

```
/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */

```

[↑ Back to docs](escape_c_docs.md)

### `Null`

```
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
 */
```

[↑ Back to docs](escape_c_docs.md)

### `new`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)


## O

### `occurred`

```
/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */

```

[↑ Back to docs](escape_c_docs.md)

### `olen`

```
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
 *
```

[↑ Back to docs](escape_c_docs.md)

### `onehex2dec`

```
/* the input is a single hex digit */
#define onehex2dec(x) hextable[x - '0']

```

[↑ Back to docs](escape_c_docs.md)

### `operating`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `options`

```
 *
 * ctrl options:
 * - REJECT_NADA: accept everything
```

[↑ Back to docs](escape_c_docs.md)

### `order`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](escape_c_docs.md)

### `ostring`

```
 *
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
```

[↑ Back to docs](escape_c_docs.md)

### `out`

```
      const char hex[] = "0123456789ABCDEF";
      char out[3]={'%'};
      out[1] = hex[in>>4];
```

[↑ Back to docs](escape_c_docs.md)

### `output`

```

  /* store output string */
  *ostring = ns;
```

[↑ Back to docs](escape_c_docs.md)

### `outputlen`

```
    size_t inputlen = (size_t)length;
    size_t outputlen;
    CURLcode res = Curl_urldecode(string, inputlen, &str, &outputlen,
```

[↑ Back to docs](escape_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](escape_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](escape_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](escape_c_docs.md)

### `pointer`

```
 *
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
```

[↑ Back to docs](escape_c_docs.md)

### `previous`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `provide`

```
/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
   the l...
```

[↑ Back to docs](escape_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)


## R

### `REJECT_CTRL`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `REJECT_NADA`

```
 * ctrl options:
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
```

[↑ Back to docs](escape_c_docs.md)

### `REJECT_ZERO`

```
 *                the data
 * - REJECT_ZERO: rejects decoded zero bytes
 *
```

[↑ Back to docs](escape_c_docs.md)

### `Returns`

```
 *
 * Returns a pointer to a malloced string in *ostring with length given in
 * *olen. If length == 0, the length is assumed to be strlen(string).
```

[↑ Back to docs](escape_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `rejects`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `res`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `return`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](escape_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](escape_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `since`

```
/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
 */
```

[↑ Back to docs](escape_c_docs.md)

### `single`

```

/* the input is a single hex digit */
#define onehex2dec(x) hextable[x - '0']
```

[↑ Back to docs](escape_c_docs.md)

### `size`

```
{
  size_t length;
  struct dynbuf d;
```

[↑ Back to docs](escape_c_docs.md)

### `size_t`

```
{
  size_t length;
  struct dynbuf d;
```

[↑ Back to docs](escape_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `src`

```
 */
void Curl_hexencode(const unsigned char *src, size_t len, /* input length */
                    unsigned char *out, size_t olen) /* output buffer...
```

[↑ Back to docs](escape_c_docs.md)

### `starts`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `static`

```

static const unsigned char hextable[] = {
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0, 0, 0, 0, 0, 0,       /* 0x30 - 0x3f */
```

[↑ Back to docs](escape_c_docs.md)

### `store`

```

  /* store output string */
  *ostring = ns;
```

[↑ Back to docs](escape_c_docs.md)

### `stored`

```
 * If length == 0, the length is assumed to be strlen(string).
 * If olen == NULL, no output length is stored.
 * 'data' is ignored since 7.82.0.
```

[↑ Back to docs](escape_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `strdup`

```
#include "escape.h"
#include "strdup.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](escape_c_docs.md)

### `string`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `strings`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `strlen`

```

  length = (inlength?(size_t)inlength:strlen(string));
  if(!length)
```

[↑ Back to docs](escape_c_docs.md)

### `struct`

```
 */
char *curl_easy_escape(struct Curl_easy *data, const char *string,
                       int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `system`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)

### `systems`

```

/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
```

[↑ Back to docs](escape_c_docs.md)


## T

### `TRUE`

```
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
 */
```

[↑ Back to docs](escape_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `terminate`

```
  }
  *ns = 0; /* terminate it */

```

[↑ Back to docs](escape_c_docs.md)

### `terminated`

```
 * Converts binary input to lowercase hex-encoded ASCII output.
 * Null-terminated.
 */
```

[↑ Back to docs](escape_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `than`

```
 * - REJECT_NADA: accept everything
 * - REJECT_CTRL: rejects control characters (byte codes lower than 32) in
 *                the data
```

[↑ Back to docs](escape_c_docs.md)

### `that`

```
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
 */
```

[↑ Back to docs](escape_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)

### `tidy`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)

### `too`

```
      else
        /* too large to return in an int, fail! */
        Curl_safefree(str);
```

[↑ Back to docs](escape_c_docs.md)

### `treat`

```
  while(length--) {
    /* treat the characters unsigned */
    unsigned char in = (unsigned char)*string++;
```

[↑ Back to docs](escape_c_docs.md)

### `two`

```
       ISXDIGIT(string[1]) && ISXDIGIT(string[2])) {
      /* this is two hexadecimal digits following a '%' */
      in = (unsigned char)(onehex2dec(...
```

[↑ Back to docs](escape_c_docs.md)


## U

### `URL`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `UndefinedBinaryOperatorResult`

```
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.UndefinedBinaryOperatorResult) */
      *o...
```

[↑ Back to docs](escape_c_docs.md)

### `Unescapes`

```
/*
 * Unescapes the given URL escaped string of given length. Returns a
 * pointer to a malloced string with length given in *olen.
```

[↑ Back to docs](escape_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](escape_c_docs.md)

### `unescape`

```

/* Escape and unescape URL encoding in strings. The functions return a new
 * allocated string or NULL if an error occurred.  */
```

[↑ Back to docs](escape_c_docs.md)

### `unescaped`

```

/* Escapes for URL the given unescaped string of given length.
 * 'data' is ignored since 7.82.0.
```

[↑ Back to docs](escape_c_docs.md)

### `unsigned`

```
  while(length--) {
    /* treat the characters unsigned */
    unsigned char in = (unsigned char)*string++;
```

[↑ Back to docs](escape_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](escape_c_docs.md)

### `urlreject`

```
                        char **ostring, size_t *olen,
                        enum urlreject ctrl)
{
```

[↑ Back to docs](escape_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `used`

```
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
 */
```

[↑ Back to docs](escape_c_docs.md)

### `uses`

```
/* For operating systems/environments that use different malloc/free
   systems for the app and for this library, we provide a free that uses
   the l...
```

[↑ Back to docs](escape_c_docs.md)


## V

### `values`

```
 *
 * The values for the enum starts at 2, to make the assert detect legacy
 * invokes that used TRUE/FALSE (0 and 1).
```

[↑ Back to docs](escape_c_docs.md)

### `versions`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `void`

```
  struct dynbuf d;
  (void)data;

```

[↑ Back to docs](escape_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](escape_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](escape_c_docs.md)

### `warnless`

```
#include "urldata.h"
#include "warnless.h"
#include "escape.h"
```

[↑ Back to docs](escape_c_docs.md)

### `warns`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](escape_c_docs.md)

### `while`

```

  while(length--) {
    /* treat the characters unsigned */
```

[↑ Back to docs](escape_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](escape_c_docs.md)

### `with`

```

/* for ABI-compatibility with previous versions */
char *curl_escape(const char *string, int inlength)
```

[↑ Back to docs](escape_c_docs.md)

### `without`

```
    while(len-- && (olen >= 3)) {
      /* clang-tidy warns on this line without this comment: */
      /* NOLINTNEXTLINE(clang-analyzer-core.Undefine...
```

[↑ Back to docs](escape_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](escape_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](escape_c_docs.md)


## Z

### `zero`

```
 *                the data
 * - REJECT_ZERO: rejects decoded zero bytes
 *
```

[↑ Back to docs](escape_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
