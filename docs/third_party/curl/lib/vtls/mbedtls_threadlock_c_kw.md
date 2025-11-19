# Keywords Index: mbedtls_threadlock.c

**Source:** `third_party/curl/lib/vtls/mbedtls_threadlock.c`
**Total Keywords:** 129

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `all`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `array`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Chan`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `CloseHandle`

```
#elif defined(_WIN32)
    if(!CloseHandle(mutex_buf[i]))
      return 0; /* CloseHandle failed */
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `CreateMutex`

```
#elif defined(_WIN32)
    mutex_buf[i] = CreateMutex(0, FALSE, 0);
    if(mutex_buf[i] == 0)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Curl_mbedtlsthreadlock_lock_function`

```

int Curl_mbedtlsthreadlock_lock_function(int n)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Curl_mbedtlsthreadlock_thread_cleanup`

```

int Curl_mbedtlsthreadlock_thread_cleanup(void)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Curl_mbedtlsthreadlock_thread_setup`

```

int Curl_mbedtlsthreadlock_thread_setup(void)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Curl_mbedtlsthreadlock_unlock_function`

```

int Curl_mbedtlsthreadlock_unlock_function(int n)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `calloc`

```

  mutex_buf = calloc(1, NUMT * sizeof(MBEDTLS_MUTEX_T));
  if(!mutex_buf)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `chan`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `curl_printf`

```
#include "mbedtls_threadlock.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## D

### `DEBUGF`

```
    if(pthread_mutex_lock(&mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
                     "Error: mbedtlsthreadlock_lock_function failed\n"));
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `define`

```

#if defined(USE_MBEDTLS) &&                                     \
  ((defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) ||   \
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `defined`

```

#if defined(USE_MBEDTLS) &&                                     \
  ((defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) ||   \
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## E

### `Error`

```
      DEBUGF(fprintf(stderr,
                     "Error: mbedtlsthreadlock_lock_function failed\n"));
      return 0; /* pthread_mutex_lock failed */
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `elif`

```
#  define MBEDTLS_MUTEX_T pthread_mutex_t
#elif defined(_WIN32)
#  define MBEDTLS_MUTEX_T HANDLE
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `endif`

```
#  define MBEDTLS_MUTEX_T HANDLE
#endif

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `error`

```
  if(!mutex_buf)
    return 0;     /* error, no number of threads defined */

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## F

### `FALSE`

```
#elif defined(_WIN32)
    mutex_buf[i] = CreateMutex(0, FALSE, 0);
    if(mutex_buf[i] == 0)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `failed`

```
    if(pthread_mutex_init(&mutex_buf[i], NULL))
      return 0; /* pthread_mutex_init failed */
#elif defined(_WIN32)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `for`

```

  for(i = 0;  i < NUMT;  i++) {
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `fprintf`

```
    if(pthread_mutex_lock(&mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
                     "Error: mbedtlsthreadlock_lock_function failed\n"));
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `free`

```
  }
  free(mutex_buf);
  mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## G

### `gmail`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## H

### `HANDLE`

```
#elif defined(_WIN32)
#  define MBEDTLS_MUTEX_T HANDLE
#endif
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `HAVE_PTHREAD_H`

```
#if defined(USE_MBEDTLS) &&                                     \
  ((defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) ||   \
    defined(_WIN32...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Hoi`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `hoiho`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## I

### `INFINITE`

```
#elif defined(_WIN32)
    if(WaitForSingleObject(mutex_buf[n], INFINITE) == WAIT_FAILED) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `int`

```
#include "mbedtls_threadlock.h"
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `locks`

```

/* number of thread locks */
#define NUMT                    2
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## M

### `MBEDTLS_MUTEX_T`

```
#  include <pthread.h>
#  define MBEDTLS_MUTEX_T pthread_mutex_t
#elif defined(_WIN32)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Mbedtls`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `mbedtls_threadlock`

```

#include "mbedtls_threadlock.h"
#include "curl_printf.h"
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `mbedtlsthreadlock_lock_function`

```

int Curl_mbedtlsthreadlock_lock_function(int n)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `mbedtlsthreadlock_unlock_function`

```

int Curl_mbedtlsthreadlock_unlock_function(int n)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `mutex_buf`

```
/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `mutexes`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## N

### `NULL`

```
/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `NUMT`

```
/* number of thread locks */
#define NUMT                    2

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `number`

```

/* number of thread locks */
#define NUMT                    2
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
#  define MBEDTLS_MUTEX_T pthread_mutex_t
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread_mutex_destroy`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
    if(pthread_mutex_destroy(&mutex_buf[i]))
      return 0; /* pthread_mutex_destroy failed...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread_mutex_init`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
    if(pthread_mutex_init(&mutex_buf[i], NULL))
      return 0; /* pthread_mutex_init failed...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread_mutex_lock`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
    if(pthread_mutex_lock(&mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread_mutex_t`

```
#  include <pthread.h>
#  define MBEDTLS_MUTEX_T pthread_mutex_t
#elif defined(_WIN32)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `pthread_mutex_unlock`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
    if(pthread_mutex_unlock(&mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## R

### `ReleaseMutex`

```
#elif defined(_WIN32)
    if(!ReleaseMutex(mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `return`

```
  if(!mutex_buf)
    return 0;     /* error, no number of threads defined */

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Hoi-Ho Chan, <hoiho.chan@gmail.com>
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `sizeof`

```

  mutex_buf = calloc(1, NUMT * sizeof(MBEDTLS_MUTEX_T));
  if(!mutex_buf)
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `static`

```
/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `stderr`

```
    if(pthread_mutex_lock(&mutex_buf[n])) {
      DEBUGF(fprintf(stderr,
                     "Error: mbedtlsthreadlock_lock_function failed\n"));
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `store`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `thread`

```
#if defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)
#  include <pthread.h>
#  define MBEDTLS_MUTEX_T pthread_mutex_t
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `threads`

```
  if(!mutex_buf)
    return 0;     /* error, no number of threads defined */

```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## U

### `USE_MBEDTLS`

```

#if defined(USE_MBEDTLS) &&                                     \
  ((defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) ||   \
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `USE_THREADS_POSIX`

```
#if defined(USE_MBEDTLS) &&                                     \
  ((defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)) ||   \
    defined(_WIN32...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## V

### `void`

```

int Curl_mbedtlsthreadlock_thread_setup(void)
{
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## W

### `WAIT_FAILED`

```
#elif defined(_WIN32)
    if(WaitForSingleObject(mutex_buf[n], INFINITE) == WAIT_FAILED) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `WaitForSingleObject`

```
#elif defined(_WIN32)
    if(WaitForSingleObject(mutex_buf[n], INFINITE) == WAIT_FAILED) {
      DEBUGF(fprintf(stderr,
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `will`

```

/* This array will store all of the mutexes available to Mbedtls. */
static MBEDTLS_MUTEX_T *mutex_buf = NULL;
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](mbedtls_threadlock_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
