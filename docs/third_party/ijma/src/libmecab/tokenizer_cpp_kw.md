# Keywords Index: tokenizer.cpp

**Source:** `third_party/ijma/src/libmecab/tokenizer.cpp`
**Total Keywords:** 182

---


## A

### `ADDUNKNWON`

```

#define ADDUNKNWON do {                                                 \
    const Token  *token = unk_tokens_[cinfo.default_type].first;        \
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `alloc`

```
  for (int i = static_cast<int>(dic_.size() - 1); i >= 0; --i) {
    DictionaryInfo *d = dictionary_info_freelist_.alloc();
    d->next = dictionary_i...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## B

### `BOS_KEY`

```
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
  bosNode->feature = bos_feature_.get();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `BUF_SIZE`

```
  if (!userdic.empty()) {
    char buf[BUF_SIZE];
    char *_dic[BUF_SIZE];
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `begin`

```
      newNode->char_type = cinfo.default_type;                          \
      newNode->surface = begin2;                                        \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `begin2`

```
      newNode->char_type = cinfo.default_type;                          \
      newNode->surface = begin2;                                        \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `begin3`

```
      newNode->surface = begin2;                                        \
      newNode->length = begin3 - begin2;                                \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `bnext`

```
      newNode->rlength = begin3 - begin;                                \
      newNode->bnext = resultNode;                                      \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `bool`

```
template Node* TokenizerImpl<Node, Path>::lookup(const char*, const char*);
template bool TokenizerImpl<Node, Path>::open(const Param &);
template Tok...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `bos`

```
N *TokenizerImpl<N, P>::getBOSNode() {
  N *bosNode = getNewNode();
  std::memset(bosNode, 0, sizeof(N));
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `bos_feature_`

```
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
  bosNode->feature = bos_feature_.get();
  bosNode->isbest = 1;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `break`

```
  for (size_t i = 1; i <= cinfo.length; ++i) {
    if (begin3 > end) break;
    if (begin3 == group_begin3) continue;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `buf`

```
  if (!userdic.empty()) {
    char buf[BUF_SIZE];
    char *_dic[BUF_SIZE];
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## C

### `CHECK_CLOSE_FALSE`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `CharInfo`

```

  space_ = property_.getCharInfo(0x20);  // ad-hoc

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "tokenizer.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `c_str`

```
  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
      << unkdic_.what();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cannot`

```
    Dictionary::result_type n = unkdic_.exactMatchSearch(key);
    CHECK_CLOSE_FALSE(n.value != -1) << "cannot find UNK category: " << key;
    const ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `category`

```
    Dictionary::result_type n = unkdic_.exactMatchSearch(key);
    CHECK_CLOSE_FALSE(n.value != -1) << "cannot find UNK category: " << key;
    const ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `char`

```
template Node* TokenizerImpl<Node, Path>::getEOSNode();
template Node* TokenizerImpl<Node, Path>::lookup(const char*, const char*);
template bool Toke...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `char_type`

```
      newNode->id = id_ - 1;                                            \
      newNode->char_type = cinfo.default_type;                          \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `charset`

```

  property_.set_charset(sysdic->charset());
  dic_.push_back(sysdic);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cinfo`

```
#define ADDUNKNWON do {                                                 \
    const Token  *token = unk_tokens_[cinfo.default_type].first;        \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `class`

```

template class TokenizerImpl<Node, Path>;
template class TokenizerImpl<LearnerNode, LearnerPath>;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `clear`

```
template TokenizerImpl<Node, Path>::TokenizerImpl();
template void TokenizerImpl<Node, Path>::clear();
template void TokenizerImpl<Node, Path>::close(...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `clen`

```
  size_t mblen = 0;
  size_t clen = 0;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `close`

```
template void TokenizerImpl<Node, Path>::clear();
template void TokenizerImpl<Node, Path>::close();
template const DictionaryInfo
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `common`

```
#include "param.h"
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `connector`

```
#include "viterbi.h"
#include "connector.h"
#include "param.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `const`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `const_cast`

```
  (*node)->wcost2  = token.wcost;
  (*node)->token   = const_cast<MeCab::Token *>(&token);
  (*node)->feature = dic.feature(token);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `const_iterator`

```

  for (std::vector<Dictionary *>::const_iterator it = dic_.begin();
       it != dic_.end(); ++it) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `continue`

```
    if (begin3 > end) break;
    if (begin3 == group_begin3) continue;
    clen = i;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cpp`

```
//
//  $Id: tokenizer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `create_filename`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## D

### `DEFAULT_MAX_GROUPING_SIZE`

```
  if (max_grouping_size_ == 0)
    max_grouping_size_ = DEFAULT_MAX_GROUPING_SIZE;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `DRESULT_SIZE`

```

#define DRESULT_SIZE 512

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Dictionary`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `DictionaryInfo`

```
template void TokenizerImpl<Node, Path>::close();
template const DictionaryInfo
*TokenizerImpl<Node, Path>::dictionary_info() const;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `daresults_`

```
    dictionary_info_freelist_(4),
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `darts`

```
#include "utils.h"
#include "darts.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `default_type`

```
#define ADDUNKNWON do {                                                 \
    const Token  *token = unk_tokens_[cinfo.default_type].first;        \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `define`

```

#define DRESULT_SIZE 512

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `delete`

```
       it != dic_.end(); ++it)
    delete *it;
  dic_.clear();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dic`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dic_`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dicdir`

```

  const std::string prefix = param.template get<std::string>("dicdir");

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dicrc`

```
  CHECK_CLOSE_FALSE(*bos_feature_ != '\0')
      << "bos-feature is undefined in dicrc";

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dictionary`

```
template const DictionaryInfo
*TokenizerImpl<Node, Path>::dictionary_info() const;
template Node* TokenizerImpl<Node, Path>::getBOSNode();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dictionary_info`

```
template const DictionaryInfo
*TokenizerImpl<Node, Path>::dictionary_info() const;
template Node* TokenizerImpl<Node, Path>::getBOSNode();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dictionary_info_`

```
    node_freelist_(NODE_FREELIST_SIZE),
    dictionary_info_freelist_(4),
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dictionary_info_freelist_`

```
    node_freelist_(NODE_FREELIST_SIZE),
    dictionary_info_freelist_(4),
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `dummy`

```
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
  bosNode->feature = bos_feature_.get();
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## E

### `empty`

```
  const std::string userdic = param.template get<std::string>("userdic");
  if (!userdic.empty()) {
    char buf[BUF_SIZE];
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `end`

```
template bool TokenizerImpl<LearnerNode, LearnerPath>::open(const Param &);
#endif

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `endif`

```
template bool TokenizerImpl<LearnerNode, LearnerPath>::open(const Param &);
#endif

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## F

### `fail`

```
    const char *tmp = begin3;
    CharInfo fail;
    begin3 = property_.seekToOtherType(begin3, end, cinfo,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `feature`

```
  (*node)->token   = const_cast<MeCab::Token *>(&token);
  (*node)->feature = dic.feature(token);
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `filename`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `find`

```
    Dictionary::result_type n = unkdic_.exactMatchSearch(key);
    CHECK_CLOSE_FALSE(n.value != -1) << "cannot find UNK category: " << key;
    const ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `first`

```
#define ADDUNKNWON do {                                                 \
    const Token  *token = unk_tokens_[cinfo.default_type].first;        \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `for`

```
    size_t n = tokenizeCSV(buf, _dic, sizeof(_dic));
    for (size_t i = 0; i < n; ++i) {
      Dictionary *d = new Dictionary;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `free`

```
TokenizerImpl<N, P>::TokenizerImpl():
    node_freelist_(NODE_FREELIST_SIZE),
    dictionary_info_freelist_(4),
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## G

### `get`

```
*TokenizerImpl<Node, Path>::dictionary_info() const;
template Node* TokenizerImpl<Node, Path>::getBOSNode();
template Node* TokenizerImpl<Node, Path>:...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `group`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `group_begin3`

```
  const char *begin3 = begin2 + mblen;
  const char *group_begin3 = 0;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `grouping`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## H

### `hoc`

```

  space_ = property_.getCharInfo(0x20);  // ad-hoc

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## I

### `id_`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "tokenizer.h"
#include "viterbi.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `incompatible`

```
      CHECK_CLOSE_FALSE(sysdic->isCompatible(*d))
          << "incompatible dictionary: " << _dic[i];
      dic_.push_back(d);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `inline`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `int`

```
  dictionary_info_freelist_.free();
  for (int i = static_cast<int>(dic_.size() - 1); i >= 0; --i) {
    DictionaryInfo *d = dictionary_info_freelist_...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `invoke`

```

  if (resultNode && !cinfo.invoke)  return resultNode;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `isbest`

```
  bosNode->feature = bos_feature_.get();
  bosNode->isbest = 1;
  bosNode->id = id_ - 1;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `iterator`

```

  for (std::vector<Dictionary *>::const_iterator it = dic_.begin();
       it != dic_.end(); ++it) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `key`

```
  for (size_t i = 0; i < property_.size(); ++i) {
    const char *key = property_.name(i);
    Dictionary::result_type n = unkdic_.exactMatchSearch(ke...
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## L

### `LearnerNode`

```
                           const Token &token,
                           LearnerNode **node) {
  (*node)->lcAttr  = token.lcAttr;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `LearnerPath`

```
template class TokenizerImpl<Node, Path>;
template class TokenizerImpl<LearnerNode, LearnerPath>;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `length`

```
      newNode->surface = begin2;                                        \
      newNode->length = begin3 - begin2;                                \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `lookup`

```
template Node* TokenizerImpl<Node, Path>::getEOSNode();
template Node* TokenizerImpl<Node, Path>::lookup(const char*, const char*);
template bool Toke...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `lsize`

```
    d->size = dic_[i]->size();
    d->lsize = dic_[i]->lsize();
    d->rsize = dic_[i]->rsize();
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## M

### `MECAB_BOS_NODE`

```
  bosNode->id = id_ - 1;
  bosNode->stat = MECAB_BOS_NODE;
  return bosNode;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `MECAB_EOS_NODE`

```
  N *eosNode = getBOSNode();  // same
  eosNode->stat = MECAB_EOS_NODE;
  return eosNode;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `MECAB_NOR_NODE`

```
        newNode->surface = begin2;
        newNode->stat = MECAB_NOR_NODE;
        newNode->char_type = cinfo.default_type;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `MECAB_UNK_NODE`

```
      newNode->bnext = resultNode;                                      \
      newNode->stat = MECAB_UNK_NODE;                                   \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `make_pair`

```
    size_t size  = unkdic_.token_size(n);
    unk_tokens_.push_back(std::make_pair(token, size));
  }
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `max`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `max_grouping_size_`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `mblen`

```
  N *resultNode = 0;
  size_t mblen = 0;
  size_t clen = 0;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `memset`

```
  N *bosNode = getNewNode();
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `mode`

```

  const char *mode = param.template get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `mutable`

```

  const char *mode = param.template get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## N

### `NODE_FREELIST_SIZE`

```
TokenizerImpl<N, P>::TokenizerImpl():
    node_freelist_(NODE_FREELIST_SIZE),
    dictionary_info_freelist_(4),
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "tokenizer.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Node`

```
                           const Token &token,
                           LearnerNode **node) {
  (*node)->lcAttr  = token.lcAttr;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `name`

```

namespace MeCab {

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `new`

```
    dictionary_info_freelist_(4),
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `next`

```
    DictionaryInfo *d = dictionary_info_freelist_.alloc();
    d->next = dictionary_info_;
    d->filename = dic_[i]->filename();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `node`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `node_freelist_`

```
TokenizerImpl<N, P>::TokenizerImpl():
    node_freelist_(NODE_FREELIST_SIZE),
    dictionary_info_freelist_(4),
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## O

### `open`

```
template Node* TokenizerImpl<Node, Path>::lookup(const char*, const char*);
template bool TokenizerImpl<Node, Path>::open(const Param &);
template Tok...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## P

### `Param`

```
template Node* TokenizerImpl<Node, Path>::lookup(const char*, const char*);
template bool TokenizerImpl<Node, Path>::open(const Param &);
template Tok...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Path`

```

template class TokenizerImpl<Node, Path>;
template class TokenizerImpl<LearnerNode, LearnerPath>;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `param`

```
#include "connector.h"
#include "param.h"
#include "common.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `posid`

```
  (*node)->rcAttr  = token.rcAttr;
  (*node)->posid   = token.posid;
  (*node)->wcost2  = token.wcost;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `prefix`

```

  const std::string prefix = param.template get<std::string>("dicdir");

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `property_`

```
      << unkdic_.what();
  CHECK_CLOSE_FALSE(property_.open(param)) << property_.what();

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `push_back`

```
  property_.set_charset(sysdic->charset());
  dic_.push_back(sysdic);

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## R

### `read_node_info`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `reset`

```

  bos_feature_.reset_string(param.template get<std::string>("bos-feature"));

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `reset_string`

```

  bos_feature_.reset_string(param.template get<std::string>("bos-feature"));

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `result_type`

```
    dictionary_info_freelist_(4),
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `return`

```
  bosNode->stat = MECAB_BOS_NODE;
  return bosNode;
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `rlength`

```
      newNode->length = begin3 - begin2;                                \
      newNode->rlength = begin3 - begin;                                \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `rsize`

```
    d->lsize = dic_[i]->lsize();
    d->rsize = dic_[i]->rsize();
    d->type = dic_[i]->type();
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## S

### `SYS_DIC_FILE`

```
  CHECK_CLOSE_FALSE(sysdic->open
                    (create_filename(prefix, SYS_DIC_FILE).c_str(), mode))
      << sysdic->what();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `same`

```
N *TokenizerImpl<N, P>::getEOSNode() {
  N *eosNode = getBOSNode();  // same
  eosNode->stat = MECAB_EOS_NODE;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `scoped_ptr`

```
#include "darts.h"
#include "scoped_ptr.h"

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `second`

```
    const Token  *token = unk_tokens_[cinfo.default_type].first;        \
    size_t size   = unk_tokens_[cinfo.default_type].second;             \
  ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `set_charset`

```

  property_.set_charset(sysdic->charset());
  dic_.push_back(sysdic);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `size`

```
    daresults_(new Dictionary::result_type[DRESULT_SIZE]),
    dictionary_info_(0), max_grouping_size_(0), id_(0) {}

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `size_t`

```
    std::strncpy(buf, userdic.c_str(), sizeof(buf));
    size_t n = tokenizeCSV(buf, _dic, sizeof(_dic));
    for (size_t i = 0; i < n; ++i) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `sizeof`

```
  N *bosNode = getNewNode();
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `space_`

```

  space_ = property_.getCharInfo(0x20);  // ad-hoc

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `stat`

```
  bosNode->id = id_ - 1;
  bosNode->stat = MECAB_BOS_NODE;
  return bosNode;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `static_cast`

```
  dictionary_info_freelist_.free();
  for (int i = static_cast<int>(dic_.size() - 1); i >= 0; --i) {
    DictionaryInfo *d = dictionary_info_freelist_...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `std`

```
  N *bosNode = getNewNode();
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `string`

```

  const std::string prefix = param.template get<std::string>("dicdir");

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `strncpy`

```
    char *_dic[BUF_SIZE];
    std::strncpy(buf, userdic.c_str(), sizeof(buf));
    size_t n = tokenizeCSV(buf, _dic, sizeof(_dic));
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `surface`

```
  std::memset(bosNode, 0, sizeof(N));
  bosNode->surface = const_cast<const char *>(BOS_KEY);  // dummy
  bosNode->feature = bos_feature_.get();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `sysdic`

```

  Dictionary *sysdic = new Dictionary;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `system`

```
  CHECK_CLOSE_FALSE(sysdic->type() == 0)
      << "not a system dictionary: " << prefix;

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "tokenizer.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "tokenizer.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Token`

```
void inline read_node_info(const Dictionary &dic,
                           const Token &token,
                           LearnerNode **node) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `TokenizerImpl`

```

template class TokenizerImpl<Node, Path>;
template class TokenizerImpl<LearnerNode, LearnerPath>;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `taku`

```
//
//  $Id: tokenizer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `template`

```

template class TokenizerImpl<Node, Path>;
template class TokenizerImpl<LearnerNode, LearnerPath>;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `tmp`

```

  const std::string tmp = param.template get<std::string>("unk-feature");
  unk_feature_.reset(0);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `token`

```
//
//  $Id: tokenizer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `token_size`

```
    const Token *token = unkdic_.token(n);
    size_t size  = unkdic_.token_size(n);
    unk_tokens_.push_back(std::make_pair(token, size));
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `tokenizer`

```
//
//  $Id: tokenizer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `type`

```

template <typename N, typename P>
TokenizerImpl<N, P>::TokenizerImpl():
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `typename`

```

template <typename N, typename P>
TokenizerImpl<N, P>::TokenizerImpl():
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## U

### `UNK`

```
  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
      << unkdic_.what();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `UNK_DIC_FILE`

```
  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
      << unkdic_.what();
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `undef`

```
  CHECK_CLOSE_FALSE(*bos_feature_ != '\0')
      << "bos-feature is undefined in dicrc";

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `undefined`

```
  CHECK_CLOSE_FALSE(*bos_feature_ != '\0')
      << "bos-feature is undefined in dicrc";

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `unk`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `unk_feature_`

```
  const std::string tmp = param.template get<std::string>("unk-feature");
  unk_feature_.reset(0);
  if (!tmp.empty()) unk_feature_.reset_string(tmp);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `unk_tokens_`

```

  unk_tokens_.clear();
  for (size_t i = 0; i < property_.size(); ++i) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `unkdic_`

```

  CHECK_CLOSE_FALSE(unkdic_.open(create_filename
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `user`

```

  const std::string userdic = param.template get<std::string>("userdic");
  if (!userdic.empty()) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `userdic`

```

  const std::string userdic = param.template get<std::string>("userdic");
  if (!userdic.empty()) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `utils`

```
#include "common.h"
#include "utils.h"
#include "darts.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## V

### `value`

```
    Dictionary::result_type n = unkdic_.exactMatchSearch(key);
    CHECK_CLOSE_FALSE(n.value != -1) << "cannot find UNK category: " << key;
    const ...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `vector`

```

  for (std::vector<Dictionary *>::const_iterator it = dic_.begin();
       it != dic_.end(); ++it) {
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `version`

```
    d->type = dic_[i]->type();
    d->version = dic_[i]->version();
    dictionary_info_ = d;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `viterbi`

```
#include "tokenizer.h"
#include "viterbi.h"
#include "connector.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `void`

```

void inline read_node_info(const Dictionary &dic,
                           const Token &token,
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## W

### `wcost`

```
  (*node)->posid   = token.posid;
  (*node)->wcost2  = token.wcost;
  (*node)->token   = const_cast<MeCab::Token *>(&token);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `wcost2`

```
  (*node)->posid   = token.posid;
  (*node)->wcost2  = token.wcost;
  (*node)->token   = const_cast<MeCab::Token *>(&token);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `what`

```
                                 (prefix, UNK_DIC_FILE).c_str(), mode))
      << unkdic_.what();
  CHECK_CLOSE_FALSE(property_.open(param)) << propert...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `while`

```
      if (unk_feature_.get()) newNode->feature = unk_feature_.get();    \
      resultNode = newNode; } } while (0)

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## _

### `_dic`

```
    char buf[BUF_SIZE];
    char *_dic[BUF_SIZE];
    std::strncpy(buf, userdic.c_str(), sizeof(buf));
```

[↑ Back to docs](tokenizer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
