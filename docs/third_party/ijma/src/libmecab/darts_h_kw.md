# Keywords Index: darts.h

**Source:** `third_party/ijma/src/libmecab/darts.h`
**Total Keywords:** 181

---


## A

### `ARray`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `alloc_size_`

```
  size_t        size_;
  size_t        alloc_size_;
  node_type_    **key_;
```

[↑ Back to docs](darts_h_docs.md)

### `and`

```
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greater than some constant
    // val...
```

[↑ Back to docs](darts_h_docs.md)

### `array`

```
template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_...
```

[↑ Back to docs](darts_h_docs.md)

### `array_`

```
template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_...
```

[↑ Back to docs](darts_h_docs.md)

### `array_type_`

```
template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_...
```

[↑ Back to docs](darts_h_docs.md)

### `array_u_type_`

```
template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_...
```

[↑ Back to docs](darts_h_docs.md)


## B

### `base`

```
  struct unit_t {
    array_type_   base;
    array_u_type_ check;
```

[↑ Back to docs](darts_h_docs.md)

### `begin`

```

    size_t begin = 0;
    size_t pos   = _max((size_t)siblings[0].code + 1, next_check_pos_) - 1;
```

[↑ Back to docs](darts_h_docs.md)

### `between`

```
    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greate...
```

[↑ Back to docs](darts_h_docs.md)

### `bool`

```
  size_t        next_check_pos_;
  bool          no_delete_;
  int           error_;
```

[↑ Back to docs](darts_h_docs.md)

### `break`

```

      break;
    }
```

[↑ Back to docs](darts_h_docs.md)

### `buf`

```
      if (-1L != static_cast<long>(std::fseek(fp, -8, SEEK_END))) {
        char buf[8];
        if (std::fread(static_cast<char*>(buf),
```

[↑ Back to docs](darts_h_docs.md)

### `build`

```

  int build(size_t     key_size,
            key_type   **key,
```

[↑ Back to docs](darts_h_docs.md)

### `but`

```

    return -1;  // found, but no value
  }
```

[↑ Back to docs](darts_h_docs.md)


## C

### `Copyright`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)

### `char`

```
}
#define SH(p)((unsigned short)(unsigned char)((p)[0]) | ((unsigned short)(unsigned char)((p)[1]) << 8))
#define LG(p)((unsigned long)(SH(p)) |((unsi...
```

[↑ Back to docs](darts_h_docs.md)

### `chasen`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)

### `check`

```
    array_type_   base;
    array_u_type_ check;
  };
```

[↑ Back to docs](darts_h_docs.md)

### `class`

```

template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
```

[↑ Back to docs](darts_h_docs.md)

### `clear`

```
                              no_delete_(0), error_(0) {}
  ~DoubleArrayImpl() { clear(); }

```

[↑ Back to docs](darts_h_docs.md)

### `code`

```
  struct node_t {
    array_u_type_ code;
    size_t     depth;
```

[↑ Back to docs](darts_h_docs.md)

### `compatibility`

```
  typedef node_type_   key_type;
  typedef array_type_  result_type;  // for compatibility

```

[↑ Back to docs](darts_h_docs.md)

### `const`

```
class Length {
 public: size_t operator()(const T *key) const
  { size_t i; for (i = 0; key[i] != (T)0; ++i) {} return i; }
```

[↑ Back to docs](darts_h_docs.md)

### `const_cast`

```
  const void *array() const {
    return const_cast<const void *>(reinterpret_cast<void *>(array_));
  }
```

[↑ Back to docs](darts_h_docs.md)

### `constant`

```
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greater than some constant
    // val...
```

[↑ Back to docs](darts_h_docs.md)

### `contents`

```
    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greate...
```

[↑ Back to docs](darts_h_docs.md)

### `continue`

```
      if ((length_ ? length_[i] : length_func_()(key_[i])) < parent.depth)
        continue;

```

[↑ Back to docs](darts_h_docs.md)

### `cstdio`

```
#include <cstring>
#include <cstdio>

```

[↑ Back to docs](darts_h_docs.md)

### `cstring`

```
#include <vector>
#include <cstring>
#include <cstdio>
```

[↑ Back to docs](darts_h_docs.md)

### `cur`

```

      array_u_type_ cur = 0;
      if ((length_ ? length_[i] : length_func_()(key_[i])) != parent.depth)
```

[↑ Back to docs](darts_h_docs.md)


## D

### `DARTS_ARRAY_SIZE_IS_DEFINED`

```
                               unsigned short> DoubleArray;
#define DARTS_ARRAY_SIZE_IS_DEFINED 1
#endif
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_H_`

```
*/
#ifndef DARTS_H_
#define DARTS_H_
```

[↑ Back to docs](darts_h_docs.md)

### `DARTS_VERSION`

```

#define DARTS_VERSION "0.31"
#include <vector>
```

[↑ Back to docs](darts_h_docs.md)

### `Darts`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `Double`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArray`

```
           class length_func_ = Length<node_type_> >
class DoubleArrayImpl {
 private:
```

[↑ Back to docs](darts_h_docs.md)

### `DoubleArrayImpl`

```
           class length_func_ = Length<node_type_> >
class DoubleArrayImpl {
 private:
```

[↑ Back to docs](darts_h_docs.md)

### `darts`

```

  $Id: darts.h 173 2009-04-18 08:10:57Z taku-ku $;

```

[↑ Back to docs](darts_h_docs.md)

### `define`

```
#ifndef DARTS_H_
#define DARTS_H_

```

[↑ Back to docs](darts_h_docs.md)

### `defined`

```

#if 4 == 4 && !defined(DARTS_ARRAY_SIZE_IS_DEFINED)
typedef Darts::DoubleArrayImpl<char, unsigned char, int,
```

[↑ Back to docs](darts_h_docs.md)

### `delete`

```
  for (size_t i = n; i < l; ++i) tmp[i] = v;
  delete [] ptr;
  return tmp;
```

[↑ Back to docs](darts_h_docs.md)

### `depth`

```
    array_u_type_ code;
    size_t     depth;
    size_t     left;
```

[↑ Back to docs](darts_h_docs.md)


## E

### `else`

```
        continue;
      } else if (!first) {
        next_check_pos_ = pos;
```

[↑ Back to docs](darts_h_docs.md)

### `empty`

```

      if (cur != prev || siblings.empty()) {
        node_t tmp_node;
```

[↑ Back to docs](darts_h_docs.md)

### `endif`

```
#define LG(p)((unsigned long)(SH(p)) |((unsigned long)(SH((p)+2)) << 16))
#endif

```

[↑ Back to docs](darts_h_docs.md)

### `error_`

```
  bool          no_delete_;
  int           error_;
  int (*progress_func_)(size_t, size_t);
```

[↑ Back to docs](darts_h_docs.md)

### `explicit`

```

  explicit DoubleArrayImpl(): array_(0), used_(0),
                              size_(0), alloc_size_(0),
```

[↑ Back to docs](darts_h_docs.md)


## F

### `FILE`

```
           size_t size = 0) {
    std::FILE *fp = std::fopen(file, mode);
    if (!fp) return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `false`

```
    size_ = 0;
    no_delete_ = false;
  }
```

[↑ Back to docs](darts_h_docs.md)

### `fclose`

```
                            sizeof(unit_t), size_, fp)) return -1;
    std::fclose(fp);

```

[↑ Back to docs](darts_h_docs.md)

### `fetch`

```

  size_t fetch(const node_t &parent, std::vector <node_t> &siblings) {
    if (error_ < 0) return 0;
```

[↑ Back to docs](darts_h_docs.md)

### `file`

```

  int open(const char *file,
           const char *mode = "rb",
```

[↑ Back to docs](darts_h_docs.md)

### `first`

```
    size_t nonzero_num = 0;
    int    first = 0;

```

[↑ Back to docs](darts_h_docs.md)

### `fopen`

```
           size_t size = 0) {
    std::FILE *fp = std::fopen(file, mode);
    if (!fp) return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `for`

```
  T *tmp = new T[l];
  for (size_t i = 0; i < n; ++i) tmp[i] = ptr[i];
  for (size_t i = n; i < l; ++i) tmp[i] = v;
```

[↑ Back to docs](darts_h_docs.md)

### `found`

```

    return -1;  // found, but no value
  }
```

[↑ Back to docs](darts_h_docs.md)

### `fread`

```
    array_ = new unit_t[size_];
    if (size_ != std::fread(reinterpret_cast<unit_t *>(array_),
                            sizeof(unit_t), size_, fp)...
```

[↑ Back to docs](darts_h_docs.md)

### `fseek`

```
    if (!fp) return -1;
    if (std::fseek(fp, offset, SEEK_SET) != 0) return -1;

```

[↑ Back to docs](darts_h_docs.md)

### `ftell`

```
      if (std::fseek(fp, 0L,     SEEK_END) != 0) return -1;
      size = std::ftell(fp);
      if (std::fseek(fp, offset, SEEK_SET) != 0) return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `fwrite`

```
    if (!fp) return -1;
    if (size_ != std::fwrite(reinterpret_cast<unit_t *>(array_),
                             sizeof(unit_t), size_, fp))
```

[↑ Back to docs](darts_h_docs.md)


## G

### `goto`

```
      for (size_t i = 1; i < siblings.size(); ++i)
        if (array_[begin + siblings[i].code].check != 0) goto next;

```

[↑ Back to docs](darts_h_docs.md)

### `greater`

```
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greater than some constant
    // val...
```

[↑ Back to docs](darts_h_docs.md)

### `gzclose`

```
                 sizeof(unit_t) * size_);
    zlib::gzclose(gzfp);
    return 0;
```

[↑ Back to docs](darts_h_docs.md)

### `gzfp`

```

    zlib::gzFile gzfp = zlib::gzopen(file, mode);
    if (!gzfp) return -1;
```

[↑ Back to docs](darts_h_docs.md)

### `gzopen`

```
#ifdef HAVE_ZLIB_H
  int gzopen(const char *file,
             const char *mode = "rb",
```

[↑ Back to docs](darts_h_docs.md)

### `gzread`

```
    if (zlib::gzseek(gzfp, offset, SEEK_SET) != 0) return -1;
    zlib::gzread(gzfp, reinterpret_cast<unit_t *>(array_),
                 sizeof(unit_...
```

[↑ Back to docs](darts_h_docs.md)

### `gzsave`

```

  int gzsave(const char *file, const char *mode = "wb",
             size_t offset = 0) {
```

[↑ Back to docs](darts_h_docs.md)

### `gzseek`

```
    array_ = new unit_t[size_];
    if (zlib::gzseek(gzfp, offset, SEEK_SET) != 0) return -1;
    zlib::gzread(gzfp, reinterpret_cast<unit_t *>(array_...
```

[↑ Back to docs](darts_h_docs.md)

### `gzwrite`

```
    if (!gzfp) return -1;
    zlib::gzwrite(gzfp, reinterpret_cast<unit_t *>(array_),
                  sizeof(unit_t) * size_);
```

[↑ Back to docs](darts_h_docs.md)


## H

### `HAVE_ZLIB_H`

```

#ifdef HAVE_ZLIB_H
namespace zlib {
```

[↑ Back to docs](darts_h_docs.md)

### `heuristics`

```

    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
```

[↑ Back to docs](darts_h_docs.md)


## I

### `ifdef`

```

#ifdef HAVE_ZLIB_H
namespace zlib {
```

[↑ Back to docs](darts_h_docs.md)

### `ifndef`

```
*/
#ifndef DARTS_H_
#define DARTS_H_
```

[↑ Back to docs](darts_h_docs.md)

### `include`

```
#define DARTS_VERSION "0.31"
#include <vector>
#include <cstring>
```

[↑ Back to docs](darts_h_docs.md)

### `index`

```
    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greate...
```

[↑ Back to docs](darts_h_docs.md)

### `inline`

```

template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
```

[↑ Back to docs](darts_h_docs.md)

### `insert`

```

  size_t insert(const std::vector <node_t> &siblings) {
    if (error_ < 0) return 0;
```

[↑ Back to docs](darts_h_docs.md)

### `int`

```
  bool          no_delete_;
  int           error_;
  int (*progress_func_)(size_t, size_t);
```

[↑ Back to docs](darts_h_docs.md)


## K

### `Kudo`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)

### `key`

```
class Length {
 public: size_t operator()(const T *key) const
  { size_t i; for (i = 0; key[i] != (T)0; ++i) {} return i; }
```

[↑ Back to docs](darts_h_docs.md)

### `key_`

```
  size_t        alloc_size_;
  node_type_    **key_;
  size_t        key_size_;
```

[↑ Back to docs](darts_h_docs.md)

### `key_pos`

```
                      size_t &node_pos,
                      size_t &key_pos,
                      size_t len = 0) {
```

[↑ Back to docs](darts_h_docs.md)

### `key_size`

```
  node_type_    **key_;
  size_t        key_size_;
  size_t        *length_;
```

[↑ Back to docs](darts_h_docs.md)

### `key_size_`

```
  node_type_    **key_;
  size_t        key_size_;
  size_t        *length_;
```

[↑ Back to docs](darts_h_docs.md)

### `key_type`

```
  typedef array_type_  value_type;
  typedef node_type_   key_type;
  typedef array_type_  result_type;  // for compatibility
```

[↑ Back to docs](darts_h_docs.md)


## L

### `Length`

```
template <class T>
class Length {
 public: size_t operator()(const T *key) const
```

[↑ Back to docs](darts_h_docs.md)

### `left`

```
    size_t     depth;
    size_t     left;
    size_t     right;
```

[↑ Back to docs](darts_h_docs.md)

### `len`

```
 public: size_t operator()(const char *key) const
  { return std::strlen(key); }
};
```

[↑ Back to docs](darts_h_docs.md)

### `length`

```
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_> >
class DoubleArrayImpl {
```

[↑ Back to docs](darts_h_docs.md)

### `length_`

```
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_> >
class DoubleArrayImpl {
```

[↑ Back to docs](darts_h_docs.md)

### `length_func_`

```
           class array_type_, class array_u_type_,
           class length_func_ = Length<node_type_> >
class DoubleArrayImpl {
```

[↑ Back to docs](darts_h_docs.md)

### `long`

```
#define SH(p)((unsigned short)(unsigned char)((p)[0]) | ((unsigned short)(unsigned char)((p)[1]) << 8))
#define LG(p)((unsigned long)(SH(p)) |((unsign...
```

[↑ Back to docs](darts_h_docs.md)


## M

### `MeCab`

```

namespace MeCab {

```

[↑ Back to docs](darts_h_docs.md)

### `mode`

```
  int open(const char *file,
           const char *mode = "rb",
           size_t offset = 0,
```

[↑ Back to docs](darts_h_docs.md)


## N

### `namespace`

```
#ifdef HAVE_ZLIB_H
namespace zlib {
#include <zlib.h>
```

[↑ Back to docs](darts_h_docs.md)

### `new`

```
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp = new T[l];
  for (size_t i = 0; i < n; ++i) tmp[i] = ptr[i];
```

[↑ Back to docs](darts_h_docs.md)

### `new_siblings`

```
    for (size_t i = 0; i < siblings.size(); ++i) {
      std::vector <node_t> new_siblings;

```

[↑ Back to docs](darts_h_docs.md)

### `new_size`

```

  size_t resize(const size_t new_size) {
    unit_t tmp;
```

[↑ Back to docs](darts_h_docs.md)

### `next`

```
  size_t        progress_;
  size_t        next_check_pos_;
  bool          no_delete_;
```

[↑ Back to docs](darts_h_docs.md)

### `next_check_pos`

```
  size_t        progress_;
  size_t        next_check_pos_;
  bool          no_delete_;
```

[↑ Back to docs](darts_h_docs.md)

### `next_check_pos_`

```
  size_t        progress_;
  size_t        next_check_pos_;
  bool          no_delete_;
```

[↑ Back to docs](darts_h_docs.md)

### `no_delete_`

```
  size_t        next_check_pos_;
  bool          no_delete_;
  int           error_;
```

[↑ Back to docs](darts_h_docs.md)

### `node`

```

template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
```

[↑ Back to docs](darts_h_docs.md)

### `node_pos`

```
                               size_t len = 0,
                               size_t node_pos = 0) {
    result = exactMatchSearch<T>(key, len, node_p...
```

[↑ Back to docs](darts_h_docs.md)

### `node_t`

```

template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
```

[↑ Back to docs](darts_h_docs.md)

### `node_type_`

```

template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
```

[↑ Back to docs](darts_h_docs.md)

### `node_u_type_`

```

template  <class node_type_,  class node_u_type_,
           class array_type_, class array_u_type_,
```

[↑ Back to docs](darts_h_docs.md)

### `non`

```
    size_t pos   = _max((size_t)siblings[0].code + 1, next_check_pos_) - 1;
    size_t nonzero_num = 0;
    int    first = 0;
```

[↑ Back to docs](darts_h_docs.md)

### `nonzero_num`

```
    size_t pos   = _max((size_t)siblings[0].code + 1, next_check_pos_) - 1;
    size_t nonzero_num = 0;
    int    first = 0;
```

[↑ Back to docs](darts_h_docs.md)

### `nonzero_size`

```

  size_t nonzero_size() const {
    size_t result = 0;
```

[↑ Back to docs](darts_h_docs.md)

### `num`

```
    size_t pos   = _max((size_t)siblings[0].code + 1, next_check_pos_) - 1;
    size_t nonzero_num = 0;
    int    first = 0;
```

[↑ Back to docs](darts_h_docs.md)


## O

### `offset`

```
           const char *mode = "rb",
           size_t offset = 0,
           size_t size = 0) {
```

[↑ Back to docs](darts_h_docs.md)

### `open`

```

  int open(const char *file,
           const char *mode = "rb",
```

[↑ Back to docs](darts_h_docs.md)

### `operator`

```
class Length {
 public: size_t operator()(const T *key) const
  { size_t i; for (i = 0; key[i] != (T)0; ++i) {} return i; }
```

[↑ Back to docs](darts_h_docs.md)

### `org`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)


## P

### `parent`

```

  size_t fetch(const node_t &parent, std::vector <node_t> &siblings) {
    if (error_ < 0) return 0;
```

[↑ Back to docs](darts_h_docs.md)

### `percentage`

```
    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greate...
```

[↑ Back to docs](darts_h_docs.md)

### `pos`

```
  size_t        progress_;
  size_t        next_check_pos_;
  bool          no_delete_;
```

[↑ Back to docs](darts_h_docs.md)

### `prev`

```

    array_u_type_ prev = 0;

```

[↑ Back to docs](darts_h_docs.md)

### `private`

```
class DoubleArrayImpl {
 private:

```

[↑ Back to docs](darts_h_docs.md)

### `progress_`

```
  array_type_   *value_;
  size_t        progress_;
  size_t        next_check_pos_;
```

[↑ Back to docs](darts_h_docs.md)

### `progress_func`

```
  int           error_;
  int (*progress_func_)(size_t, size_t);

```

[↑ Back to docs](darts_h_docs.md)

### `progress_func_`

```
  int           error_;
  int (*progress_func_)(size_t, size_t);

```

[↑ Back to docs](darts_h_docs.md)

### `ptr`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)

### `public`

```
class Length {
 public: size_t operator()(const T *key) const
  { size_t i; for (i = 0; key[i] != (T)0; ++i) {} return i; }
```

[↑ Back to docs](darts_h_docs.md)

### `push_back`

```

        siblings.push_back(tmp_node);
      }
```

[↑ Back to docs](darts_h_docs.md)


## R

### `reinterpret_cast`

```

      const node_u_type_ *tmp = reinterpret_cast<node_u_type_ *>(key_[i]);

```

[↑ Back to docs](darts_h_docs.md)

### `resize`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)

### `result`

```
  typedef node_type_   key_type;
  typedef array_type_  result_type;  // for compatibility

```

[↑ Back to docs](darts_h_docs.md)

### `result_len`

```
                            T* result,
                            size_t result_len,
                            size_t len = 0,
```

[↑ Back to docs](darts_h_docs.md)

### `result_pair_type`

```

  struct result_pair_type {
    value_type value;
```

[↑ Back to docs](darts_h_docs.md)

### `result_type`

```
  typedef node_type_   key_type;
  typedef array_type_  result_type;  // for compatibility

```

[↑ Back to docs](darts_h_docs.md)

### `return`

```

template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
```

[↑ Back to docs](darts_h_docs.md)

### `right`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)

### `root_node`

```

    node_t root_node;
    root_node.left  = 0;
```

[↑ Back to docs](darts_h_docs.md)


## S

### `SEEK_END`

```
    if (!size) {
      if (std::fseek(fp, 0L,     SEEK_END) != 0) return -1;
      size = std::ftell(fp);
```

[↑ Back to docs](darts_h_docs.md)

### `SEEK_SET`

```
    if (!fp) return -1;
    if (std::fseek(fp, offset, SEEK_SET) != 0) return -1;

```

[↑ Back to docs](darts_h_docs.md)

### `Simple`

```

    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
```

[↑ Back to docs](darts_h_docs.md)

### `System`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `save`

```

  int save(const char *file,
           const char *mode = "wb",
```

[↑ Back to docs](darts_h_docs.md)

### `set_array`

```

  void set_array(void *ptr, size_t size = 0) {
    clear();
```

[↑ Back to docs](darts_h_docs.md)

### `set_result`

```

  void set_result(value_type& x, value_type r, size_t) {
    x = r;
```

[↑ Back to docs](darts_h_docs.md)

### `short`

```
}
#define SH(p)((unsigned short)(unsigned char)((p)[0]) | ((unsigned short)(unsigned char)((p)[1]) << 8))
#define LG(p)((unsigned long)(SH(p)) |((unsi...
```

[↑ Back to docs](darts_h_docs.md)

### `siblings`

```

  size_t fetch(const node_t &parent, std::vector <node_t> &siblings) {
    if (error_ < 0) return 0;
```

[↑ Back to docs](darts_h_docs.md)

### `size`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)

### `size_`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)

### `size_t`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)

### `sizeof`

```

  size_t unit_size()  const { return sizeof(unit_t); }
  size_t size()       const { return size_; }
```

[↑ Back to docs](darts_h_docs.md)

### `some`

```
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greater than some constant
    // val...
```

[↑ Back to docs](darts_h_docs.md)

### `static_cast`

```
    used_  = _resize(used_, alloc_size_, new_size,
                     static_cast<unsigned char>(0));
    alloc_size_ = new_size;
```

[↑ Back to docs](darts_h_docs.md)

### `std`

```
#include <cstring>
#include <cstdio>

```

[↑ Back to docs](darts_h_docs.md)

### `strlen`

```
 public: size_t operator()(const char *key) const
  { return std::strlen(key); }
};
```

[↑ Back to docs](darts_h_docs.md)

### `struct`

```

  struct node_t {
    array_u_type_ code;
```

[↑ Back to docs](darts_h_docs.md)


## T

### `T`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `Taku`

```

  Copyright(C) 2001-2007 Taku Kudo <taku@chasen.org>
*/
```

[↑ Back to docs](darts_h_docs.md)

### `Trie`

```
/*
  Darts -- Double-ARray Trie System

```

[↑ Back to docs](darts_h_docs.md)

### `taku`

```

  $Id: darts.h 173 2009-04-18 08:10:57Z taku-ku $;

```

[↑ Back to docs](darts_h_docs.md)

### `template`

```

template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
```

[↑ Back to docs](darts_h_docs.md)

### `than`

```
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greater than some constant
    // val...
```

[↑ Back to docs](darts_h_docs.md)

### `the`

```
    // -- Simple heuristics --
    // if the percentage of non-empty contents in check between the index
    // 'next_check_pos' and 'check' is greate...
```

[↑ Back to docs](darts_h_docs.md)

### `tmp`

```
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp = new T[l];
  for (size_t i = 0; i < n; ++i) tmp[i] = ptr[i];
```

[↑ Back to docs](darts_h_docs.md)

### `tmp_node`

```
      if (cur != prev || siblings.empty()) {
        node_t tmp_node;
        tmp_node.depth = parent.depth + 1;
```

[↑ Back to docs](darts_h_docs.md)

### `total_size`

```
  size_t size()       const { return size_; }
  size_t total_size() const { return size_ * sizeof(unit_t); }

```

[↑ Back to docs](darts_h_docs.md)

### `traverse`

```

  value_type traverse(const key_type *key,
                      size_t &node_pos,
```

[↑ Back to docs](darts_h_docs.md)

### `true`

```

    while (true) {
   next:
```

[↑ Back to docs](darts_h_docs.md)

### `typedef`

```

  typedef array_type_  value_type;
  typedef node_type_   key_type;
```

[↑ Back to docs](darts_h_docs.md)


## U

### `unit_size`

```

  size_t unit_size()  const { return sizeof(unit_t); }
  size_t size()       const { return size_; }
```

[↑ Back to docs](darts_h_docs.md)

### `unit_t`

```

  struct unit_t {
    array_type_   base;
```

[↑ Back to docs](darts_h_docs.md)

### `unsigned`

```
}
#define SH(p)((unsigned short)(unsigned char)((p)[0]) | ((unsigned short)(unsigned char)((p)[1]) << 8))
#define LG(p)((unsigned long)(SH(p)) |((unsi...
```

[↑ Back to docs](darts_h_docs.md)

### `used_`

```
  unit_t        *array_;
  unsigned char *used_;
  size_t        size_;
```

[↑ Back to docs](darts_h_docs.md)


## V

### `value`

```
  size_t        *length_;
  array_type_   *value_;
  size_t        progress_;
```

[↑ Back to docs](darts_h_docs.md)

### `value_`

```
  size_t        *length_;
  array_type_   *value_;
  size_t        progress_;
```

[↑ Back to docs](darts_h_docs.md)

### `value_type`

```

  typedef array_type_  value_type;
  typedef node_type_   key_type;
```

[↑ Back to docs](darts_h_docs.md)

### `vector`

```
#define DARTS_VERSION "0.31"
#include <vector>
#include <cstring>
```

[↑ Back to docs](darts_h_docs.md)

### `void`

```

  void set_result(value_type& x, value_type r, size_t) {
    x = r;
```

[↑ Back to docs](darts_h_docs.md)


## W

### `while`

```

    while (true) {
   next:
```

[↑ Back to docs](darts_h_docs.md)

### `written`

```
    // value(e.g. 0.9),
    // new 'next_check_pos' index is written by 'check'.
    if (1.0 * nonzero_num/(pos - next_check_pos_ + 1) >= 0.95)
```

[↑ Back to docs](darts_h_docs.md)


## Z

### `zlib`

```
#ifdef HAVE_ZLIB_H
namespace zlib {
#include <zlib.h>
```

[↑ Back to docs](darts_h_docs.md)


## _

### `_max`

```

template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
```

[↑ Back to docs](darts_h_docs.md)

### `_resize`

```
template <class T> inline T _max(T x, T y) { return(x > y) ? x : y; }
template <class T> inline T* _resize(T* ptr, size_t n, size_t l, T v) {
  T *tmp...
```

[↑ Back to docs](darts_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
