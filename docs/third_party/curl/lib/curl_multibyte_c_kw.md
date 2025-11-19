# Keywords Index: curl_multibyte.c

**Source:** `third_party/curl/lib/curl_multibyte.c`
**Total Keywords:** 141

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `buffer`

```

int curlx_win32_stat(const char *path, struct_stat *buffer)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `bytes`

```
  if(str_w) {
    int bytes = WideCharToMultiByte(CP_UTF8, 0, str_w, -1,
                                    NULL, 0, NULL, NULL);
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `CP_UTF8`

```
  if(str_utf8) {
    int str_w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                        str_utf8, -1, NULL, 0)...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `char`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `clean`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `const`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `conversions`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curl_memory`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curl_multibyte`

```

#include "curl_multibyte.h"

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curlx`

```
 *
 * The functions in this file are curlx functions which are not tracked by the
 * curl memory tracker memdebug.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curlx_unicodefree`

```
    result = _wopen(filename_w, oflag, pmode);
    curlx_unicodefree(filename_w);
  }
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curlx_win32_fopen`

```

FILE *curlx_win32_fopen(const char *filename, const char *mode)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curlx_win32_open`

```

int curlx_win32_open(const char *filename, int oflag, ...)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `curlx_win32_stat`

```

int curlx_win32_stat(const char *path, struct_stat *buffer)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## E

### `EINVAL`

```
  else
    errno = EINVAL;
  return result;
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `else`

```
  }
  else
    errno = EINVAL;
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `endif`

```

#endif /* _WIN32 */

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `errno`

```
  else
    errno = EINVAL;
  return result;
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## F

### `FILE`

```

#if defined(USE_WIN32_LARGE_FILES) || defined(USE_WIN32_SMALL_FILES)

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `filename`

```

int curlx_win32_open(const char *filename, int oflag, ...)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `filename_w`

```
  int result = -1;
  wchar_t *filename_w = curlx_convert_UTF8_to_wchar(filename);
#endif
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `fopen`

```

FILE *curlx_win32_fopen(const char *filename, const char *mode)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `free`

```
                               str_w_len) == 0) {
          free(str_w);
          return NULL;
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `functions`

```
 *
 * The functions in this file are curlx functions which are not tracked by the
 * curl memory tracker memdebug.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## H

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `ifdef`

```

#ifdef _UNICODE
  int result = -1;
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `include`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `included`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `int`

```
  if(str_utf8) {
    int str_w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                        str_utf8, -1, NULL, 0)...
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `kernel32`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `library`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## M

### `MB_ERR_INVALID_CHARS`

```
  if(str_utf8) {
    int str_w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                        str_utf8, -1, NULL, 0)...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `MultiByte`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `MultiByteToWideChar`

```
  if(str_utf8) {
    int str_w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                        str_utf8, -1, NULL, 0)...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `malloc`

```
    if(str_w_len > 0) {
      str_w = malloc(str_w_len * sizeof(wchar_t));
      if(str_w) {
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `means`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `mem`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `memdebug`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `memory`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `mode`

```
{
  int pmode = 0;

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `mode_w`

```
  wchar_t *filename_w = curlx_convert_UTF8_to_wchar(filename);
  wchar_t *mode_w = curlx_convert_UTF8_to_wchar(mode);
  if(filename_w && mode_w)
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## N

### `NULL`

```
{
  wchar_t *str_w = NULL;

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `not`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## O

### `O_CREAT`

```
  va_start(param, oflag);
  if(oflag & O_CREAT)
    pmode = va_arg(param, int);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `oflag`

```

int curlx_win32_open(const char *filename, int oflag, ...)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `param`

```

  va_list param;
  va_start(param, oflag);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `path`

```

int curlx_win32_stat(const char *path, struct_stat *buffer)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `path_w`

```
  int result = -1;
  wchar_t *path_w = curlx_convert_UTF8_to_wchar(path);
  if(path_w) {
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `pmode`

```
{
  int pmode = 0;

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `purposely`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `result`

```
#ifdef _UNICODE
  int result = -1;
  wchar_t *filename_w = curlx_convert_UTF8_to_wchar(filename);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `return`

```
          free(str_w);
          return NULL;
        }
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `See`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `scan`

```
/*
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `sizeof`

```
    if(str_w_len > 0) {
      str_w = malloc(str_w_len * sizeof(wchar_t));
      if(str_w) {
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `str_utf8`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `str_w`

```
{
  wchar_t *str_w = NULL;

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `str_w_len`

```
  if(str_utf8) {
    int str_w_len = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS,
                                        str_utf8, -1, NULL, 0)...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `struct_stat`

```

int curlx_win32_stat(const char *path, struct_stat *buffer)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `test`

```
 * This file is 'mem-include-scan' clean, which means memdebug.h and
 * curl_memory.h are purposely not included in this file. See test 1132.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `tracked`

```
 *
 * The functions in this file are curlx functions which are not tracked by the
 * curl memory tracker memdebug.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `tracker`

```
 * The functions in this file are curlx functions which are not tracked by the
 * curl memory tracker memdebug.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## U

### `USE_WIN32_LARGE_FILES`

```

#if defined(USE_WIN32_LARGE_FILES) || defined(USE_WIN32_SMALL_FILES)

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `USE_WIN32_SMALL_FILES`

```

#if defined(USE_WIN32_LARGE_FILES) || defined(USE_WIN32_SMALL_FILES)

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `using`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## V

### `va_arg`

```
  if(oflag & O_CREAT)
    pmode = va_arg(param, int);
  va_end(param);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `va_end`

```
    pmode = va_arg(param, int);
  va_end(param);

```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `va_list`

```

  va_list param;
  va_start(param, oflag);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `va_start`

```
  va_list param;
  va_start(param, oflag);
  if(oflag & O_CREAT)
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `WideCharToMultiByte`

```
  if(str_w) {
    int bytes = WideCharToMultiByte(CP_UTF8, 0, str_w, -1,
                                    NULL, 0, NULL, NULL);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `Windows`

```
/*
 * MultiByte conversions using Windows kernel32 library.
 */
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `wchar_t`

```

wchar_t *curlx_convert_UTF8_to_wchar(const char *str_utf8)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_multibyte_c_docs.md)


## _

### `_open`

```

int curlx_win32_open(const char *filename, int oflag, ...)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_stat`

```

int curlx_win32_stat(const char *path, struct_stat *buffer)
{
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_stati64`

```
#else
  return _stati64(path, buffer);
#endif
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_wfopen`

```
  if(filename_w && mode_w)
    result = _wfopen(filename_w, mode_w);
  else
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_wopen`

```
  if(filename_w) {
    result = _wopen(filename_w, oflag, pmode);
    curlx_unicodefree(filename_w);
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_wstat`

```
#if defined(USE_WIN32_SMALL_FILES)
    result = _wstat(path_w, buffer);
#else
```

[↑ Back to docs](curl_multibyte_c_docs.md)

### `_wstati64`

```
#else
    result = _wstati64(path_w, buffer);
#endif
```

[↑ Back to docs](curl_multibyte_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
