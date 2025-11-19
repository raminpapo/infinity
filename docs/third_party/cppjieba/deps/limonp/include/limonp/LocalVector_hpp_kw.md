# Keywords Index: LocalVector.hpp

**Source:** `third_party/cppjieba/deps/limonp/include/limonp/LocalVector.hpp`
**Total Keywords:** 73

---


## A

### `and`

```
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is sim...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `assert`

```
#include <stdlib.h>
#include <assert.h>
#include <string.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## B

### `begin`

```
  }
  LocalVector(const_iterator  begin, const_iterator end) { // TODO: make it faster
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `bool`

```
  }
  bool empty() const {
    return 0 == size();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `buffer_`

```
 private:
  T buffer_[LOCAL_VECTOR_BUFFER_SIZE];
  T * ptr_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## C

### `capacity`

```
  size_t size_;
  size_t capacity_;
 public:
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `capacity_`

```
  size_t size_;
  size_t capacity_;
 public:
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `char`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `class`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `clear`

```
  LocalVector<T>& operator = (const LocalVector<T>& vec) {
    clear();
    size_ = vec.size();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `const`

```
 */
const size_t LOCAL_VECTOR_BUFFER_SIZE = 16;
template <class T>
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `const_iterator`

```
 public:
  typedef const T* const_iterator ;
  typedef T value_type;
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## D

### `dangerous`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `define`

```
#ifndef LIMONP_LOCAL_VECTOR_HPP
#define LIMONP_LOCAL_VECTOR_HPP

```

[↑ Back to docs](LocalVector_hpp_docs.md)


## E

### `else`

```
      ptr_ = buffer_;
    } else {
      ptr_ = (T*) malloc(vec.capacity() * sizeof(T));
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `empty`

```
  }
  bool empty() const {
    return 0 == size();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `end`

```
  }
  LocalVector(const_iterator  begin, const_iterator end) { // TODO: make it faster
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](LocalVector_hpp_docs.md)


## F

### `faster`

```
  }
  LocalVector(const_iterator  begin, const_iterator end) { // TODO: make it faster
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `for`

```
  os<<"[\""<<vec[0];
  for(size_t i = 1; i < vec.size(); i++) {
    os<<"\", \""<<vec[i];
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `free`

```
    if(ptr_ != buffer_) {
      free(ptr_);
    }
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## I

### `ifndef`

```
#ifndef LIMONP_LOCAL_VECTOR_HPP
#define LIMONP_LOCAL_VECTOR_HPP
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `include`

```

#include <iostream>
#include <stdlib.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `init_`

```
  LocalVector() {
    init_();
  };
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `int`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `iostream`

```

#include <iostream>
#include <stdlib.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## L

### `LIMONP_LOCAL_VECTOR_HPP`

```
#ifndef LIMONP_LOCAL_VECTOR_HPP
#define LIMONP_LOCAL_VECTOR_HPP
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `LOCAL_VECTOR_BUFFER_SIZE`

```
 */
const size_t LOCAL_VECTOR_BUFFER_SIZE = 16;
template <class T>
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `LocalVector`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `limonp`

```

namespace limonp {
using namespace std;
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## M

### `make`

```
  }
  LocalVector(const_iterator  begin, const_iterator end) { // TODO: make it faster
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `malloc`

```
    } else {
      ptr_ = (T*) malloc(vec.capacity() * sizeof(T));
      assert(ptr_);
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `may`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `memcpy`

```
    if(vec.buffer_ == vec.ptr_) {
      memcpy(static_cast<void*>(buffer_), vec.buffer_, sizeof(T) * size_);
      ptr_ = buffer_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `must`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## N

### `namespace`

```

namespace limonp {
using namespace std;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `next`

```
    }
    T * next =  (T*)malloc(sizeof(T) * size);
    assert(next);
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `not`

```
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is sim...
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## O

### `old`

```
    assert(next);
    T * old = ptr_;
    ptr_ = next;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `operator`

```
 public:
  LocalVector<T>& operator = (const LocalVector<T>& vec) {
    clear();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `or`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `ostream`

```

#include <iostream>
#include <stdlib.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## P

### `primitive`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `private`

```
  typedef size_t size_type;
 private:
  T buffer_[LOCAL_VECTOR_BUFFER_SIZE];
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `ptr_`

```
  T buffer_[LOCAL_VECTOR_BUFFER_SIZE];
  T * ptr_;
  size_t size_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `public`

```
class LocalVector {
 public:
  typedef const T* const_iterator ;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `push_back`

```
    while(begin != end) {
      push_back(*begin++);
    }
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## R

### `reserve`

```
      assert(capacity_);
      reserve(capacity_ * 2);
    }
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `return`

```
    }
    return *this;
  }
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## S

### `simple`

```
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is sim...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `size`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `size_`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `size_t`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `size_type`

```
  typedef T value_type;
  typedef size_t size_type;
 private:
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `sizeof`

```
    if(vec.buffer_ == vec.ptr_) {
      memcpy(static_cast<void*>(buffer_), vec.buffer_, sizeof(T) * size_);
      ptr_ = buffer_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `static_cast`

```
    if(vec.buffer_ == vec.ptr_) {
      memcpy(static_cast<void*>(buffer_), vec.buffer_, sizeof(T) * size_);
      ptr_ = buffer_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `std`

```
#include <iostream>
#include <stdlib.h>
#include <assert.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `stdlib`

```
#include <iostream>
#include <stdlib.h>
#include <assert.h>
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `string`

```
#include <assert.h>
#include <string.h>

```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `struct`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## T

### `T`

```
#ifndef LIMONP_LOCAL_VECTOR_HPP
#define LIMONP_LOCAL_VECTOR_HPP
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `TODO`

```
  }
  LocalVector(const_iterator  begin, const_iterator end) { // TODO: make it faster
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `template`

```
const size_t LOCAL_VECTOR_BUFFER_SIZE = 16;
template <class T>
class LocalVector {
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `tested`

```
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is sim...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `this`

```
    init_();
    *this = vec;
  }
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `type`

```
/*
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is ...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `typedef`

```
 public:
  typedef const T* const_iterator ;
  typedef T value_type;
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## U

### `using`

```
namespace limonp {
using namespace std;
/*
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## V

### `value_type`

```
  typedef const T* const_iterator ;
  typedef T value_type;
  typedef size_t size_type;
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `vec`

```
  };
  LocalVector(const LocalVector<T>& vec) {
    init_();
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `void`

```
    if(vec.buffer_ == vec.ptr_) {
      memcpy(static_cast<void*>(buffer_), vec.buffer_, sizeof(T) * size_);
      ptr_ = buffer_;
```

[↑ Back to docs](LocalVector_hpp_docs.md)


## W

### `well`

```
 * LocalVector<T> : T must be primitive type (char , int, size_t), if T is struct or class, LocalVector<T> may be dangerous..
 * LocalVector<T> is sim...
```

[↑ Back to docs](LocalVector_hpp_docs.md)

### `while`

```
    init_();
    while(begin != end) {
      push_back(*begin++);
```

[↑ Back to docs](LocalVector_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
