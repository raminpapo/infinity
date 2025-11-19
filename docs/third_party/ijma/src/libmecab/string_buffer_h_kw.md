# Keywords Index: string_buffer.h

**Source:** `third_party/ijma/src/libmecab/string_buffer.h`
**Total Keywords:** 66

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `alloc_size_`

```
  size_t  size_;
  size_t  alloc_size_;
  char   *ptr_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)


## B

### `bool`

```
  char   *ptr_;
  bool    is_delete_;
  bool    error_;
```

[↑ Back to docs](string_buffer_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFE...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `c_str`

```
  StringBuffer& operator<< (const std::string& n) {
    return this->write(n.c_str());
  }
```

[↑ Back to docs](string_buffer_h_docs.md)

### `char`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_h_docs.md)

### `class`

```

class StringBuffer {
 private:
```

[↑ Back to docs](string_buffer_h_docs.md)

### `clear`

```

  void clear() { size_ = 0; }
  const char *str() const {
```

[↑ Back to docs](string_buffer_h_docs.md)

### `common`

```
#include <string>
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](string_buffer_h_docs.md)

### `const`

```
  StringBuffer& write(char);
  StringBuffer& write(const char*, size_t);
  StringBuffer& write(const char*);
```

[↑ Back to docs](string_buffer_h_docs.md)

### `const_cast`

```
  const char *str() const {
    return error_ ?  0 : const_cast<const char*>(ptr_);
  }
```

[↑ Back to docs](string_buffer_h_docs.md)


## D

### `define`

```
#ifndef MECAB_STRINGBUFFER_H
#define MECAB_STRINGBUFFER_H

```

[↑ Back to docs](string_buffer_h_docs.md)

### `double`

```
  StringBuffer& write(const char*);
  StringBuffer& operator<<(double n)             { _DTOA(n); }
  StringBuffer& operator<<(short int n)          { ...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `dtoa`

```
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); return this->write(fbuf);} while (0)
#define _DTOA(n)  do { char fbuf[64]; dtoa(n, fbuf); return...
```

[↑ Back to docs](string_buffer_h_docs.md)


## E

### `endif`

```

#endif

```

[↑ Back to docs](string_buffer_h_docs.md)

### `error_`

```
  bool    is_delete_;
  bool    error_;
  bool    reserve(size_t);
```

[↑ Back to docs](string_buffer_h_docs.md)

### `explicit`

```
 public:
  explicit StringBuffer(): size_(0), alloc_size_(0),
                           ptr_(0), is_delete_(true), error_(false) {}
```

[↑ Back to docs](string_buffer_h_docs.md)


## F

### `false`

```
  explicit StringBuffer(): size_(0), alloc_size_(0),
                           ptr_(0), is_delete_(true), error_(false) {}
  explicit StringBuffer(ch...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `fbuf`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFER_H
#define MECAB_STRINGBUFFER_H
```

[↑ Back to docs](string_buffer_h_docs.md)

### `include`

```

#include <string>
#include "common.h"
```

[↑ Back to docs](string_buffer_h_docs.md)

### `int`

```
  StringBuffer& operator<<(double n)             { _DTOA(n); }
  StringBuffer& operator<<(short int n)          { _ITOA(n); }
  StringBuffer& operator...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `is_delete_`

```
  char   *ptr_;
  bool    is_delete_;
  bool    error_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `itoa`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_h_docs.md)


## L

### `long`

```
  StringBuffer& operator<<(int n)                { _ITOA(n); }
  StringBuffer& operator<<(long int n)           { _ITOA(n); }
  StringBuffer& operator...
```

[↑ Back to docs](string_buffer_h_docs.md)


## M

### `MECAB_STRINGBUFFER_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFER_H
#define MECAB_STRINGBUFFER_H
```

[↑ Back to docs](string_buffer_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFE...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](string_buffer_h_docs.md)


## O

### `operator`

```
  StringBuffer& write(const char*);
  StringBuffer& operator<<(double n)             { _DTOA(n); }
  StringBuffer& operator<<(short int n)          { ...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `private`

```
class StringBuffer {
 private:
  size_t  size_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `ptr_`

```
  size_t  alloc_size_;
  char   *ptr_;
  bool    is_delete_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `public`

```

 public:
  explicit StringBuffer(): size_(0), alloc_size_(0),
```

[↑ Back to docs](string_buffer_h_docs.md)


## R

### `reserve`

```
  bool    error_;
  bool    reserve(size_t);

```

[↑ Back to docs](string_buffer_h_docs.md)

### `return`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `StringBuffer`

```

class StringBuffer {
 private:
```

[↑ Back to docs](string_buffer_h_docs.md)

### `short`

```
  StringBuffer& operator<<(double n)             { _DTOA(n); }
  StringBuffer& operator<<(short int n)          { _ITOA(n); }
  StringBuffer& operator...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `size_`

```
 private:
  size_t  size_;
  size_t  alloc_size_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `size_t`

```
 private:
  size_t  size_;
  size_t  alloc_size_;
```

[↑ Back to docs](string_buffer_h_docs.md)

### `std`

```

  StringBuffer& operator<< (const std::string& n) {
    return this->write(n.c_str());
```

[↑ Back to docs](string_buffer_h_docs.md)

### `str`

```
//
//  $Id: string_buffer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `string`

```
//
//  $Id: string_buffer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `string_buffer`

```
//
//  $Id: string_buffer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFE...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STRINGBUFFE...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `taku`

```
//
//  $Id: string_buffer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_h_docs.md)

### `this`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `true`

```
  explicit StringBuffer(): size_(0), alloc_size_(0),
                           ptr_(0), is_delete_(true), error_(false) {}
  explicit StringBuffer(ch...
```

[↑ Back to docs](string_buffer_h_docs.md)


## U

### `uitoa`

```
#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retur...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `unsigned`

```
  StringBuffer& operator<<(long int n)           { _ITOA(n); }
  StringBuffer& operator<<(unsigned short int n) { _UITOA(n); }
  StringBuffer& operato...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `utils`

```
#include "common.h"
#include "utils.h"

```

[↑ Back to docs](string_buffer_h_docs.md)


## V

### `virtual`

```

  virtual ~StringBuffer();

```

[↑ Back to docs](string_buffer_h_docs.md)

### `void`

```

  void clear() { size_ = 0; }
  const char *str() const {
```

[↑ Back to docs](string_buffer_h_docs.md)


## W

### `while`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)

### `write`

```

#define _ITOA(n)  do { char fbuf[64]; itoa(n, fbuf); return this->write(fbuf); } while (0)
#define _UITOA(n) do { char fbuf[64]; uitoa(n, fbuf); retu...
```

[↑ Back to docs](string_buffer_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
