# Keywords Index: tool_util.c

**Source:** `third_party/curl/src/tool_util.c`
**Total Keywords:** 234

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_util_c_docs.md)

### `Accept`

```

/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `actually`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](tool_util_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `analyze`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `any`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](tool_util_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `argument`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)

### `availability`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](tool_util_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)


## B

### `back`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `backward`

```
  ** clock drifting and external source time synchronization it can jump
  ** forward or backward in time.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_util_c_docs.md)

### `bit`

```
#ifdef _WIN32_WCE
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
```

[↑ Back to docs](tool_util_c_docs.md)

### `bug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_util_c_docs.md)


## C

### `CLOCK_MONOTONIC`

```
  struct timespec tsnow;
  if(0 == clock_gettime(CLOCK_MONOTONIC, &tsnow)) {
    now.tv_sec = tsnow.tv_sec;
```

[↑ Back to docs](tool_util_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `Case`

```

/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `callback`

```

/* Indirect version to use as qsort callback. */
int struplocompare4sort(const void *p1, const void *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `can`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](tool_util_c_docs.md)

### `case`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `change`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](tool_util_c_docs.md)

### `char`

```
/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `clock`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `clock_gettime`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `compare`

```

/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `configure`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](tool_util_c_docs.md)

### `const`

```
/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_util_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `could`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](tool_util_c_docs.md)

### `count`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `counterpart`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `curl_off_t`

```

int tool_ftruncate64(int fd, curl_off_t where)
{
```

[↑ Back to docs](tool_util_c_docs.md)


## D

### `DWORD`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `Disable`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `define`

```

#if defined(HAVE_STRCASECMP) && defined(HAVE_STRINGS_H)
#include <strings.h>
```

[↑ Back to docs](tool_util_c_docs.md)

### `defined`

```

#if defined(HAVE_STRCASECMP) && defined(HAVE_STRINGS_H)
#include <strings.h>
```

[↑ Back to docs](tool_util_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `detected`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](tool_util_c_docs.md)

### `diff`

```
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `difference`

```
 *
 * Returns: the time difference in number of milliseconds.
 */
```

[↑ Back to docs](tool_util_c_docs.md)

### `disable`

```
#pragma warning(push)
#pragma warning(disable:28159)
#endif
```

[↑ Back to docs](tool_util_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_util_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `does`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](tool_util_c_docs.md)

### `drifting`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](tool_util_c_docs.md)

### `due`

```
  /*
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
```

[↑ Back to docs](tool_util_c_docs.md)


## E

### `Epoch`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](tool_util_c_docs.md)

### `Even`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](tool_util_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `elif`

```

#elif defined(HAVE_CLOCK_GETTIME_MONOTONIC)

```

[↑ Back to docs](tool_util_c_docs.md)

### `else`

```
  }
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `endif`

```
#include <strings.h>
#endif

```

[↑ Back to docs](tool_util_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `external`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](tool_util_c_docs.md)


## F

### `fallback`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `first`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)

### `fix`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `forward`

```
  ** clock drifting and external source time synchronization it can jump
  ** forward or backward in time.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `function`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_util_c_docs.md)


## G

### `GetTickCount`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `GetTickCount64`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `get`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `gettimeofday`

```
  else
    (void)gettimeofday(&now, NULL);
#else
```

[↑ Back to docs](tool_util_c_docs.md)

### `granted`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)


## H

### `HANDLE`

```

  if(!SetEndOfFile((HANDLE)handle))
    return -1;
```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_CLOCK_GETTIME_MONOTONIC`

```

#elif defined(HAVE_CLOCK_GETTIME_MONOTONIC)

```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_GETTIMEOFDAY`

```
  */
#ifdef HAVE_GETTIMEOFDAY
  else
```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_STRCASECMP`

```

#if defined(HAVE_STRCASECMP) && defined(HAVE_STRINGS_H)
#include <strings.h>
```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_STRCMPI`

```
  return strcasecmp(p1, p2);
#elif defined(HAVE_STRCMPI)
  return strcmpi(p1, p2);
```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_STRICMP`

```
  return strcmpi(p1, p2);
#elif defined(HAVE_STRICMP)
  return stricmp(p1, p2);
```

[↑ Back to docs](tool_util_c_docs.md)

### `HAVE_STRINGS_H`

```

#if defined(HAVE_STRCASECMP) && defined(HAVE_STRINGS_H)
#include <strings.h>
```

[↑ Back to docs](tool_util_c_docs.md)

### `handle`

```
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
#  undef _get_osfhandle
#  define _get_osfhandle(fd) (fd)
```

[↑ Back to docs](tool_util_c_docs.md)

### `happen`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](tool_util_c_docs.md)

### `has`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `hnd`

```
#  undef _lseeki64
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
#  undef _get_osfhandle
```

[↑ Back to docs](tool_util_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](tool_util_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `Indirect`

```

/* Indirect version to use as qsort callback. */
int struplocompare4sort(const void *p1, const void *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `ifdef`

```
  */
#ifdef HAVE_GETTIMEOFDAY
  else
```

[↑ Back to docs](tool_util_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_util_c_docs.md)

### `increased`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `insensitive`

```

/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `int`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `intptr_t`

```
{
  intptr_t handle = _get_osfhandle(fd);

```

[↑ Back to docs](tool_util_c_docs.md)

### `issues`

```
  struct timeval now;
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](tool_util_c_docs.md)


## J

### `jump`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](tool_util_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `keep`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_util_c_docs.md)


## L

### `LARGE_INTEGER`

```
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
    QueryPerformanceCounter(&count);
```

[↑ Back to docs](tool_util_c_docs.md)

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_util_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `like`

```
#ifdef _WIN32_WCE
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
```

[↑ Back to docs](tool_util_c_docs.md)

### `long`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
    now.tv_usec = (long)((count.QuadPart % tool_fre...
```

[↑ Back to docs](tool_util_c_docs.md)

### `lseek`

```
#ifdef _WIN32_WCE
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
```

[↑ Back to docs](tool_util_c_docs.md)


## M

### `Make`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `memdebug`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_util_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `might`

```
  struct timeval now;
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](tool_util_c_docs.md)

### `milliseconds`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `monotonic`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `monotonically`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `more`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)


## N

### `NULL`

```
  else
    (void)gettimeofday(&now, NULL);
#else
```

[↑ Back to docs](tool_util_c_docs.md)

### `negative`

```
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `newer`

```
 */
long tvdiff(struct timeval newer, struct timeval older)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `not`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `now`

```
/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `number`

```
 *
 * Returns: the time difference in number of milliseconds.
 */
```

[↑ Back to docs](tool_util_c_docs.md)


## O

### `occurs`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `ofs`

```
#  undef _lseeki64
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
#  undef _get_osfhandle
```

[↑ Back to docs](tool_util_c_docs.md)

### `older`

```
 */
long tvdiff(struct timeval newer, struct timeval older)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `once`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](tool_util_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `other`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `otherwise`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_util_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_util_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_util_c_docs.md)

### `point`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `pointers`

```

/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `pop`

```
#if defined(_MSC_VER)
#pragma warning(pop)
#endif
```

[↑ Back to docs](tool_util_c_docs.md)

### `position`

```
/*
 * Truncate a file handle at a 64-bit position 'where'.
 */
```

[↑ Back to docs](tool_util_c_docs.md)

### `pragma`

```
#if defined(_MSC_VER)
#pragma warning(push)
#pragma warning(disable:28159)
```

[↑ Back to docs](tool_util_c_docs.md)

### `pre`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `preferred`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `process`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](tool_util_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `push`

```
#if defined(_MSC_VER)
#pragma warning(push)
#pragma warning(disable:28159)
```

[↑ Back to docs](tool_util_c_docs.md)


## Q

### `QPC`

```
  struct timeval now;
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](tool_util_c_docs.md)

### `QuadPart`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
    now.tv_usec = (long)((count.QuadPart % tool_fre...
```

[↑ Back to docs](tool_util_c_docs.md)

### `QueryPerformanceCounter`

```
    LARGE_INTEGER count;
    QueryPerformanceCounter(&count);
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
```

[↑ Back to docs](tool_util_c_docs.md)

### `qsort`

```

/* Indirect version to use as qsort callback. */
int struplocompare4sort(const void *p1, const void *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `queried`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)


## R

### `Returns`

```
 *
 * Returns: the time difference in number of milliseconds.
 */
```

[↑ Back to docs](tool_util_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `recent`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)

### `return`

```
  }
  return now;
}
```

[↑ Back to docs](tool_util_c_docs.md)

### `returns`

```
  /*
  ** time() returns the value of time in seconds since the Epoch.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `runtime`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)


## S

### `SEEK_SET`

```

  if(_lseeki64(fd, where, SEEK_SET) < 0)
    return -1;
```

[↑ Back to docs](tool_util_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `SetEndOfFile`

```

  if(!SetEndOfFile((HANDLE)handle))
    return -1;
```

[↑ Back to docs](tool_util_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_util_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `seconds`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `simply`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `since`

```
  /*
  ** time() returns the value of time in seconds since the Epoch.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `something`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](tool_util_c_docs.md)

### `source`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `start`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `started`

```
  ** in any case the time starting point does not change once that the
  ** system has started up.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `starting`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `strcasecmp`

```
#ifdef HAVE_STRCASECMP
  return strcasecmp(p1, p2);
#elif defined(HAVE_STRCMPI)
```

[↑ Back to docs](tool_util_c_docs.md)

### `strcmp`

```
#elif defined(HAVE_STRCMPI)
  return strcmpi(p1, p2);
#elif defined(HAVE_STRICMP)
```

[↑ Back to docs](tool_util_c_docs.md)

### `strcmpi`

```
#elif defined(HAVE_STRCMPI)
  return strcmpi(p1, p2);
#elif defined(HAVE_STRICMP)
```

[↑ Back to docs](tool_util_c_docs.md)

### `stricmp`

```
#elif defined(HAVE_STRICMP)
  return stricmp(p1, p2);
#else
```

[↑ Back to docs](tool_util_c_docs.md)

### `strings`

```
#if defined(HAVE_STRCASECMP) && defined(HAVE_STRINGS_H)
#include <strings.h>
#endif
```

[↑ Back to docs](tool_util_c_docs.md)

### `struct`

```
/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `struplocompare`

```
/* Case insensitive compare. Accept NULL pointers. */
int struplocompare(const char *p1, const char *p2)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `struplocompare4sort`

```
/* Indirect version to use as qsort callback. */
int struplocompare4sort(const void *p1, const void *p2)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `sure`

```
/*
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
```

[↑ Back to docs](tool_util_c_docs.md)

### `synchronization`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](tool_util_c_docs.md)

### `system`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](tool_util_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `Time`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `Truncate`

```
/*
 * Truncate a file handle at a 64-bit position 'where'.
 */
```

[↑ Back to docs](tool_util_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `that`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)

### `time`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `timer`

```
  struct timeval now;
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](tool_util_c_docs.md)

### `timespec`

```
  struct timeval now;
  struct timespec tsnow;
  if(0 == clock_gettime(CLOCK_MONOTONIC, &tsnow)) {
```

[↑ Back to docs](tool_util_c_docs.md)

### `timeval`

```

/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
```

[↑ Back to docs](tool_util_c_docs.md)

### `tool_freq`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
    now.tv_usec = (long)((count.QuadPart % tool_fre...
```

[↑ Back to docs](tool_util_c_docs.md)

### `tool_ftruncate64`

```

int tool_ftruncate64(int fd, curl_off_t where)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `tool_setup`

```
 ***************************************************************************/
#include "tool_setup.h"

```

[↑ Back to docs](tool_util_c_docs.md)

### `tool_util`

```

#include "tool_util.h"

```

[↑ Back to docs](tool_util_c_docs.md)

### `truly`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](tool_util_c_docs.md)

### `tsnow`

```
  struct timeval now;
  struct timespec tsnow;
  if(0 == clock_gettime(CLOCK_MONOTONIC, &tsnow)) {
```

[↑ Back to docs](tool_util_c_docs.md)

### `tv_nsec`

```
    now.tv_sec = tsnow.tv_sec;
    now.tv_usec = (int)(tsnow.tv_nsec / 1000);
  }
```

[↑ Back to docs](tool_util_c_docs.md)

### `tv_sec`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
    now.tv_usec = (long)((count.QuadPart % tool_fre...
```

[↑ Back to docs](tool_util_c_docs.md)

### `tv_usec`

```
    now.tv_sec = (long)(count.QuadPart / tool_freq.QuadPart);
    now.tv_usec = (long)((count.QuadPart % tool_freq.QuadPart) * 1000000 /
             ...
```

[↑ Back to docs](tool_util_c_docs.md)

### `tvdiff`

```
 */
long tvdiff(struct timeval newer, struct timeval older)
{
```

[↑ Back to docs](tool_util_c_docs.md)

### `tvnow`

```
/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
{
```

[↑ Back to docs](tool_util_c_docs.md)


## U

### `USE_TOOL_FTRUNCATE`

```

#ifdef USE_TOOL_FTRUNCATE

```

[↑ Back to docs](tool_util_c_docs.md)

### `unavailable`

```
#ifdef _WIN32_WCE
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
```

[↑ Back to docs](tool_util_c_docs.md)

### `undef`

```
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
```

[↑ Back to docs](tool_util_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `unspecified`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](tool_util_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)


## V

### `Vista`

```
  struct timeval now;
  if(tool_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](tool_util_c_docs.md)

### `value`

```
  /*
  ** time() returns the value of time in seconds since the Epoch.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `version`

```

/* Indirect version to use as qsort callback. */
int struplocompare4sort(const void *p1, const void *p2)
```

[↑ Back to docs](tool_util_c_docs.md)

### `void`

```
/* In case of bug fix this function has a counterpart in timeval.c */
struct timeval tvnow(void)
{
```

[↑ Back to docs](tool_util_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_util_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_util_c_docs.md)

### `When`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](tool_util_c_docs.md)

### `warning`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](tool_util_c_docs.md)

### `weird`

```
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
 *
```

[↑ Back to docs](tool_util_c_docs.md)

### `when`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](tool_util_c_docs.md)

### `whence`

```
#  undef _lseeki64
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
#  undef _get_osfhandle
```

[↑ Back to docs](tool_util_c_docs.md)

### `where`

```
/*
 * Truncate a file handle at a 64-bit position 'where'.
 */
```

[↑ Back to docs](tool_util_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_util_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_util_c_docs.md)

### `will`

```
 * Make sure that the first argument is the more recent time, as otherwise
 * we will get a weird negative time-diff back...
 *
```

[↑ Back to docs](tool_util_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](tool_util_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_util_c_docs.md)


## _

### `_get_osfhandle`

```
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
#  undef _get_osfhandle
#  define _get_osfhandle(fd) (fd)
```

[↑ Back to docs](tool_util_c_docs.md)

### `_lseeki64`

```
/* 64-bit lseek-like function unavailable */
#  undef _lseeki64
#  define _lseeki64(hnd,ofs,whence) lseek(hnd,ofs,whence)
```

[↑ Back to docs](tool_util_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
