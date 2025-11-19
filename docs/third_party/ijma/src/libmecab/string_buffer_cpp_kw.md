# Keywords Index: string_buffer.cpp

**Source:** `third_party/ijma/src/libmecab/string_buffer.cpp`
**Total Keywords:** 53

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `alloc_size_`

```
  if (!is_delete_) {
    error_ = (size_ + length >= alloc_size_);
    return (!error_);
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## B

### `BUF_SIZE`

```

#define DEFAULT_ALLOC_SIZE BUF_SIZE

```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `bool`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `char`

```
      alloc_size_ = DEFAULT_ALLOC_SIZE;
      ptr_ = new char[alloc_size_];
    }
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `common`

```
#include <cstdio>
#include "common.h"
#include "string_buffer.h"
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `const`

```

StringBuffer& StringBuffer::write(const char* str) {
  return this->write(str, std::strlen(str));
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `cpp`

```
//
//  $Id: string_buffer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `cstdio`

```
#include <cstring>
#include <cstdio>
#include "common.h"
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `cstring`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <cstdio>
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## D

### `DEFAULT_ALLOC_SIZE`

```

#define DEFAULT_ALLOC_SIZE BUF_SIZE

```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `define`

```

#define DEFAULT_ALLOC_SIZE BUF_SIZE

```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `delete`

```
bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
    error_ = (size_ + length >= alloc_size_);
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## E

### `error_`

```
  if (!is_delete_) {
    error_ = (size_ + length >= alloc_size_);
    return (!error_);
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## I

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <cstdio>
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `is_delete_`

```
bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
    error_ = (size_ + length >= alloc_size_);
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## L

### `len`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `length`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## M

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `memcpy`

```
    char *new_ptr = new char[alloc_size_];
    std::memcpy(new_ptr, ptr_, size_);
    delete [] ptr_;
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `new`

```
      alloc_size_ = DEFAULT_ALLOC_SIZE;
      ptr_ = new char[alloc_size_];
    }
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `new_ptr`

```
    } while (len >= alloc_size_);
    char *new_ptr = new char[alloc_size_];
    std::memcpy(new_ptr, ptr_, size_);
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## P

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `ptr_`

```
      alloc_size_ = DEFAULT_ALLOC_SIZE;
      ptr_ = new char[alloc_size_];
    }
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## R

### `reserve`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `return`

```
    error_ = (size_ + length >= alloc_size_);
    return (!error_);
  }
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `StringBuffer`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `size_`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `size_t`

```

bool StringBuffer::reserve(size_t length) {
  if (!is_delete_) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `std`

```
#include <cstring>
#include <cstdio>
#include "common.h"
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `str`

```
//
//  $Id: string_buffer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `string_buffer`

```
//
//  $Id: string_buffer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `strlen`

```
StringBuffer& StringBuffer::write(const char* str) {
  return this->write(str, std::strlen(str));
}
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `taku`

```
//
//  $Id: string_buffer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `this`

```
  }
  return *this;
}
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## W

### `while`

```
      alloc_size_ *= 2;
    } while (len >= alloc_size_);
    char *new_ptr = new char[alloc_size_];
```

[↑ Back to docs](string_buffer_cpp_docs.md)

### `write`

```

StringBuffer& StringBuffer::write(char str) {
  if (reserve(1)) {
```

[↑ Back to docs](string_buffer_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](string_buffer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
