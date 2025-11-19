# Keywords Index: dictionary_rewriter.h

**Source:** `third_party/ijma/src/libmecab/dictionary_rewriter.h`
**Total Keywords:** 72

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## B

### `bool`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `cache_`

```
  RewriteRules right_rewrite_;
  std::map<std::string, FeatureSet> cache_;

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `char`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `class`

```

class Iconv;

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `clear`

```
            Iconv *iconv = 0);
  void clear();
  bool rewrite(const std::string &feature,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `common`

```
#include <map>
#include "common.h"
#include "mecab.h"
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `const`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## D

### `DictionaryRewriter`

```

class DictionaryRewriter {
 private:
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `define`

```
#ifndef MECAB_DICTIONARY_REWRITER_H
#define MECAB_DICTIONARY_REWRITER_H

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `dictionary_rewriter`

```
//
//  $Id: dictionary_rewriter.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `dpat_`

```
  std::vector<std::string> spat_;
  std::vector<std::string> dpat_;
 public:
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `dst`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## E

### `endif`

```
}
#endif

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## F

### `FeatureSet`

```

struct FeatureSet {
  std::string ufeature;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `feature`

```
struct FeatureSet {
  std::string ufeature;
  std::string lfeature;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `filename`

```
 public:
  bool open(const char *filename,
            Iconv *iconv = 0);
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `freelist`

```
#include "mecab.h"
#include "freelist.h"

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## I

### `Iconv`

```

class Iconv;

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `iconv`

```
  bool open(const char *filename,
            Iconv *iconv = 0);
  void clear();
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_REWRITER_H
#define MECAB_DICTIONARY_REWRITER_H
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `include`

```

#include <vector>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `input`

```
  bool rewrite(size_t size,
               const char **input,
               std::string *output) const;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `int`

```
  void clear() { rewrite_.clear(); }
  int id(const char *key) const;
};
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `key`

```
  void clear() { rewrite_.clear(); }
  int id(const char *key) const;
};
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## L

### `left_rewrite_`

```
  RewriteRules unigram_rewrite_;
  RewriteRules left_rewrite_;
  RewriteRules right_rewrite_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `lfeature`

```
  std::string ufeature;
  std::string lfeature;
  std::string rfeature;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## M

### `MECAB_DICTIONARY_REWRITER_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_REWRITER_H
#define MECAB_DICTIONARY_REWRITER_H
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `map`

```
#include <string>
#include <map>
#include "common.h"
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `mecab`

```
#include "common.h"
#include "mecab.h"
#include "freelist.h"
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## O

### `open`

```
 public:
  bool open(const char *filename,
            Iconv *iconv = 0);
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `output`

```
               const char **input,
               std::string *output) const;
};
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## P

### `POSIDGenerator`

```

class POSIDGenerator {
 private:
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `private`

```
class RewritePattern {
 private:
  std::vector<std::string> spat_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `public`

```
  std::vector<std::string> dpat_;
 public:
  bool set_pattern(const char *src, const char *dst);
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## R

### `RewritePattern`

```

class RewritePattern {
 private:
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `RewriteRules`

```

class RewriteRules: public std::vector<RewritePattern> {
 public:
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `rewrite`

```
//
//  $Id: dictionary_rewriter.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `rewrite2`

```

  bool rewrite2(const std::string &feature,
                std::string *ufeature,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `rewrite_`

```
 private:
  RewriteRules unigram_rewrite_;
  RewriteRules left_rewrite_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `rfeature`

```
  std::string lfeature;
  std::string rfeature;
};
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `right_rewrite_`

```
  RewriteRules left_rewrite_;
  RewriteRules right_rewrite_;
  std::map<std::string, FeatureSet> cache_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `set_pattern`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `size`

```
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
               const char **input,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `size_t`

```
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
               const char **input,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `spat_`

```
 private:
  std::vector<std::string> spat_;
  std::vector<std::string> dpat_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `src`

```
 public:
  bool set_pattern(const char *src, const char *dst);
  bool rewrite(size_t size,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `std`

```
 private:
  std::vector<std::string> spat_;
  std::vector<std::string> dpat_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `string`

```
#include <vector>
#include <string>
#include <map>
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `struct`

```

struct FeatureSet {
  std::string ufeature;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_DICTIONARY_...
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `taku`

```
//
//  $Id: dictionary_rewriter.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## U

### `ufeature`

```
struct FeatureSet {
  std::string ufeature;
  std::string lfeature;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `unigram_rewrite_`

```
 private:
  RewriteRules unigram_rewrite_;
  RewriteRules left_rewrite_;
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## V

### `vector`

```

#include <vector>
#include <string>
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)

### `void`

```
            Iconv *iconv = 0);
  void clear();
  bool rewrite(const std::string &feature,
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_rewriter_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
