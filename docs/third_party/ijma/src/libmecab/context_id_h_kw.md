# Keywords Index: context_id.h

**Source:** `third_party/ijma/src/libmecab/context_id.h`
**Total Keywords:** 62

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `add`

```
  void clear();
  void add(const char *l, const char *r);
  void addBOS(const char *l, const char *r);
```

[↑ Back to docs](context_id_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)


## B

### `bool`

```
  void addBOS(const char *l, const char *r);
  bool save(const char* lfile,
            const char* rfile);
```

[↑ Back to docs](context_id_h_docs.md)

### `build`

```
            const char* rfile);
  bool build();
  bool open(const char *lfile,
```

[↑ Back to docs](context_id_h_docs.md)


## C

### `ContextID`

```

class ContextID {
 private:
```

[↑ Back to docs](context_id_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_...
```

[↑ Back to docs](context_id_h_docs.md)

### `char`

```
  void clear();
  void add(const char *l, const char *r);
  void addBOS(const char *l, const char *r);
```

[↑ Back to docs](context_id_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_h_docs.md)

### `class`

```

class Param;
class Iconv;
```

[↑ Back to docs](context_id_h_docs.md)

### `clear`

```
 public:
  void clear();
  void add(const char *l, const char *r);
```

[↑ Back to docs](context_id_h_docs.md)

### `const`

```
  void clear();
  void add(const char *l, const char *r);
  void addBOS(const char *l, const char *r);
```

[↑ Back to docs](context_id_h_docs.md)

### `context_id`

```
//
//  $Id: context_id.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_h_docs.md)


## D

### `define`

```
#ifndef MECAB_CONTEXT_ID_H
#define MECAB_CONTEXT_ID_H

```

[↑ Back to docs](context_id_h_docs.md)


## E

### `endif`

```
}
#endif

```

[↑ Back to docs](context_id_h_docs.md)


## I

### `Iconv`

```
class Param;
class Iconv;

```

[↑ Back to docs](context_id_h_docs.md)

### `iconv`

```
            const char *rfile,
            Iconv *iconv = 0);
  int  lid(const char *l) const;
```

[↑ Back to docs](context_id_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_H
#define MECAB_CONTEXT_ID_H
```

[↑ Back to docs](context_id_h_docs.md)

### `include`

```

#include <map>
#include <string>
```

[↑ Back to docs](context_id_h_docs.md)

### `int`

```
 private:
  std::map<std::string, int>  left_;
  std::map<std::string, int>  right_;
```

[↑ Back to docs](context_id_h_docs.md)

### `is_valid`

```

  bool is_valid(size_t lid, size_t rid) {
    return (lid >= 0 && lid < left_size() &&
```

[↑ Back to docs](context_id_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_h_docs.md)


## L

### `left_`

```
 private:
  std::map<std::string, int>  left_;
  std::map<std::string, int>  right_;
```

[↑ Back to docs](context_id_h_docs.md)

### `left_bos_`

```
  std::map<std::string, int>  right_;
  std::string                 left_bos_;
  std::string                 right_bos_;
```

[↑ Back to docs](context_id_h_docs.md)

### `left_ids`

```

  const std::map<std::string, int>& left_ids()  const { return left_; }
  const std::map<std::string, int>& right_ids() const { return right_; }
```

[↑ Back to docs](context_id_h_docs.md)

### `left_size`

```

  size_t left_size() const { return left_.size(); }
  size_t right_size() const { return right_.size(); }
```

[↑ Back to docs](context_id_h_docs.md)

### `lfile`

```
  void addBOS(const char *l, const char *r);
  bool save(const char* lfile,
            const char* rfile);
```

[↑ Back to docs](context_id_h_docs.md)

### `lid`

```
            Iconv *iconv = 0);
  int  lid(const char *l) const;
  int  rid(const char *r) const;
```

[↑ Back to docs](context_id_h_docs.md)


## M

### `MECAB_CONTEXT_ID_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_H
#define MECAB_CONTEXT_ID_H
```

[↑ Back to docs](context_id_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](context_id_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_...
```

[↑ Back to docs](context_id_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](context_id_h_docs.md)


## O

### `open`

```
  bool build();
  bool open(const char *lfile,
            const char *rfile,
```

[↑ Back to docs](context_id_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_h_docs.md)


## P

### `Param`

```

class Param;
class Iconv;
```

[↑ Back to docs](context_id_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `private`

```
class ContextID {
 private:
  std::map<std::string, int>  left_;
```

[↑ Back to docs](context_id_h_docs.md)

### `public`

```

 public:
  void clear();
```

[↑ Back to docs](context_id_h_docs.md)


## R

### `return`

```

  size_t left_size() const { return left_.size(); }
  size_t right_size() const { return right_.size(); }
```

[↑ Back to docs](context_id_h_docs.md)

### `rfile`

```
  bool save(const char* lfile,
            const char* rfile);
  bool build();
```

[↑ Back to docs](context_id_h_docs.md)

### `rid`

```
  int  lid(const char *l) const;
  int  rid(const char *r) const;

```

[↑ Back to docs](context_id_h_docs.md)

### `right_`

```
  std::map<std::string, int>  left_;
  std::map<std::string, int>  right_;
  std::string                 left_bos_;
```

[↑ Back to docs](context_id_h_docs.md)

### `right_bos_`

```
  std::string                 left_bos_;
  std::string                 right_bos_;

```

[↑ Back to docs](context_id_h_docs.md)

### `right_ids`

```
  const std::map<std::string, int>& left_ids()  const { return left_; }
  const std::map<std::string, int>& right_ids() const { return right_; }

```

[↑ Back to docs](context_id_h_docs.md)

### `right_size`

```
  size_t left_size() const { return left_.size(); }
  size_t right_size() const { return right_.size(); }

```

[↑ Back to docs](context_id_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)

### `save`

```
  void addBOS(const char *l, const char *r);
  bool save(const char* lfile,
            const char* rfile);
```

[↑ Back to docs](context_id_h_docs.md)

### `size`

```

  size_t left_size() const { return left_.size(); }
  size_t right_size() const { return right_.size(); }
```

[↑ Back to docs](context_id_h_docs.md)

### `size_t`

```

  size_t left_size() const { return left_.size(); }
  size_t right_size() const { return right_.size(); }
```

[↑ Back to docs](context_id_h_docs.md)

### `std`

```
 private:
  std::map<std::string, int>  left_;
  std::map<std::string, int>  right_;
```

[↑ Back to docs](context_id_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](context_id_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](context_id_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_...
```

[↑ Back to docs](context_id_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_CONTEXT_ID_...
```

[↑ Back to docs](context_id_h_docs.md)

### `taku`

```
//
//  $Id: context_id.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](context_id_h_docs.md)


## V

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](context_id_h_docs.md)

### `void`

```
 public:
  void clear();
  void add(const char *l, const char *r);
```

[↑ Back to docs](context_id_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](context_id_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
