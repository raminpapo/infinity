# Keywords Index: tokenizer.h

**Source:** `third_party/ijma/src/libmecab/tokenizer.h`
**Total Keywords:** 96

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `alloc`

```
  inline N *getNewNode() {
    N *node = node_freelist_.alloc();
    std::memset(node, 0, sizeof(N));
```

[↑ Back to docs](tokenizer_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)


## B

### `begin`

```

  N *lookup(const char *begin, const char *end);

```

[↑ Back to docs](tokenizer_h_docs.md)

### `bool`

```

  bool open(const Param &);
  void close();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `bos_feature_`

```
  Dictionary                             unkdic_;
  scoped_string                          bos_feature_;
  scoped_string                          unk_...
```

[↑ Back to docs](tokenizer_h_docs.md)


## C

### `CharInfo`

```
  DictionaryInfo                        *dictionary_info_;
  CharInfo                               space_;
  CharProperty                           p...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `CharProperty`

```
  CharInfo                               space_;
  CharProperty                           property_;
  size_t                                 max_grou...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `char`

```
#include "dictionary.h"
#include "char_property.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](tokenizer_h_docs.md)

### `char_property`

```
#include "dictionary.h"
#include "char_property.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](tokenizer_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_h_docs.md)

### `class`

```

class Param;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `clear`

```
  void close();
  void clear();

```

[↑ Back to docs](tokenizer_h_docs.md)

### `close`

```
  bool open(const Param &);
  void close();
  void clear();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `const`

```
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dicti...
```

[↑ Back to docs](tokenizer_h_docs.md)


## D

### `Dictionary`

```
 private:
  std::vector<Dictionary *>              dic_;
  Dictionary                             unkdic_;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `DictionaryInfo`

```
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<c...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `daresults_`

```
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dictionary::result_type>  daresults_;
  DictionaryInfo                   ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `define`

```
#ifndef MECAB_TOKENIZER_H
#define MECAB_TOKENIZER_H

```

[↑ Back to docs](tokenizer_h_docs.md)

### `dic_`

```
 private:
  std::vector<Dictionary *>              dic_;
  Dictionary                             unkdic_;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `dictionary`

```
#include "freelist.h"
#include "dictionary.h"
#include "char_property.h"
```

[↑ Back to docs](tokenizer_h_docs.md)

### `dictionary_info`

```
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<c...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `dictionary_info_`

```
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<c...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `dictionary_info_freelist_`

```
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<c...
```

[↑ Back to docs](tokenizer_h_docs.md)


## E

### `end`

```

  N *lookup(const char *begin, const char *end);

```

[↑ Back to docs](tokenizer_h_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](tokenizer_h_docs.md)

### `explicit`

```

  explicit TokenizerImpl();
  virtual ~TokenizerImpl() { this->close(); }
```

[↑ Back to docs](tokenizer_h_docs.md)


## F

### `FreeList`

```
  scoped_string                          unk_feature_;
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>            ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `freelist`

```
#include "mecab.h"
#include "freelist.h"
#include "dictionary.h"
```

[↑ Back to docs](tokenizer_h_docs.md)


## I

### `id_`

```
  size_t                                 max_grouping_size_;
  unsigned int                           id_;
  whatlog                                wh...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
#define MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `include`

```

#include "mecab.h"
#include "freelist.h"
```

[↑ Back to docs](tokenizer_h_docs.md)

### `inline`

```

  inline N *getNewNode() {
    N *node = node_freelist_.alloc();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `int`

```
  size_t                                 max_grouping_size_;
  unsigned int                           id_;
  whatlog                                wh...
```

[↑ Back to docs](tokenizer_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_h_docs.md)


## L

### `LearnerNode`

```
typedef TokenizerImpl<Node, Path>               Tokenizer;
typedef TokenizerImpl<LearnerNode, LearnerPath> LearnerTokenizer;
}
```

[↑ Back to docs](tokenizer_h_docs.md)

### `LearnerPath`

```
typedef TokenizerImpl<Node, Path>               Tokenizer;
typedef TokenizerImpl<LearnerNode, LearnerPath> LearnerTokenizer;
}
```

[↑ Back to docs](tokenizer_h_docs.md)

### `LearnerTokenizer`

```
typedef TokenizerImpl<Node, Path>               Tokenizer;
typedef TokenizerImpl<LearnerNode, LearnerPath> LearnerTokenizer;
}
```

[↑ Back to docs](tokenizer_h_docs.md)

### `lookup`

```

  N *lookup(const char *begin, const char *end);

```

[↑ Back to docs](tokenizer_h_docs.md)


## M

### `MECAB_TOKENIZER_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
#define MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `max_grouping_size_`

```
  CharProperty                           property_;
  size_t                                 max_grouping_size_;
  unsigned int                       ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `mecab`

```

#include "mecab.h"
#include "freelist.h"
```

[↑ Back to docs](tokenizer_h_docs.md)

### `memset`

```
    N *node = node_freelist_.alloc();
    std::memset(node, 0, sizeof(N));
    node->id = id_++;
```

[↑ Back to docs](tokenizer_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Node`

```

  inline N *getNewNode() {
    N *node = node_freelist_.alloc();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](tokenizer_h_docs.md)

### `node`

```
  scoped_string                          unk_feature_;
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>            ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `node_freelist_`

```
  scoped_string                          unk_feature_;
  FreeList<N>                            node_freelist_;
  FreeList<DictionaryInfo>            ...
```

[↑ Back to docs](tokenizer_h_docs.md)


## O

### `open`

```

  bool open(const Param &);
  void close();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_h_docs.md)


## P

### `Param`

```

class Param;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Path`

```

typedef TokenizerImpl<Node, Path>               Tokenizer;
typedef TokenizerImpl<LearnerNode, LearnerPath> LearnerTokenizer;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `pair`

```
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dicti...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `private`

```
class TokenizerImpl {
 private:
  std::vector<Dictionary *>              dic_;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `property_`

```
  CharInfo                               space_;
  CharProperty                           property_;
  size_t                                 max_grou...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `public`

```

 public:

```

[↑ Back to docs](tokenizer_h_docs.md)


## R

### `result_type`

```
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dictionary::result_type>  daresults_;
  DictionaryInfo                   ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `return`

```
    node->id = id_++;
    return node;
  }
```

[↑ Back to docs](tokenizer_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `scoped_array`

```
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dictionary::result_type>  daresults_;
  DictionaryInfo                   ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `scoped_ptr`

```
#include "char_property.h"
#include "scoped_ptr.h"

```

[↑ Back to docs](tokenizer_h_docs.md)

### `scoped_string`

```
  Dictionary                             unkdic_;
  scoped_string                          bos_feature_;
  scoped_string                          unk_...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `size_t`

```
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dicti...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `sizeof`

```
    N *node = node_freelist_.alloc();
    std::memset(node, 0, sizeof(N));
    node->id = id_++;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `space_`

```
  DictionaryInfo                        *dictionary_info_;
  CharInfo                               space_;
  CharProperty                           p...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `std`

```
 private:
  std::vector<Dictionary *>              dic_;
  Dictionary                             unkdic_;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `str`

```
  Dictionary                             unkdic_;
  scoped_string                          bos_feature_;
  scoped_string                          unk_...
```

[↑ Back to docs](tokenizer_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Token`

```
template <typename N, typename P>
class TokenizerImpl {
 private:
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Tokenizer`

```
template <typename N, typename P>
class TokenizerImpl {
 private:
```

[↑ Back to docs](tokenizer_h_docs.md)

### `TokenizerImpl`

```
template <typename N, typename P>
class TokenizerImpl {
 private:
```

[↑ Back to docs](tokenizer_h_docs.md)

### `taku`

```
//
//  $Id: tokenizer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `template`

```

template <typename N, typename P>
class TokenizerImpl {
```

[↑ Back to docs](tokenizer_h_docs.md)

### `this`

```
  explicit TokenizerImpl();
  virtual ~TokenizerImpl() { this->close(); }
};
```

[↑ Back to docs](tokenizer_h_docs.md)

### `tokenizer`

```
//
//  $Id: tokenizer.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_h_docs.md)

### `typedef`

```

typedef TokenizerImpl<Node, Path>               Tokenizer;
typedef TokenizerImpl<LearnerNode, LearnerPath> LearnerTokenizer;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `typename`

```

template <typename N, typename P>
class TokenizerImpl {
```

[↑ Back to docs](tokenizer_h_docs.md)


## U

### `unk_feature_`

```
  scoped_string                          bos_feature_;
  scoped_string                          unk_feature_;
  FreeList<N>                           ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `unk_tokens_`

```
  FreeList<DictionaryInfo>               dictionary_info_freelist_;
  std::vector<std::pair<const Token *, size_t> > unk_tokens_;
  scoped_array<Dicti...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `unkdic_`

```
  std::vector<Dictionary *>              dic_;
  Dictionary                             unkdic_;
  scoped_string                          bos_feature_...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `unsigned`

```
  size_t                                 max_grouping_size_;
  unsigned int                           id_;
  whatlog                                wh...
```

[↑ Back to docs](tokenizer_h_docs.md)


## V

### `vector`

```
 private:
  std::vector<Dictionary *>              dic_;
  Dictionary                             unkdic_;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `virtual`

```
  explicit TokenizerImpl();
  virtual ~TokenizerImpl() { this->close(); }
};
```

[↑ Back to docs](tokenizer_h_docs.md)

### `void`

```
  bool open(const Param &);
  void close();
  void clear();
```

[↑ Back to docs](tokenizer_h_docs.md)


## W

### `what`

```
  unsigned int                           id_;
  whatlog                                what_;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `what_`

```
  unsigned int                           id_;
  whatlog                                what_;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `whatlog`

```
  unsigned int                           id_;
  whatlog                                what_;

```

[↑ Back to docs](tokenizer_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
