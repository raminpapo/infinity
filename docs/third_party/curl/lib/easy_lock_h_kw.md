# Keywords Index: easy_lock.h

**Source:** `third_party/curl/lib/easy_lock.h`
**Total Keywords:** 138

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_lock_h_docs.md)

### `AcquireSRWLockExclusive`

```

#define curl_simple_lock_lock(m) AcquireSRWLockExclusive(m)
#define curl_simple_lock_unlock(m) ReleaseSRWLockExclusive(m)
```

[↑ Back to docs](easy_lock_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `atomic_exchange_explicit`

```
  for(;;) {
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
      break;
```

[↑ Back to docs](easy_lock_h_docs.md)

### `atomic_int`

```

#define curl_simple_lock atomic_int
#define CURL_SIMPLE_LOCK_INIT 0
```

[↑ Back to docs](easy_lock_h_docs.md)

### `atomic_load_explicit`

```
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `atomic_store_explicit`

```
{
  atomic_store_explicit(lock, false, memory_order_release);
}
```

[↑ Back to docs](easy_lock_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_lock_h_docs.md)

### `break`

```
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
      break;
    /* Reduce cache coherency traffic */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `built`

```
/* a clang-thing */
#ifndef __has_builtin
#define __has_builtin(x) 0
```

[↑ Back to docs](easy_lock_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `CURL_SIMPLE_LOCK_INIT`

```
#define curl_simple_lock SRWLOCK
#define CURL_SIMPLE_LOCK_INIT SRWLOCK_INIT

```

[↑ Back to docs](easy_lock_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `cache`

```
      break;
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
```

[↑ Back to docs](easy_lock_h_docs.md)

### `clang`

```

/* a clang-thing */
#ifndef __has_builtin
```

[↑ Back to docs](easy_lock_h_docs.md)

### `coherency`

```
      break;
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
```

[↑ Back to docs](easy_lock_h_docs.md)

### `compiler`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](easy_lock_h_docs.md)

### `curl_simple_lock`

```

#define curl_simple_lock SRWLOCK
#define CURL_SIMPLE_LOCK_INIT SRWLOCK_INIT
```

[↑ Back to docs](easy_lock_h_docs.md)

### `curl_simple_lock_lock`

```

#define curl_simple_lock_lock(m) AcquireSRWLockExclusive(m)
#define curl_simple_lock_unlock(m) ReleaseSRWLockExclusive(m)
```

[↑ Back to docs](easy_lock_h_docs.md)

### `curl_simple_lock_unlock`

```
#define curl_simple_lock_lock(m) AcquireSRWLockExclusive(m)
#define curl_simple_lock_unlock(m) ReleaseSRWLockExclusive(m)

```

[↑ Back to docs](easy_lock_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_EASY_LOCK_H
#define HEADER_CURL_EASY_LOCK_H
/***************************************************************************
```

[↑ Back to docs](easy_lock_h_docs.md)

### `defined`

```

#if defined(_WIN32_WINNT) && _WIN32_WINNT >= 0x600

```

[↑ Back to docs](easy_lock_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_lock_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `elif`

```

#elif defined(HAVE_ATOMIC) && defined(HAVE_STDATOMIC_H)
#include <stdatomic.h>
```

[↑ Back to docs](easy_lock_h_docs.md)

### `else`

```

#else

```

[↑ Back to docs](easy_lock_h_docs.md)

### `endif`

```
#define SRWLOCK_INIT NULL
#endif
#endif /* __MINGW32__ */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## F

### `false`

```
{
  atomic_store_explicit(lock, false, memory_order_release);
}
```

[↑ Back to docs](easy_lock_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `for`

```
{
  for(;;) {
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
```

[↑ Back to docs](easy_lock_h_docs.md)

### `function`

```
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */

```

[↑ Back to docs](easy_lock_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## G

### `GCC`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `GLOBAL_INIT_IS_THREADSAFE`

```

#define GLOBAL_INIT_IS_THREADSAFE

```

[↑ Back to docs](easy_lock_h_docs.md)


## H

### `HAVE_ATOMIC`

```

#elif defined(HAVE_ATOMIC) && defined(HAVE_STDATOMIC_H)
#include <stdatomic.h>
```

[↑ Back to docs](easy_lock_h_docs.md)

### `HAVE_BUILTIN_IA32_PAUSE`

```
  __has_builtin(__builtin_ia32_pause)
#define HAVE_BUILTIN_IA32_PAUSE
#endif
```

[↑ Back to docs](easy_lock_h_docs.md)

### `HAVE_PTHREAD_H`

```

#elif defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)

```

[↑ Back to docs](easy_lock_h_docs.md)

### `HAVE_SCHED_YIELD`

```
#include <stdatomic.h>
#if defined(HAVE_SCHED_YIELD)
#include <sched.h>
```

[↑ Back to docs](easy_lock_h_docs.md)

### `HAVE_STDATOMIC_H`

```

#elif defined(HAVE_ATOMIC) && defined(HAVE_STDATOMIC_H)
#include <stdatomic.h>
```

[↑ Back to docs](easy_lock_h_docs.md)

### `HEADER_CURL_EASY_LOCK_H`

```
#ifndef HEADER_CURL_EASY_LOCK_H
#define HEADER_CURL_EASY_LOCK_H
```

[↑ Back to docs](easy_lock_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `Intel`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `i386`

```

/* if GCC on i386/x86_64 or if the built-in is present */
#if ( (defined(__GNUC__) && !defined(__clang__)) &&     \
```

[↑ Back to docs](easy_lock_h_docs.md)

### `ifdef`

```

#ifdef __MINGW32__
#ifndef SRWLOCK_INIT
```

[↑ Back to docs](easy_lock_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_EASY_LOCK_H
#define HEADER_CURL_EASY_LOCK_H
```

[↑ Back to docs](easy_lock_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](easy_lock_h_docs.md)

### `inline`

```

static inline void curl_simple_lock_lock(curl_simple_lock *lock)
{
```

[↑ Back to docs](easy_lock_h_docs.md)

### `its`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `lies`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `like`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `load`

```
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `lock`

```

#define curl_simple_lock SRWLOCK
#define CURL_SIMPLE_LOCK_INIT SRWLOCK_INIT
```

[↑ Back to docs](easy_lock_h_docs.md)

### `look`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)


## M

### `mandatory`

```
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
#ifdef HAVE_BUILTIN_IA32_PAUSE
```

[↑ Back to docs](easy_lock_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `memory`

```
  for(;;) {
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
      break;
```

[↑ Back to docs](easy_lock_h_docs.md)

### `memory_order_acquire`

```
  for(;;) {
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
      break;
```

[↑ Back to docs](easy_lock_h_docs.md)

### `memory_order_relaxed`

```
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `memory_order_release`

```
{
  atomic_store_explicit(lock, false, memory_order_release);
}
```

[↑ Back to docs](easy_lock_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)


## N

### `NULL`

```
#ifndef SRWLOCK_INIT
#define SRWLOCK_INIT NULL
#endif
```

[↑ Back to docs](easy_lock_h_docs.md)

### `not`

```
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
#ifdef HAVE_BUILTIN_IA32_PAUSE
```

[↑ Back to docs](easy_lock_h_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `override`

```
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */

```

[↑ Back to docs](easy_lock_h_docs.md)


## P

### `PTHREAD_MUTEX_INITIALIZER`

```
#define curl_simple_lock pthread_mutex_t
#define CURL_SIMPLE_LOCK_INIT PTHREAD_MUTEX_INITIALIZER
#define curl_simple_lock_lock(m) pthread_mutex_lock(m...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `present`

```

/* if GCC on i386/x86_64 or if the built-in is present */
#if ( (defined(__GNUC__) && !defined(__clang__)) &&     \
```

[↑ Back to docs](easy_lock_h_docs.md)

### `pthread`

```

#include <pthread.h>

```

[↑ Back to docs](easy_lock_h_docs.md)

### `pthread_mutex_lock`

```
#define CURL_SIMPLE_LOCK_INIT PTHREAD_MUTEX_INITIALIZER
#define curl_simple_lock_lock(m) pthread_mutex_lock(m)
#define curl_simple_lock_unlock(m) pthr...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `pthread_mutex_t`

```

#define curl_simple_lock pthread_mutex_t
#define CURL_SIMPLE_LOCK_INIT PTHREAD_MUTEX_INITIALIZER
```

[↑ Back to docs](easy_lock_h_docs.md)

### `pthread_mutex_unlock`

```
#define curl_simple_lock_lock(m) pthread_mutex_lock(m)
#define curl_simple_lock_unlock(m) pthread_mutex_unlock(m)

```

[↑ Back to docs](easy_lock_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)


## R

### `Reduce`

```
      break;
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
```

[↑ Back to docs](easy_lock_h_docs.md)

### `ReleaseSRWLockExclusive`

```
#define curl_simple_lock_lock(m) AcquireSRWLockExclusive(m)
#define curl_simple_lock_unlock(m) ReleaseSRWLockExclusive(m)

```

[↑ Back to docs](easy_lock_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `SRWLOCK`

```
#ifdef __MINGW32__
#ifndef SRWLOCK_INIT
#define SRWLOCK_INIT NULL
```

[↑ Back to docs](easy_lock_h_docs.md)

### `SRWLOCK_INIT`

```
#ifdef __MINGW32__
#ifndef SRWLOCK_INIT
#define SRWLOCK_INIT NULL
```

[↑ Back to docs](easy_lock_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `sched`

```
#if defined(HAVE_SCHED_YIELD)
#include <sched.h>
#endif
```

[↑ Back to docs](easy_lock_h_docs.md)

### `sched_yield`

```
#elif defined(HAVE_SCHED_YIELD)
      sched_yield();
#endif
```

[↑ Back to docs](easy_lock_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `static`

```

static inline void curl_simple_lock_lock(curl_simple_lock *lock)
{
```

[↑ Back to docs](easy_lock_h_docs.md)

### `stdatomic`

```
#elif defined(HAVE_ATOMIC) && defined(HAVE_STDATOMIC_H)
#include <stdatomic.h>
#if defined(HAVE_SCHED_YIELD)
```

[↑ Back to docs](easy_lock_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `thing`

```

/* a clang-thing */
#ifndef __has_builtin
```

[↑ Back to docs](easy_lock_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)

### `traffic`

```
      break;
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
```

[↑ Back to docs](easy_lock_h_docs.md)

### `tries`

```
#ifndef __INTEL_COMPILER
/* The Intel compiler tries to look like GCC *and* clang *and* lies in its
   __has_builtin() function, so override it. */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `true`

```
  for(;;) {
    if(!atomic_exchange_explicit(lock, true, memory_order_acquire))
      break;
```

[↑ Back to docs](easy_lock_h_docs.md)


## U

### `USE_THREADS_POSIX`

```

#elif defined(USE_THREADS_POSIX) && defined(HAVE_PTHREAD_H)

```

[↑ Back to docs](easy_lock_h_docs.md)

### `undef`

```

#undef  GLOBAL_INIT_IS_THREADSAFE

```

[↑ Back to docs](easy_lock_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](easy_lock_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)


## V

### `void`

```

static inline void curl_simple_lock_lock(curl_simple_lock *lock)
{
```

[↑ Back to docs](easy_lock_h_docs.md)

### `volatile`

```
#elif defined(__aarch64__)
      __asm__ volatile("yield" ::: "memory");
#elif defined(HAVE_SCHED_YIELD)
```

[↑ Back to docs](easy_lock_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_lock_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](easy_lock_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](easy_lock_h_docs.md)

### `while`

```
    /* Reduce cache coherency traffic */
    while(atomic_load_explicit(lock, memory_order_relaxed)) {
      /* Reduce load (not mandatory) */
```

[↑ Back to docs](easy_lock_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](easy_lock_h_docs.md)


## X

### `x86_64`

```

/* if GCC on i386/x86_64 or if the built-in is present */
#if ( (defined(__GNUC__) && !defined(__clang__)) &&     \
```

[↑ Back to docs](easy_lock_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](easy_lock_h_docs.md)

### `yield`

```
#elif defined(__aarch64__)
      __asm__ volatile("yield" ::: "memory");
#elif defined(HAVE_SCHED_YIELD)
```

[↑ Back to docs](easy_lock_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](easy_lock_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
