# Keywords Index: thread.h

**Source:** `third_party/ijma/src/libmecab/thread.h`
**Total Keywords:** 72

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `arg`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)


## B

### `BEGINTHREAD`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)


## C

### `CHECK_DIE`

```
                   static_cast<void *>(this));
    CHECK_DIE(res == 0) << "pthread_create failed: " << res;
#else
```

[↑ Back to docs](thread_h_docs.md)

### `CloseHandle`

```
    WaitForSingleObject(hnd, INFINITE);
    CloseHandle(hnd);
#endif
```

[↑ Back to docs](thread_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](thread_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](thread_h_docs.md)

### `class`

```

class thread {
 private:
```

[↑ Back to docs](thread_h_docs.md)

### `common`

```

#include "common.h"

```

[↑ Back to docs](thread_h_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](thread_h_docs.md)


## D

### `DWORD`

```
#ifdef _WIN32
    DWORD id;
    hnd = BEGINTHREAD(0, 0, &thread::wrapper, this, 0, &id);
```

[↑ Back to docs](thread_h_docs.md)

### `define`

```
#ifndef MECAB_THREAD_H
#define MECAB_THREAD_H

```

[↑ Back to docs](thread_h_docs.md)

### `defined`

```

#if defined HAVE_PTHREAD_H
#define MECAB_USE_THREAD 1
```

[↑ Back to docs](thread_h_docs.md)


## E

### `else`

```
#include <pthread.h>
#else
#ifdef _WIN32
```

[↑ Back to docs](thread_h_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](thread_h_docs.md)


## F

### `failed`

```
                   static_cast<void *>(this));
    CHECK_DIE(res == 0) << "pthread_create failed: " << res;
#else
```

[↑ Back to docs](thread_h_docs.md)

### `flag`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)

### `func`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)


## H

### `HANDLE`

```
#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
  ...
```

[↑ Back to docs](thread_h_docs.md)

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](thread_h_docs.md)

### `HAVE_PTHREAD_H`

```

#ifdef HAVE_PTHREAD_H
#include <pthread.h>
```

[↑ Back to docs](thread_h_docs.md)

### `hnd`

```
#ifdef HAVE_PTHREAD_H
  pthread_t hnd;
#else
```

[↑ Back to docs](thread_h_docs.md)


## I

### `INFINITE`

```
#ifdef _WIN32
    WaitForSingleObject(hnd, INFINITE);
    CloseHandle(hnd);
```

[↑ Back to docs](thread_h_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](thread_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
#define MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `include`

```

#include "common.h"

```

[↑ Back to docs](thread_h_docs.md)

### `int`

```
#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
  ...
```

[↑ Back to docs](thread_h_docs.md)


## J

### `join`

```

  void join() {
#ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](thread_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](thread_h_docs.md)


## M

### `MECAB_THREAD_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
#define MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `MECAB_USE_THREAD`

```
#if defined HAVE_PTHREAD_H
#define MECAB_USE_THREAD 1
#endif
```

[↑ Back to docs](thread_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](thread_h_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](thread_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `private`

```
class thread {
 private:
#ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `process`

```
#include <windows.h>
#include <process.h>
#endif
```

[↑ Back to docs](thread_h_docs.md)

### `pthread`

```
#ifdef HAVE_PTHREAD_H
#include <pthread.h>
#else
```

[↑ Back to docs](thread_h_docs.md)

### `pthread_create`

```
#ifdef HAVE_PTHREAD_H
    int res = pthread_create(&hnd, 0, &thread::wrapper,
                   static_cast<void *>(this));
```

[↑ Back to docs](thread_h_docs.md)

### `pthread_join`

```
#ifdef HAVE_PTHREAD_H
    pthread_join(hnd, 0);
#else
```

[↑ Back to docs](thread_h_docs.md)

### `pthread_t`

```
#ifdef HAVE_PTHREAD_H
  pthread_t hnd;
#else
```

[↑ Back to docs](thread_h_docs.md)

### `ptr`

```
 public:
  static void* wrapper(void *ptr) {
    thread *p = static_cast<thread *>(ptr);
```

[↑ Back to docs](thread_h_docs.md)

### `public`

```

 public:
  static void* wrapper(void *ptr) {
```

[↑ Back to docs](thread_h_docs.md)


## R

### `res`

```
#ifdef HAVE_PTHREAD_H
    int res = pthread_create(&hnd, 0, &thread::wrapper,
                   static_cast<void *>(this));
```

[↑ Back to docs](thread_h_docs.md)

### `return`

```
    p->run();
    return 0;
  }
```

[↑ Back to docs](thread_h_docs.md)

### `run`

```
    thread *p = static_cast<thread *>(ptr);
    p->run();
    return 0;
```

[↑ Back to docs](thread_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)

### `src`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)

### `stack`

```

#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
```

[↑ Back to docs](thread_h_docs.md)

### `start`

```

  void start() {
#ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `static`

```
 public:
  static void* wrapper(void *ptr) {
    thread *p = static_cast<thread *>(ptr);
```

[↑ Back to docs](thread_h_docs.md)

### `static_cast`

```
  static void* wrapper(void *ptr) {
    thread *p = static_cast<thread *>(ptr);
    p->run();
```

[↑ Back to docs](thread_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](thread_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_THREAD_H
```

[↑ Back to docs](thread_h_docs.md)

### `taku`

```
//
//  $Id: thread.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](thread_h_docs.md)

### `this`

```
    int res = pthread_create(&hnd, 0, &thread::wrapper,
                   static_cast<void *>(this));
    CHECK_DIE(res == 0) << "pthread_create fail...
```

[↑ Back to docs](thread_h_docs.md)

### `thread`

```
//
//  $Id: thread.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](thread_h_docs.md)


## U

### `unsigned`

```
#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
  ...
```

[↑ Back to docs](thread_h_docs.md)


## V

### `virtual`

```

  virtual void run() {}

```

[↑ Back to docs](thread_h_docs.md)

### `void`

```
#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
  ...
```

[↑ Back to docs](thread_h_docs.md)


## W

### `WaitForSingleObject`

```
#ifdef _WIN32
    WaitForSingleObject(hnd, INFINITE);
    CloseHandle(hnd);
```

[↑ Back to docs](thread_h_docs.md)

### `windows`

```
#ifdef _WIN32
#include <windows.h>
#include <process.h>
```

[↑ Back to docs](thread_h_docs.md)

### `wrapper`

```
 public:
  static void* wrapper(void *ptr) {
    thread *p = static_cast<thread *>(ptr);
```

[↑ Back to docs](thread_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](thread_h_docs.md)


## _

### `_beginthreadex`

```
#define BEGINTHREAD(src, stack, func, arg, flag, id)                    \
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
  ...
```

[↑ Back to docs](thread_h_docs.md)

### `_stdcall`

```
  (HANDLE)_beginthreadex((void *)(src), (unsigned)(stack),              \
                         (unsigned(_stdcall *)(void *))(func), (void *)(arg)...
```

[↑ Back to docs](thread_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
