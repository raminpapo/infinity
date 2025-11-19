# Keywords Index: timeval.c

**Source:** `third_party/curl/lib/timeval.c`
**Total Keywords:** 240

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timeval_c_docs.md)

### `Apple`

```
  /*
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
```

[↑ Back to docs](timeval_c_docs.md)

### `absolute`

```
  /*
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dep...
```

[↑ Back to docs](timeval_c_docs.md)

### `actually`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](timeval_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `analyze`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `any`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](timeval_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `availability`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](timeval_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)


## B

### `backward`

```
  ** clock drifting and external source time synchronization it can jump
  ** forward or backward in time.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timeval_c_docs.md)

### `bool`

```
        (HAVE_BUILTIN_AVAILABLE == 1)
  bool have_clock_gettime = FALSE;
  if(__builtin_available(macOS 10.12, iOS 10, tvOS 10, watchOS 3, *))
```

[↑ Back to docs](timeval_c_docs.md)

### `bug`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)


## C

### `CLOCK_MONOTONIC`

```
#endif
    (0 == clock_gettime(CLOCK_MONOTONIC_RAW, &tsnow))) {
    cnow.tv_sec = tsnow.tv_sec;
```

[↑ Back to docs](timeval_c_docs.md)

### `CLOCK_MONOTONIC_RAW`

```
#endif
    (0 == clock_gettime(CLOCK_MONOTONIC_RAW, &tsnow))) {
    cnow.tv_sec = tsnow.tv_sec;
```

[↑ Back to docs](timeval_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_freq`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_fr...
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_isVistaOrGreater`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_now`

```
/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_timediff`

```
 */
timediff_t Curl_timediff(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_timediff_ceil`

```
 */
timediff_t Curl_timediff_ceil(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `Curl_timediff_us`

```
 */
timediff_t Curl_timediff_us(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `called`

```
  ** code compiles but fails during runtime if clock_gettime() is
  ** called on unsupported OS version.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `can`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](timeval_c_docs.md)

### `case`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `change`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](timeval_c_docs.md)

### `clock`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `clock_gettime`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `cnow`

```
#endif
  struct curltime cnow;
  struct timespec tsnow;
```

[↑ Back to docs](timeval_c_docs.md)

### `code`

```
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
  ** called o...
```

[↑ Back to docs](timeval_c_docs.md)

### `compiles`

```
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
  ** called o...
```

[↑ Back to docs](timeval_c_docs.md)

### `configure`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](timeval_c_docs.md)

### `conversion`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)

### `convert`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timeval_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `could`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](timeval_c_docs.md)

### `count`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `counterpart`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `curltime`

```
/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
{
```

[↑ Back to docs](timeval_c_docs.md)


## D

### `DWORD`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `Disable`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `defined`

```

#if defined(_WIN32)

```

[↑ Back to docs](timeval_c_docs.md)

### `denom`

```

  if(0 == timebase.denom)
    (void) mach_timebase_info(&timebase);
```

[↑ Back to docs](timeval_c_docs.md)

### `dependent`

```
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dependen...
```

[↑ Back to docs](timeval_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `detected`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](timeval_c_docs.md)

### `diff`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `difference`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `diffs`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `disable`

```
#pragma warning(push)
#pragma warning(disable:28159)
#endif
```

[↑ Back to docs](timeval_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timeval_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `does`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](timeval_c_docs.md)

### `drifting`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](timeval_c_docs.md)

### `due`

```
  /*
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
```

[↑ Back to docs](timeval_c_docs.md)

### `during`

```
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
  ** called o...
```

[↑ Back to docs](timeval_c_docs.md)


## E

### `Epoch`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](timeval_c_docs.md)

### `Even`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](timeval_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `elif`

```

#elif defined(HAVE_CLOCK_GETTIME_MONOTONIC) ||  \
  defined(HAVE_CLOCK_GETTIME_MONOTONIC_RAW)
```

[↑ Back to docs](timeval_c_docs.md)

### `else`

```
  }
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
```

[↑ Back to docs](timeval_c_docs.md)

### `endif`

```
#pragma warning(disable:28159)
#endif
    DWORD milliseconds = GetTickCount();
```

[↑ Back to docs](timeval_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `external`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](timeval_c_docs.md)


## F

### `FALSE`

```
        (HAVE_BUILTIN_AVAILABLE == 1)
  bool have_clock_gettime = FALSE;
  if(__builtin_available(macOS 10.12, iOS 10, tvOS 10, watchOS 3, *))
```

[↑ Back to docs](timeval_c_docs.md)

### `For`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `factors`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)

### `fails`

```
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
  ** called o...
```

[↑ Back to docs](timeval_c_docs.md)

### `fallback`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `fix`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `forward`

```
  ** clock drifting and external source time synchronization it can jump
  ** forward or backward in time.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `function`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](timeval_c_docs.md)


## G

### `GetTickCount`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `GetTickCount64`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `gettimeofday`

```
  else {
    (void)gettimeofday(&now, NULL);
    cnow.tv_sec = now.tv_sec;
```

[↑ Back to docs](timeval_c_docs.md)

### `granted`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)


## H

### `HAVE_BUILTIN_AVAILABLE`

```
  */
#if defined(__APPLE__) && defined(HAVE_BUILTIN_AVAILABLE) && \
        (HAVE_BUILTIN_AVAILABLE == 1)
```

[↑ Back to docs](timeval_c_docs.md)

### `HAVE_CLOCK_GETTIME_MONOTONIC`

```

#elif defined(HAVE_CLOCK_GETTIME_MONOTONIC) ||  \
  defined(HAVE_CLOCK_GETTIME_MONOTONIC_RAW)
```

[↑ Back to docs](timeval_c_docs.md)

### `HAVE_CLOCK_GETTIME_MONOTONIC_RAW`

```
#elif defined(HAVE_CLOCK_GETTIME_MONOTONIC) ||  \
  defined(HAVE_CLOCK_GETTIME_MONOTONIC_RAW)

```

[↑ Back to docs](timeval_c_docs.md)

### `HAVE_GETTIMEOFDAY`

```
  */
#ifdef HAVE_GETTIMEOFDAY
  struct timeval now;
```

[↑ Back to docs](timeval_c_docs.md)

### `HAVE_MACH_ABSOLUTE_TIME`

```

#elif defined(HAVE_MACH_ABSOLUTE_TIME)

```

[↑ Back to docs](timeval_c_docs.md)

### `happen`

```
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
  ** r...
```

[↑ Back to docs](timeval_c_docs.md)

### `has`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `have_clock_gettime`

```
        (HAVE_BUILTIN_AVAILABLE == 1)
  bool have_clock_gettime = FALSE;
  if(__builtin_available(macOS 10.12, iOS 10, tvOS 10, watchOS 3, *))
```

[↑ Back to docs](timeval_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](timeval_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `ifdef`

```
  */
#ifdef HAVE_GETTIMEOFDAY
  struct timeval now;
```

[↑ Back to docs](timeval_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `include`

```

#include "timeval.h"

```

[↑ Back to docs](timeval_c_docs.md)

### `increased`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `int`

```
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_freq.QuadPart) * 1000000 /
            ...
```

[↑ Back to docs](timeval_c_docs.md)

### `issues`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)


## J

### `jump`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](timeval_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timeval_c_docs.md)


## L

### `LARGE_INTEGER`

```
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
    QueryPerformanceCounter(&count);
```

[↑ Back to docs](timeval_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `large`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)


## M

### `Mac`

```
  /*
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dep...
```

[↑ Back to docs](timeval_c_docs.md)

### `Mach`

```
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dependen...
```

[↑ Back to docs](timeval_c_docs.md)

### `Monotonic`

```
  /*
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dep...
```

[↑ Back to docs](timeval_c_docs.md)

### `mach`

```
#include <stdint.h>
#include <mach/mach_time.h>

```

[↑ Back to docs](timeval_c_docs.md)

### `mach_absolute_time`

```
  /*
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dep...
```

[↑ Back to docs](timeval_c_docs.md)

### `mach_time`

```
#include <stdint.h>
#include <mach/mach_time.h>

```

[↑ Back to docs](timeval_c_docs.md)

### `mach_timebase_info`

```
  ** To convert to nanoseconds, one must use conversion factors specified by
  ** mach_timebase_info().
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `mach_timebase_info_data_t`

```
  */
  static mach_timebase_info_data_t timebase;
  struct curltime cnow;
```

[↑ Back to docs](timeval_c_docs.md)

### `max`

```
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `microseconds`

```
/*
 * Returns: time difference in number of microseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `might`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)

### `milliseconds`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `monotonic`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `monotonically`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `must`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)


## N

### `NULL`

```
  else {
    (void)gettimeofday(&now, NULL);
    cnow.tv_sec = now.tv_sec;
```

[↑ Back to docs](timeval_c_docs.md)

### `nanoseconds`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)

### `newer`

```
 */
timediff_t Curl_timediff(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `not`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `now`

```
/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `number`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `numer`

```
  usecs = mach_absolute_time();
  usecs *= timebase.numer;
  usecs /= timebase.denom;
```

[↑ Back to docs](timeval_c_docs.md)


## O

### `occurs`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `older`

```
 */
timediff_t Curl_timediff(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `once`

```
  ** could be the system start-up time, the Epoch, or something else,
  ** in any case the time starting point does not change once that the
  ** syst...
```

[↑ Back to docs](timeval_c_docs.md)

### `one`

```
  ** returns time in Mach "absolute time units," which are platform-dependent.
  ** To convert to nanoseconds, one must use conversion factors specifi...
```

[↑ Back to docs](timeval_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `other`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](timeval_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timeval_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timeval_c_docs.md)

### `platform`

```
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dependen...
```

[↑ Back to docs](timeval_c_docs.md)

### `point`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `pop`

```
#if defined(_MSC_VER)
#pragma warning(pop)
#endif
```

[↑ Back to docs](timeval_c_docs.md)

### `pragma`

```
#if defined(_MSC_VER)
#pragma warning(push)
#pragma warning(disable:28159)
```

[↑ Back to docs](timeval_c_docs.md)

### `pre`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `preferred`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `process`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](timeval_c_docs.md)

### `provided`

```
  /*
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dep...
```

[↑ Back to docs](timeval_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `push`

```
#if defined(_MSC_VER)
#pragma warning(push)
#pragma warning(disable:28159)
```

[↑ Back to docs](timeval_c_docs.md)


## Q

### `QPC`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)

### `QuadPart`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_fr...
```

[↑ Back to docs](timeval_c_docs.md)

### `QueryPerformanceCounter`

```
    LARGE_INTEGER count;
    QueryPerformanceCounter(&count);
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
```

[↑ Back to docs](timeval_c_docs.md)

### `queried`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)


## R

### `Returns`

```
/*
 * Returns: time difference in number of milliseconds. For too large diffs it
 * returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `ret`

```
  }
  return now;
}
```

[↑ Back to docs](timeval_c_docs.md)

### `return`

```
  }
  return now;
}
```

[↑ Back to docs](timeval_c_docs.md)

### `returns`

```
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dependen...
```

[↑ Back to docs](timeval_c_docs.md)

### `rounded`

```
/*
 * Returns: time difference in number of milliseconds, rounded up.
 * For too large diffs it returns max value.
```

[↑ Back to docs](timeval_c_docs.md)

### `runtime`

```
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
  ** called o...
```

[↑ Back to docs](timeval_c_docs.md)


## S

### `SDK`

```
  /*
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
```

[↑ Back to docs](timeval_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timeval_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `seconds`

```
#endif
    DWORD milliseconds = GetTickCount();
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `simply`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `since`

```
  /*
  ** time() returns the value of time in seconds since the Epoch.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `something`

```
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** could be the system start-up time, the Epoch, or something else,
  ** in ...
```

[↑ Back to docs](timeval_c_docs.md)

### `source`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `specified`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `start`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `started`

```
  ** in any case the time starting point does not change once that the
  ** system has started up.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `starting`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `static`

```
  */
  static mach_timebase_info_data_t timebase;
  struct curltime cnow;
```

[↑ Back to docs](timeval_c_docs.md)

### `stdint`

```

#include <stdint.h>
#include <mach/mach_time.h>
```

[↑ Back to docs](timeval_c_docs.md)

### `struct`

```
/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `symbol`

```
  /*
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
```

[↑ Back to docs](timeval_c_docs.md)

### `synchronization`

```
  ** gettimeofday() is not granted to be increased monotonically, due to
  ** clock drifting and external source time synchronization it can jump
  **...
```

[↑ Back to docs](timeval_c_docs.md)

### `system`

```
#include <curl/curl.h>
#include "system_win32.h"

```

[↑ Back to docs](timeval_c_docs.md)

### `system_win32`

```
#include <curl/curl.h>
#include "system_win32.h"

```

[↑ Back to docs](timeval_c_docs.md)


## T

### `TIMEDIFF_T_MAX`

```
  timediff_t diff = (timediff_t)newer.tv_sec-older.tv_sec;
  if(diff >= (TIMEDIFF_T_MAX/1000))
    return TIMEDIFF_T_MAX;
```

[↑ Back to docs](timeval_c_docs.md)

### `TIMEDIFF_T_MIN`

```
    return TIMEDIFF_T_MAX;
  else if(diff <= (TIMEDIFF_T_MIN/1000))
    return TIMEDIFF_T_MIN;
```

[↑ Back to docs](timeval_c_docs.md)

### `TRUE`

```
  if(__builtin_available(macOS 10.12, iOS 10, tvOS 10, watchOS 3, *))
    have_clock_gettime = TRUE;
#endif
```

[↑ Back to docs](timeval_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `Time`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `that`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)

### `thus`

```
  /*
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
```

[↑ Back to docs](timeval_c_docs.md)

### `time`

```

#include "timeval.h"

```

[↑ Back to docs](timeval_c_docs.md)

### `time_t`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_fr...
```

[↑ Back to docs](timeval_c_docs.md)

### `timebase`

```
  ** To convert to nanoseconds, one must use conversion factors specified by
  ** mach_timebase_info().
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `timediff_t`

```
 */
timediff_t Curl_timediff(struct curltime newer, struct curltime older)
{
```

[↑ Back to docs](timeval_c_docs.md)

### `timer`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)

### `timespec`

```
  struct curltime cnow;
  struct timespec tsnow;

```

[↑ Back to docs](timeval_c_docs.md)

### `timeval`

```

#include "timeval.h"

```

[↑ Back to docs](timeval_c_docs.md)

### `too`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `tool_util`

```

/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
```

[↑ Back to docs](timeval_c_docs.md)

### `truly`

```
  /*
  ** Even when the configure process has truly detected monotonic clock
  ** availability, it might happen that it is not actually available at
```

[↑ Back to docs](timeval_c_docs.md)

### `tsnow`

```
  struct curltime cnow;
  struct timespec tsnow;

```

[↑ Back to docs](timeval_c_docs.md)

### `tv_nsec`

```
    cnow.tv_sec = tsnow.tv_sec;
    cnow.tv_usec = (int)(tsnow.tv_nsec / 1000);
  }
```

[↑ Back to docs](timeval_c_docs.md)

### `tv_sec`

```
    QueryPerformanceCounter(&count);
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_fr...
```

[↑ Back to docs](timeval_c_docs.md)

### `tv_usec`

```
    now.tv_sec = (time_t)(count.QuadPart / Curl_freq.QuadPart);
    now.tv_usec = (int)((count.QuadPart % Curl_freq.QuadPart) * 1000000 /
            ...
```

[↑ Back to docs](timeval_c_docs.md)


## U

### `uint64_t`

```
  struct curltime cnow;
  uint64_t usecs;

```

[↑ Back to docs](timeval_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](timeval_c_docs.md)

### `units`

```
  ** Monotonic timer on Mac OS is provided by mach_absolute_time(), which
  ** returns time in Mach "absolute time units," which are platform-dependen...
```

[↑ Back to docs](timeval_c_docs.md)

### `unittest`

```
 *
 * @unittest: 1323
 */
```

[↑ Back to docs](timeval_c_docs.md)

### `unspecified`

```
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
  ** co...
```

[↑ Back to docs](timeval_c_docs.md)

### `unsupported`

```
  ** code compiles but fails during runtime if clock_gettime() is
  ** called on unsupported OS version.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `usecs`

```
  struct curltime cnow;
  uint64_t usecs;

```

[↑ Back to docs](timeval_c_docs.md)


## V

### `Vista`

```
  struct curltime now;
  if(Curl_isVistaOrGreater) { /* QPC timer might have issues pre-Vista */
    LARGE_INTEGER count;
```

[↑ Back to docs](timeval_c_docs.md)

### `value`

```
  /*
  ** time() returns the value of time in seconds since the Epoch.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `version`

```
  ** code compiles but fails during runtime if clock_gettime() is
  ** called on unsupported OS version.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `void`

```
/* In case of bug fix this function has a counterpart in tool_util.c */
struct curltime Curl_now(void)
{
```

[↑ Back to docs](timeval_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timeval_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](timeval_c_docs.md)

### `When`

```
  ** availability, it might happen that it is not actually available at
  ** runtime. When this occurs simply fallback to other time source.
  */
```

[↑ Back to docs](timeval_c_docs.md)

### `warning`

```
  else {
    /* Disable /analyze warning that GetTickCount64 is preferred  */
#if defined(_MSC_VER)
```

[↑ Back to docs](timeval_c_docs.md)

### `weak`

```
  /*
  ** clock_gettime() may be defined by Apple's SDK as weak symbol thus
  ** code compiles but fails during runtime if clock_gettime() is
```

[↑ Back to docs](timeval_c_docs.md)

### `when`

```
  /*
  ** clock_gettime() is granted to be increased monotonically when the
  ** monotonic clock is queried. Time starting point is unspecified, it
```

[↑ Back to docs](timeval_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](timeval_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](timeval_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](timeval_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](timeval_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
