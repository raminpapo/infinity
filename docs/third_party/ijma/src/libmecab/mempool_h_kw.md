# Keywords Index: mempool.h

**Source:** `third_party/ijma/src/libmecab/mempool.h`
**Total Keywords:** 110

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)


## B

### `been`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `begin`

```
        pool__.lock();                                              \
        if (map->begin() == 0 && !map->open(file.c_str(), mode)) {  \
          ...
```

[↑ Back to docs](mempool_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `c_str`

```
#define MMAP_OPEN(type, map, file, mode) do {                                           \
    const jma::DictUnit* dict = jma::JMA_Dictionary::instanc...
```

[↑ Back to docs](mempool_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)

### `class`

```

template <typename _Key, typename _Value> class MemoryPool {
 private:
```

[↑ Back to docs](mempool_h_docs.md)

### `close`

```
            pool__.unlock();                                        \
            close();                                                \
          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `const`

```
#define MMAP_OPEN(type, map, file, mode) do {                                           \
    const jma::DictUnit* dict = jma::JMA_Dictionary::instanc...
```

[↑ Back to docs](mempool_h_docs.md)

### `const_iterator`

```
      std::cout << "rpool_.size(): " << rpool_.size() << std::endl;
      for(typename std::map<_Value*, std::pair<_Key, size_t> >::const_iterator it=...
```

[↑ Back to docs](mempool_h_docs.md)

### `count`

```
      m = it->second;
      rpool_[m].second++;  // reference count;
    }
```

[↑ Back to docs](mempool_h_docs.md)

### `cout`

```
  void debugPrint() const {
      std::cout << "MemoryPool::debugPrint()" << std::endl;
      std::cout << "rpool_.size(): " << rpool_.size() << std::...
```

[↑ Back to docs](mempool_h_docs.md)


## D

### `DictUnit`

```
#define MMAP_OPEN(type, map, file, mode) do {                                           \
    const jma::DictUnit* dict = jma::JMA_Dictionary::instanc...
```

[↑ Back to docs](mempool_h_docs.md)

### `define`

```
#ifndef MECAB_MEM_POOL_H
#define MECAB_MEM_POOL_H

```

[↑ Back to docs](mempool_h_docs.md)

### `delete`

```
        if (map->isArchive()) {                             \
            delete map;                                     \
        } else {          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `dict`

```
#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary

```

[↑ Back to docs](mempool_h_docs.md)


## E

### `else`

```
        map = new Mmap<type>(*dict);                                \
    } else {                                                        \
        Me...
```

[↑ Back to docs](mempool_h_docs.md)

### `end`

```
    for (typename std::map<_Key, _Value*>::iterator it = pool_.begin();
         it != pool_.end(); it++)
      delete it->second;
```

[↑ Back to docs](mempool_h_docs.md)

### `endif`

```

#endif
#endif
```

[↑ Back to docs](mempool_h_docs.md)

### `endl`

```
  void debugPrint() const {
      std::cout << "MemoryPool::debugPrint()" << std::endl;
      std::cout << "rpool_.size(): " << rpool_.size() << std::...
```

[↑ Back to docs](mempool_h_docs.md)

### `erase`

```
              pool_.find(it->second.first);
          pool_.erase(it2);
          rpool_.erase(it);
```

[↑ Back to docs](mempool_h_docs.md)

### `explicit`

```

  explicit MemoryPool() {}

```

[↑ Back to docs](mempool_h_docs.md)


## F

### `false`

```
            close();                                                \
            return false;                                           \
        } ...
```

[↑ Back to docs](mempool_h_docs.md)

### `file`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `find`

```

    typename std::map<_Key, _Value*>::iterator it = pool_.find(key);
    _Value* m = 0;
```

[↑ Back to docs](mempool_h_docs.md)

### `first`

```
          typename std::map<_Key, _Value*>::iterator it2 =
              pool_.find(it->second.first);
          pool_.erase(it2);
```

[↑ Back to docs](mempool_h_docs.md)

### `for`

```
    mutex_.lock();
    for (typename std::map<_Key, _Value*>::iterator it = pool_.begin();
         it != pool_.end(); it++)
```

[↑ Back to docs](mempool_h_docs.md)


## G

### `get`

```
#define MMAP_OPEN(type, map, file, mode) do {                                           \
    const jma::DictUnit* dict = jma::JMA_Dictionary::instanc...
```

[↑ Back to docs](mempool_h_docs.md)


## H

### `has`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
#define MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `include`

```

#include <map>
#include <iostream>
```

[↑ Back to docs](mempool_h_docs.md)

### `insert`

```
      m = new _Value;
      pool_.insert(std::make_pair(key, m));
      rpool_[m] = std::make_pair(key, static_cast<size_t>(1));
```

[↑ Back to docs](mempool_h_docs.md)

### `instance`

```
#define MMAP_OPEN(type, map, file, mode) do {                                           \
    const jma::DictUnit* dict = jma::JMA_Dictionary::instanc...
```

[↑ Back to docs](mempool_h_docs.md)

### `iostream`

```
#include <map>
#include <iostream>
#ifndef MECAB_WITHOUT_SHARE_DIC
```

[↑ Back to docs](mempool_h_docs.md)

### `it2`

```
        if (it->second.second == 0) {
          typename std::map<_Key, _Value*>::iterator it2 =
              pool_.find(it->second.first);
```

[↑ Back to docs](mempool_h_docs.md)

### `iterator`

```
    mutex_.lock();
    for (typename std::map<_Key, _Value*>::iterator it = pool_.begin();
         it != pool_.end(); it++)
```

[↑ Back to docs](mempool_h_docs.md)


## J

### `JMA_Dictionary`

```
#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary

```

[↑ Back to docs](mempool_h_docs.md)

### `JMA_UserDictionary`

```
#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary

```

[↑ Back to docs](mempool_h_docs.md)

### `jma`

```
#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary

```

[↑ Back to docs](mempool_h_docs.md)

### `jma_dictionary`

```
#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary

```

[↑ Back to docs](mempool_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)

### `key`

```
 public:
  typedef _Key   key_type;
  typedef _Value value_type;
```

[↑ Back to docs](mempool_h_docs.md)

### `key_type`

```
 public:
  typedef _Key   key_type;
  typedef _Value value_type;
```

[↑ Back to docs](mempool_h_docs.md)


## L

### `lock`

```
        map = pool__.get((file));                                   \
        pool__.lock();                                              \
        if...
```

[↑ Back to docs](mempool_h_docs.md)


## M

### `MECAB_MEM_POOL_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
#define MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `MECAB_WITHOUT_SHARE_DIC`

```
#include <iostream>
#ifndef MECAB_WITHOUT_SHARE_DIC

```

[↑ Back to docs](mempool_h_docs.md)

### `MMAP_CLOSE`

```

#define MMAP_CLOSE(type, map) do {                          \
    if (map) {                                              \
```

[↑ Back to docs](mempool_h_docs.md)

### `MMAP_OPEN`

```
// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file,...
```

[↑ Back to docs](mempool_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `MemoryPool`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `Mmap`

```
    if (dict) {                                                     \
        map = new Mmap<type>(*dict);                                \
    } else...
```

[↑ Back to docs](mempool_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `Mutex`

```
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;

```

[↑ Back to docs](mempool_h_docs.md)

### `make_pair`

```
      m = new _Value;
      pool_.insert(std::make_pair(key, m));
      rpool_[m] = std::make_pair(key, static_cast<size_t>(1));
```

[↑ Back to docs](mempool_h_docs.md)

### `map`

```

#include <map>
#include <iostream>
```

[↑ Back to docs](mempool_h_docs.md)

### `mempool`

```
//
//  $Id: mempool.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mempool_h_docs.md)

### `mode`

```
// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file,...
```

[↑ Back to docs](mempool_h_docs.md)

### `mutex`

```

#include "mutex.h"
#include "jma_dictionary.h" // JMA_Dictionary, JMA_UserDictionary
```

[↑ Back to docs](mempool_h_docs.md)

### `mutex_`

```
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;

```

[↑ Back to docs](mempool_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](mempool_h_docs.md)

### `new`

```
    if (dict) {                                                     \
        map = new Mmap<type>(*dict);                                \
    } else...
```

[↑ Back to docs](mempool_h_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)


## O

### `only`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `open`

```
        pool__.lock();                                              \
        if (map->begin() == 0 && !map->open(file.c_str(), mode)) {  \
          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `pair`

```
  std::map<_Key, _Value*> pool_;
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;
```

[↑ Back to docs](mempool_h_docs.md)

### `pool_`

```
    } else {                                                        \
        MemoryPool<std::string, Mmap<type> >& pool__ =              \
        ge...
```

[↑ Back to docs](mempool_h_docs.md)

### `pool__`

```
    } else {                                                        \
        MemoryPool<std::string, Mmap<type> >& pool__ =              \
        ge...
```

[↑ Back to docs](mempool_h_docs.md)

### `pooled`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `private`

```
template <typename _Key, typename _Value> class MemoryPool {
 private:
  std::map<_Key, _Value*> pool_;
```

[↑ Back to docs](mempool_h_docs.md)

### `public`

```

 public:
  typedef _Key   key_type;
```

[↑ Back to docs](mempool_h_docs.md)


## R

### `ref`

```
      m = it->second;
      rpool_[m].second++;  // reference count;
    }
```

[↑ Back to docs](mempool_h_docs.md)

### `reference`

```
      m = it->second;
      rpool_[m].second++;  // reference count;
    }
```

[↑ Back to docs](mempool_h_docs.md)

### `release`

```
            getMemoryPool<std::string, Mmap<type> >();      \
            pool__.release(map);                            \
        }                 ...
```

[↑ Back to docs](mempool_h_docs.md)

### `return`

```
            close();                                                \
            return false;                                           \
        } ...
```

[↑ Back to docs](mempool_h_docs.md)

### `rpool_`

```
  std::map<_Key, _Value*> pool_;
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;
```

[↑ Back to docs](mempool_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)

### `second`

```
         it != pool_.end(); it++)
      delete it->second;
    mutex_.unlock();
```

[↑ Back to docs](mempool_h_docs.md)

### `size`

```
  std::map<_Key, _Value*> pool_;
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;
```

[↑ Back to docs](mempool_h_docs.md)

### `size_t`

```
  std::map<_Key, _Value*> pool_;
  std::map<_Value*, std::pair<_Key, size_t> > rpool_;
  Mutex mutex_;
```

[↑ Back to docs](mempool_h_docs.md)

### `static`

```
      pool_.insert(std::make_pair(key, m));
      rpool_[m] = std::make_pair(key, static_cast<size_t>(1));
    } else {
```

[↑ Back to docs](mempool_h_docs.md)

### `static_cast`

```
      pool_.insert(std::make_pair(key, m));
      rpool_[m] = std::make_pair(key, static_cast<size_t>(1));
    } else {
```

[↑ Back to docs](mempool_h_docs.md)

### `std`

```
    } else {                                                        \
        MemoryPool<std::string, Mmap<type> >& pool__ =              \
        ge...
```

[↑ Back to docs](mempool_h_docs.md)

### `string`

```
    } else {                                                        \
        MemoryPool<std::string, Mmap<type> >& pool__ =              \
        ge...
```

[↑ Back to docs](mempool_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mempool_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MEM_POOL_H
```

[↑ Back to docs](mempool_h_docs.md)

### `taku`

```
//
//  $Id: mempool.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mempool_h_docs.md)

### `template`

```

template <typename _Key, typename _Value> class MemoryPool {
 private:
```

[↑ Back to docs](mempool_h_docs.md)

### `that`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `type`

```
// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file,...
```

[↑ Back to docs](mempool_h_docs.md)

### `typedef`

```
 public:
  typedef _Key   key_type;
  typedef _Value value_type;
```

[↑ Back to docs](mempool_h_docs.md)

### `typename`

```

template <typename _Key, typename _Value> class MemoryPool {
 private:
```

[↑ Back to docs](mempool_h_docs.md)


## U

### `unlock`

```
            WHAT << map->what();                                    \
            pool__.unlock();                                        \
          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `use`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)


## V

### `value_type`

```
  typedef _Key   key_type;
  typedef _Value value_type;

```

[↑ Back to docs](mempool_h_docs.md)

### `virtual`

```

  virtual ~MemoryPool() {
    mutex_.lock();
```

[↑ Back to docs](mempool_h_docs.md)

### `void`

```

  void lock() { mutex_.lock(); }
  void unlock() { mutex_.unlock(); }
```

[↑ Back to docs](mempool_h_docs.md)


## W

### `WHAT`

```
        if (map->begin() == 0 && !map->open(file.c_str(), mode)) {  \
            WHAT << map->what();                                    \
          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `what`

```
        if (map->begin() == 0 && !map->open(file.c_str(), mode)) {  \
            WHAT << map->what();                                    \
          ...
```

[↑ Back to docs](mempool_h_docs.md)

### `when`

```

// use MeCab::MemoryPool only when that file has not been pooled in jma::JMA_Dictionary and jma::JMA_UserDictionary
#define MMAP_OPEN(type, map, file...
```

[↑ Back to docs](mempool_h_docs.md)

### `while`

```
    }                                                               \
} while (0)

```

[↑ Back to docs](mempool_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mempool_h_docs.md)


## _

### `_Key`

```

template <typename _Key, typename _Value> class MemoryPool {
 private:
```

[↑ Back to docs](mempool_h_docs.md)

### `_Value`

```

template <typename _Key, typename _Value> class MemoryPool {
 private:
```

[↑ Back to docs](mempool_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
