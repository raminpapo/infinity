# Keywords Index: StringUtil.hpp

**Source:** `third_party/cppjieba/deps/limonp/include/limonp/StringUtil.hpp`
**Total Keywords:** 157

---


## A

### `algorithm`

```
#include <vector>
#include <algorithm>
#include <cctype>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `argument`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `ascii`

```
/************************************
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `assert`

```
#include <map>
#include <cassert>
#include <ctime>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `author`

```
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
 ************************************/
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## B

### `base`

```
inline std::string& RTrim(std::string &s) {
  s.erase(std::find_if(s.rbegin(), s.rend(), [](const char & c) { return !IsSpace(c); }).base(), s.end());...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `begin`

```
template<class T>
void Join(T begin, T end, string& res, const string& connector) {
  if(begin == end) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `bool`

```

inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## C

### `c_str`

```
    va_start(ap, fmt);
    int n = vsnprintf((char *)str.c_str(), size, fmt, ap);
    va_end(ap);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `cassert`

```
#include <map>
#include <cassert>
#include <ctime>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `cast`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `cctype`

```
#include <algorithm>
#include <cctype>
#include <map>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `ch1`

```
  }
  char ch1, ch2;
  uint16_t tmp;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `ch2`

```
  }
  char ch1, ch2;
  uint16_t tmp;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `char`

```
using namespace std;
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `class`

```

template<class T>
void Join(T begin, T end, string& res, const string& connector) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `clear`

```
inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
  size_t Start = 0;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `com`

```
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
 ************************************/
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `compare`

```
  }
  return 0 == str.compare(0, prefix.length(), prefix);
}
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `connector`

```
template<class T>
void Join(T begin, T end, string& res, const string& connector) {
  if(begin == end) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `const`

```
using namespace std;
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `core`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `ctime`

```
#include <cassert>
#include <ctime>
#include <stdint.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## D

### `define`

```
#ifndef LIMONP_STR_FUNCTS_H
#define LIMONP_STR_FUNCTS_H
#include <fstream>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `defined`

```

  #if defined(_WIN32) || defined(_WIN64)
  errno_t e = localtime_s(&tmNow, &timeNow);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `dump`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## E

### `EndsWith`

```

inline bool EndsWith(const string& str, const string& suffix) {
  if(suffix.length() > str.length()) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `else`

```
      size = n + 1;
    else
      size *= 2;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `enc`

```
/************************************
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `end`

```
    int n = vsnprintf((char *)str.c_str(), size, fmt, ap);
    va_end(ap);
    if (n > -1 && n < size) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `endif`

```
  assert(tm_tmp != nullptr);
  #endif

```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `erase`

```
inline std::string& LTrim(std::string &s) {
  s.erase(s.begin(), std::find_if(s.begin(), s.end(), [](const char & c) { return !IsSpace(c); }));
  retu...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `errno_t`

```
  #if defined(_WIN32) || defined(_WIN64)
  errno_t e = localtime_s(&tmNow, &timeNow);
  assert(e = 0);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `example`

```
/*
 * format example: "%Y-%m-%d %H:%M:%S"
 */
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## F

### `false`

```
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? false : std::isspace(c & 0xff) != ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `file`

```
/************************************
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `find`

```
inline std::string& LTrim(std::string &s) {
  s.erase(s.begin(), std::find_if(s.begin(), s.end(), [](const char & c) { return !IsSpace(c); }));
  retu...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `find_first_of`

```
  while(Start < src.size()) {
    end = src.find_first_of(pattern, Start);
    if(string::npos == end || res.size() >= maxsplit) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `find_if`

```
inline std::string& LTrim(std::string &s) {
  s.erase(s.begin(), std::find_if(s.begin(), s.end(), [](const char & c) { return !IsSpace(c); }));
  retu...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `first`

```
  while(Start < src.size()) {
    end = src.find_first_of(pattern, Start);
    if(string::npos == end || res.size() >= maxsplit) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `fmt`

```
using namespace std;
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `for`

```
inline string& Upper(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))toupper);
  return str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `format`

```
/*
 * format example: "%Y-%m-%d %H:%M:%S"
 */
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `fstream`

```
#define LIMONP_STR_FUNCTS_H
#include <fstream>
#include <iostream>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `functional`

```
#include <memory.h>
#include <functional>
#include <locale>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## G

### `GBKTrans`

```
template <class Uint16Container>
bool GBKTrans(const char* const str, size_t len, Uint16Container& vec) {
  vec.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `GetTime`

```
 */
inline void GetTime(const string& format, string&  timeStr) {
  time_t timeNow;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `gmail`

```
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
 ************************************/
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## H

### `here`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `high`

```

inline uint16_t TwocharToUint16(char high, char low) {
  return (((uint16_t(high) & 0x00ff ) << 8) | (uint16_t(low) & 0x00ff));
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `hpp`

```
#include <algorithm>
#include "StdExtension.hpp"

```

[↑ Back to docs](StringUtil_hpp_docs.md)


## I

### `IsInStr`

```

inline bool IsInStr(const string& str, char ch) {
  return str.find(ch) != string::npos;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `IsSpace`

```

inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `ifndef`

```
 ************************************/
#ifndef LIMONP_STR_FUNCTS_H
#define LIMONP_STR_FUNCTS_H
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `include`

```
#define LIMONP_STR_FUNCTS_H
#include <fstream>
#include <iostream>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `inline`

```
using namespace std;
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `int`

```
#include <ctime>
#include <stdint.h>
#include <stdio.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <string>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `isspace`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `iterator`

```
#include <sys/types.h>
#include <iterator>
#include <algorithm>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## J

### `Join`

```
template<class T>
void Join(T begin, T end, string& res, const string& connector) {
  if(begin == end) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## L

### `LIMONP_STR_FUNCTS_H`

```
 ************************************/
#ifndef LIMONP_STR_FUNCTS_H
#define LIMONP_STR_FUNCTS_H
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `LTrim`

```

inline std::string& LTrim(std::string &s) {
  s.erase(s.begin(), std::find_if(s.begin(), s.end(), [](const char & c) { return !IsSpace(c); }));
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Lower`

```

inline string& Lower(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))tolower);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `large`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `len`

```
inline bool StartsWith(const string& str, const string& prefix) {
  if(prefix.length() > str.length()) {
    return false;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `length`

```
inline bool StartsWith(const string& str, const string& prefix) {
  if(prefix.length() > str.length()) {
    return false;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `limonp`

```

namespace limonp {
using namespace std;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `locale`

```
#include <functional>
#include <locale>
#include <sstream>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `localtime_r`

```
  #else
  struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
  assert(tm_tmp != nullptr);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `localtime_s`

```
  #if defined(_WIN32) || defined(_WIN64)
  errno_t e = localtime_s(&tmNow, &timeNow);
  assert(e = 0);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `low`

```
inline string& Lower(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))tolower);
  return str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## M

### `map`

```
#include <cctype>
#include <map>
#include <cassert>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `maxsplit`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `memory`

```
#include <stdarg.h>
#include <memory.h>
#include <functional>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## N

### `namespace`

```

namespace limonp {
using namespace std;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `need`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `npos`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `nullptr`

```
  struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
  assert(tm_tmp != nullptr);
  #endif
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## P

### `PathJoin`

```

inline string PathJoin(const string& path1, const string& path2) {
  if(EndsWith(path1, "/")) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `pair`

```
  res.clear();
  //pair<char, char> pa;
  char first, second;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `passing`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `path1`

```

inline string PathJoin(const string& path1, const string& path2) {
  if(EndsWith(path1, "/")) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `path2`

```

inline string PathJoin(const string& path1, const string& path2) {
  if(EndsWith(path1, "/")) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `pattern`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `prefix`

```

inline bool StartsWith(const string& str, const string& prefix) {
  if(prefix.length() > str.length()) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `push_back`

```
      sub = src.substr(Start);
      res.push_back(sub);
      return;
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## R

### `RTrim`

```

inline std::string& RTrim(std::string &s) {
  s.erase(std::find_if(s.rbegin(), s.rend(), [](const char & c) { return !IsSpace(c); }).base(), s.end())...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `rbegin`

```
inline std::string& RTrim(std::string &s) {
  s.erase(std::find_if(s.rbegin(), s.rend(), [](const char & c) { return !IsSpace(c); }).base(), s.end());...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `rend`

```
inline std::string& RTrim(std::string &s) {
  s.erase(std::find_if(s.rbegin(), s.rend(), [](const char & c) { return !IsSpace(c); }).base(), s.end());...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `res`

```
  while (1) {
    str.resize(size);
    va_start(ap, fmt);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `resize`

```
  while (1) {
    str.resize(size);
    va_start(ap, fmt);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `return`

```
      str.resize(n);
      return str;
    }
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## S

### `Split`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Start`

```
  res.clear();
  size_t Start = 0;
  size_t end = 0;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `StartsWith`

```

inline bool StartsWith(const string& str, const string& prefix) {
  if(prefix.length() > str.length()) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `StdExtension`

```
#include <algorithm>
#include "StdExtension.hpp"

```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `StringFormat`

```
using namespace std;
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `second`

```
  //pair<char, char> pa;
  char first, second;
  while(begin != end) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `size`

```
inline string StringFormat(const char* fmt, ...) {
  int size = 256;
  std::string str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `size_t`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `src`

```

inline void Split(const string& src, vector<string>& res, const string& pattern, size_t maxsplit = string::npos) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `sstream`

```
#include <locale>
#include <sstream>
#include <sys/types.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `std`

```
#include <ctime>
#include <stdint.h>
#include <stdio.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `stdarg`

```
#include <stdio.h>
#include <stdarg.h>
#include <memory.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `stdint`

```
#include <ctime>
#include <stdint.h>
#include <stdio.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `stdio`

```
#include <stdint.h>
#include <stdio.h>
#include <stdarg.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `str`

```
#define LIMONP_STR_FUNCTS_H
#include <fstream>
#include <iostream>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `strftime`

```
  
  size_t len = strftime((char*)timeStr.c_str(), timeStr.size(), format.c_str(), &tmNow);
  
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `string`

```
#include <iostream>
#include <string>
#include <vector>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `stringstream`

```
  }
  stringstream ss;
  ss<<*begin;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `struct`

```

  struct tm tmNow;

```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `sub`

```
  size_t end = 0;
  string sub;
  while(Start < src.size()) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `substr`

```
    if(string::npos == end || res.size() >= maxsplit) {
      sub = src.substr(Start);
      res.push_back(sub);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `suffix`

```

inline bool EndsWith(const string& str, const string& suffix) {
  if(suffix.length() > str.length()) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `sys`

```
#include <sstream>
#include <sys/types.h>
#include <iterator>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## T

### `T`

```
 ************************************/
#ifndef LIMONP_STR_FUNCTS_H
#define LIMONP_STR_FUNCTS_H
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Trim`

```

inline std::string& LTrim(std::string &s) {
  s.erase(s.begin(), std::find_if(s.begin(), s.end(), [](const char & c) { return !IsSpace(c); }));
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `TwocharToUint16`

```

inline uint16_t TwocharToUint16(char high, char low) {
  return (((uint16_t(high) & 0x00ff ) << 8) | (uint16_t(low) & 0x00ff));
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `template`

```

template<class T>
void Join(T begin, T end, string& res, const string& connector) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `the`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `time`

```
#include <cassert>
#include <ctime>
#include <stdint.h>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `time_t`

```
inline void GetTime(const string& format, string&  timeStr) {
  time_t timeNow;
  time(&timeNow);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `tm`

```
  char ch1, ch2;
  uint16_t tmp;
  vec.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `tm_tmp`

```
  #else
  struct tm * tm_tmp = localtime_r(&timeNow, &tmNow);
  assert(tm_tmp != nullptr);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `tmp`

```
  char ch1, ch2;
  uint16_t tmp;
  vec.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `tolower`

```
inline string& Lower(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))tolower);
  return str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `total`

```
    if(!(str[i] & 0x80)) { // 0xxxxxxx
      // 7bit, total 7bit
      tmp = (uint8_t)(str[i]) & 0x7f;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `toupper`

```
inline string& Upper(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))toupper);
  return str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `transform`

```
inline string& Upper(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))toupper);
  return str;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `true`

```
  }
  return true;
}
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `type`

```
#include <algorithm>
#include <cctype>
#include <map>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `types`

```
#include <sstream>
#include <sys/types.h>
#include <iterator>
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## U

### `Uint16Container`

```

template <class Uint16Container>
bool Utf8ToUnicode(const char * const str, size_t len, Uint16Container& vec) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Uint16ContainerConIter`

```

template <class Uint16ContainerConIter>
void UnicodeToUtf8(Uint16ContainerConIter begin, Uint16ContainerConIter end, string& res) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Uint32Container`

```

template <class Uint32Container>
bool Utf8ToUnicode32(const string& str, Uint32Container& vec) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Uint32ContainerConIter`

```

template <class Uint32ContainerConIter>
void Unicode32ToUtf8(Uint32ContainerConIter begin, Uint32ContainerConIter end, string& res) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Unicode32ToUtf8`

```
template <class Uint32ContainerConIter>
void Unicode32ToUtf8(Uint32ContainerConIter begin, Uint32ContainerConIter end, string& res) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `UnicodeToUtf8`

```
template <class Uint16ContainerConIter>
void UnicodeToUtf8(Uint16ContainerConIter begin, Uint16ContainerConIter end, string& res) {
  res.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Upper`

```

inline string& Upper(string& str) {
  transform(str.begin(), str.end(), str.begin(), (int (*)(int))toupper);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Utf8ToUnicode`

```
template <class Uint16Container>
bool Utf8ToUnicode(const char * const str, size_t len, Uint16Container& vec) {
  if(!str) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `Utf8ToUnicode32`

```
template <class Uint32Container>
bool Utf8ToUnicode32(const string& str, Uint32Container& vec) {
  uint32_t tmp;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `uint16_t`

```

inline uint16_t TwocharToUint16(char high, char low) {
  return (((uint16_t(high) & 0x00ff ) << 8) | (uint16_t(low) & 0x00ff));
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `uint32_t`

```
bool Utf8ToUnicode32(const string& str, Uint32Container& vec) {
  uint32_t tmp;
  vec.clear();
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `uint8_t`

```
      i++;
    } else if ((uint8_t)str[i] <= 0xdf && i + 1 < len) { // 110xxxxxx
      ch1 = (str[i] >> 2) & 0x07;
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `unsigned`

```

inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `using`

```
namespace limonp {
using namespace std;
inline string StringFormat(const char* fmt, ...) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## V

### `va_end`

```
    int n = vsnprintf((char *)str.c_str(), size, fmt, ap);
    va_end(ap);
    if (n > -1 && n < size) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `va_list`

```
  std::string str;
  va_list ap;
  while (1) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `va_start`

```
    str.resize(size);
    va_start(ap, fmt);
    int n = vsnprintf((char *)str.c_str(), size, fmt, ap);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `vec`

```
#include <string>
#include <vector>
#include <algorithm>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `vector`

```
#include <string>
#include <vector>
#include <algorithm>
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `void`

```
template<class T>
void Join(T begin, T end, string& res, const string& connector) {
  if(begin == end) {
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `vsnprintf`

```
    va_start(ap, fmt);
    int n = vsnprintf((char *)str.c_str(), size, fmt, ap);
    va_end(ap);
```

[↑ Back to docs](StringUtil_hpp_docs.md)


## W

### `when`

```
inline bool IsSpace(unsigned c) {
  // when passing large int as the argument of isspace, it core dump, so here need a type cast.
  return c > 0xff ? ...
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `while`

```
  va_list ap;
  while (1) {
    str.resize(size);
```

[↑ Back to docs](StringUtil_hpp_docs.md)

### `wuyanyi09`

```
 * file enc : ascii
 * author   : wuyanyi09@gmail.com
 ************************************/
```

[↑ Back to docs](StringUtil_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
