# Keywords Index: curl_threads.c

**Source:** `third_party/curl/lib/curl_threads.c`
**Total Keywords:** 130

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_threads_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `arg`

```
  unsigned int (*func)(void *);
  void *arg;
};
```

[↑ Back to docs](curl_threads_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_threads_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `CURL_STDCALL`

```
#endif
                                 (CURL_STDCALL *func) (void *),
                                 void *arg)
```

[↑ Back to docs](curl_threads_c_docs.md)

### `CURL_WINDOWS_APP`

```
curl_thread_t Curl_thread_create(
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
                                 DWORD
```

[↑ Back to docs](curl_threads_c_docs.md)

### `CloseHandle`

```
  if(hnd != curl_thread_t_null)
    CloseHandle(hnd);
}
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `CreateThread`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
  thread_handle = CreateThread(NULL, 0, func, arg, 0, NULL);
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Curl_actual_call`

```

struct Curl_actual_call {
  unsigned int (*func)(void *);
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Curl_thread_create`

```

curl_thread_t Curl_thread_create(unsigned int (*func) (void *), void *arg)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Curl_thread_destroy`

```

void Curl_thread_destroy(curl_thread_t hnd)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Curl_thread_join`

```

int Curl_thread_join(curl_thread_t *hnd)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_memory`

```
#include "curl_threads.h"
#include "curl_memory.h"
/* The last #include file should be: */
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_thread_create_thunk`

```

static void *curl_thread_create_thunk(void *arg)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_thread_t`

```

curl_thread_t Curl_thread_create(unsigned int (*func) (void *), void *arg)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_thread_t_null`

```
  free(ac);
  return curl_thread_t_null;
}
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_threads`

```

#include "curl_threads.h"
#include "curl_memory.h"
```

[↑ Back to docs](curl_threads_c_docs.md)

### `curl_win_thread_handle_t`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
  typedef HANDLE curl_win_thread_handle_t;
#else
```

[↑ Back to docs](curl_threads_c_docs.md)


## D

### `DWORD`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
                                 DWORD
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `defined`

```

#if defined(USE_THREADS_POSIX)
#  ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](curl_threads_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_threads_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## E

### `EACCES`

```
              gle == ERROR_NOT_ENOUGH_MEMORY) ?
             EACCES : EINVAL);
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `EINVAL`

```
              gle == ERROR_NOT_ENOUGH_MEMORY) ?
             EACCES : EINVAL);
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `ERROR_ACCESS_DENIED`

```
    DWORD gle = GetLastError();
    errno = ((gle == ERROR_ACCESS_DENIED ||
              gle == ERROR_NOT_ENOUGH_MEMORY) ?
```

[↑ Back to docs](curl_threads_c_docs.md)

### `ERROR_NOT_ENOUGH_MEMORY`

```
    errno = ((gle == ERROR_ACCESS_DENIED ||
              gle == ERROR_NOT_ENOUGH_MEMORY) ?
             EACCES : EINVAL);
```

[↑ Back to docs](curl_threads_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `elif`

```
#  endif
#elif defined(USE_THREADS_WIN32)
#  include <process.h>
```

[↑ Back to docs](curl_threads_c_docs.md)

### `else`

```
                                 DWORD
#else
                                 unsigned int
```

[↑ Back to docs](curl_threads_c_docs.md)

### `endif`

```
#    include <pthread.h>
#  endif
#elif defined(USE_THREADS_WIN32)
```

[↑ Back to docs](curl_threads_c_docs.md)

### `err`

```
  if(!(ac && t))
    goto err;

```

[↑ Back to docs](curl_threads_c_docs.md)

### `errno`

```
    DWORD gle = GetLastError();
    errno = ((gle == ERROR_ACCESS_DENIED ||
              gle == ERROR_NOT_ENOUGH_MEMORY) ?
```

[↑ Back to docs](curl_threads_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## F

### `FALSE`

```
#else
  int ret = (WaitForSingleObjectEx(*hnd, INFINITE, FALSE) == WAIT_OBJECT_0);
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `free`

```

  free(ac);

```

[↑ Back to docs](curl_threads_c_docs.md)

### `func`

```
struct Curl_actual_call {
  unsigned int (*func)(void *);
  void *arg;
```

[↑ Back to docs](curl_threads_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## G

### `GetLastError`

```
#ifdef _WIN32_WCE
    DWORD gle = GetLastError();
    errno = ((gle == ERROR_ACCESS_DENIED ||
```

[↑ Back to docs](curl_threads_c_docs.md)

### `gle`

```
#ifdef _WIN32_WCE
    DWORD gle = GetLastError();
    errno = ((gle == ERROR_ACCESS_DENIED ||
```

[↑ Back to docs](curl_threads_c_docs.md)

### `goto`

```
  if(!(ac && t))
    goto err;

```

[↑ Back to docs](curl_threads_c_docs.md)


## H

### `HANDLE`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
  typedef HANDLE curl_win_thread_handle_t;
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `HAVE_PTHREAD_H`

```
#if defined(USE_THREADS_POSIX)
#  ifdef HAVE_PTHREAD_H
#    include <pthread.h>
```

[↑ Back to docs](curl_threads_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `hnd`

```

void Curl_thread_destroy(curl_thread_t hnd)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## I

### `INFINITE`

```
    (_WIN32_WINNT < _WIN32_WINNT_VISTA)
  int ret = (WaitForSingleObject(*hnd, INFINITE) == WAIT_OBJECT_0);
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `ifdef`

```
#if defined(USE_THREADS_POSIX)
#  ifdef HAVE_PTHREAD_H
#    include <pthread.h>
```

[↑ Back to docs](curl_threads_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](curl_threads_c_docs.md)

### `int`

```
struct Curl_actual_call {
  unsigned int (*func)(void *);
  void *arg;
```

[↑ Back to docs](curl_threads_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `LongToHandle`

```
  t = (curl_thread_t)thread_handle;
  if((t == 0) || (t == LongToHandle(-1L))) {
#ifdef _WIN32_WCE
```

[↑ Back to docs](curl_threads_c_docs.md)

### `last`

```
#include "curl_memory.h"
/* The last #include file should be: */
#include "memdebug.h"
```

[↑ Back to docs](curl_threads_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)


## M

### `malloc`

```
{
  curl_thread_t t = malloc(sizeof(pthread_t));
  struct Curl_actual_call *ac = malloc(sizeof(struct Curl_actual_call));
```

[↑ Back to docs](curl_threads_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `memdebug`

```
/* The last #include file should be: */
#include "memdebug.h"

```

[↑ Back to docs](curl_threads_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)


## N

### `NULL`

```

  if(pthread_create(t, NULL, curl_thread_create_thunk, ac) != 0)
    goto err;
```

[↑ Back to docs](curl_threads_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `process`

```
#elif defined(USE_THREADS_WIN32)
#  include <process.h>
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `pthread`

```
#  ifdef HAVE_PTHREAD_H
#    include <pthread.h>
#  endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `pthread_create`

```

  if(pthread_create(t, NULL, curl_thread_create_thunk, ac) != 0)
    goto err;
```

[↑ Back to docs](curl_threads_c_docs.md)

### `pthread_detach`

```
  if(hnd != curl_thread_t_null) {
    pthread_detach(*hnd);
    free(hnd);
```

[↑ Back to docs](curl_threads_c_docs.md)

### `pthread_join`

```
{
  int ret = (pthread_join(**hnd, NULL) == 0);

```

[↑ Back to docs](curl_threads_c_docs.md)

### `pthread_t`

```
{
  curl_thread_t t = malloc(sizeof(pthread_t));
  struct Curl_actual_call *ac = malloc(sizeof(struct Curl_actual_call));
```

[↑ Back to docs](curl_threads_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)


## R

### `real_arg`

```
  unsigned int (*func)(void *) = ac->func;
  void *real_arg = ac->arg;

```

[↑ Back to docs](curl_threads_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `ret`

```

  return 0;
}
```

[↑ Back to docs](curl_threads_c_docs.md)

### `return`

```

  return 0;
}
```

[↑ Back to docs](curl_threads_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `sizeof`

```
{
  curl_thread_t t = malloc(sizeof(pthread_t));
  struct Curl_actual_call *ac = malloc(sizeof(struct Curl_actual_call));
```

[↑ Back to docs](curl_threads_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `static`

```

static void *curl_thread_create_thunk(void *arg)
{
```

[↑ Back to docs](curl_threads_c_docs.md)

### `struct`

```

struct Curl_actual_call {
  unsigned int (*func)(void *);
```

[↑ Back to docs](curl_threads_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)

### `thread_handle`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
  typedef HANDLE curl_win_thread_handle_t;
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `typedef`

```
#if defined(_WIN32_WCE) || defined(CURL_WINDOWS_APP)
  typedef HANDLE curl_win_thread_handle_t;
#else
```

[↑ Back to docs](curl_threads_c_docs.md)


## U

### `USE_THREADS_`

```

#if defined(USE_THREADS_POSIX)
#  ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](curl_threads_c_docs.md)

### `USE_THREADS_POSIX`

```

#if defined(USE_THREADS_POSIX)
#  ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](curl_threads_c_docs.md)

### `USE_THREADS_WIN32`

```
#  endif
#elif defined(USE_THREADS_WIN32)
#  include <process.h>
```

[↑ Back to docs](curl_threads_c_docs.md)

### `uintptr_t`

```
#else
  typedef uintptr_t curl_win_thread_handle_t;
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](curl_threads_c_docs.md)

### `unsigned`

```
struct Curl_actual_call {
  unsigned int (*func)(void *);
  void *arg;
```

[↑ Back to docs](curl_threads_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)


## V

### `void`

```
struct Curl_actual_call {
  unsigned int (*func)(void *);
  void *arg;
```

[↑ Back to docs](curl_threads_c_docs.md)


## W

### `WAIT_OBJECT_0`

```
    (_WIN32_WINNT < _WIN32_WINNT_VISTA)
  int ret = (WaitForSingleObject(*hnd, INFINITE) == WAIT_OBJECT_0);
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_threads_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](curl_threads_c_docs.md)

### `WaitForSingleObject`

```
    (_WIN32_WINNT < _WIN32_WINNT_VISTA)
  int ret = (WaitForSingleObject(*hnd, INFINITE) == WAIT_OBJECT_0);
#else
```

[↑ Back to docs](curl_threads_c_docs.md)

### `WaitForSingleObjectEx`

```
#else
  int ret = (WaitForSingleObjectEx(*hnd, INFINITE, FALSE) == WAIT_OBJECT_0);
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](curl_threads_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](curl_threads_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](curl_threads_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](curl_threads_c_docs.md)


## _

### `_beginthreadex`

```
#else
  thread_handle = _beginthreadex(NULL, 0, func, arg, 0, NULL);
#endif
```

[↑ Back to docs](curl_threads_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
