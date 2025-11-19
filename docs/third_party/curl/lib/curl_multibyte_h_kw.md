# Keywords Index: curl_multibyte.h

**Source:** `third_party/curl/lib/curl_multibyte.h`
**Total Keywords:** 155

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Allocated`

```
 *
 * Allocated memory should be free'd with curlx_unicodefree().
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `assumed`

```
 * are duplicated via strdup and remain in whatever the passed in encoding is,
 * which is assumed to be UTF-8 but may be other encoding. Therefore th...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## B

### `Because`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `build`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `builds`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `call`

```
 * by the curl memory tracker memdebug. you will notice that curlx
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `case`

```
 *
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in enc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `char`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `code`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `conditional`

```
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preprocessor conditional directives needed by code using these
 * to different...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `const`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `const_tbyte_ptr`

```
  unsigned short       *tbyte_ptr;
  const unsigned short *const_tbyte_ptr;
} xcharp_u;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `const_tchar_ptr`

```
  unsigned short       *tchar_ptr;
  const unsigned short *const_tchar_ptr;
  unsigned short       *tbyte_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `conversion`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `conversions`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `curlx`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `curlx_unicodefree`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_MULTIBYTE_H
#define HEADER_CURL_MULTIBYTE_H
/***************************************************************************
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `differentiate`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `directives`

```
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preprocessor conditional directives needed by code using these
 * to different...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `duplicated`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `else`

```

#else

```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `encoding`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `endif`

```
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
#endif /* _WIN32 */

```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `ensure`

```
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * and that is to ensure that the curl memdebug override macros do not ...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `for`

```
 * are duplicated via strdup and remain in whatever the passed in encoding is,
 * which is assumed to be UTF-8 but may be other encoding. Therefore th...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `free`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `from`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `function`

```
 * which is assumed to be UTF-8 but may be other encoding. Therefore the
 * significance of the conversion functions is primarily for UNICODE builds.
...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `functions`

```
 * which is assumed to be UTF-8 but may be other encoding. Therefore the
 * significance of the conversion functions is primarily for UNICODE builds.
...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## H

### `HEADER_CURL_MULTIBYTE_H`

```
#ifndef HEADER_CURL_MULTIBYTE_H
#define HEADER_CURL_MULTIBYTE_H
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_MULTIBYTE_H
#define HEADER_CURL_MULTIBYTE_H
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](curl_multibyte_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `kernel32`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `library`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `like`

```
 * by the curl memory tracker memdebug. you will notice that curlx
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## M

### `Macros`

```
/*
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `MultiByte`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `macros`

```
 * by the curl memory tracker memdebug. you will notice that curlx
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `main`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `memdebug`

```
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
 * fun...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `memory`

```
 *
 * Allocated memory should be free'd with curlx_unicodefree().
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `minimize`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## N

### `NULL`

```
      (free)(ptr);                                      \
      (ptr) = NULL;                                     \
    }                             ...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Note`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `needed`

```
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preprocessor conditional directives needed by code using these
 * to different...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `non`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `not`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `notice`

```
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
 * fun...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `number`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `other`

```
 * are duplicated via strdup and remain in whatever the passed in encoding is,
 * which is assumed to be UTF-8 but may be other encoding. Therefore th...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `override`

```
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * and that is to ensure that the curl memdebug override macros do not ...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `parentheses`

```
 * by the curl memory tracker memdebug. you will notice that curlx
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `passed`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `preprocessor`

```
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preprocessor conditional directives needed by code using these
 * to different...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `primarily`

```
 * which is assumed to be UTF-8 but may be other encoding. Therefore the
 * significance of the conversion functions is primarily for UNICODE builds.
...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `ptr`

```
 * by the curl memory tracker memdebug. you will notice that curlx
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `purpose`

```
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preproc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `remain`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `replace`

```
 * function-like macros call free and strdup in parentheses, eg (strdup)(ptr),
 * and that is to ensure that the curl memdebug override macros do not ...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `short`

```
typedef union {
  unsigned short       *tchar_ptr;
  const unsigned short *const_tchar_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `significance`

```
 * which is assumed to be UTF-8 but may be other encoding. Therefore the
 * significance of the conversion functions is primarily for UNICODE builds.
...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `str_utf8`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `str_w`

```
wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
#endif /* _WIN32 */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `strdup`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `strings`

```
 *
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in enc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Therefore`

```
 * are duplicated via strdup and remain in whatever the passed in encoding is,
 * which is assumed to be UTF-8 but may be other encoding. Therefore th...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `tbyte_ptr`

```
  const unsigned short *const_tchar_ptr;
  unsigned short       *tbyte_ptr;
  const unsigned short *const_tbyte_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `tchar`

```
/*
 * Macros curlx_convert_UTF8_to_tchar(), curlx_convert_tchar_to_UTF8()
 * and curlx_unicodefree() main purpose is to minimize the number of
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `tchar_ptr`

```
typedef union {
  unsigned short       *tchar_ptr;
  const unsigned short *const_tchar_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `that`

```
 *
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in enc...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `their`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `them`

```
 * and that is to ensure that the curl memdebug override macros do not replace
 * them.
 */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `these`

```
 * and curlx_unicodefree() main purpose is to minimize the number of
 * preprocessor conditional directives needed by code using these
 * to different...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `tracked`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `tracker`

```
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
 * fun...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `typedef`

```

typedef union {
  unsigned short       *tchar_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## U

### `UNICODE`

```
 * preprocessor conditional directives needed by code using these
 * to differentiate UNICODE from non-UNICODE builds.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `UTF`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `union`

```

typedef union {
  unsigned short       *tchar_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `unsigned`

```
typedef union {
  unsigned short       *tchar_ptr;
  const unsigned short *const_tchar_ptr;
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `usage`

```
 *
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `using`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## V

### `via`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `Windows`

```
 /*
  * MultiByte conversions using Windows kernel32 library.
  */
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `wchar_t`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8);
char *curlx_convert_wchar_to_UTF8(const wchar_t *str_w);
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `whatever`

```
 * In the case of a non-UNICODE build the tchar strings are char strings that
 * are duplicated via strdup and remain in whatever the passed in encodi...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `while`

```
    }                                                   \
  } while(0)

```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `will`

```
 * Note: Because these are curlx functions their memory usage is not tracked
 * by the curl memory tracker memdebug. you will notice that curlx
 * fun...
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `with`

```
 *
 * Allocated memory should be free'd with curlx_unicodefree().
 *
```

[↑ Back to docs](curl_multibyte_h_docs.md)


## X

### `xcharp_u`

```
  const unsigned short *const_tbyte_ptr;
} xcharp_u;

```

[↑ Back to docs](curl_multibyte_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
