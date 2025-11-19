# Keywords Index: freelist.h

**Source:** `third_party/ijma/src/libmecab/freelist.h`
**Total Keywords:** 62

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `algorithm`

```
#include <vector>
#include <algorithm>
#include "utils.h"
```

[↑ Back to docs](freelist_h_docs.md)

### `alloc`

```

  T* alloc() {
    if (pi_ == size) {
```

[↑ Back to docs](freelist_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)


## C

### `ChunkFreeList`

```

template <class T> class ChunkFreeList {
 private:
```

[↑ Back to docs](freelist_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)

### `class`

```

template <class T> class FreeList {
 private:
```

[↑ Back to docs](freelist_h_docs.md)

### `common`

```
#include "utils.h"
#include "common.h"

```

[↑ Back to docs](freelist_h_docs.md)


## D

### `default_size`

```
  size_t li_;
  size_t default_size;

```

[↑ Back to docs](freelist_h_docs.md)

### `define`

```
#ifndef MECAB_FREELIST_H
#define MECAB_FREELIST_H

```

[↑ Back to docs](freelist_h_docs.md)

### `delete`

```
    for (li_ = 0; li_ < freeList.size(); li_++)
      delete [] freeList[li_];
  }
```

[↑ Back to docs](freelist_h_docs.md)


## E

### `endif`

```
}
#endif

```

[↑ Back to docs](freelist_h_docs.md)

### `explicit`

```

  explicit FreeList(size_t _size): pi_(0), li_(0), size(_size) {}

```

[↑ Back to docs](freelist_h_docs.md)


## F

### `FreeList`

```

template <class T> class FreeList {
 private:
```

[↑ Back to docs](freelist_h_docs.md)

### `first`

```
    while (li_ < freelist_.size()) {
      if ((pi_ + req) < freelist_[li_].first) {
        T *r = freelist_[li_].second + pi_;
```

[↑ Back to docs](freelist_h_docs.md)

### `for`

```
  virtual ~FreeList() {
    for (li_ = 0; li_ < freeList.size(); li_++)
      delete [] freeList[li_];
```

[↑ Back to docs](freelist_h_docs.md)

### `free`

```
//
//  $Id: freelist.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](freelist_h_docs.md)

### `freelist`

```
//
//  $Id: freelist.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](freelist_h_docs.md)

### `freelist_`

```
 private:
  std::vector<std::pair<size_t, T *> > freelist_;
  size_t pi_;
```

[↑ Back to docs](freelist_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
#define MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `include`

```

#include <vector>
#include <algorithm>
```

[↑ Back to docs](freelist_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)


## L

### `li_`

```
  size_t           pi_;
  size_t           li_;
  size_t           size;
```

[↑ Back to docs](freelist_h_docs.md)


## M

### `MECAB_FREELIST_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
#define MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `make_pair`

```
    size_t _size = _max(req, default_size);
    freelist_.push_back(std::make_pair(_size, new T[_size]));
    li_ = freelist_.size() - 1;
```

[↑ Back to docs](freelist_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](freelist_h_docs.md)

### `new`

```
    }
    if (li_ == freeList.size()) freeList.push_back(new T[size]);
    return freeList[li_] + (pi_++);
```

[↑ Back to docs](freelist_h_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `pair`

```
 private:
  std::vector<std::pair<size_t, T *> > freelist_;
  size_t pi_;
```

[↑ Back to docs](freelist_h_docs.md)

### `pi_`

```
  std::vector<T *> freeList;
  size_t           pi_;
  size_t           li_;
```

[↑ Back to docs](freelist_h_docs.md)

### `private`

```
template <class T> class FreeList {
 private:
  std::vector<T *> freeList;
```

[↑ Back to docs](freelist_h_docs.md)

### `public`

```

 public:
  void free() { li_ = pi_ = 0; }
```

[↑ Back to docs](freelist_h_docs.md)

### `push_back`

```
    }
    if (li_ == freeList.size()) freeList.push_back(new T[size]);
    return freeList[li_] + (pi_++);
```

[↑ Back to docs](freelist_h_docs.md)


## R

### `req`

```

  T* alloc(size_t req = 1) {
    while (li_ < freelist_.size()) {
```

[↑ Back to docs](freelist_h_docs.md)

### `return`

```
    if (li_ == freeList.size()) freeList.push_back(new T[size]);
    return freeList[li_] + (pi_++);
  }
```

[↑ Back to docs](freelist_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)

### `second`

```
      if ((pi_ + req) < freelist_[li_].first) {
        T *r = freelist_[li_].second + pi_;
        pi_ += req;
```

[↑ Back to docs](freelist_h_docs.md)

### `size`

```
  std::vector<T *> freeList;
  size_t           pi_;
  size_t           li_;
```

[↑ Back to docs](freelist_h_docs.md)

### `size_t`

```
  std::vector<T *> freeList;
  size_t           pi_;
  size_t           li_;
```

[↑ Back to docs](freelist_h_docs.md)

### `src`

```

  T* alloc(T *src) {
    T* n = alloc(1);
```

[↑ Back to docs](freelist_h_docs.md)

### `std`

```
 private:
  std::vector<T *> freeList;
  size_t           pi_;
```

[↑ Back to docs](freelist_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](freelist_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_FREELIST_H
```

[↑ Back to docs](freelist_h_docs.md)

### `taku`

```
//
//  $Id: freelist.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](freelist_h_docs.md)

### `template`

```

template <class T> class FreeList {
 private:
```

[↑ Back to docs](freelist_h_docs.md)


## U

### `utils`

```
#include <algorithm>
#include "utils.h"
#include "common.h"
```

[↑ Back to docs](freelist_h_docs.md)


## V

### `vector`

```

#include <vector>
#include <algorithm>
```

[↑ Back to docs](freelist_h_docs.md)

### `virtual`

```

  virtual ~FreeList() {
    for (li_ = 0; li_ < freeList.size(); li_++)
```

[↑ Back to docs](freelist_h_docs.md)

### `void`

```
 public:
  void free() { li_ = pi_ = 0; }

```

[↑ Back to docs](freelist_h_docs.md)


## W

### `while`

```
  T* alloc(size_t req = 1) {
    while (li_ < freelist_.size()) {
      if ((pi_ + req) < freelist_[li_].first) {
```

[↑ Back to docs](freelist_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](freelist_h_docs.md)


## _

### `_max`

```
    }
    size_t _size = _max(req, default_size);
    freelist_.push_back(std::make_pair(_size, new T[_size]));
```

[↑ Back to docs](freelist_h_docs.md)

### `_size`

```

  explicit FreeList(size_t _size): pi_(0), li_(0), size(_size) {}

```

[↑ Back to docs](freelist_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
