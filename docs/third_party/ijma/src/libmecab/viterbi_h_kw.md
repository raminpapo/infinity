# Keywords Index: viterbi.h

**Source:** `third_party/ijma/src/libmecab/viterbi.h`
**Total Keywords:** 95

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `all_morphs`

```

  bool  all_morphs() const;
  void  set_all_morphs(bool all_morphs);
```

[↑ Back to docs](viterbi_h_docs.md)

### `analyze`

```

  bool (Viterbi::*analyze_)(const char *, size_t);
  bool (Viterbi::*connect_)(size_t, Node *);
```

[↑ Back to docs](viterbi_h_docs.md)

### `analyze_`

```

  bool (Viterbi::*analyze_)(const char *, size_t);
  bool (Viterbi::*connect_)(size_t, Node *);
```

[↑ Back to docs](viterbi_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)


## B

### `begin_`

```
  Node*                bosNode_;
  const char*          begin_;
  const char*          end_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `begin_node_list_`

```
  std::vector<Node *>  end_node_list_;
  std::vector<Node *>  begin_node_list_;
  std::vector<char>    sentence_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `bool`

```
  double               Z_;
  bool                 copy_sentence_;
  bool                 partial_;
```

[↑ Back to docs](viterbi_h_docs.md)


## C

### `Connector`

```
class Param;
class Connector;

```

[↑ Back to docs](viterbi_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `char`

```
  Node*                bosNode_;
  const char*          begin_;
  const char*          end_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)

### `class`

```

class Param;
class Connector;
```

[↑ Back to docs](viterbi_h_docs.md)

### `clear`

```
 public:
  void clear();
  bool open(const Param &param, Tokenizer *t, Connector *c);
```

[↑ Back to docs](viterbi_h_docs.md)

### `close`

```
  bool open(const Param &param, Tokenizer *t, Connector *c);
  void close();

```

[↑ Back to docs](viterbi_h_docs.md)

### `connect`

```
  Tokenizer*           tokenizer_;
  Connector*           connector_;
  Node*                eosNode_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `connect_`

```
  bool (Viterbi::*analyze_)(const char *, size_t);
  bool (Viterbi::*connect_)(size_t, Node *);
  Node *(Viterbi::*buildLattice_)();
```

[↑ Back to docs](viterbi_h_docs.md)

### `connector_`

```
  Tokenizer*           tokenizer_;
  Connector*           connector_;
  Node*                eosNode_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `const`

```
  Node*                bosNode_;
  const char*          begin_;
  const char*          end_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `constraint_buf_`

```
  std::vector<char>    sentence_;
  std::vector<char>    constraint_buf_;

```

[↑ Back to docs](viterbi_h_docs.md)

### `copy_sentence_`

```
  double               Z_;
  bool                 copy_sentence_;
  bool                 partial_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `cost_factor_`

```
  double               theta_;
  int                  cost_factor_;
  double               Z_;
```

[↑ Back to docs](viterbi_h_docs.md)


## D

### `define`

```
#ifndef MECAB_VITERBI_H
#define MECAB_VITERBI_H

```

[↑ Back to docs](viterbi_h_docs.md)

### `double`

```
  int                  level_;
  double               theta_;
  int                  cost_factor_;
```

[↑ Back to docs](viterbi_h_docs.md)


## E

### `end_`

```
  const char*          begin_;
  const char*          end_;
  int                  level_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `end_node_list_`

```
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
  std::vector<Node *>  begin_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](viterbi_h_docs.md)

### `explicit`

```

  explicit Viterbi();
  virtual ~Viterbi();
```

[↑ Back to docs](viterbi_h_docs.md)


## F

### `FreeList`

```
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `float`

```

  float theta() const { return theta_ * cost_factor_; }
  void set_theta(float theta) { theta_ = theta / cost_factor_; }
```

[↑ Back to docs](viterbi_h_docs.md)

### `forwardbackward`

```

  bool forwardbackward(const char *str, size_t len);
  bool viterbi(const char *str, size_t len);
```

[↑ Back to docs](viterbi_h_docs.md)

### `freelist`

```
#include "mecab.h"
#include "freelist.h"
#include "tokenizer.h"
```

[↑ Back to docs](viterbi_h_docs.md)


## I

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
#define MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `include`

```

#include <vector>
#include "mecab.h"
```

[↑ Back to docs](viterbi_h_docs.md)

### `inline`

```

  inline bool connect(size_t p, Node* n) {
    return(this->*connect_)(p, n);
```

[↑ Back to docs](viterbi_h_docs.md)

### `int`

```
  const char*          end_;
  int                  level_;
  double               theta_;
```

[↑ Back to docs](viterbi_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)


## L

### `lattice_level`

```

  int  lattice_level() const { return level_; }
  void  set_lattice_level(int level);
```

[↑ Back to docs](viterbi_h_docs.md)

### `len`

```

  bool forwardbackward(const char *str, size_t len);
  bool viterbi(const char *str, size_t len);
```

[↑ Back to docs](viterbi_h_docs.md)

### `level`

```
  const char*          end_;
  int                  level_;
  double               theta_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `level_`

```
  const char*          end_;
  int                  level_;
  double               theta_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `lookup`

```

  Node *lookup(size_t pos);

```

[↑ Back to docs](viterbi_h_docs.md)


## M

### `MECAB_VITERBI_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
#define MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `mecab`

```
#include <vector>
#include "mecab.h"
#include "freelist.h"
```

[↑ Back to docs](viterbi_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `Node`

```
  Connector*           connector_;
  Node*                eosNode_;
  Node*                bosNode_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](viterbi_h_docs.md)

### `node`

```
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
  std::vector<Node *>  begin_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)


## O

### `open`

```
  void clear();
  bool open(const Param &param, Tokenizer *t, Connector *c);
  void close();
```

[↑ Back to docs](viterbi_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)


## P

### `Param`

```

class Param;
class Connector;
```

[↑ Back to docs](viterbi_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `Path`

```
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `param`

```
  void clear();
  bool open(const Param &param, Tokenizer *t, Connector *c);
  void close();
```

[↑ Back to docs](viterbi_h_docs.md)

### `partial`

```
  bool                 copy_sentence_;
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `partial_`

```
  bool                 copy_sentence_;
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `path_freelist_`

```
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `pos`

```

  Node *lookup(size_t pos);

```

[↑ Back to docs](viterbi_h_docs.md)

### `private`

```
class Viterbi {
 private:
  Tokenizer*           tokenizer_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `public`

```

 public:
  void clear();
```

[↑ Back to docs](viterbi_h_docs.md)


## R

### `return`

```
  inline bool connect(size_t p, Node* n) {
    return(this->*connect_)(p, n);
  }
```

[↑ Back to docs](viterbi_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `scoped_ptr`

```
  bool                 partial_;
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `sen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)

### `sentence_`

```
  double               Z_;
  bool                 copy_sentence_;
  bool                 partial_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `set_all_morphs`

```
  bool  all_morphs() const;
  void  set_all_morphs(bool all_morphs);

```

[↑ Back to docs](viterbi_h_docs.md)

### `set_lattice_level`

```
  int  lattice_level() const { return level_; }
  void  set_lattice_level(int level);

```

[↑ Back to docs](viterbi_h_docs.md)

### `set_partial`

```
  bool partial() const { return partial_; }
  void set_partial(bool partial) { partial_ = partial; }

```

[↑ Back to docs](viterbi_h_docs.md)

### `set_theta`

```
  float theta() const { return theta_ * cost_factor_; }
  void set_theta(float theta) { theta_ = theta / cost_factor_; }

```

[↑ Back to docs](viterbi_h_docs.md)

### `size_t`

```

  bool (Viterbi::*analyze_)(const char *, size_t);
  bool (Viterbi::*connect_)(size_t, Node *);
```

[↑ Back to docs](viterbi_h_docs.md)

### `std`

```
  scoped_ptr<FreeList<Path> > path_freelist_;
  std::vector<Node *>  end_node_list_;
  std::vector<Node *>  begin_node_list_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `str`

```
  std::vector<char>    sentence_;
  std::vector<char>    constraint_buf_;

```

[↑ Back to docs](viterbi_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_VITERBI_H
```

[↑ Back to docs](viterbi_h_docs.md)

### `Tokenizer`

```
 private:
  Tokenizer*           tokenizer_;
  Connector*           connector_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `taku`

```
//
//  $Id: viterbi.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `theta`

```
  int                  level_;
  double               theta_;
  int                  cost_factor_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `theta_`

```
  int                  level_;
  double               theta_;
  int                  cost_factor_;
```

[↑ Back to docs](viterbi_h_docs.md)

### `this`

```
  inline bool connect(size_t p, Node* n) {
    return(this->*connect_)(p, n);
  }
```

[↑ Back to docs](viterbi_h_docs.md)

### `tokenizer`

```
#include "freelist.h"
#include "tokenizer.h"

```

[↑ Back to docs](viterbi_h_docs.md)

### `tokenizer_`

```
 private:
  Tokenizer*           tokenizer_;
  Connector*           connector_;
```

[↑ Back to docs](viterbi_h_docs.md)


## V

### `Viterbi`

```

class Viterbi {
 private:
```

[↑ Back to docs](viterbi_h_docs.md)

### `vector`

```

#include <vector>
#include "mecab.h"
```

[↑ Back to docs](viterbi_h_docs.md)

### `virtual`

```
  explicit Viterbi();
  virtual ~Viterbi();
};
```

[↑ Back to docs](viterbi_h_docs.md)

### `viterbi`

```
//
//  $Id: viterbi.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbi_h_docs.md)

### `void`

```
 public:
  void clear();
  bool open(const Param &param, Tokenizer *t, Connector *c);
```

[↑ Back to docs](viterbi_h_docs.md)


## W

### `what`

```

  whatlog what_;

```

[↑ Back to docs](viterbi_h_docs.md)

### `what_`

```

  whatlog what_;

```

[↑ Back to docs](viterbi_h_docs.md)

### `whatlog`

```

  whatlog what_;

```

[↑ Back to docs](viterbi_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
