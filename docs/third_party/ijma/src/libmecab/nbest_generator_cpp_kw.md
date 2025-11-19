# Keywords Index: nbest_generator.cpp

**Source:** `third_party/ijma/src/libmecab/nbest_generator.cpp`
**Total Keywords:** 64

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `agenda_`

```
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `alloc`

```
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_.alloc();
  eos->node = node;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## B

### `BOS`

```

    if (rnode->stat == MECAB_BOS_NODE) {  // BOS
      for (QueueElement *n = top; n->next; n = n->next) {
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `bool`

```

bool NBestGenerator::set(Node *node) {
  freelist_.free();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `change`

```
      for (QueueElement *n = top; n->next; n = n->next) {
        n->node->next = n->next->node;   // change next & prev
        n->next->node->prev =...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `cost`

```
        n->next->node->prev = n->node;
        // TODO: rewrite costs;
      }
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `costs`

```
        n->next->node->prev = n->node;
        // TODO: rewrite costs;
      }
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `cpp`

```
//
//  $Id: nbest_generator.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## E

### `EOS`

```
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `empty`

```
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `eos`

```
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_.alloc();
  eos->node = node;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## F

### `for`

```
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `free`

```
bool NBestGenerator::set(Node *node) {
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `freelist_`

```
bool NBestGenerator::set(Node *node) {
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## I

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
#include "mecab.h"
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## L

### `lnext`

```

    for (Path *path = rnode->lpath; path; path = path->lnext) {
      QueueElement *n = freelist_.alloc();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `lnode`

```
      QueueElement *n = freelist_.alloc();
      n->node = path->lnode;
      n->gx = path->cost + top->gx;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `long`

```

long NBestGenerator::nextScore(){
	return score;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `lpath`

```

    for (Path *path = rnode->lpath; path; path = path->lnext) {
      QueueElement *n = freelist_.alloc();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## M

### `MECAB_BOS_NODE`

```

    if (rnode->stat == MECAB_BOS_NODE) {  // BOS
      for (QueueElement *n = top; n->next; n = n->next) {
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `make`

```
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `mecab`

```
#include <queue>
#include "mecab.h"
#include "nbest_generator.h"
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## N

### `NBestGenerator`

```

bool NBestGenerator::set(Node *node) {
  freelist_.free();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Node`

```

bool NBestGenerator::set(Node *node) {
  freelist_.free();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `nbest_generator`

```
//
//  $Id: nbest_generator.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `next`

```
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `node`

```

bool NBestGenerator::set(Node *node) {
  freelist_.free();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## O

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Path`

```

    for (Path *path = rnode->lpath; path; path = path->lnext) {
      QueueElement *n = freelist_.alloc();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `path`

```

    for (Path *path = rnode->lpath; path; path = path->lnext) {
      QueueElement *n = freelist_.alloc();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `pop`

```
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `prev`

```
      for (QueueElement *n = top; n->next; n = n->next) {
        n->node->next = n->next->node;   // change next & prev
        n->next->node->prev =...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `push`

```
  eos->fx = eos->gx = 0;
  agenda_.push(eos);
  return true;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## Q

### `QueueElement`

```
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_.alloc();
  eos->node = node;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `queue`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
#include "mecab.h"
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## R

### `return`

```
  agenda_.push(eos);
  return true;
}
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `rewrite`

```
        n->next->node->prev = n->node;
        // TODO: rewrite costs;
      }
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `rnode`

```
    agenda_.pop();
    Node *rnode = top->node;

```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `score`

```
      }
      score = top->fx;
      return rnode;
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `seek`

```
  freelist_.free();
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `set`

```

bool NBestGenerator::set(Node *node) {
  freelist_.free();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `stat`

```

    if (rnode->stat == MECAB_BOS_NODE) {  // BOS
      for (QueueElement *n = top; n->next; n = n->next) {
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## T

### `TODO`

```
        n->next->node->prev = n->node;
        // TODO: rewrite costs;
      }
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <queue>
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `taku`

```
//
//  $Id: nbest_generator.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `top`

```
  while (!agenda_.empty()) {
    QueueElement *top = agenda_.top();
    agenda_.pop();
```

[↑ Back to docs](nbest_generator_cpp_docs.md)

### `true`

```
  agenda_.push(eos);
  return true;
}
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## W

### `while`

```
  for (; node->next; node = node->next) {}   // seek to EOS;
  while (!agenda_.empty()) agenda_.pop();   // make empty
  QueueElement *eos = freelist_...
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
