# Keywords Index: nbest_generator.h

**Source:** `third_party/ijma/src/libmecab/nbest_generator.h`
**Total Keywords:** 60

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `after`

```
  /**
   * Invoked after invoking next()
   */
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `agenda_`

```
  std::priority_queue<QueueElement *, std::vector<QueueElement *>,
                      QueueElementComp> agenda_;
  FreeList <QueueElement> freelist...
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)


## B

### `bool`

```
   public:
    const bool operator()(QueueElement *q1, QueueElement *q2) {
      return (q1->fx > q2->fx);
```

[↑ Back to docs](nbest_generator_h_docs.md)


## C

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENER...
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `class`

```

class NBestGenerator {
 private:
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `const`

```
   public:
    const bool operator()(QueueElement *q1, QueueElement *q2) {
      return (q1->fx > q2->fx);
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `cost`

```
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
    long gx;  // g(x)
```

[↑ Back to docs](nbest_generator_h_docs.md)


## D

### `define`

```
#ifndef MECAB_NBEST_GENERATOR_H
#define MECAB_NBEST_GENERATOR_H

```

[↑ Back to docs](nbest_generator_h_docs.md)


## E

### `endif`

```

#endif

```

[↑ Back to docs](nbest_generator_h_docs.md)

### `explicit`

```
 public:
  explicit NBestGenerator(): freelist_(512) {}
  virtual ~NBestGenerator() {}
```

[↑ Back to docs](nbest_generator_h_docs.md)


## F

### `FreeList`

```
                      QueueElementComp> agenda_;
  FreeList <QueueElement> freelist_;
  long score;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `for`

```
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
    long gx;  // g(x)
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `freelist`

```
#include "mecab.h"
#include "freelist.h"

```

[↑ Back to docs](nbest_generator_h_docs.md)

### `freelist_`

```
                      QueueElementComp> agenda_;
  FreeList <QueueElement> freelist_;
  long score;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `function`

```
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
    long gx;  // g(x)
```

[↑ Back to docs](nbest_generator_h_docs.md)


## I

### `Invoked`

```
  /**
   * Invoked after invoking next()
   */
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENERATOR_H
#define MECAB_NBEST_GENERATOR_H
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `include`

```

#include <queue>
#include "mecab.h"
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `invoking`

```
  /**
   * Invoked after invoking next()
   */
```

[↑ Back to docs](nbest_generator_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_h_docs.md)


## L

### `long`

```
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
    long gx;  // g(x)
```

[↑ Back to docs](nbest_generator_h_docs.md)


## M

### `MECAB_NBEST_GENERATOR_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENERATOR_H
#define MECAB_NBEST_GENERATOR_H
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `mecab`

```
#include <queue>
#include "mecab.h"
#include "freelist.h"
```

[↑ Back to docs](nbest_generator_h_docs.md)


## N

### `NBestGenerator`

```

class NBestGenerator {
 private:
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENER...
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Node`

```
  struct QueueElement {
    Node *node;
    QueueElement *next;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](nbest_generator_h_docs.md)

### `nbest_generator`

```
//
//  $Id: nbest_generator.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `next`

```
    Node *node;
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `node`

```
  struct QueueElement {
    Node *node;
    QueueElement *next;
```

[↑ Back to docs](nbest_generator_h_docs.md)


## O

### `operator`

```
   public:
    const bool operator()(QueueElement *q1, QueueElement *q2) {
      return (q1->fx > q2->fx);
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_h_docs.md)


## P

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `priority_queue`

```

  std::priority_queue<QueueElement *, std::vector<QueueElement *>,
                      QueueElementComp> agenda_;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `private`

```
class NBestGenerator {
 private:
  struct QueueElement {
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `public`

```
  class QueueElementComp {
   public:
    const bool operator()(QueueElement *q1, QueueElement *q2) {
```

[↑ Back to docs](nbest_generator_h_docs.md)


## Q

### `QueueElement`

```
 private:
  struct QueueElement {
    Node *node;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `QueueElementComp`

```

  class QueueElementComp {
   public:
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `queue`

```

#include <queue>
#include "mecab.h"
```

[↑ Back to docs](nbest_generator_h_docs.md)


## R

### `return`

```
    const bool operator()(QueueElement *q1, QueueElement *q2) {
      return (q1->fx > q2->fx);
    }
```

[↑ Back to docs](nbest_generator_h_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `score`

```
  FreeList <QueueElement> freelist_;
  long score;
 public:
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `search`

```
    QueueElement *next;
    long fx;  // f(x) = h(x) + g(x): cost function for A* search
    long gx;  // g(x)
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `set`

```
  virtual ~NBestGenerator() {}
  bool  set(Node *);
  Node* next();
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `std`

```

  std::priority_queue<QueueElement *, std::vector<QueueElement *>,
                      QueueElementComp> agenda_;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `struct`

```
 private:
  struct QueueElement {
    Node *node;
```

[↑ Back to docs](nbest_generator_h_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENER...
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_NBEST_GENER...
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `taku`

```
//
//  $Id: nbest_generator.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](nbest_generator_h_docs.md)


## V

### `vector`

```

  std::priority_queue<QueueElement *, std::vector<QueueElement *>,
                      QueueElementComp> agenda_;
```

[↑ Back to docs](nbest_generator_h_docs.md)

### `virtual`

```
  explicit NBestGenerator(): freelist_(512) {}
  virtual ~NBestGenerator() {}
  bool  set(Node *);
```

[↑ Back to docs](nbest_generator_h_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](nbest_generator_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
