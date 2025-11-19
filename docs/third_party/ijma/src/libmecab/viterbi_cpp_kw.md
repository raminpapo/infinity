# Keywords Index: viterbi.cpp

**Source:** `third_party/ijma/src/libmecab/viterbi.cpp`
**Total Keywords:** 162

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `algorithm`

```
#include <cmath>
#include <algorithm>
#include "param.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `all`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `all_morphs`

```
  set_partial(param.get<bool>("partial"));
  set_all_morphs(param.get<bool>("all-morphs"));

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `allocate`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `alpha`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `analyze`

```
  connect_ = &Viterbi::connectNormal;
  analyze_ = &Viterbi::viterbi;
  if (level_ >= 1) {
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `analyze_`

```
  connect_ = &Viterbi::connectNormal;
  analyze_ = &Viterbi::viterbi;
  if (level_ >= 1) {
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)


## B

### `BUF_SIZE`

```
bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
  char *c1[64];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `back_inserter`

```
  std::vector<char *> lines;
  const size_t lsize = tokenize(str, "\n", std::back_inserter(lines), 0xffff);
  CHECK_FALSE(0xffff != lsize) << "too lon...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `begin_`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `begin_node_list`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `begin_node_list_`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `beta`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `bnext`

```
  for (int pos = 0;   pos <= static_cast<long>(len);  ++pos)
    for (Node *node = begin_node_list_[pos]; node; node = node->bnext)
      calc_alpha(n...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `bool`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `break`

```
      if (!connect(pos, eosNode_)) return 0;
      break;
    }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `buf1`

```
bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
  char *c1[64];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `buf2`

```
  char *c1[64];
  char buf2[BUF_SIZE];
  char *c2[64];
```

[↑ Back to docs](viterbi_cpp_docs.md)


## C

### `CHECK_FALSE`

```
  cost_factor_ = param.get<int>("cost-factor");
  CHECK_FALSE(cost_factor_ > 0) << "cost-factor is empty";

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Connector`

```

bool Viterbi::open(const Param &param, Tokenizer *t, Connector *c) {
  tokenizer_ = t;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `calc_alpha`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `calc_beta`

```

void calc_beta(Node *n, double beta) {
  n->beta = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `char`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `clear`

```

  clear();

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `close`

```

Viterbi::~Viterbi() { close(); }

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `cmath`

```
#include <cstring>
#include <cmath>
#include <algorithm>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `column`

```

  char* column[2];
  size_t pos = 1;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `common`

```
#include "viterbi.h"
#include "common.h"
#include "string_buffer.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `connect`

```
#include "string_buffer.h"
#include "connector.h"

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `connect_`

```
  level_ = level;
  connect_ = &Viterbi::connectNormal;
  analyze_ = &Viterbi::viterbi;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `connector`

```
#include "string_buffer.h"
#include "connector.h"

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `connector_`

```
  tokenizer_ = t;
  connector_ = c;

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `const`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `const_cast`

```

  *sentence = const_cast<const char*>(os.str());
  *len = pos - 1;  // remove the last ' '
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `constraint_buf_`

```
                              size_t *len) {
  constraint_buf_.resize(*len + 1);
  char *str = &constraint_buf_[0];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `copy_sentence_`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `cost`

```
    n->alpha = logsumexp(n->alpha,
                         -beta * path->cost + path->lnode->alpha,
                         path == n->lpath);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `cost_factor_`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `cpp`

```
//
//  $Id: viterbi.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `cstring`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <cmath>
```

[↑ Back to docs](viterbi_cpp_docs.md)


## D

### `define`

```
#include "viterbisub.h"
#define _VITERBI_WITH_ALL_PATH
#include "viterbisub.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `double`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)


## E

### `EOS`

```

  Z_ = begin_node_list_[len]->alpha;  // alpha of EOS

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `else`

```
        prev = n;
      } else {
        result = n;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `empty`

```
  cost_factor_ = param.get<int>("cost-factor");
  CHECK_FALSE(cost_factor_ > 0) << "cost-factor is empty";

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `end_`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `end_node_list`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `end_node_list_`

```
Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `enext`

```
  for (int pos = static_cast<long>(len); pos >= 0;    --pos)
    for (Node *node = end_node_list_[pos]; node; node = node->enext)
      calc_beta(node...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `exp`

```
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
                         -beta * path->cost + path->lnode->...
```

[↑ Back to docs](viterbi_cpp_docs.md)


## F

### `FreeList`

```
    if (!path_freelist_.get()) {
      path_freelist_.reset(new FreeList<Path>(PATH_FREELIST_SIZE));
    }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `factor`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `false`

```
    if (std::strcmp(c1[i], "*") != 0 &&
        std::strcmp(c1[i], c2[i]) != 0) return false;
  }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `feature`

```
      c->surface = column[0];
      c->feature = column[1];
      c->length  = len;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `for`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `forwardbackward`

```
  if (level_ >= 2) {
    analyze_ = &Viterbi::forwardbackward;
  }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `free`

```
  end_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
  path_freelist_.reset(0);

```

[↑ Back to docs](viterbi_cpp_docs.md)


## G

### `get`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)


## I

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <cmath>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `int`

```
  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
  CHECK_FALSE(cost_factor_ > 0) << "cost-fact...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `isbest`

```
  for (Node *prevNode; node->prev;) {
    node->isbest = 1;
    prevNode = node->prev;
```

[↑ Back to docs](viterbi_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_cpp_docs.md)


## L

### `last`

```
  *sentence = const_cast<const char*>(os.str());
  *len = pos - 1;  // remove the last ' '

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lattice`

```
  set_theta(param.get<double>("theta"));
  set_lattice_level(param.get<int>("lattice-level"));
  set_partial(param.get<bool>("partial"));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `len`

```

Node *Viterbi::analyze(const char *str, size_t len) {
  if (!partial_ && copy_sentence_) {
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `length`

```
  bosNode_->end_node_list = &end_node_list_[0];
  bosNode_->sentence_length = len;

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `level`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `level_`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lines`

```

  std::vector<char *> lines;
  const size_t lsize = tokenize(str, "\n", std::back_inserter(lines), 0xffff);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lnext`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lnode`

```
    n->alpha = logsumexp(n->alpha,
                         -beta * path->cost + path->lnode->alpha,
                         path == n->lpath);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `logsumexp`

```
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
                         -beta * path->cost + path->lnode->...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `long`

```
  end_node_list_[0]->alpha = 0.0;
  for (int pos = 0;   pos <= static_cast<long>(len);  ++pos)
    for (Node *node = begin_node_list_[pos]; node; node...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lookup`

```
    if (end_node_list_[pos]) {
      Node * rNode = tokenizer_->lookup(begin_ + pos, end_);
      rNode = filterNode(rNode, pos);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lpath`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `lsize`

```
  std::vector<char *> lines;
  const size_t lsize = tokenize(str, "\n", std::back_inserter(lines), 0xffff);
  CHECK_FALSE(0xffff != lsize) << "too lon...
```

[↑ Back to docs](viterbi_cpp_docs.md)


## M

### `MIN_INPUT_BUFFER_SIZE`

```

  begin_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
  end_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `memset`

```

  std::memset(&end_node_list_[0],   0,
              sizeof(end_node_list_[0]) * (len + 4));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `morphs`

```
  set_partial(param.get<bool>("partial"));
  set_all_morphs(param.get<bool>("all-morphs"));

```

[↑ Back to docs](viterbi_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Node`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `new`

```
    if (!path_freelist_.get()) {
      path_freelist_.reset(new FreeList<Path>(PATH_FREELIST_SIZE));
    }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `next`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `node`

```
    n->alpha = logsumexp(n->alpha,
                         -beta * path->cost + path->lnode->alpha,
                         path == n->lpath);
```

[↑ Back to docs](viterbi_cpp_docs.md)


## O

### `open`

```

bool Viterbi::open(const Param &param, Tokenizer *t, Connector *c) {
  tokenizer_ = t;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_cpp_docs.md)


## P

### `PATH_FREELIST_SIZE`

```
    if (!path_freelist_.get()) {
      path_freelist_.reset(new FreeList<Path>(PATH_FREELIST_SIZE));
    }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Param`

```

bool Viterbi::open(const Param &param, Tokenizer *t, Connector *c) {
  tokenizer_ = t;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Path`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `param`

```
#include <algorithm>
#include "param.h"
#include "viterbi.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `partial`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `partial_`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `partial_match`

```

bool partial_match(const char *f1, const char *f2) {
  char buf1[BUF_SIZE];
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `path`

```
  n->alpha = 0.0;
  for (Path *path = n->lpath; path; path = path->lnext)
    n->alpha = logsumexp(n->alpha,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `path_freelist_`

```
  end_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
  path_freelist_.reset(0);

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `pos`

```
  end_node_list_[0]->alpha = 0.0;
  for (int pos = 0;   pos <= static_cast<long>(len);  ++pos)
    for (Node *node = begin_node_list_[pos]; node; node...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `prev`

```

  Node *prev = bosNode_;
  const size_t len = static_cast<size_t>(end_ - begin_);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `prob`

```
    for (Node *node = begin_node_list_[pos]; node; node = node->bnext)
      node->prob = std::exp(node->alpha + node->beta - Z_);

```

[↑ Back to docs](viterbi_cpp_docs.md)


## R

### `remove`

```
  *sentence = const_cast<const char*>(os.str());
  *len = pos - 1;  // remove the last ' '

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `reserve`

```

  begin_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
  end_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `reset`

```
  end_node_list_.reserve(MIN_INPUT_BUFFER_SIZE);
  path_freelist_.reset(0);

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `resize`

```
  if (!partial_ && copy_sentence_) {
    sentence_.resize(len + 1);
    std::strncpy(&sentence_[0], str, len);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `result`

```
  Node *prev = 0;
  Node *result = 0;

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `return`

```
    if (std::strcmp(c1[i], "*") != 0 &&
        std::strcmp(c1[i], c2[i]) != 0) return false;
  }
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `rlength`

```
      c->length  = len;
      c->rlength = len + 1;
      c->bnext = 0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `rnext`

```
  n->beta = 0.0;
  for (Path *path = n->rpath; path; path = path->rnext)
    n->beta = logsumexp(n->beta,
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `rnode`

```
    n->beta = logsumexp(n->beta,
                        -beta * path->cost + path->rnode->beta,
                        path == n->rpath);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `rpath`

```
  n->beta = 0.0;
  for (Path *path = n->rpath; path; path = path->rnext)
    n->beta = logsumexp(n->beta,
```

[↑ Back to docs](viterbi_cpp_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `StringBuffer`

```
  sentence_.resize(*len + 1);
  StringBuffer os(&sentence_[0], *len + 1);
  os << ' ';
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `sentence`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `sentence_`

```

  copy_sentence_ = param.get<bool>("allocate-sentence");
  cost_factor_ = param.get<int>("cost-factor");
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `sentence_length`

```
  bosNode_->end_node_list = &end_node_list_[0];
  bosNode_->sentence_length = len;

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `separator`

```
    if (size == 2) {
      CHECK_FALSE(*column[1] != '\0') << "use \\t as separator";
      Node *c = tokenizer_->getNewNode();
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `set_all_morphs`

```
  set_partial(param.get<bool>("partial"));
  set_all_morphs(param.get<bool>("all-morphs"));

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `set_lattice_level`

```
  set_theta(param.get<double>("theta"));
  set_lattice_level(param.get<int>("lattice-level"));
  set_partial(param.get<bool>("partial"));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `set_partial`

```
  set_lattice_level(param.get<int>("lattice-level"));
  set_partial(param.get<bool>("partial"));
  set_all_morphs(param.get<bool>("all-morphs"));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `set_theta`

```

  set_theta(param.get<double>("theta"));
  set_lattice_level(param.get<int>("lattice-level"));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `size`

```
  char *c2[64];
  std::strncpy(buf1, f1, sizeof(buf1));
  std::strncpy(buf2, f2, sizeof(buf2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `size_t`

```

  size_t n1 = MeCab::tokenizeCSV(buf1, c1, sizeof(c1));
  size_t n2 = MeCab::tokenizeCSV(buf2, c2, sizeof(c2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `sizeof`

```
  char *c2[64];
  std::strncpy(buf1, f1, sizeof(buf1));
  std::strncpy(buf2, f2, sizeof(buf2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `static_cast`

```
  end_node_list_[0]->alpha = 0.0;
  for (int pos = 0;   pos <= static_cast<long>(len);  ++pos)
    for (Node *node = begin_node_list_[pos]; node; node...
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `std`

```
  char *c2[64];
  std::strncpy(buf1, f1, sizeof(buf1));
  std::strncpy(buf2, f2, sizeof(buf2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <cmath>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `strcmp`

```
  for (size_t i = 0; i < n; ++i) {
    if (std::strcmp(c1[i], "*") != 0 &&
        std::strcmp(c1[i], c2[i]) != 0) return false;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `string_buffer`

```
#include "common.h"
#include "string_buffer.h"
#include "connector.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `strlen`

```
    os << column[0] << ' ';
    const size_t len = std::strlen(column[0]);
    if (size == 2) {
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `strncpy`

```
  char *c2[64];
  std::strncpy(buf1, f1, sizeof(buf1));
  std::strncpy(buf2, f2, sizeof(buf2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `surface`

```
  end_   = begin_ + len;
  bosNode_->surface = begin_;
  end_node_list_[0] = bosNode_;
```

[↑ Back to docs](viterbi_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `Tokenizer`

```

bool Viterbi::open(const Param &param, Tokenizer *t, Connector *c) {
  tokenizer_ = t;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `taku`

```
//
//  $Id: viterbi.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `the`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `theta`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `theta_`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `this`

```

  if (!(this->*analyze_)(str, len))
    return 0;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `tokenize`

```

  size_t n1 = MeCab::tokenizeCSV(buf1, c1, sizeof(c1));
  size_t n2 = MeCab::tokenizeCSV(buf2, c2, sizeof(c2));
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `tokenizer_`

```
bool Viterbi::open(const Param &param, Tokenizer *t, Connector *c) {
  tokenizer_ = t;
  connector_ = c;
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `too`

```
  const size_t lsize = tokenize(str, "\n", std::back_inserter(lines), 0xffff);
  CHECK_FALSE(0xffff != lsize) << "too long lines";

```

[↑ Back to docs](viterbi_cpp_docs.md)

### `true`

```
  }
  return true;
}
```

[↑ Back to docs](viterbi_cpp_docs.md)


## U

### `undef`

```

#undef _VITERBI_WITH_ALL_PATH
#include "viterbisub.h"
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `use`

```
    if (size == 2) {
      CHECK_FALSE(*column[1] != '\0') << "use \\t as separator";
      Node *c = tokenizer_->getNewNode();
```

[↑ Back to docs](viterbi_cpp_docs.md)


## V

### `Viterbi`

```

Viterbi::Viterbi() : level_(0), theta_(0.0), cost_factor_(0),
                     end_node_list_(0), begin_node_list_(0) {}
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `vector`

```

  std::vector<char *> lines;
  const size_t lsize = tokenize(str, "\n", std::back_inserter(lines), 0xffff);
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `viterbi`

```
//
//  $Id: viterbi.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `viterbisub`

```
#undef _VITERBI_WITH_ALL_PATH
#include "viterbisub.h"
#define _VITERBI_WITH_ALL_PATH
```

[↑ Back to docs](viterbi_cpp_docs.md)

### `void`

```
namespace {
void calc_alpha(Node *n, double beta) {
  n->alpha = 0.0;
```

[↑ Back to docs](viterbi_cpp_docs.md)


## W

### `wcost`

```
      c->bnext = 0;
      c->wcost = 0;
      begin_node_list_[pos - 1] = c;
```

[↑ Back to docs](viterbi_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbi_cpp_docs.md)


## _

### `_min`

```
  size_t n2 = MeCab::tokenizeCSV(buf2, c2, sizeof(c2));
  size_t n  = _min(n1, n2);

```

[↑ Back to docs](viterbi_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
