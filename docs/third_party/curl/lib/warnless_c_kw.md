# Keywords Index: warnless.c

**Source:** `third_party/curl/lib/warnless.c`
**Total Keywords:** 160

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `arpa`

```
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_c_docs.md)

### `bits`

```
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `buf`

```

ssize_t curlx_read(int fd, void *buf, size_t count)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `builds`

```
/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
#undef HEADER_CURL_WARNLESS_H_REDEFS
```

[↑ Back to docs](warnless_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SCHAR`

```
#define CURL_MASK_UCHAR   ((unsigned char)~0)
#define CURL_MASK_SCHAR   (CURL_MASK_UCHAR >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SCOFFT`

```
#define CURL_MASK_UCOFFT  ((unsigned CURL_TYPEOF_CURL_OFF_T)~0)
#define CURL_MASK_SCOFFT  (CURL_MASK_UCOFFT >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SINT`

```
#define CURL_MASK_UINT    ((unsigned int)~0)
#define CURL_MASK_SINT    (CURL_MASK_UINT >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SLONG`

```
#define CURL_MASK_ULONG   ((unsigned long)~0)
#define CURL_MASK_SLONG   (CURL_MASK_ULONG >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SSHORT`

```
#define CURL_MASK_USHORT  ((unsigned short)~0)
#define CURL_MASK_SSHORT  (CURL_MASK_USHORT >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_SSIZE_T`

```
#define CURL_MASK_USIZE_T ((size_t)~0)
#define CURL_MASK_SSIZE_T (CURL_MASK_USIZE_T >> 1)

```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_UCHAR`

```

#define CURL_MASK_UCHAR   ((unsigned char)~0)
#define CURL_MASK_SCHAR   (CURL_MASK_UCHAR >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_UCOFFT`

```

#define CURL_MASK_UCOFFT  ((unsigned CURL_TYPEOF_CURL_OFF_T)~0)
#define CURL_MASK_SCOFFT  (CURL_MASK_UCOFFT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_UINT`

```

#define CURL_MASK_UINT    ((unsigned int)~0)
#define CURL_MASK_SINT    (CURL_MASK_UINT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_ULONG`

```

#define CURL_MASK_ULONG   ((unsigned long)~0)
#define CURL_MASK_SLONG   (CURL_MASK_ULONG >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_USHORT`

```

#define CURL_MASK_USHORT  ((unsigned short)~0)
#define CURL_MASK_SSHORT  (CURL_MASK_USHORT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_MASK_USIZE_T`

```

#define CURL_MASK_USIZE_T ((size_t)~0)
#define CURL_MASK_SSIZE_T (CURL_MASK_USIZE_T >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `CURL_TYPEOF_CURL_OFF_T`

```

#define CURL_MASK_UCOFFT  ((unsigned CURL_TYPEOF_CURL_OFF_T)~0)
#define CURL_MASK_SCOFFT  (CURL_MASK_UCOFFT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `cast`

```
#  pragma warning(push)
#  pragma warning(disable:4310) /* cast truncates constant value */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `char`

```

#define CURL_MASK_UCHAR   ((unsigned char)~0)
#define CURL_MASK_SCHAR   (CURL_MASK_UCHAR >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `const`

```
#  pragma warning(push)
#  pragma warning(disable:4310) /* cast truncates constant value */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `constant`

```
#  pragma warning(push)
#  pragma warning(disable:4310) /* cast truncates constant value */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `continue`

```

/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
```

[↑ Back to docs](warnless_c_docs.md)

### `conversion`

```
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `count`

```

ssize_t curlx_read(int fd, void *buf, size_t count)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `curl_off_t`

```
/*
** unsigned size_t to signed curl_off_t
*/
```

[↑ Back to docs](warnless_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](warnless_c_docs.md)

### `curl_socket_t`

```
/*
** curl_socket_t to signed int
*/
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_read`

```

ssize_t curlx_read(int fd, void *buf, size_t count)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sitosk`

```

curl_socket_t curlx_sitosk(int i)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sitouz`

```

size_t curlx_sitouz(int sinum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sktosi`

```

int curlx_sktosi(curl_socket_t s)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sltosi`

```

int curlx_sltosi(long slnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sltoui`

```

unsigned int curlx_sltoui(long slnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sltous`

```

unsigned short curlx_sltous(long slnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sotouz`

```

size_t curlx_sotouz(curl_off_t sonum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_sztosi`

```

int curlx_sztosi(ssize_t sznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uitous`

```

unsigned short curlx_uitous(unsigned int uinum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_ultouc`

```

unsigned char curlx_ultouc(unsigned long ulnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_ultous`

```

unsigned short curlx_ultous(unsigned long ulnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uztosi`

```

int curlx_uztosi(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uztoso`

```

curl_off_t curlx_uztoso(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uztosz`

```

ssize_t curlx_uztosz(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uztoui`

```

unsigned int curlx_uztoui(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_uztoul`

```

unsigned long curlx_uztoul(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `curlx_write`

```

ssize_t curlx_write(int fd, const void *buf, size_t count)
{
```

[↑ Back to docs](warnless_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(ulnum <= (unsigned long) CURL_MASK_USHORT);
  return (unsigned short)(ulnum & (unsigned long) CURL_MASK_USHORT);
```

[↑ Back to docs](warnless_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `define`

```

#if defined(__INTEL_COMPILER) && defined(__unix__)

```

[↑ Back to docs](warnless_c_docs.md)

### `defined`

```

#if defined(__INTEL_COMPILER) && defined(__unix__)

```

[↑ Back to docs](warnless_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `disable`

```
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## E

### `Ensure`

```

/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
```

[↑ Back to docs](warnless_c_docs.md)

### `effect`

```

/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
```

[↑ Back to docs](warnless_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `elif`

```
#  pragma warning(disable:810) /* conversion may lose significant bits */
#elif defined(_MSC_VER)
#  pragma warning(push)
```

[↑ Back to docs](warnless_c_docs.md)

### `endif`

```
#  include <netinet/in.h>
#endif
#ifdef HAVE_ARPA_INET_H
```

[↑ Back to docs](warnless_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## H

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#  include <arpa/inet.h>
```

[↑ Back to docs](warnless_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](warnless_c_docs.md)

### `HEADER_CURL_WARNLESS_H_REDEFS`

```
   in "unity" builds. */
#undef HEADER_CURL_WARNLESS_H_REDEFS

```

[↑ Back to docs](warnless_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## I

### `INT_MAX`

```

#if UINT_MAX < SIZE_T_MAX
  DEBUGASSERT(uznum <= (size_t) CURL_MASK_UINT);
```

[↑ Back to docs](warnless_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `ifdef`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](warnless_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](warnless_c_docs.md)

### `inet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `int`

```

#define CURL_MASK_UINT    ((unsigned int)~0)
#define CURL_MASK_SINT    (CURL_MASK_UINT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](warnless_c_docs.md)


## L

### `LONG_MAX`

```

#if ULONG_MAX < SIZE_T_MAX
  DEBUGASSERT(uznum <= (size_t) CURL_MASK_ULONG);
```

[↑ Back to docs](warnless_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `limits`

```

#include <limits.h>

```

[↑ Back to docs](warnless_c_docs.md)

### `long`

```

#define CURL_MASK_ULONG   ((unsigned long)~0)
#define CURL_MASK_SLONG   (CURL_MASK_ULONG >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `lose`

```
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
#endif
```

[↑ Back to docs](warnless_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)


## N

### `netinet`

```
#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
#endif
```

[↑ Back to docs](warnless_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](warnless_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_c_docs.md)

### `pop`

```
#ifdef __INTEL_COMPILER
#  pragma warning(pop)
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `pragma`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
```

[↑ Back to docs](warnless_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `push`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
```

[↑ Back to docs](warnless_c_docs.md)


## R

### `read`

```
#ifdef _WIN32
#undef read
#undef write
```

[↑ Back to docs](warnless_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `redefinitions`

```

/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
```

[↑ Back to docs](warnless_c_docs.md)

### `return`

```
  DEBUGASSERT(ulnum <= (unsigned long) CURL_MASK_USHORT);
  return (unsigned short)(ulnum & (unsigned long) CURL_MASK_USHORT);

```

[↑ Back to docs](warnless_c_docs.md)


## S

### `SIZE_T_MAX`

```

#if ULONG_MAX < SIZE_T_MAX
  DEBUGASSERT(uznum <= (size_t) CURL_MASK_ULONG);
```

[↑ Back to docs](warnless_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `SSIZE_T_MAX`

```
  DEBUGASSERT(sznum >= 0);
#if INT_MAX < SSIZE_T_MAX
  DEBUGASSERT((size_t) sznum <= (size_t) CURL_MASK_SINT);
```

[↑ Back to docs](warnless_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `short`

```

#define CURL_MASK_USHORT  ((unsigned short)~0)
#define CURL_MASK_SSHORT  (CURL_MASK_USHORT >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `signed`

```

#define CURL_MASK_UCHAR   ((unsigned char)~0)
#define CURL_MASK_SCHAR   (CURL_MASK_UCHAR >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `significant`

```
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `sinum`

```

size_t curlx_sitouz(int sinum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `size_t`

```

#define CURL_MASK_USIZE_T ((size_t)~0)
#define CURL_MASK_SSIZE_T (CURL_MASK_USIZE_T >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `slnum`

```

int curlx_sltosi(long slnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `sonum`

```

size_t curlx_sotouz(curl_off_t sonum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `ssize_t`

```
/*
** unsigned size_t to signed ssize_t
*/
```

[↑ Back to docs](warnless_c_docs.md)

### `sznum`

```

int curlx_sztosi(ssize_t sznum)
{
```

[↑ Back to docs](warnless_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `that`

```

/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
```

[↑ Back to docs](warnless_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)

### `truncates`

```
#  pragma warning(push)
#  pragma warning(disable:4310) /* cast truncates constant value */
#endif
```

[↑ Back to docs](warnless_c_docs.md)


## U

### `UINT_MAX`

```

#if UINT_MAX < SIZE_T_MAX
  DEBUGASSERT(uznum <= (size_t) CURL_MASK_UINT);
```

[↑ Back to docs](warnless_c_docs.md)

### `ULONG_MAX`

```

#if ULONG_MAX < SIZE_T_MAX
  DEBUGASSERT(uznum <= (size_t) CURL_MASK_ULONG);
```

[↑ Back to docs](warnless_c_docs.md)

### `USE_WINSOCK`

```

#ifdef USE_WINSOCK

```

[↑ Back to docs](warnless_c_docs.md)

### `uinum`

```

unsigned short curlx_uitous(unsigned int uinum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `ulnum`

```

unsigned short curlx_ultous(unsigned long ulnum)
{
```

[↑ Back to docs](warnless_c_docs.md)

### `undef`

```
#ifdef _WIN32
#undef read
#undef write
```

[↑ Back to docs](warnless_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](warnless_c_docs.md)

### `unity`

```
/* Ensure that warnless.h redefinitions continue to have an effect
   in "unity" builds. */
#undef HEADER_CURL_WARNLESS_H_REDEFS
```

[↑ Back to docs](warnless_c_docs.md)

### `unsigned`

```

#define CURL_MASK_UCHAR   ((unsigned char)~0)
#define CURL_MASK_SCHAR   (CURL_MASK_UCHAR >> 1)
```

[↑ Back to docs](warnless_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `uznum`

```

curl_off_t curlx_uztoso(size_t uznum)
{
```

[↑ Back to docs](warnless_c_docs.md)


## V

### `value`

```
#  pragma warning(push)
#  pragma warning(disable:4310) /* cast truncates constant value */
#endif
```

[↑ Back to docs](warnless_c_docs.md)

### `void`

```

ssize_t curlx_read(int fd, void *buf, size_t count)
{
```

[↑ Back to docs](warnless_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](warnless_c_docs.md)

### `warning`

```
#ifdef __INTEL_COMPILER
#  pragma warning(push)
#  pragma warning(disable:810) /* conversion may lose significant bits */
```

[↑ Back to docs](warnless_c_docs.md)

### `warnless`

```

#include "warnless.h"

```

[↑ Back to docs](warnless_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](warnless_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](warnless_c_docs.md)

### `write`

```
#undef read
#undef write
#endif
```

[↑ Back to docs](warnless_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](warnless_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](warnless_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
