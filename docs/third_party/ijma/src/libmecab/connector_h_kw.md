# Keywords Index: connector.h

**Source:** `third_party/ijma/src/libmecab/connector.h`
**Total Keywords:** 81

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `access`

```

  // access to raw matrix
  short *mutable_matrix() { return &matrix_[0]; }
```

[↑ Back to docs](connector_h_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)


## B

### `bool`

```

  bool open(const Param &param);
  void close();
```

[↑ Back to docs](connector_h_docs.md)


## C

### `Connector`

```

class Connector {
 private:
```

[↑ Back to docs](connector_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `char`

```

  const char *what() { return what_.str(); }

```

[↑ Back to docs](connector_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)

### `class`

```
namespace MeCab {
class Param;
template <class T> class Mmap;
```

[↑ Back to docs](connector_h_docs.md)

### `clear`

```
  void close();
  void clear() {}

```

[↑ Back to docs](connector_h_docs.md)

### `close`

```
  bool open(const Param &param);
  void close();
  void clear() {}
```

[↑ Back to docs](connector_h_docs.md)

### `cmmap_`

```
 private:
  Mmap<short>    *cmmap_;
  short          *matrix_;
```

[↑ Back to docs](connector_h_docs.md)

### `common`

```
#include "mecab.h"
#include "common.h"

```

[↑ Back to docs](connector_h_docs.md)

### `compile`

```

  static bool compile(const char *, const char *);

```

[↑ Back to docs](connector_h_docs.md)

### `connector`

```
//
//  $Id: connector.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](connector_h_docs.md)

### `const`

```

  bool open(const Param &param);
  void close();
```

[↑ Back to docs](connector_h_docs.md)

### `cost`

```

  inline int cost(const Node *lNode, const Node *rNode) const {
    return matrix_[ lNode->rcAttr + lsize_ * rNode->lcAttr ] + rNode->wcost;
```

[↑ Back to docs](connector_h_docs.md)


## D

### `define`

```
#ifndef MECAB_CONNECTOR_H
#define MECAB_CONNECTOR_H

```

[↑ Back to docs](connector_h_docs.md)


## E

### `endif`

```
}
#endif

```

[↑ Back to docs](connector_h_docs.md)

### `explicit`

```

  explicit Connector():
      cmmap_(0), matrix_(0), lsize_(0), rsize_(0) {}
```

[↑ Back to docs](connector_h_docs.md)


## F

### `filename`

```

  bool openText(const char *filename);
  bool open(const char *filename, const char *mode = "r");
```

[↑ Back to docs](connector_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
#define MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `include`

```

#include "mecab.h"
#include "common.h"
```

[↑ Back to docs](connector_h_docs.md)

### `inline`

```

  inline int cost(const Node *lNode, const Node *rNode) const {
    return matrix_[ lNode->rcAttr + lsize_ * rNode->lcAttr ] + rNode->wcost;
```

[↑ Back to docs](connector_h_docs.md)

### `int`

```

  inline int cost(const Node *lNode, const Node *rNode) const {
    return matrix_[ lNode->rcAttr + lsize_ * rNode->lcAttr ] + rNode->wcost;
```

[↑ Back to docs](connector_h_docs.md)

### `is_valid`

```

  bool is_valid(size_t lid, size_t rid) const {
    return (lid >= 0 && lid < rsize_ && rid >= 0 && rid < lsize_);
```

[↑ Back to docs](connector_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)


## L

### `left_size`

```

  size_t left_size()  const { return static_cast<size_t>(lsize_); }
  size_t right_size() const { return static_cast<size_t>(rsize_); }
```

[↑ Back to docs](connector_h_docs.md)

### `lid`

```

  bool is_valid(size_t lid, size_t rid) const {
    return (lid >= 0 && lid < rsize_ && rid >= 0 && rid < lsize_);
```

[↑ Back to docs](connector_h_docs.md)

### `lsize`

```
  short          *matrix_;
  unsigned short  lsize_;
  unsigned short  rsize_;
```

[↑ Back to docs](connector_h_docs.md)

### `lsize_`

```
  short          *matrix_;
  unsigned short  lsize_;
  unsigned short  rsize_;
```

[↑ Back to docs](connector_h_docs.md)


## M

### `MECAB_CONNECTOR_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
#define MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `Mmap`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](connector_h_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `matrix`

```
  Mmap<short>    *cmmap_;
  short          *matrix_;
  unsigned short  lsize_;
```

[↑ Back to docs](connector_h_docs.md)

### `matrix_`

```
  Mmap<short>    *cmmap_;
  short          *matrix_;
  unsigned short  lsize_;
```

[↑ Back to docs](connector_h_docs.md)

### `mecab`

```

#include "mecab.h"
#include "common.h"
```

[↑ Back to docs](connector_h_docs.md)

### `mode`

```
  bool openText(const char *filename);
  bool open(const char *filename, const char *mode = "r");

```

[↑ Back to docs](connector_h_docs.md)

### `mutable_matrix`

```
  // access to raw matrix
  short *mutable_matrix() { return &matrix_[0]; }
  const short *matrix() const { return &matrix_[0]; }
```

[↑ Back to docs](connector_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `Node`

```

  inline int cost(const Node *lNode, const Node *rNode) const {
    return matrix_[ lNode->rcAttr + lsize_ * rNode->lcAttr ] + rNode->wcost;
```

[↑ Back to docs](connector_h_docs.md)

### `namespace`

```

namespace MeCab {
class Param;
```

[↑ Back to docs](connector_h_docs.md)


## O

### `open`

```

  bool open(const Param &param);
  void close();
```

[↑ Back to docs](connector_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)


## P

### `Param`

```
namespace MeCab {
class Param;
template <class T> class Mmap;
```

[↑ Back to docs](connector_h_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `param`

```

  bool open(const Param &param);
  void close();
```

[↑ Back to docs](connector_h_docs.md)

### `private`

```
class Connector {
 private:
  Mmap<short>    *cmmap_;
```

[↑ Back to docs](connector_h_docs.md)

### `public`

```

 public:

```

[↑ Back to docs](connector_h_docs.md)


## R

### `raw`

```

  // access to raw matrix
  short *mutable_matrix() { return &matrix_[0]; }
```

[↑ Back to docs](connector_h_docs.md)

### `return`

```

  const char *what() { return what_.str(); }

```

[↑ Back to docs](connector_h_docs.md)

### `rid`

```

  bool is_valid(size_t lid, size_t rid) const {
    return (lid >= 0 && lid < rsize_ && rid >= 0 && rid < lsize_);
```

[↑ Back to docs](connector_h_docs.md)

### `right_size`

```
  size_t left_size()  const { return static_cast<size_t>(lsize_); }
  size_t right_size() const { return static_cast<size_t>(rsize_); }

```

[↑ Back to docs](connector_h_docs.md)

### `rsize`

```
  unsigned short  lsize_;
  unsigned short  rsize_;
  whatlog         what_;
```

[↑ Back to docs](connector_h_docs.md)

### `rsize_`

```
  unsigned short  lsize_;
  unsigned short  rsize_;
  whatlog         what_;
```

[↑ Back to docs](connector_h_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)

### `set_left_size`

```

  void set_left_size(size_t lsize)  { lsize_ = lsize; }
  void set_right_size(size_t rsize) { rsize_ = rsize; }
```

[↑ Back to docs](connector_h_docs.md)

### `set_right_size`

```
  void set_left_size(size_t lsize)  { lsize_ = lsize; }
  void set_right_size(size_t rsize) { rsize_ = rsize; }

```

[↑ Back to docs](connector_h_docs.md)

### `short`

```
 private:
  Mmap<short>    *cmmap_;
  short          *matrix_;
```

[↑ Back to docs](connector_h_docs.md)

### `size_t`

```

  size_t left_size()  const { return static_cast<size_t>(lsize_); }
  size_t right_size() const { return static_cast<size_t>(rsize_); }
```

[↑ Back to docs](connector_h_docs.md)

### `static`

```

  size_t left_size()  const { return static_cast<size_t>(lsize_); }
  size_t right_size() const { return static_cast<size_t>(rsize_); }
```

[↑ Back to docs](connector_h_docs.md)

### `static_cast`

```

  size_t left_size()  const { return static_cast<size_t>(lsize_); }
  size_t right_size() const { return static_cast<size_t>(rsize_); }
```

[↑ Back to docs](connector_h_docs.md)

### `str`

```

  const char *what() { return what_.str(); }

```

[↑ Back to docs](connector_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONNECTOR_H
```

[↑ Back to docs](connector_h_docs.md)

### `taku`

```
//
//  $Id: connector.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](connector_h_docs.md)

### `template`

```
class Param;
template <class T> class Mmap;

```

[↑ Back to docs](connector_h_docs.md)

### `this`

```

  virtual ~Connector() { this->close(); }
};
```

[↑ Back to docs](connector_h_docs.md)


## U

### `unsigned`

```
  short          *matrix_;
  unsigned short  lsize_;
  unsigned short  rsize_;
```

[↑ Back to docs](connector_h_docs.md)


## V

### `virtual`

```

  virtual ~Connector() { this->close(); }
};
```

[↑ Back to docs](connector_h_docs.md)

### `void`

```
  bool open(const Param &param);
  void close();
  void clear() {}
```

[↑ Back to docs](connector_h_docs.md)


## W

### `wcost`

```
  inline int cost(const Node *lNode, const Node *rNode) const {
    return matrix_[ lNode->rcAttr + lsize_ * rNode->lcAttr ] + rNode->wcost;
  }
```

[↑ Back to docs](connector_h_docs.md)

### `what`

```
  unsigned short  rsize_;
  whatlog         what_;

```

[↑ Back to docs](connector_h_docs.md)

### `what_`

```
  unsigned short  rsize_;
  whatlog         what_;

```

[↑ Back to docs](connector_h_docs.md)

### `whatlog`

```
  unsigned short  rsize_;
  whatlog         what_;

```

[↑ Back to docs](connector_h_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
