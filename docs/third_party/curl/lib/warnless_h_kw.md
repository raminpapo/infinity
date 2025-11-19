# Keywords Index: warnless.h

**Source:** `third_party/curl/lib/warnless.h`
**Total Keywords:** 116

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_h_docs.md)

### `buf`

```

ssize_t curlx_read(int fd, void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `CURLX_FUNCTION_CAST`

```

#define CURLX_FUNCTION_CAST(target_type, func) \
  (target_type)(void (*) (void))(func)
```

[↑ Back to docs](warnless_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `char`

```

unsigned char curlx_ultouc(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `const`

```

ssize_t curlx_write(int fd, const void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `count`

```

ssize_t curlx_read(int fd, void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `curl_off_t`

```

curl_off_t curlx_uztoso(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](warnless_h_docs.md)

### `curl_socket_t`

```
#ifdef USE_WINSOCK
#include <curl/curl.h> /* for curl_socket_t */
#endif
```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_read`

```

ssize_t curlx_read(int fd, void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sitosk`

```

curl_socket_t curlx_sitosk(int i);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sitouz`

```

size_t curlx_sitouz(int sinum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sktosi`

```

int curlx_sktosi(curl_socket_t s);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sltosi`

```

int curlx_sltosi(long slnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sltoui`

```

unsigned int curlx_sltoui(long slnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sltous`

```

unsigned short curlx_sltous(long slnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sotouz`

```

size_t curlx_sotouz(curl_off_t sonum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_sztosi`

```

int curlx_sztosi(ssize_t sznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uitous`

```

unsigned short curlx_uitous(unsigned int uinum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_ultouc`

```

unsigned char curlx_ultouc(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_ultous`

```

unsigned short curlx_ultous(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uztosi`

```

int curlx_uztosi(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uztoso`

```

curl_off_t curlx_uztoso(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uztosz`

```

ssize_t curlx_uztosz(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uztoui`

```

unsigned int curlx_uztoui(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_uztoul`

```

unsigned long curlx_uztoul(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `curlx_write`

```

ssize_t curlx_write(int fd, const void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_WARNLESS_H
#define HEADER_CURL_WARNLESS_H
/***************************************************************************
```

[↑ Back to docs](warnless_h_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](warnless_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `endif`

```
#include <curl/curl.h> /* for curl_socket_t */
#endif

```

[↑ Back to docs](warnless_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `for`

```
#ifdef USE_WINSOCK
#include <curl/curl.h> /* for curl_socket_t */
#endif
```

[↑ Back to docs](warnless_h_docs.md)

### `func`

```

#define CURLX_FUNCTION_CAST(target_type, func) \
  (target_type)(void (*) (void))(func)
```

[↑ Back to docs](warnless_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## H

### `HEADER_CURL_WARNLESS_H`

```
#ifndef HEADER_CURL_WARNLESS_H
#define HEADER_CURL_WARNLESS_H
```

[↑ Back to docs](warnless_h_docs.md)

### `HEADER_CURL_WARNLESS_H_REDEFS`

```

#ifndef HEADER_CURL_WARNLESS_H_REDEFS
#define HEADER_CURL_WARNLESS_H_REDEFS
```

[↑ Back to docs](warnless_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `ifdef`

```

#ifdef USE_WINSOCK
#include <curl/curl.h> /* for curl_socket_t */
```

[↑ Back to docs](warnless_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_WARNLESS_H
#define HEADER_CURL_WARNLESS_H
```

[↑ Back to docs](warnless_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](warnless_h_docs.md)

### `int`

```

int curlx_uztosi(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `long`

```

unsigned short curlx_ultous(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](warnless_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)


## R

### `read`

```

ssize_t curlx_read(int fd, void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `short`

```

unsigned short curlx_ultous(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `sinum`

```

size_t curlx_sitouz(int sinum);

```

[↑ Back to docs](warnless_h_docs.md)

### `size_t`

```

int curlx_uztosi(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `slnum`

```

int curlx_sltosi(long slnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `sonum`

```

size_t curlx_sotouz(curl_off_t sonum);

```

[↑ Back to docs](warnless_h_docs.md)

### `ssize_t`

```

ssize_t curlx_uztosz(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)

### `sznum`

```

int curlx_sztosi(ssize_t sznum);

```

[↑ Back to docs](warnless_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `target_type`

```

#define CURLX_FUNCTION_CAST(target_type, func) \
  (target_type)(void (*) (void))(func)
```

[↑ Back to docs](warnless_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)


## U

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK
#include <curl/curl.h> /* for curl_socket_t */
```

[↑ Back to docs](warnless_h_docs.md)

### `uinum`

```

unsigned short curlx_uitous(unsigned int uinum);

```

[↑ Back to docs](warnless_h_docs.md)

### `ulnum`

```

unsigned short curlx_ultous(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `undef`

```
#if defined(_WIN32)
#undef  read
#define read(fd, buf, count)  curlx_read(fd, buf, count)
```

[↑ Back to docs](warnless_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](warnless_h_docs.md)

### `unsigned`

```

unsigned short curlx_ultous(unsigned long ulnum);

```

[↑ Back to docs](warnless_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `uznum`

```

int curlx_uztosi(size_t uznum);

```

[↑ Back to docs](warnless_h_docs.md)


## V

### `void`

```
#define CURLX_FUNCTION_CAST(target_type, func) \
  (target_type)(void (*) (void))(func)

```

[↑ Back to docs](warnless_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_h_docs.md)

### `write`

```

ssize_t curlx_write(int fd, const void *buf, size_t count);

```

[↑ Back to docs](warnless_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
