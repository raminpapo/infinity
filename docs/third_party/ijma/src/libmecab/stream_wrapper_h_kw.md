# Keywords Index: stream_wrapper.h

**Source:** `third_party/ijma/src/libmecab/stream_wrapper.h`
**Total Keywords:** 53

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAP...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `char`

```
  std::istream *operator->() const { return is_;  }
  explicit istream_wrapper(const char* filename): is_(0) {
    if (std::strcmp(filename, "-") == 0...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `cin`

```
    if (std::strcmp(filename, "-") == 0)
      is_ = &std::cin;
    else
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `class`

```

class istream_wrapper {
 private:
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `const`

```
 public:
  std::istream &operator*() const  { return *is_; }
  std::istream *operator->() const { return is_;  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `cout`

```
    if (std::strcmp(filename, "-") == 0)
      os_ = &std::cout;
    else
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `cstring`

```
#include <fstream>
#include <cstring>

```

[↑ Back to docs](stream_wrapper_h_docs.md)


## D

### `define`

```
#ifndef MECAB_STREAM_WRAPPER_H
#define MECAB_STREAM_WRAPPER_H

```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `delete`

```
  virtual ~istream_wrapper() {
    if (is_ != &std::cin) delete is_;
  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## E

### `else`

```
      is_ = &std::cin;
    else
      is_ = new std::ifstream(filename);
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `explicit`

```
  std::istream *operator->() const { return is_;  }
  explicit istream_wrapper(const char* filename): is_(0) {
    if (std::strcmp(filename, "-") == 0...
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## F

### `filename`

```
  std::istream *operator->() const { return is_;  }
  explicit istream_wrapper(const char* filename): is_(0) {
    if (std::strcmp(filename, "-") == 0...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `fstream`

```
#include <iostream>
#include <fstream>
#include <cstring>
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAPPER_H
#define MECAB_STREAM_WRAPPER_H
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `ifstream`

```
    else
      is_ = new std::ifstream(filename);
  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `include`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `iostream`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `is_`

```
 private:
  std::istream* is_;
 public:
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `istream`

```

class istream_wrapper {
 private:
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `istream_wrapper`

```

class istream_wrapper {
 private:
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## M

### `MECAB_STREAM_WRAPPER_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAPPER_H
#define MECAB_STREAM_WRAPPER_H
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAP...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `new`

```
    else
      is_ = new std::ifstream(filename);
  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## O

### `ofstream`

```
    else
      os_ = new std::ofstream(filename);
  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `operator`

```
 public:
  std::istream &operator*() const  { return *is_; }
  std::istream *operator->() const { return is_;  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `os_`

```
 private:
  std::ostream* os_;
 public:
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `ostream`

```

#include <iostream>
#include <fstream>
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `ostream_wrapper`

```

class ostream_wrapper {
 private:
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `private`

```
class istream_wrapper {
 private:
  std::istream* is_;
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `public`

```
  std::istream* is_;
 public:
  std::istream &operator*() const  { return *is_; }
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## R

### `return`

```
 public:
  std::istream &operator*() const  { return *is_; }
  std::istream *operator->() const { return is_;  }
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `std`

```
 private:
  std::istream* is_;
 public:
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `strcmp`

```
  explicit istream_wrapper(const char* filename): is_(0) {
    if (std::strcmp(filename, "-") == 0)
      is_ = &std::cin;
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `stream_wrapper`

```
//
//  $Id: stream_wrapper.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAP...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_STREAM_WRAP...
```

[↑ Back to docs](stream_wrapper_h_docs.md)

### `taku`

```
//
//  $Id: stream_wrapper.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## V

### `virtual`

```

  virtual ~istream_wrapper() {
    if (is_ != &std::cin) delete is_;
```

[↑ Back to docs](stream_wrapper_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](stream_wrapper_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
