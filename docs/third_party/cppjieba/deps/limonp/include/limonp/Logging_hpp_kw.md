# Keywords Index: Logging.hpp

**Source:** `third_party/cppjieba/deps/limonp/include/limonp/Logging.hpp`
**Total Keywords:** 74

---


## A

### `abort`

```
    if (level_ == LL_FATAL) {
      abort();
    }
```

[↑ Back to docs](Logging_hpp_docs.md)

### `already`

```
#ifdef XLOG
#error "XLOG has been defined already"
#endif // XLOG
```

[↑ Back to docs](Logging_hpp_docs.md)

### `assert`

```
#include <iostream>
#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](Logging_hpp_docs.md)


## B

### `been`

```
#ifdef XLOG
#error "XLOG has been defined already"
#endif // XLOG
```

[↑ Back to docs](Logging_hpp_docs.md)

### `buf`

```
    
    char buf[32];
    
```

[↑ Back to docs](Logging_hpp_docs.md)


## C

### `cassert`

```
#include <iostream>
#include <cassert>
#include <cstdlib>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `cerr`

```
#endif
    std::cerr << stream_.str() << std::endl;
    if (level_ == LL_FATAL) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `char`

```

static const char * LOG_LEVEL_ARRAY[] = {"DEBUG","INFO","WARN","ERROR","FATAL"};
static const char * LOG_TIME_FORMAT = "%Y-%m-%d %H:%M:%S";
```

[↑ Back to docs](Logging_hpp_docs.md)

### `class`

```

class Logger {
 public:
```

[↑ Back to docs](Logging_hpp_docs.md)

### `const`

```

static const char * LOG_LEVEL_ARRAY[] = {"DEBUG","INFO","WARN","ERROR","FATAL"};
static const char * LOG_TIME_FORMAT = "%Y-%m-%d %H:%M:%S";
```

[↑ Back to docs](Logging_hpp_docs.md)

### `cstdlib`

```
#include <cassert>
#include <cstdlib>
#include <ctime>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `ctime`

```
#include <cstdlib>
#include <ctime>

```

[↑ Back to docs](Logging_hpp_docs.md)


## D

### `DEBUG`

```
enum {
  LL_DEBUG = 0, 
  LL_INFO = 1, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `define`

```
#ifndef LIMONP_LOGGING_HPP
#define LIMONP_LOGGING_HPP

```

[↑ Back to docs](Logging_hpp_docs.md)

### `defined`

```
#ifdef XLOG
#error "XLOG has been defined already"
#endif // XLOG
```

[↑ Back to docs](Logging_hpp_docs.md)


## E

### `ERROR`

```
  LL_WARNING = 2, 
  LL_ERROR = 3, 
  LL_FATAL = 4,
```

[↑ Back to docs](Logging_hpp_docs.md)

### `else`

```
    assert(e = 0);
    #else
    struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
```

[↑ Back to docs](Logging_hpp_docs.md)

### `endif`

```
#error "XLOG has been defined already"
#endif // XLOG
#ifdef XCHECK
```

[↑ Back to docs](Logging_hpp_docs.md)

### `endl`

```
#endif
    std::cerr << stream_.str() << std::endl;
    if (level_ == LL_FATAL) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `enum`

```

enum {
  LL_DEBUG = 0, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `errno_t`

```
    #if defined(_WIN32) || defined(_WIN64)
    errno_t e = localtime_s(&tmNow, &timeNow);
    assert(e = 0);
```

[↑ Back to docs](Logging_hpp_docs.md)

### `error`

```
#ifdef XLOG
#error "XLOG has been defined already"
#endif // XLOG
```

[↑ Back to docs](Logging_hpp_docs.md)

### `exp`

```
#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "] ...
```

[↑ Back to docs](Logging_hpp_docs.md)


## F

### `FATAL`

```
#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "] ...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `false`

```
#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "] ...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `filename`

```
 public:
  Logger(size_t level, const char* filename, int lineno)
   : level_(level) {
```

[↑ Back to docs](Logging_hpp_docs.md)


## H

### `has`

```
#ifdef XLOG
#error "XLOG has been defined already"
#endif // XLOG
```

[↑ Back to docs](Logging_hpp_docs.md)


## I

### `INFO`

```
  LL_DEBUG = 0, 
  LL_INFO = 1, 
  LL_WARNING = 2, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `ifdef`

```

#ifdef XLOG
#error "XLOG has been defined already"
```

[↑ Back to docs](Logging_hpp_docs.md)

### `ifndef`

```
#ifndef LIMONP_LOGGING_HPP
#define LIMONP_LOGGING_HPP
```

[↑ Back to docs](Logging_hpp_docs.md)

### `include`

```

#include <sstream>
#include <iostream>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `int`

```
 public:
  Logger(size_t level, const char* filename, int lineno)
   : level_(level) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `iostream`

```
#include <sstream>
#include <iostream>
#include <cassert>
```

[↑ Back to docs](Logging_hpp_docs.md)


## L

### `LIMONP_LOGGING_HPP`

```
#ifndef LIMONP_LOGGING_HPP
#define LIMONP_LOGGING_HPP
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_`

```

#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "]...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_DEBUG`

```
enum {
  LL_DEBUG = 0, 
  LL_INFO = 1, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_ERROR`

```
  LL_WARNING = 2, 
  LL_ERROR = 3, 
  LL_FATAL = 4,
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_FATAL`

```
  LL_ERROR = 3, 
  LL_FATAL = 4,
}; // enum
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_INFO`

```
  LL_DEBUG = 0, 
  LL_INFO = 1, 
  LL_WARNING = 2, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LL_WARNING`

```
  LL_INFO = 1, 
  LL_WARNING = 2, 
  LL_ERROR = 3, 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LOGGING_LEVEL`

```
   : level_(level) {
#ifdef LOGGING_LEVEL
     if (level_ < LOGGING_LEVEL) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LOG_LEVEL_ARRAY`

```

static const char * LOG_LEVEL_ARRAY[] = {"DEBUG","INFO","WARN","ERROR","FATAL"};
static const char * LOG_TIME_FORMAT = "%Y-%m-%d %H:%M:%S";
```

[↑ Back to docs](Logging_hpp_docs.md)

### `LOG_TIME_FORMAT`

```
static const char * LOG_LEVEL_ARRAY[] = {"DEBUG","INFO","WARN","ERROR","FATAL"};
static const char * LOG_TIME_FORMAT = "%Y-%m-%d %H:%M:%S";

```

[↑ Back to docs](Logging_hpp_docs.md)

### `Logger`

```

#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "]...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `level`

```

#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "]...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `level_`

```
  Logger(size_t level, const char* filename, int lineno)
   : level_(level) {
#ifdef LOGGING_LEVEL
```

[↑ Back to docs](Logging_hpp_docs.md)

### `limonp`

```

#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "]...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `lineno`

```
 public:
  Logger(size_t level, const char* filename, int lineno)
   : level_(level) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `localtime_r`

```
    #else
    struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
    assert(tm_tmp != nullptr);
```

[↑ Back to docs](Logging_hpp_docs.md)

### `localtime_s`

```
    #if defined(_WIN32) || defined(_WIN64)
    errno_t e = localtime_s(&tmNow, &timeNow);
    assert(e = 0);
```

[↑ Back to docs](Logging_hpp_docs.md)


## N

### `namespace`

```

namespace limonp {

```

[↑ Back to docs](Logging_hpp_docs.md)

### `nullptr`

```
    struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
    assert(tm_tmp != nullptr);
    #endif
```

[↑ Back to docs](Logging_hpp_docs.md)


## O

### `ostream`

```
#include <sstream>
#include <iostream>
#include <cassert>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `ostringstream`

```
 private:
  std::ostringstream stream_;
  size_t level_;
```

[↑ Back to docs](Logging_hpp_docs.md)


## P

### `private`

```

 private:
  std::ostringstream stream_;
```

[↑ Back to docs](Logging_hpp_docs.md)

### `public`

```
class Logger {
 public:
  Logger(size_t level, const char* filename, int lineno)
```

[↑ Back to docs](Logging_hpp_docs.md)


## R

### `return`

```
     if (level_ < LOGGING_LEVEL) {
       return;
     }
```

[↑ Back to docs](Logging_hpp_docs.md)


## S

### `Stream`

```

#define XLOG(level) limonp::Logger(limonp::LL_##level, __FILE__, __LINE__).Stream() 
#define XCHECK(exp) if(!(exp)) XLOG(FATAL) << "exp: ["#exp << "]...
```

[↑ Back to docs](Logging_hpp_docs.md)

### `size_t`

```
 public:
  Logger(size_t level, const char* filename, int lineno)
   : level_(level) {
```

[↑ Back to docs](Logging_hpp_docs.md)

### `sizeof`

```
#endif
    assert(level_ <= sizeof(LOG_LEVEL_ARRAY)/sizeof(*LOG_LEVEL_ARRAY));
    
```

[↑ Back to docs](Logging_hpp_docs.md)

### `sstream`

```

#include <sstream>
#include <iostream>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `static`

```

static const char * LOG_LEVEL_ARRAY[] = {"DEBUG","INFO","WARN","ERROR","FATAL"};
static const char * LOG_TIME_FORMAT = "%Y-%m-%d %H:%M:%S";
```

[↑ Back to docs](Logging_hpp_docs.md)

### `std`

```
#include <cassert>
#include <cstdlib>
#include <ctime>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `str`

```

#include <sstream>
#include <iostream>
```

[↑ Back to docs](Logging_hpp_docs.md)

### `stream_`

```

    stream_ << buf 
      << " " << filename 
```

[↑ Back to docs](Logging_hpp_docs.md)

### `strftime`

```

    strftime(buf, sizeof(buf), LOG_TIME_FORMAT, &tmNow);

```

[↑ Back to docs](Logging_hpp_docs.md)

### `struct`

```

    struct tm tmNow;

```

[↑ Back to docs](Logging_hpp_docs.md)


## T

### `time`

```
#include <cstdlib>
#include <ctime>

```

[↑ Back to docs](Logging_hpp_docs.md)

### `time_t`

```
    
    time_t timeNow;
    time(&timeNow);
```

[↑ Back to docs](Logging_hpp_docs.md)

### `tm`

```

    struct tm tmNow;

```

[↑ Back to docs](Logging_hpp_docs.md)

### `tm_tmp`

```
    #else
    struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
    assert(tm_tmp != nullptr);
```

[↑ Back to docs](Logging_hpp_docs.md)


## W

### `WARN`

```
  LL_INFO = 1, 
  LL_WARNING = 2, 
  LL_ERROR = 3, 
```

[↑ Back to docs](Logging_hpp_docs.md)


## X

### `XCHECK`

```
#endif // XLOG
#ifdef XCHECK
#error "XCHECK has been defined already"
```

[↑ Back to docs](Logging_hpp_docs.md)

### `XLOG`

```

#ifdef XLOG
#error "XLOG has been defined already"
```

[↑ Back to docs](Logging_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
