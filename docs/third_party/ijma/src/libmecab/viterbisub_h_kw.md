# Keywords Index: viterbisub.h

**Source:** `third_party/ijma/src/libmecab/viterbisub.h`
**Total Keywords:** 63

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `alloc`

```
#ifdef _VITERBI_WITH_ALL_PATH
        Path *path   = path_freelist_->alloc();
        path->cost   = lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)


## B

### `bnext`

```
#endif
    for (;rNode; rNode = rNode->bnext) {
       long bestCost = 2147483647;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `bool`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)


## C

### `CHECK_FALSE`

```
      // overflow check 2003/03/09
      CHECK_FALSE(bestNode) << "too long sentence.";

```

[↑ Back to docs](viterbisub_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "viterbi.h"
```

[↑ Back to docs](viterbisub_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbisub_h_docs.md)

### `check`

```

      // overflow check 2003/03/09
      CHECK_FALSE(bestNode) << "too long sentence.";
```

[↑ Back to docs](viterbisub_h_docs.md)

### `connector_`

```
#ifdef _VITERBI_WITH_ALL_PATH
         int  lcost = connector_->cost(lNode, rNode);  // local cost
         long cost  = lNode->cost + lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `cost`

```
#ifdef _VITERBI_WITH_ALL_PATH
         int  lcost = connector_->cost(lNode, rNode);  // local cost
         long cost  = lNode->cost + lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)


## E

### `else`

```
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
  bool Viterbi::connectNormal(size_t pos, Node *rNode) {
```

[↑ Back to docs](viterbisub_h_docs.md)

### `end_node_list_`

```

      for (Node *lNode = end_node_list_[pos]; lNode; lNode = lNode->enext) {
#ifdef _VITERBI_WITH_ALL_PATH
```

[↑ Back to docs](viterbisub_h_docs.md)

### `endif`

```
  bool Viterbi::connectNormal(size_t pos, Node *rNode) {
#endif
    for (;rNode; rNode = rNode->bnext) {
```

[↑ Back to docs](viterbisub_h_docs.md)

### `enext`

```

      for (Node *lNode = end_node_list_[pos]; lNode; lNode = lNode->enext) {
#ifdef _VITERBI_WITH_ALL_PATH
```

[↑ Back to docs](viterbisub_h_docs.md)


## F

### `for`

```

// for MSVC
#undef max
```

[↑ Back to docs](viterbisub_h_docs.md)


## I

### `ifdef`

```

#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
```

[↑ Back to docs](viterbisub_h_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "viterbi.h"

```

[↑ Back to docs](viterbisub_h_docs.md)

### `int`

```
#ifdef _VITERBI_WITH_ALL_PATH
         int  lcost = connector_->cost(lNode, rNode);  // local cost
         long cost  = lNode->cost + lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbisub_h_docs.md)


## L

### `lcost`

```
#ifdef _VITERBI_WITH_ALL_PATH
         int  lcost = connector_->cost(lNode, rNode);  // local cost
         long cost  = lNode->cost + lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `lnext`

```
        path->lnode  = lNode;
        path->lnext  = rNode->lpath;
        rNode->lpath = path;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `lnode`

```
        path->rnode  = rNode;
        path->lnode  = lNode;
        path->lnext  = rNode->lpath;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `local`

```
#ifdef _VITERBI_WITH_ALL_PATH
         int  lcost = connector_->cost(lNode, rNode);  // local cost
         long cost  = lNode->cost + lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `long`

```
    for (;rNode; rNode = rNode->bnext) {
       long bestCost = 2147483647;

```

[↑ Back to docs](viterbisub_h_docs.md)

### `lpath`

```
        path->lnode  = lNode;
        path->lnext  = rNode->lpath;
        rNode->lpath = path;
```

[↑ Back to docs](viterbisub_h_docs.md)


## M

### `MSVC`

```

// for MSVC
#undef max
```

[↑ Back to docs](viterbisub_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `max`

```
// for MSVC
#undef max

```

[↑ Back to docs](viterbisub_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "viterbi.h"
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Node`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](viterbisub_h_docs.md)

### `next`

```
#endif
    for (;rNode; rNode = rNode->bnext) {
       long bestCost = 2147483647;
```

[↑ Back to docs](viterbisub_h_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbisub_h_docs.md)

### `overflow`

```

      // overflow check 2003/03/09
      CHECK_FALSE(bestNode) << "too long sentence.";
```

[↑ Back to docs](viterbisub_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Path`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)

### `path`

```
#ifdef _VITERBI_WITH_ALL_PATH
        Path *path   = path_freelist_->alloc();
        path->cost   = lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `path_freelist_`

```
#ifdef _VITERBI_WITH_ALL_PATH
        Path *path   = path_freelist_->alloc();
        path->cost   = lcost;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `pos`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)

### `prev`

```

      rNode->prev = bestNode;
      rNode->next = 0;
```

[↑ Back to docs](viterbisub_h_docs.md)


## R

### `return`

```

    return true;
  }
```

[↑ Back to docs](viterbisub_h_docs.md)

### `rlength`

```
      rNode->cost = bestCost;
      size_t x    = rNode->rlength + pos;
      rNode->enext = end_node_list_[x];
```

[↑ Back to docs](viterbisub_h_docs.md)

### `rnext`

```
        rNode->lpath = path;
        path->rnext  = lNode->rpath;
        lNode->rpath = path;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `rnode`

```
        path->cost   = lcost;
        path->rnode  = rNode;
        path->lnode  = lNode;
```

[↑ Back to docs](viterbisub_h_docs.md)

### `rpath`

```
        rNode->lpath = path;
        path->rnext  = lNode->rpath;
        lNode->rpath = path;
```

[↑ Back to docs](viterbisub_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `sentence`

```
      // overflow check 2003/03/09
      CHECK_FALSE(bestNode) << "too long sentence.";

```

[↑ Back to docs](viterbisub_h_docs.md)

### `size_t`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "viterbi.h"
```

[↑ Back to docs](viterbisub_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include "viterbi.h"
```

[↑ Back to docs](viterbisub_h_docs.md)

### `taku`

```
//
//  $Id: viterbisub.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `too`

```
      // overflow check 2003/03/09
      CHECK_FALSE(bestNode) << "too long sentence.";

```

[↑ Back to docs](viterbisub_h_docs.md)

### `true`

```

    return true;
  }
```

[↑ Back to docs](viterbisub_h_docs.md)


## U

### `undef`

```
// for MSVC
#undef max

```

[↑ Back to docs](viterbisub_h_docs.md)


## V

### `Viterbi`

```
#ifdef _VITERBI_WITH_ALL_PATH
bool Viterbi::connectWithAllPath(size_t pos, Node *rNode) {
#else
```

[↑ Back to docs](viterbisub_h_docs.md)

### `viterbi`

```
//
//  $Id: viterbisub.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbisub_h_docs.md)

### `viterbisub`

```
//
//  $Id: viterbisub.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](viterbisub_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](viterbisub_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
