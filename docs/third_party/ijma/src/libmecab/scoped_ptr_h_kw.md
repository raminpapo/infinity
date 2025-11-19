# Keywords Index: scoped_ptr.h

**Source:** `third_party/ijma/src/libmecab/scoped_ptr.h`
**Total Keywords:** 66

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## B

### `before`

```
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
   */
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `binded`

```
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
   */
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_...
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `c_str`

```
    char *p = new char[str.size() + 1];
    std::strcpy(p, str.c_str());
    reset(p);
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `char`

```

class scoped_string: public scoped_array<char> {
 public:
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `class`

```

template<class T> class scoped_ptr {
 private:
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `const`

```
  T * ptr_;
  scoped_ptr(scoped_ptr const &);
  scoped_ptr & operator= (scoped_ptr const &);
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `cstring`

```

#include <cstring>
#include <string>
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## D

### `define`

```
#ifndef MECAB_SCOPED_PTR_H
#define MECAB_SCOPED_PTR_H

```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `delete`

```
  explicit scoped_ptr(T * p = 0): ptr_(p) {}
  virtual ~scoped_ptr() { delete ptr_; }
  void reset(T * p = 0) {
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## E

### `element_type`

```
 public:
  typedef T element_type;
  explicit scoped_ptr(T * p = 0): ptr_(p) {}
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `explicit`

```
  typedef T element_type;
  explicit scoped_ptr(T * p = 0): ptr_(p) {}
  virtual ~scoped_ptr() { delete ptr_; }
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## F

### `for`

```
  /**
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## G

### `get`

```
  T * operator->() const  { return ptr_;  }
  T * get() const         { return ptr_;  }
};
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_H
#define MECAB_SCOPED_PTR_H
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `include`

```

#include <cstring>
#include <string>
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## M

### `MECAB_SCOPED_PTR_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_H
#define MECAB_SCOPED_PTR_H
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_...
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `new`

```
  void reset_string(const std::string &str) {
    char *p = new char[str.size() + 1];
    std::strcpy(p, str.c_str());
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## O

### `operator`

```
  scoped_ptr(scoped_ptr const &);
  scoped_ptr & operator= (scoped_ptr const &);
  typedef scoped_ptr<T> this_type;
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `pointer`

```
  /**
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `private`

```
template<class T> class scoped_ptr {
 private:
  T * ptr_;
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `ptr_`

```
 private:
  T * ptr_;
  scoped_ptr(scoped_ptr const &);
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `public`

```

 public:
  typedef T element_type;
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## R

### `reset`

```
  virtual ~scoped_ptr() { delete ptr_; }
  void reset(T * p = 0) {
    delete ptr_;
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `reset_string`

```
 public:
  explicit scoped_string() { reset_string(""); }
  explicit scoped_string(const std::string &str) {
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `return`

```
  }
  T & operator*() const   { return *ptr_; }
  T * operator->() const  { return ptr_;  }
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `scoped_array`

```

template<class T> class scoped_array {
 private:
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `scoped_ptr`

```
//
//  $Id: scoped_ptr.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `scoped_string`

```

class scoped_string: public scoped_array<char> {
 public:
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `size`

```
  T * get() const         { return ptr_;  }
  T & operator[](size_t i) const   { return ptr_[i]; }
};
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `size_t`

```
  T * get() const         { return ptr_;  }
  T & operator[](size_t i) const   { return ptr_[i]; }
};
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `std`

```
  explicit scoped_string() { reset_string(""); }
  explicit scoped_string(const std::string &str) {
    reset_string(str);
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `str`

```

#include <cstring>
#include <string>
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `strcpy`

```
    char *p = new char[str.size() + 1];
    std::strcpy(p, str.c_str());
    reset(p);
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `string`

```

#include <cstring>
#include <string>
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `strlen`

```
  void reset_string(const char *str) {
    char *p = new char[std::strlen(str) + 1];
    std::strcpy(p, str);
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_...
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_SCOPED_PTR_...
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `taku`

```
//
//  $Id: scoped_ptr.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `template`

```

template<class T> class scoped_ptr {
 private:
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `the`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `then`

```
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
   */
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `this_type`

```
  scoped_ptr & operator= (scoped_ptr const &);
  typedef scoped_ptr<T> this_type;

```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `typedef`

```
  scoped_ptr & operator= (scoped_ptr const &);
  typedef scoped_ptr<T> this_type;

```

[↑ Back to docs](scoped_ptr_h_docs.md)


## U

### `Unbind`

```
  /**
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `unbind`

```
   */
  T* unbind() {
    T* p = ptr_;
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## V

### `virtual`

```
  explicit scoped_ptr(T * p = 0): ptr_(p) {}
  virtual ~scoped_ptr() { delete ptr_; }
  void reset(T * p = 0) {
```

[↑ Back to docs](scoped_ptr_h_docs.md)

### `void`

```
  virtual ~scoped_ptr() { delete ptr_; }
  void reset(T * p = 0) {
    delete ptr_;
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](scoped_ptr_h_docs.md)


## Z

### `zero`

```
   * Unbind the pointer (for iJMA).
   * \return the pointer binded before, then zero pointer is binded.
   */
```

[↑ Back to docs](scoped_ptr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
