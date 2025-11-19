# Keywords Index: mutex.h

**Source:** `third_party/ijma/src/libmecab/mutex.h`
**Total Keywords:** 71

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)


## C

### `CRITICAL_SECTION`

```
#ifdef _USE_WINDOWS_MUTEX
  CRITICAL_SECTION mutex_;
#endif
```

[↑ Back to docs](mutex_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mutex_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `char`

```
 public:
  const char *what() { return what_.str(); }

```

[↑ Back to docs](mutex_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mutex_h_docs.md)

### `class`

```

class Mutex {
 private:
```

[↑ Back to docs](mutex_h_docs.md)

### `common`

```
#include <string>
#include "common.h"
#include "string_buffer.h"
```

[↑ Back to docs](mutex_h_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](mutex_h_docs.md)

### `const`

```
 public:
  const char *what() { return what_.str(); }

```

[↑ Back to docs](mutex_h_docs.md)


## D

### `DeleteCriticalSection`

```
    unlock();
    DeleteCriticalSection(&mutex_);
  }
```

[↑ Back to docs](mutex_h_docs.md)

### `define`

```
#ifndef MECAB_MUTEX_H
#define MECAB_MUTEX_H

```

[↑ Back to docs](mutex_h_docs.md)

### `defined`

```
#else
#if defined(_WIN32) && !defined(__CYGWIN__)
#ifdef HAVE_WINDOWS_H
```

[↑ Back to docs](mutex_h_docs.md)

### `does`

```
#else
  Mutex() { WHAT("this machine does not support mutex"); }
  virtual ~Mutex() {}
```

[↑ Back to docs](mutex_h_docs.md)


## E

### `EnterCriticalSection`

```
  }
  void lock()   { EnterCriticalSection(&mutex_); }
  void unlock() { LeaveCriticalSection(&mutex_); }
```

[↑ Back to docs](mutex_h_docs.md)

### `else`

```
#include <pthread.h>
#else
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mutex_h_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](mutex_h_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](mutex_h_docs.md)

### `HAVE_PTHREAD_H`

```
#ifndef MECAB_WITHOUT_MUTEX_LOCK
#ifdef HAVE_PTHREAD_H
#define _USE_PTHREAD_MUTEX
```

[↑ Back to docs](mutex_h_docs.md)

### `HAVE_WINDOWS_H`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#ifdef HAVE_WINDOWS_H
#include <windows.h>
```

[↑ Back to docs](mutex_h_docs.md)


## I

### `InitializeCriticalSection`

```
#ifdef _USE_WINDOWS_MUTEX
  Mutex()       { InitializeCriticalSection(&mutex_); }
  virtual ~Mutex() {
```

[↑ Back to docs](mutex_h_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](mutex_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
#define MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `include`

```

#include <string>
#include "common.h"
```

[↑ Back to docs](mutex_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mutex_h_docs.md)


## L

### `LeaveCriticalSection`

```
  void lock()   { EnterCriticalSection(&mutex_); }
  void unlock() { LeaveCriticalSection(&mutex_); }
#else
```

[↑ Back to docs](mutex_h_docs.md)

### `lock`

```
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
  void lock()   { pthread_mutex_lock(&mutex_); }
  void unlock() { pthread_mutex_unlock(&mutex...
```

[↑ Back to docs](mutex_h_docs.md)


## M

### `MECAB_MUTEX_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
#define MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `MECAB_WITHOUT_MUTEX_LOCK`

```

#ifndef MECAB_WITHOUT_MUTEX_LOCK
#ifdef HAVE_PTHREAD_H
```

[↑ Back to docs](mutex_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `Mutex`

```

class Mutex {
 private:
```

[↑ Back to docs](mutex_h_docs.md)

### `machine`

```
#else
  Mutex() { WHAT("this machine does not support mutex"); }
  virtual ~Mutex() {}
```

[↑ Back to docs](mutex_h_docs.md)

### `mutex`

```
//
//  $Id: mutex.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mutex_h_docs.md)

### `mutex_`

```
#ifdef _USE_PTHREAD_MUTEX
  pthread_mutex_t mutex_;
#else
```

[↑ Back to docs](mutex_h_docs.md)


## N

### `NULL`

```
#ifdef _USE_PTHREAD_MUTEX
  Mutex()       { pthread_mutex_init(&mutex_, NULL); }
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
```

[↑ Back to docs](mutex_h_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](mutex_h_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mutex_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `private`

```
class Mutex {
 private:
#ifdef _USE_PTHREAD_MUTEX
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread`

```
#define _USE_PTHREAD_MUTEX
#include <pthread.h>
#else
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread_mutex_destroy`

```
  Mutex()       { pthread_mutex_init(&mutex_, NULL); }
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
  void lock()   { pthread_mutex_lock(&m...
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread_mutex_init`

```
#ifdef _USE_PTHREAD_MUTEX
  Mutex()       { pthread_mutex_init(&mutex_, NULL); }
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread_mutex_lock`

```
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
  void lock()   { pthread_mutex_lock(&mutex_); }
  void unlock() { pthread_mutex_unlock(&mutex...
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread_mutex_t`

```
#ifdef _USE_PTHREAD_MUTEX
  pthread_mutex_t mutex_;
#else
```

[↑ Back to docs](mutex_h_docs.md)

### `pthread_mutex_unlock`

```
  void lock()   { pthread_mutex_lock(&mutex_); }
  void unlock() { pthread_mutex_unlock(&mutex_); }
#else
```

[↑ Back to docs](mutex_h_docs.md)

### `public`

```

 public:
  const char *what() { return what_.str(); }
```

[↑ Back to docs](mutex_h_docs.md)


## R

### `return`

```
 public:
  const char *what() { return what_.str(); }

```

[↑ Back to docs](mutex_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)

### `str`

```

#include <string>
#include "common.h"
```

[↑ Back to docs](mutex_h_docs.md)

### `string`

```

#include <string>
#include "common.h"
```

[↑ Back to docs](mutex_h_docs.md)

### `string_buffer`

```
#include "common.h"
#include "string_buffer.h"

```

[↑ Back to docs](mutex_h_docs.md)

### `support`

```
#else
  Mutex() { WHAT("this machine does not support mutex"); }
  virtual ~Mutex() {}
```

[↑ Back to docs](mutex_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mutex_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MUTEX_H
```

[↑ Back to docs](mutex_h_docs.md)

### `taku`

```
//
//  $Id: mutex.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mutex_h_docs.md)

### `this`

```
#else
  Mutex() { WHAT("this machine does not support mutex"); }
  virtual ~Mutex() {}
```

[↑ Back to docs](mutex_h_docs.md)


## U

### `unlock`

```
  void lock()   { pthread_mutex_lock(&mutex_); }
  void unlock() { pthread_mutex_unlock(&mutex_); }
#else
```

[↑ Back to docs](mutex_h_docs.md)


## V

### `virtual`

```
  Mutex()       { pthread_mutex_init(&mutex_, NULL); }
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
  void lock()   { pthread_mutex_lock(&m...
```

[↑ Back to docs](mutex_h_docs.md)

### `void`

```
  virtual ~Mutex() {  pthread_mutex_destroy(&mutex_); }
  void lock()   { pthread_mutex_lock(&mutex_); }
  void unlock() { pthread_mutex_unlock(&mutex...
```

[↑ Back to docs](mutex_h_docs.md)


## W

### `WHAT`

```
#else
  Mutex() { WHAT("this machine does not support mutex"); }
  virtual ~Mutex() {}
```

[↑ Back to docs](mutex_h_docs.md)

### `what`

```
#endif
  whatlog what_;

```

[↑ Back to docs](mutex_h_docs.md)

### `what_`

```
#endif
  whatlog what_;

```

[↑ Back to docs](mutex_h_docs.md)

### `whatlog`

```
#endif
  whatlog what_;

```

[↑ Back to docs](mutex_h_docs.md)

### `windows`

```
#ifdef HAVE_WINDOWS_H
#include <windows.h>
#endif
```

[↑ Back to docs](mutex_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mutex_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
