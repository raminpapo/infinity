# Keywords Index: iconv_utils.cpp

**Source:** `third_party/ijma/src/libmecab/iconv_utils.cpp`
**Total Keywords:** 128

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `assign`

```
  }
  str->assign(obuf_org, olen_org - olen);
#else
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## B

### `bool`

```
namespace MeCab {
bool Iconv::open(const char* from, const char* to) {
  ic_ = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `buf`

```
  tmp.reserve(olen);
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## C

### `CP932`

```
      return "EUC-JP";
    case  MeCab::CP932:
      return "SHIFT-JIS";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `CP_THREAD_ACP`

```
      std::cerr << "charset " << str
                << " is not defined, use 'CP_THREAD_ACP'";
      return CP_THREAD_ACP;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `CP_UTF8`

```
    case MeCab::UTF8:
      return CP_UTF8;
    case MeCab::UTF16:
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `c_str`

```
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
                                                str->c_str(),
                           ...
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `case`

```
  switch (charset) {
    case MeCab::UTF8:
      return "UTF-8";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `cerr`

```
    default:
      std::cerr << "charset " << str
                << " is not defined, use " MECAB_DEFAULT_CHARSET;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `char`

```
#include "iconv_utils.h"
#include "char_property.h"

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `char_property`

```
#include "iconv_utils.h"
#include "char_property.h"

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `character`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `charset`

```
#ifdef HAVE_ICONV
const char * decode_charset_iconv(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `common`

```
#include <string>
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `const`

```
#ifdef HAVE_ICONV
const char * decode_charset_iconv(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `const_cast`

```
  tmp.reserve(olen);
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `convert`

```

bool Iconv::convert(std::string *str) {
  if (str->empty()) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `covert`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `cpp`

```
//
//  $Id: iconv_utils.cpp 175 2009-05-31 02:34:37Z taku-ku $;
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `cstring`

```
#include <fstream>
#include <cstring>
#include <string>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## D

### `DWORD`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
DWORD decode_charset_win32(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `data`

```
  tmp.reserve(olen);
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `decode_charset`

```
#ifdef HAVE_ICONV
const char * decode_charset_iconv(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `decode_charset_iconv`

```
#ifdef HAVE_ICONV
const char * decode_charset_iconv(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `decode_charset_win32`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
DWORD decode_charset_win32(const char *str) {
  const int charset = MeCab::decode_charset(str);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `default`

```
      return "UTF-16BE";
    default:
      std::cerr << "charset " << str
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(__CYGWIN__)
#include "windows.h"
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## E

### `EUC`

```
      return "UTF-8";
    case MeCab::EUC_JP:
      return "EUC-JP";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `EUC_JP`

```
      return "UTF-8";
    case MeCab::EUC_JP:
      return "EUC-JP";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `else`

```
  }
#else
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `empty`

```
bool Iconv::convert(std::string *str) {
  if (str->empty()) {
    return true;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `encoded`

```

  scoped_array<char> encoded(new char[output_len + 1]);
  if (::WideCharToMultiByte(to_cp_, 0, wide_str.get(), wide_len,
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `endl`

```
#else
  std::cerr << "iconv_open is not supported" << std::endl;
#endif
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## F

### `false`

```
    ic_ = 0;
    return false;
  }
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `fill`

```
  char *obuf = obuf_org;
  std::fill(obuf, obuf + olen, 0);
  size_t olen_org = olen;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `first`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `for`

```
      char *buf = const_cast<char *>(str->data());
      for (size_t i = 0; i < 2 * wide_len; i += 2) {
        std::swap(buf[i], buf[i+1]);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `from`

```
namespace MeCab {
bool Iconv::open(const char* from, const char* to) {
  ic_ = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `from2`

```
#if defined HAVE_ICONV
  const char *from2 = decode_charset_iconv(from);
  const char *to2 = decode_charset_iconv(to);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `from_cp_`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  from_cp_ = decode_charset_win32(from);
  to_cp_ = decode_charset_win32(to);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `fstream`

```
#include <iostream>
#include <fstream>
#include <cstring>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## G

### `get`

```

  if (!wide_str.get()) {
    return false;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `HAVE_ICONV`

```

#ifdef HAVE_ICONV
const char * decode_charset_iconv(const char *str) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## I

### `ICONV_CONST`

```
  while (ilen != 0) {
    if (iconv(ic_, (ICONV_CONST char **)&ibuf, &ilen, &obuf, &olen)
        == (size_t) -1) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Iconv`

```
namespace MeCab {
bool Iconv::open(const char* from, const char* to) {
  ic_ = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `ibuf`

```
  tmp.reserve(olen);
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `ic_`

```
bool Iconv::open(const char* from, const char* to) {
  ic_ = 0;
#if defined HAVE_ICONV
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iconv`

```
//
//  $Id: iconv_utils.cpp 175 2009-05-31 02:34:37Z taku-ku $;
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iconv_close`

```
#if defined HAVE_ICONV
  if (ic_ != 0) iconv_close(ic_);
#endif
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iconv_open`

```
  ic_ = 0;
  ic_ = iconv_open(to2, from2);
  if (ic_ == (iconv_t)(-1)) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iconv_t`

```
  ic_ = iconv_open(to2, from2);
  if (ic_ == (iconv_t)(-1)) {
    ic_ = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iconv_utils`

```
//
//  $Id: iconv_utils.cpp 175 2009-05-31 02:34:37Z taku-ku $;
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `ilen`

```
#if defined HAVE_ICONV
  size_t ilen = 0;
  size_t olen = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <fstream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `int`

```
const char * decode_charset_iconv(const char *str) {
  const int charset = MeCab::decode_charset(str);
  switch (charset) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `iostream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <fstream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## J

### `JIS`

```
    case  MeCab::CP932:
      return "SHIFT-JIS";
    case  MeCab::UTF16:
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## M

### `MECAB_DEFAULT_CHARSET`

```
      std::cerr << "charset " << str
                << " is not defined, use " MECAB_DEFAULT_CHARSET;
      return MECAB_DEFAULT_CHARSET;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `MultiByteToWideChar`

```
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
                                                st...
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `memcpy`

```
    str->resize(2 * wide_len);
    memcpy(const_cast<char *>(str->data()),
           reinterpret_cast<char *>(wide_str.get()), wide_len * 2);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## N

### `NULL`

```
                                                str->c_str(),
                                                -1, NULL, 0);
  if (wide_len == 0) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `new`

```

  scoped_array<wchar_t> wide_str(new wchar_t[wide_len + 1]);

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `not`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## O

### `obuf`

```
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
  char *obuf = obuf_org;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `obuf_org`

```
  char *ibuf = const_cast<char *>(str->data());
  char *obuf_org = const_cast<char *>(tmp.data());
  char *obuf = obuf_org;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `olen`

```
  size_t ilen = 0;
  size_t olen = 0;
  ilen = str->size();
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `olen_org`

```
  std::fill(obuf, obuf + olen, 0);
  size_t olen_org = olen;
  iconv(ic_, 0, &ilen, 0, &olen);  // reset iconv state
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `open`

```
namespace MeCab {
bool Iconv::open(const char* from, const char* to) {
  ic_ = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `output_len`

```

  const size_t output_len = ::WideCharToMultiByte(to_cp_, 0,
                                                  wide_str.get(),
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## P

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## R

### `reinterpret_cast`

```
    memcpy(const_cast<char *>(str->data()),
           reinterpret_cast<char *>(wide_str.get()), wide_len * 2);
    if (to_cp_ == 1201) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `reserve`

```
  std::string tmp;
  tmp.reserve(olen);
  char *ibuf = const_cast<char *>(str->data());
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `reset`

```
  size_t olen_org = olen;
  iconv(ic_, 0, &ilen, 0, &olen);  // reset iconv state
  while (ilen != 0) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `resize`

```
  if (to_cp_ == 1200 || to_cp_ == 1201) {
    str->resize(2 * wide_len);
    memcpy(const_cast<char *>(str->data()),
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `return`

```
    case MeCab::UTF8:
      return "UTF-8";
    case MeCab::EUC_JP:
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## S

### `SHIFT`

```
    case  MeCab::CP932:
      return "SHIFT-JIS";
    case  MeCab::UTF16:
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `scoped_array`

```

  scoped_array<wchar_t> wide_str(new wchar_t[wide_len + 1]);

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `scoped_ptr`

```
#include "utils.h"
#include "scoped_ptr.h"

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `size`

```
#if defined HAVE_ICONV
  size_t ilen = 0;
  size_t olen = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `size_t`

```
#if defined HAVE_ICONV
  size_t ilen = 0;
  size_t olen = 0;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `state`

```
  size_t olen_org = olen;
  iconv(ic_, 0, &ilen, 0, &olen);  // reset iconv state
  while (ilen != 0) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `std`

```
    default:
      std::cerr << "charset " << str
                << " is not defined, use " MECAB_DEFAULT_CHARSET;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <fstream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `strcmp`

```
  const char *to2 = decode_charset_iconv(to);
  if (std::strcmp(from2, to2) == 0) {
    return true;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `string`

```
#include <fstream>
#include <cstring>
#include <string>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `supported`

```
#else
  std::cerr << "iconv_open is not supported" << std::endl;
#endif
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `swap`

```
      for (size_t i = 0; i < 2 * wide_len; i += 2) {
        std::swap(buf[i], buf[i+1]);
      }
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `switch`

```
  const int charset = MeCab::decode_charset(str);
  switch (charset) {
    case MeCab::UTF8:
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `taku`

```
//
//  $Id: iconv_utils.cpp 175 2009-05-31 02:34:37Z taku-ku $;
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `tmp`

```
  olen = ilen * 4;
  std::string tmp;
  tmp.reserve(olen);
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `to2`

```
  const char *from2 = decode_charset_iconv(from);
  const char *to2 = decode_charset_iconv(to);
  if (std::strcmp(from2, to2) == 0) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `to_cp_`

```
  from_cp_ = decode_charset_win32(from);
  to_cp_ = decode_charset_win32(to);
  if (from_cp_ == to_cp_) {
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `true`

```
  if (std::strcmp(from2, to2) == 0) {
    return true;
  }
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## U

### `UTF`

```
  switch (charset) {
    case MeCab::UTF8:
      return "UTF-8";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `UTF16`

```
      return "SHIFT-JIS";
    case  MeCab::UTF16:
      return "UTF-16";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `UTF16BE`

```
      return "UTF-16LE";
    case  MeCab::UTF16BE:
      return "UTF-16BE";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `UTF16LE`

```
      return "UTF-16";
    case  MeCab::UTF16LE:
      return "UTF-16LE";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `UTF8`

```
  switch (charset) {
    case MeCab::UTF8:
      return "UTF-8";
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `use`

```
      std::cerr << "charset " << str
                << " is not defined, use " MECAB_DEFAULT_CHARSET;
      return MECAB_DEFAULT_CHARSET;
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `utils`

```
//
//  $Id: iconv_utils.cpp 175 2009-05-31 02:34:37Z taku-ku $;
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## W

### `WideCharToMultiByte`

```

  const size_t output_len = ::WideCharToMultiByte(to_cp_, 0,
                                                  wide_str.get(),
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `wchar_t`

```

  scoped_array<wchar_t> wide_str(new wchar_t[wide_len + 1]);

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `while`

```
  iconv(ic_, 0, &ilen, 0, &olen);  // reset iconv state
  while (ilen != 0) {
    if (iconv(ic_, (ICONV_CONST char **)&ibuf, &ilen, &obuf, &olen)
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `wide`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `wide_len`

```
  // covert it to wide character first
  const size_t wide_len = ::MultiByteToWideChar(from_cp_, 0,
                                                st...
```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `wide_str`

```

  scoped_array<wchar_t> wide_str(new wchar_t[wide_len + 1]);

```

[↑ Back to docs](iconv_utils_cpp_docs.md)

### `windows`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include "windows.h"
#endif
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](iconv_utils_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
