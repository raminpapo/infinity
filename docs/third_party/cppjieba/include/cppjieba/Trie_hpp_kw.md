# Keywords Index: Trie.hpp

**Source:** `third_party/cppjieba/include/cppjieba/Trie.hpp`
**Total Keywords:** 88

---


## A

### `assert`

```
        size_t max_word_len = MAX_WORD_LENGTH) const {
    assert(root_ != NULL);
    res.resize(end - begin);
```

[↑ Back to docs](Trie_hpp_docs.md)


## B

### `begin`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `break`

```
        if (ptNode == NULL || ptNode->next == NULL) {
          break;
        }
```

[↑ Back to docs](Trie_hpp_docs.md)


## C

### `CPPJIEBA_TRIE_HPP`

```
#ifndef CPPJIEBA_TRIE_HPP
#define CPPJIEBA_TRIE_HPP
```

[↑ Back to docs](Trie_hpp_docs.md)

### `CreateTrie`

```
   : root_(new TrieNode) {
    CreateTrie(keys, valuePointers);
  }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `c_str`

```
//   s << unit.word;
//   return os << StringFormat("%s %s %.3lf", s.c_str(), unit.tag.c_str(), unit.weight);
// }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `citer`

```
    const TrieNode* ptNode = root_;
    TrieNode::NextMap::const_iterator citer;
    for (RuneStrArray::const_iterator it = begin; it != end; it++) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `class`

```

class TrieNode {
 public :
```

[↑ Back to docs](Trie_hpp_docs.md)

### `const`

```

const size_t MAX_WORD_LENGTH = 512;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `const_iterator`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `cppjieba`

```

namespace cppjieba {

```

[↑ Back to docs](Trie_hpp_docs.md)


## D

### `Dag`

```

struct Dag {
  RuneStr runestr;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `DeleteNode`

```
  ~Trie() {
    DeleteNode(root_);
  }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `DictUnit`

```

struct DictUnit {
  Unicode word;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `debugging`

```

// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `define`

```
#ifndef CPPJIEBA_TRIE_HPP
#define CPPJIEBA_TRIE_HPP

```

[↑ Back to docs](Trie_hpp_docs.md)

### `delete`

```
        ptNode = kmIter->second;
        delete ptNode;
        break;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `double`

```
  Unicode word;
  double weight;
  string tag;
```

[↑ Back to docs](Trie_hpp_docs.md)


## E

### `else`

```
        ptNode = citer->second;
      } else {
        ptNode = NULL;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `empty`

```
  void CreateTrie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers) {
    if (valuePointers.empty() || keys.empty()) {
      ...
```

[↑ Back to docs](Trie_hpp_docs.md)

### `end`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `endif`

```

#endif // CPPJIEBA_TRIE_HPP

```

[↑ Back to docs](Trie_hpp_docs.md)

### `erase`

```
        //从unordered_map中擦除该项
        ptNode->next->erase(*citer);
        //删除该node
```

[↑ Back to docs](Trie_hpp_docs.md)


## F

### `Find`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `find`

```
      }
      citer = ptNode->next->find(it->rune);
      if (ptNode->next->end() == citer) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `first`

```
  RuneStr runestr;
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `for`

```

// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
```

[↑ Back to docs](Trie_hpp_docs.md)


## H

### `hpp`

```
#include <queue>
#include "limonp/StdExtension.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](Trie_hpp_docs.md)


## I

### `InsertNode`

```

  void InsertNode(const Unicode& key, const DictUnit* ptValue) {
    if (key.begin() == key.end()) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `ifndef`

```
#ifndef CPPJIEBA_TRIE_HPP
#define CPPJIEBA_TRIE_HPP
```

[↑ Back to docs](Trie_hpp_docs.md)

### `include`

```

#include <vector>
#include <queue>
```

[↑ Back to docs](Trie_hpp_docs.md)

### `inline`

```
// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
//   string s;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `insert`

```

        ptNode->next->insert(make_pair(*citer, nextNode));
        ptNode = nextNode;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `iterator`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)


## K

### `key`

```
 public:
  Trie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers)
   : root_(new TrieNode) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `keys`

```
 public:
  Trie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers)
   : root_(new TrieNode) {
```

[↑ Back to docs](Trie_hpp_docs.md)


## L

### `LocalVector`

```
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
  const DictUnit * pInfo;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `limonp`

```
#include <queue>
#include "limonp/StdExtension.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](Trie_hpp_docs.md)


## M

### `MAX_WORD_LENGTH`

```

const size_t MAX_WORD_LENGTH = 512;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `make_pair`

```

        ptNode->next->insert(make_pair(*citer, nextNode));
        ptNode = nextNode;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `max_word_len`

```
        vector<struct Dag>&res, 
        size_t max_word_len = MAX_WORD_LENGTH) const {
    assert(root_ != NULL);
```

[↑ Back to docs](Trie_hpp_docs.md)


## N

### `NULL`

```
  size_t nextPos; // TODO
  Dag():runestr(), pInfo(NULL), weight(0.0), nextPos(0) {
  }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `NextMap`

```
 public:
  typedef unordered_map<TrieKey, TrieNode*> NextMap;
  NextMap *next;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `namespace`

```

namespace cppjieba {

```

[↑ Back to docs](Trie_hpp_docs.md)

### `new`

```
  Trie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers)
   : root_(new TrieNode) {
    CreateTrie(keys, valuePointers);
```

[↑ Back to docs](Trie_hpp_docs.md)

### `next`

```
  RuneStr runestr;
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `nexts`

```
  RuneStr runestr;
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `node`

```
        ptNode->next->erase(*citer);
        //删除该node
        ptNode = kmIter->second;
```

[↑ Back to docs](Trie_hpp_docs.md)


## O

### `offset`

```
  RuneStr runestr;
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `operator`

```
// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
//   string s;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `ostream`

```
// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
//   string s;
```

[↑ Back to docs](Trie_hpp_docs.md)


## P

### `pair`

```
  // [offset, nexts.first]
  limonp::LocalVector<pair<size_t, const DictUnit*> > nexts;
  const DictUnit * pInfo;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `private`

```
 }
 private:
  void CreateTrie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `public`

```
class TrieNode {
 public :
  TrieNode(): next(NULL), ptValue(NULL) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `push_back`

```
      if (ptNode != NULL) {
        res[i].nexts.push_back(pair<size_t, const DictUnit*>(i, ptNode->ptValue));
      } else {
```

[↑ Back to docs](Trie_hpp_docs.md)


## Q

### `queue`

```
#include <vector>
#include <queue>
#include "limonp/StdExtension.hpp"
```

[↑ Back to docs](Trie_hpp_docs.md)


## R

### `Rune`

```
struct Dag {
  RuneStr runestr;
  // [offset, nexts.first]
```

[↑ Back to docs](Trie_hpp_docs.md)

### `RuneStr`

```
struct Dag {
  RuneStr runestr;
  // [offset, nexts.first]
```

[↑ Back to docs](Trie_hpp_docs.md)

### `RuneStrArray`

```

  const DictUnit* Find(RuneStrArray::const_iterator begin, RuneStrArray::const_iterator end) const {
    if (begin == end) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `res`

```
        RuneStrArray::const_iterator end, 
        vector<struct Dag>&res, 
        size_t max_word_len = MAX_WORD_LENGTH) const {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `resize`

```
    assert(root_ != NULL);
    res.resize(end - begin);

```

[↑ Back to docs](Trie_hpp_docs.md)

### `return`

```
//   s << unit.word;
//   return os << StringFormat("%s %s %.3lf", s.c_str(), unit.tag.c_str(), unit.weight);
// }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `root_`

```
  Trie(const vector<Unicode>& keys, const vector<const DictUnit*>& valuePointers)
   : root_(new TrieNode) {
    CreateTrie(keys, valuePointers);
```

[↑ Back to docs](Trie_hpp_docs.md)

### `rune`

```
struct Dag {
  RuneStr runestr;
  // [offset, nexts.first]
```

[↑ Back to docs](Trie_hpp_docs.md)

### `runestr`

```
struct Dag {
  RuneStr runestr;
  // [offset, nexts.first]
```

[↑ Back to docs](Trie_hpp_docs.md)


## S

### `StdExtension`

```
#include <queue>
#include "limonp/StdExtension.hpp"
#include "Unicode.hpp"
```

[↑ Back to docs](Trie_hpp_docs.md)

### `StringFormat`

```
//   s << unit.word;
//   return os << StringFormat("%s %s %.3lf", s.c_str(), unit.tag.c_str(), unit.weight);
// }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `second`

```
      }
      ptNode = citer->second;
    }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `size`

```

const size_t MAX_WORD_LENGTH = 512;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `size_t`

```

const size_t MAX_WORD_LENGTH = 512;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `static_cast`

```
      } else {
        res[i].nexts.push_back(pair<size_t, const DictUnit*>(i, static_cast<const DictUnit*>(NULL)));
      }
```

[↑ Back to docs](Trie_hpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `string`

```
  double weight;
  string tag;
}; // struct DictUnit
```

[↑ Back to docs](Trie_hpp_docs.md)

### `struct`

```

struct DictUnit {
  Unicode word;
```

[↑ Back to docs](Trie_hpp_docs.md)


## T

### `TODO`

```
  double weight;
  size_t nextPos; // TODO
  Dag():runestr(), pInfo(NULL), weight(0.0), nextPos(0) {
```

[↑ Back to docs](Trie_hpp_docs.md)

### `Trie`

```

typedef Rune TrieKey;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `TrieKey`

```

typedef Rune TrieKey;

```

[↑ Back to docs](Trie_hpp_docs.md)

### `TrieNode`

```

class TrieNode {
 public :
```

[↑ Back to docs](Trie_hpp_docs.md)

### `tag`

```
  double weight;
  string tag;
}; // struct DictUnit
```

[↑ Back to docs](Trie_hpp_docs.md)

### `typedef`

```

typedef Rune TrieKey;

```

[↑ Back to docs](Trie_hpp_docs.md)


## U

### `Unicode`

```
#include "limonp/StdExtension.hpp"
#include "Unicode.hpp"

```

[↑ Back to docs](Trie_hpp_docs.md)

### `unit`

```
// for debugging
// inline ostream & operator << (ostream& os, const DictUnit& unit) {
//   string s;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `unordered_map`

```
 public:
  typedef unordered_map<TrieKey, TrieNode*> NextMap;
  NextMap *next;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](Trie_hpp_docs.md)


## V

### `vector`

```

#include <vector>
#include <queue>
```

[↑ Back to docs](Trie_hpp_docs.md)

### `void`

```

  void Find(RuneStrArray::const_iterator begin, 
        RuneStrArray::const_iterator end, 
```

[↑ Back to docs](Trie_hpp_docs.md)


## W

### `weight`

```
  Unicode word;
  double weight;
  string tag;
```

[↑ Back to docs](Trie_hpp_docs.md)

### `word`

```
struct DictUnit {
  Unicode word;
  double weight;
```

[↑ Back to docs](Trie_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
