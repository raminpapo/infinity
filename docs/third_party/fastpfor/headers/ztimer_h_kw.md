# Keywords Index: ztimer.h

**Source:** `third_party/fastpfor/headers/ztimer.h`
**Total Keywords:** 126

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `about`

```
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/fe...
```

[↑ Back to docs](ztimer_h_docs.md)

### `adapted`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `and`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `author`

```
/**
 *  author: Preston Bannister
 */
```

[↑ Back to docs](ztimer_h_docs.md)


## B

### `Bannister`

```
/**
 *  author: Preston Bannister
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `been`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `between`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)

### `bool`

```
  static time_point now() {
    static bool isInited = false;
    static LARGE_INTEGER frequency = {{0, 0}};
```

[↑ Back to docs](ztimer_h_docs.md)

### `bug`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)


## C

### `CPU`

```

class CPUTimer {
public:
```

[↑ Back to docs](ztimer_h_docs.md)

### `CPUTimer`

```

class CPUTimer {
public:
```

[↑ Back to docs](ztimer_h_docs.md)

### `chrono`

```
struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
```

[↑ Back to docs](ztimer_h_docs.md)

### `class`

```
 */
class WallClockTimer {
public:
```

[↑ Back to docs](ztimer_h_docs.md)

### `clock`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `clock_t`

```
public:
  // clock_t t1, t2;
  struct rusage t1, t2;
```

[↑ Back to docs](ztimer_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](ztimer_h_docs.md)

### `com`

```

#include "common.h"

```

[↑ Back to docs](ztimer_h_docs.md)

### `common`

```

#include "common.h"

```

[↑ Back to docs](ztimer_h_docs.md)

### `connect`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `count`

```
    }
    LARGE_INTEGER counter;
    QueryPerformanceCounter(&counter);
```

[↑ Back to docs](ztimer_h_docs.md)

### `counter`

```
    }
    LARGE_INTEGER counter;
    QueryPerformanceCounter(&counter);
```

[↑ Back to docs](ztimer_h_docs.md)


## D

### `define`

```
#ifndef ZTIMER_H_
#define ZTIMER_H_

```

[↑ Back to docs](ztimer_h_docs.md)

### `defined`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `delta`

```
  uint64_t elapsed() {
    std::chrono::microseconds delta =
        std::chrono::duration_cast<std::chrono::microseconds>(t2 - t1);
```

[↑ Back to docs](ztimer_h_docs.md)

### `den`

```
                                                frequency.QuadPart *
                                                period::den / period::num)));
  }
```

[↑ Back to docs](ztimer_h_docs.md)

### `details`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `difference`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)

### `double`

```
    QueryPerformanceCounter(&counter);
    return time_point(duration(static_cast<rep>((double)counter.QuadPart /
                                    ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `duration`

```
struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
```

[↑ Back to docs](ztimer_h_docs.md)

### `duration_cast`

```
    std::chrono::microseconds delta =
        std::chrono::duration_cast<std::chrono::microseconds>(t2 - t1);
    return delta.count();
```

[↑ Back to docs](ztimer_h_docs.md)


## E

### `elapsed`

```
  }
  uint64_t elapsed() {
    std::chrono::microseconds delta =
```

[↑ Back to docs](ztimer_h_docs.md)

### `else`

```
  typedef qpc_clock clock;
#else
  typedef std::chrono::high_resolution_clock clock;
```

[↑ Back to docs](ztimer_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](ztimer_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](ztimer_h_docs.md)

### `false`

```
  static time_point now() {
    static bool isInited = false;
    static LARGE_INTEGER frequency = {{0, 0}};
```

[↑ Back to docs](ztimer_h_docs.md)

### `feedback`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `for`

```
    if (!isInited) {
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `frequency`

```
    static bool isInited = false;
    static LARGE_INTEGER frequency = {{0, 0}};
    if (!isInited) {
```

[↑ Back to docs](ztimer_h_docs.md)

### `from`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)


## G

### `GetLastError`

```
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                               std::to_string(GetLastError()));
      }
```

[↑ Back to docs](ztimer_h_docs.md)

### `getrusage`

```
  CPUTimer() : t1(), t2() {
    getrusage(RUSAGE_SELF, &t1);
    // t1 = clock();
```

[↑ Back to docs](ztimer_h_docs.md)


## H

### `has`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `here`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `high_precision_clock`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `high_resolution_clock`

```
#else
  typedef std::chrono::high_resolution_clock clock;
#endif
```

[↑ Back to docs](ztimer_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `https`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)


## I

### `Implementation`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `ifdef`

```
//
#ifdef _WIN32
#define NOMINMAX
```

[↑ Back to docs](ztimer_h_docs.md)

### `ifndef`

```

#ifndef ZTIMER_H_
#define ZTIMER_H_
```

[↑ Back to docs](ztimer_h_docs.md)

### `include`

```

#include "common.h"

```

[↑ Back to docs](ztimer_h_docs.md)


## L

### `LARGE_INTEGER`

```
    static bool isInited = false;
    static LARGE_INTEGER frequency = {{0, 0}};
    if (!isInited) {
```

[↑ Back to docs](ztimer_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `logic_error`

```
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                   ...
```

[↑ Back to docs](ztimer_h_docs.md)


## M

### `micro`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `microseconds`

```
  uint64_t elapsed() {
    std::chrono::microseconds delta =
        std::chrono::duration_cast<std::chrono::microseconds>(t2 - t1);
```

[↑ Back to docs](ztimer_h_docs.md)

### `microsoft`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)


## N

### `NOMINMAX`

```
#ifdef _WIN32
#define NOMINMAX
#define WINDOWS_LEAN_AND_MEAN
```

[↑ Back to docs](ztimer_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](ztimer_h_docs.md)

### `nanoseconds`

```
struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
```

[↑ Back to docs](ztimer_h_docs.md)

### `not`

```
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                   ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `now`

```
  typedef std::chrono::time_point<qpc_clock, duration> time_point;
  static time_point now() {
    static bool isInited = false;
```

[↑ Back to docs](ztimer_h_docs.md)

### `num`

```
                                                frequency.QuadPart *
                                                period::den / period::num)));
  }
```

[↑ Back to docs](ztimer_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)


## P

### `Preston`

```
/**
 *  author: Preston Bannister
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `period`

```
  typedef duration::rep rep;
  typedef duration::period period;
  typedef std::chrono::time_point<qpc_clock, duration> time_point;
```

[↑ Back to docs](ztimer_h_docs.md)

### `post`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `precision`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `proxy`

```
  }
  // proxy for userelapsed
  uint64_t elapsed() { return totalelapsed(); }
```

[↑ Back to docs](ztimer_h_docs.md)

### `public`

```
class WallClockTimer {
public:
#ifdef _WIN32
```

[↑ Back to docs](ztimer_h_docs.md)


## Q

### `QuadPart`

```
    QueryPerformanceCounter(&counter);
    return time_point(duration(static_cast<rep>((double)counter.QuadPart /
                                    ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `QueryPerformanceCounter`

```
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                   ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `QueryPerformanceFrequency`

```
    if (!isInited) {
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `qpc_clock`

```

struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
```

[↑ Back to docs](ztimer_h_docs.md)

### `questions`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)


## R

### `RUSAGE_SELF`

```
  CPUTimer() : t1(), t2() {
    getrusage(RUSAGE_SELF, &t1);
    // t1 = clock();
```

[↑ Back to docs](ztimer_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](ztimer_h_docs.md)

### `rep`

```
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
  typedef duration::period period;
```

[↑ Back to docs](ztimer_h_docs.md)

### `reset`

```
  }
  void reset() {
    t1 = clock::now();
```

[↑ Back to docs](ztimer_h_docs.md)

### `return`

```
    QueryPerformanceCounter(&counter);
    return time_point(duration(static_cast<rep>((double)counter.QuadPart /
                                    ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `returns`

```
  uint64_t totalelapsed() { return userelapsed() + systemelapsed(); }
  // returns the *user* CPU time in micro seconds (mu s)
  uint64_t userelapsed(...
```

[↑ Back to docs](ztimer_h_docs.md)

### `ru_stime`

```
  uint64_t systemelapsed() {
    return ((t2.ru_stime.tv_sec - t1.ru_stime.tv_sec) * 1000ULL * 1000ULL) +
           ((t2.ru_stime.tv_usec - t1.ru_sti...
```

[↑ Back to docs](ztimer_h_docs.md)

### `ru_utime`

```
  uint64_t userelapsed() {
    return ((t2.ru_utime.tv_sec - t1.ru_utime.tv_sec) * 1000ULL * 1000ULL) +
           ((t2.ru_utime.tv_usec - t1.ru_utime...
```

[↑ Back to docs](ztimer_h_docs.md)

### `rusage`

```
  // clock_t t1, t2;
  struct rusage t1, t2;

```

[↑ Back to docs](ztimer_h_docs.md)


## S

### `See`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `seconds`

```
struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
```

[↑ Back to docs](ztimer_h_docs.md)

### `split`

```
  }
  uint64_t split() {
    t2 = clock::now();
```

[↑ Back to docs](ztimer_h_docs.md)

### `stackoverflow`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `static`

```
  typedef std::chrono::time_point<qpc_clock, duration> time_point;
  static time_point now() {
    static bool isInited = false;
```

[↑ Back to docs](ztimer_h_docs.md)

### `static_cast`

```
    QueryPerformanceCounter(&counter);
    return time_point(duration(static_cast<rep>((double)counter.QuadPart /
                                    ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `std`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)

### `stdsteady`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)

### `stdsystem`

```
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-stdsy...
```

[↑ Back to docs](ztimer_h_docs.md)

### `struct`

```

struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
```

[↑ Back to docs](ztimer_h_docs.md)

### `supported`

```
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                   ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `system`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `system_clock`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `systemelapsed`

```

  uint64_t totalelapsed() { return userelapsed() + systemelapsed(); }
  // returns the *user* CPU time in micro seconds (mu s)
```

[↑ Back to docs](ztimer_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](ztimer_h_docs.md)

### `taken`

```
//
// Implementation has been taken from a post on stackoverflow and adapted here
// http://stackoverflow.com/questions/13263277/difference-between-st...
```

[↑ Back to docs](ztimer_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](ztimer_h_docs.md)

### `throw`

```
      if (QueryPerformanceFrequency(&frequency) == 0) {
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                   ...
```

[↑ Back to docs](ztimer_h_docs.md)

### `time`

```
  typedef duration::period period;
  typedef std::chrono::time_point<qpc_clock, duration> time_point;
  static time_point now() {
```

[↑ Back to docs](ztimer_h_docs.md)

### `time_point`

```
  typedef duration::period period;
  typedef std::chrono::time_point<qpc_clock, duration> time_point;
  static time_point now() {
```

[↑ Back to docs](ztimer_h_docs.md)

### `to_string`

```
        throw std::logic_error("QueryPerformanceCounter not supported: " +
                               std::to_string(GetLastError()));
      }
```

[↑ Back to docs](ztimer_h_docs.md)

### `totalelapsed`

```
  // proxy for userelapsed
  uint64_t elapsed() { return totalelapsed(); }

```

[↑ Back to docs](ztimer_h_docs.md)

### `true`

```
      }
      isInited = true;
    }
```

[↑ Back to docs](ztimer_h_docs.md)

### `tv_sec`

```
  uint64_t userelapsed() {
    return ((t2.ru_utime.tv_sec - t1.ru_utime.tv_sec) * 1000ULL * 1000ULL) +
           ((t2.ru_utime.tv_usec - t1.ru_utime...
```

[↑ Back to docs](ztimer_h_docs.md)

### `tv_usec`

```
    return ((t2.ru_utime.tv_sec - t1.ru_utime.tv_sec) * 1000ULL * 1000ULL) +
           ((t2.ru_utime.tv_usec - t1.ru_utime.tv_usec));
  }
```

[↑ Back to docs](ztimer_h_docs.md)

### `typedef`

```
struct qpc_clock {
  typedef std::chrono::nanoseconds duration;
  typedef duration::rep rep;
```

[↑ Back to docs](ztimer_h_docs.md)


## U

### `uint64_t`

```
  }
  uint64_t elapsed() {
    std::chrono::microseconds delta =
```

[↑ Back to docs](ztimer_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](ztimer_h_docs.md)

### `user`

```
  }
  // proxy for userelapsed
  uint64_t elapsed() { return totalelapsed(); }
```

[↑ Back to docs](ztimer_h_docs.md)

### `userelapsed`

```
  }
  // proxy for userelapsed
  uint64_t elapsed() { return totalelapsed(); }
```

[↑ Back to docs](ztimer_h_docs.md)


## V

### `VS2012`

```
//
// VS2012 bug: high_precision_clock is defined as system_clock and precision is
// about 15 MS!!
```

[↑ Back to docs](ztimer_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)

### `VisualStudio`

```
// about 15 MS!!
// See: https://connect.microsoft.com/VisualStudio/feedback/details/719443
//
```

[↑ Back to docs](ztimer_h_docs.md)

### `void`

```
  }
  void reset() {
    t1 = clock::now();
```

[↑ Back to docs](ztimer_h_docs.md)


## W

### `WINDOWS_LEAN_AND_MEAN`

```
#define NOMINMAX
#define WINDOWS_LEAN_AND_MEAN
#include <windows.h>
```

[↑ Back to docs](ztimer_h_docs.md)

### `WallClockTimer`

```
 */
class WallClockTimer {
public:
```

[↑ Back to docs](ztimer_h_docs.md)

### `windows`

```
#define WINDOWS_LEAN_AND_MEAN
#include <windows.h>

```

[↑ Back to docs](ztimer_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](ztimer_h_docs.md)


## Z

### `ZTIMER_H_`

```

#ifndef ZTIMER_H_
#define ZTIMER_H_
```

[↑ Back to docs](ztimer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
