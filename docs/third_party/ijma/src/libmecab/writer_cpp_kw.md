# Keywords Index: writer.cpp

**Source:** `third_party/ijma/src/libmecab/writer.cpp`
**Total Keywords:** 178

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `after`

```
              default: CHECK_FALSE(false)
                  << "[iseSCwcnblLh] is required after %p";
              case 'i': *os << node->id; break; ...
```

[↑ Back to docs](writer_cpp_docs.md)

### `alpha`

```
        << ' ' << static_cast<int>(node->isbest)
        << ' ' << node->alpha
        << ' ' << node->beta
```

[↑ Back to docs](writer_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `available`

```
            CHECK_FALSE(node->feature[0] != '\0')
                << "no feature information available";

```

[↑ Back to docs](writer_cpp_docs.md)


## B

### `BOS`

```
      *os << "U\t";
      if (node->stat == MECAB_BOS_NODE)
        *os << "BOS";
```

[↑ Back to docs](writer_cpp_docs.md)

### `BUF_SIZE`

```
                       const char *sentence, const Node *node) {
  char buf[BUF_SIZE];
  char *ptr[64];
```

[↑ Back to docs](writer_cpp_docs.md)

### `best`

```
        << ' ' << static_cast<int>(node->stat)
        << ' ' << static_cast<int>(node->isbest)
        << ' ' << node->alpha
```

[↑ Back to docs](writer_cpp_docs.md)

### `beta`

```
        << ' ' << node->alpha
        << ' ' << node->beta
        << ' ' << node->prob
```

[↑ Back to docs](writer_cpp_docs.md)

### `bool`

```

bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
```

[↑ Back to docs](writer_cpp_docs.md)

### `bos`

```
    std::string unk_format  = "%m\\t%H\\n";
    std::string bos_format  = "";
    std::string eos_format  = "EOS\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `bos_format`

```
    std::string unk_format  = "%m\\t%H\\n";
    std::string bos_format  = "";
    std::string eos_format  = "EOS\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `bos_format2`

```
        param.get<std::string>(node_format_key.c_str());
    const std::string bos_format2 =
        param.get<std::string>(bos_format_key.c_str());
```

[↑ Back to docs](writer_cpp_docs.md)

### `bos_format_`

```
    std::string node_format_key = "node-format";
    std::string bos_format_key  = "bos-format";
    std::string eos_format_key  = "eos-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `bos_format_key`

```
    std::string node_format_key = "node-format";
    std::string bos_format_key  = "bos-format";
    std::string eos_format_key  = "eos-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `break`

```
    switch (*p) {
      default: *os << *p; break;

```

[↑ Back to docs](writer_cpp_docs.md)

### `buf`

```
#include "utils.h"
#include "string_buffer.h"
#include "writer.h"
```

[↑ Back to docs](writer_cpp_docs.md)


## C

### `CHECK_FALSE`

```
      const std::string tmp = param.get<std::string>(node_format_key.c_str());
      CHECK_FALSE(!tmp.empty())
          << "unknown format type [" <<...
```

[↑ Back to docs](writer_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
```

[↑ Back to docs](writer_cpp_docs.md)

### `c_str`

```
      eon_format_key += ostyle;
      const std::string tmp = param.get<std::string>(node_format_key.c_str());
      CHECK_FALSE(!tmp.empty())
```

[↑ Back to docs](writer_cpp_docs.md)

### `cannot`

```

            CHECK_FALSE(*++p =='[') << "cannot find '['";
            size_t n = 0;
```

[↑ Back to docs](writer_cpp_docs.md)

### `case`

```
  switch (node->stat) {
    case MECAB_BOS_NODE:
      return writeNode(os, bos_format_.get(),  sentence, node);
```

[↑ Back to docs](writer_cpp_docs.md)

### `change`

```
            char separator = '\t';  // default separator
            if (*p == 'F') {  // change separator
              if (*++p == '\\')
```

[↑ Back to docs](writer_cpp_docs.md)

### `char`

```

bool Writer::write(StringBuffer *os, const char* str, const Node *bosNode) {
  return (this->*_write)(os, str, bosNode);
```

[↑ Back to docs](writer_cpp_docs.md)

### `char_type`

```
        << ' ' << node->posid
        << ' ' << static_cast<int>(node->char_type)
        << ' ' << static_cast<int>(node->stat)
```

[↑ Back to docs](writer_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_cpp_docs.md)

### `close`

```

void Writer::close() {
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `common`

```
#include <iostream>
#include "common.h"
#include "utils.h"
```

[↑ Back to docs](writer_cpp_docs.md)

### `connection`

```
                break;
                // connection cost
              case 'C': *os << node->cost -
```

[↑ Back to docs](writer_cpp_docs.md)

### `const`

```

bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
```

[↑ Back to docs](writer_cpp_docs.md)

### `cost`

```
        << ' ' << node->prob
        << ' ' << node->cost;

```

[↑ Back to docs](writer_cpp_docs.md)

### `cpp`

```
//
//  $Id: writer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `cstdio`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
#include <cstring>
```

[↑ Back to docs](writer_cpp_docs.md)

### `cstring`

```
#include <cstdio>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](writer_cpp_docs.md)

### `current`

```
                  default: CHECK_FALSE(false) << "lr is required after %ph";
                  case 'l': *os << node->lcAttr; break;   // current
    ...
```

[↑ Back to docs](writer_cpp_docs.md)


## D

### `default`

```
  } else {
    // default values
    std::string node_format = "%m\\t%H\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `dump`

```
    _write = &Writer::writeNone;
  } else if (ostyle == "dump") {
    _write = &Writer::writeDump;
```

[↑ Back to docs](writer_cpp_docs.md)


## E

### `EOS`

```
    std::string bos_format  = "";
    std::string eos_format  = "EOS\\n";
    std::string eon_format  = "";
```

[↑ Back to docs](writer_cpp_docs.md)

### `else`

```
    _write = &Writer::writeWakati;
  } else if (ostyle == "none") {
    _write = &Writer::writeNone;
```

[↑ Back to docs](writer_cpp_docs.md)

### `empty`

```

    if (!ostyle.empty()) {
      node_format_key += "-";
```

[↑ Back to docs](writer_cpp_docs.md)

### `end`

```
                break;
                // end position
              case 'e': *os << static_cast<int>
```

[↑ Back to docs](writer_cpp_docs.md)

### `eon`

```
    std::string eos_format  = "EOS\\n";
    std::string eon_format  = "";

```

[↑ Back to docs](writer_cpp_docs.md)

### `eon_format`

```
    std::string eos_format  = "EOS\\n";
    std::string eon_format  = "";

```

[↑ Back to docs](writer_cpp_docs.md)

### `eon_format2`

```
        param.get<std::string>(unk_format_key.c_str());
    const std::string eon_format2 =
        param.get<std::string>(eon_format_key.c_str());
```

[↑ Back to docs](writer_cpp_docs.md)

### `eon_format_`

```
    std::string unk_format_key  = "unk-format";
    std::string eon_format_key  = "eon-format";

```

[↑ Back to docs](writer_cpp_docs.md)

### `eon_format_key`

```
    std::string unk_format_key  = "unk-format";
    std::string eon_format_key  = "eon-format";

```

[↑ Back to docs](writer_cpp_docs.md)

### `eos`

```
    std::string bos_format  = "";
    std::string eos_format  = "EOS\\n";
    std::string eon_format  = "";
```

[↑ Back to docs](writer_cpp_docs.md)

### `eos_format`

```
    std::string bos_format  = "";
    std::string eos_format  = "EOS\\n";
    std::string eon_format  = "";
```

[↑ Back to docs](writer_cpp_docs.md)

### `eos_format2`

```
        param.get<std::string>(bos_format_key.c_str());
    const std::string eos_format2 =
        param.get<std::string>(eos_format_key.c_str());
```

[↑ Back to docs](writer_cpp_docs.md)

### `eos_format_`

```
    std::string bos_format_key  = "bos-format";
    std::string eos_format_key  = "eos-format";
    std::string unk_format_key  = "unk-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `eos_format_key`

```
    std::string bos_format_key  = "bos-format";
    std::string eos_format_key  = "eos-format";
    std::string unk_format_key  = "unk-format";
```

[↑ Back to docs](writer_cpp_docs.md)


## F

### `false`

```
                       const Node *bosNode) {
  if (!writeNode(os, bos_format_.get(), str, bosNode)) return false;
  const Node *node = 0;
```

[↑ Back to docs](writer_cpp_docs.md)

### `feature`

```
    os->write(node->surface, node->length);
    *os << '\t' << node->feature;  // << '\t';
    *os << '\n';
```

[↑ Back to docs](writer_cpp_docs.md)

### `find`

```

            CHECK_FALSE(*++p =='[') << "cannot find '['";
            size_t n = 0;
```

[↑ Back to docs](writer_cpp_docs.md)

### `float`

```
                     const Node *bosNode) {
  static const float min_prob = 0.0001;
  for (const Node *node = bosNode; node; node = node->next) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `fmt`

```
  const Node *node = 0;
  const char *fmt = 0;
  for (node = bosNode->next; node->next; node = node->next) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `for`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `format`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `fstream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](writer_cpp_docs.md)


## G

### `get`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `given`

```
                case ',': case ']':
                  CHECK_FALSE(n < psize) << "given index is out of range";
                  isfil = (ptr[n][0] !=...
```

[↑ Back to docs](writer_cpp_docs.md)

### `goto`

```
                  }
                  if (*p == ']') goto last;
                  sep = isfil;
```

[↑ Back to docs](writer_cpp_docs.md)


## H

### `Hidden`

```
              case 'L': *os << node->rlength;    break;
              case 'h': {  // Hidden Layer ID
                switch (*++p) {
```

[↑ Back to docs](writer_cpp_docs.md)


## I

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
#include <cstring>
```

[↑ Back to docs](writer_cpp_docs.md)

### `including`

```
              case 'l': *os << node->length; break;  // length of morph
                // length of morph including the spaces
              case 'L'...
```

[↑ Back to docs](writer_cpp_docs.md)

### `index`

```
                case ',': case ']':
                  CHECK_FALSE(n < psize) << "given index is out of range";
                  isfil = (ptr[n][0] !=...
```

[↑ Back to docs](writer_cpp_docs.md)

### `information`

```
                CHECK_FALSE(node->lpath)
                    << "no path information, use -l option";
                for (Path *path = node->lpath; p...
```

[↑ Back to docs](writer_cpp_docs.md)

### `input`

```
          default: CHECK_FALSE(false) << "unkonwn meta char " << *p;
            // input sentence
          case 'S': os->write(sentence, std::strlen...
```

[↑ Back to docs](writer_cpp_docs.md)

### `int`

```
    *os << ' ' << node->feature
        << ' ' << static_cast<int>(node->surface - str)
        << ' ' << static_cast<int>(node->surface - str + node-...
```

[↑ Back to docs](writer_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include "common.h"
```

[↑ Back to docs](writer_cpp_docs.md)

### `isbest`

```
        << ' ' << static_cast<int>(node->stat)
        << ' ' << static_cast<int>(node->isbest)
        << ' ' << node->alpha
```

[↑ Back to docs](writer_cpp_docs.md)

### `isfil`

```
            bool sep = false;
            bool isfil = false;
            p++;
```

[↑ Back to docs](writer_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_cpp_docs.md)


## L

### `Layer`

```
              case 'L': *os << node->rlength;    break;
              case 'h': {  // Hidden Layer ID
                switch (*++p) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `last`

```
                  }
                  if (*p == ']') goto last;
                  sep = isfil;
```

[↑ Back to docs](writer_cpp_docs.md)

### `length`

```
  for (const Node *node = bosNode->next; node->next; node = node->next) {
    os->write(node->surface, node->length);
    *os << '\t' << node->feature...
```

[↑ Back to docs](writer_cpp_docs.md)

### `lnext`

```
    }
    for (const Path *path = node->lpath; path; path = path->lnext) {
      if (path->prob >= min_prob) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `lnode`

```
      if (path->prob >= min_prob) {
        *os << "B\t" << path->lnode->feature << '\t'
            << node->feature << '\t' << path->prob << '\n';
```

[↑ Back to docs](writer_cpp_docs.md)

### `lpath`

```
    }
    for (const Path *path = node->lpath; path; path = path->lnext) {
      if (path->prob >= min_prob) {
```

[↑ Back to docs](writer_cpp_docs.md)


## M

### `MECAB_BOS_NODE`

```
      *os << "U\t";
      if (node->stat == MECAB_BOS_NODE)
        *os << "BOS";
```

[↑ Back to docs](writer_cpp_docs.md)

### `MECAB_EON_NODE`

```
      return writeNode(os, node_format_.get(), sentence, node);
    case MECAB_EON_NODE:
      return writeNode(os, eon_format_.get(), sentence, node)...
```

[↑ Back to docs](writer_cpp_docs.md)

### `MECAB_EOS_NODE`

```
        *os << "BOS";
      else if (node->stat == MECAB_EOS_NODE)
        *os << "EOS";
```

[↑ Back to docs](writer_cpp_docs.md)

### `MECAB_NOR_NODE`

```
      return writeNode(os, unk_format_.get(),  sentence, node);
    case MECAB_NOR_NODE:
      return writeNode(os, node_format_.get(), sentence, node...
```

[↑ Back to docs](writer_cpp_docs.md)

### `MECAB_UNK_NODE`

```
  for (node = bosNode->next; node->next; node = node->next) {
    fmt = (node->stat == MECAB_UNK_NODE ? unk_format_.get() :
           node_format_.ge...
```

[↑ Back to docs](writer_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `macros`

```

      case '%': {  // macros
        switch (*++p) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `meta`

```
        switch (*++p) {
          default: CHECK_FALSE(false) << "unkonwn meta char " << *p;
            // input sentence
```

[↑ Back to docs](writer_cpp_docs.md)

### `min_prob`

```
                     const Node *bosNode) {
  static const float min_prob = 0.0001;
  for (const Node *node = bosNode; node; node = node->next) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `mode`

```
              case 'p': {
                char mode = *++p;
                char sep = *++p;
```

[↑ Back to docs](writer_cpp_docs.md)

### `morph`

```
          case 'L': *os << std::strlen(sentence); break;
            // morph
          case 'm': os->write(node->surface, node->length); break;
```

[↑ Back to docs](writer_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
```

[↑ Back to docs](writer_cpp_docs.md)

### `Node`

```

bool Writer::write(StringBuffer *os, const char* str, const Node *bosNode) {
  return (this->*_write)(os, str, bosNode);
```

[↑ Back to docs](writer_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](writer_cpp_docs.md)

### `next`

```
                          const Node *bosNode) {
  for (const Node *node = bosNode->next; node->next; node = node->next) {
    os->write(node->surface...
```

[↑ Back to docs](writer_cpp_docs.md)

### `node`

```
    // default values
    std::string node_format = "%m\\t%H\\n";
    std::string unk_format  = "%m\\t%H\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `node_format`

```
    // default values
    std::string node_format = "%m\\t%H\\n";
    std::string unk_format  = "%m\\t%H\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `node_format2`

```

    const std::string node_format2 =
        param.get<std::string>(node_format_key.c_str());
```

[↑ Back to docs](writer_cpp_docs.md)

### `node_format_`

```

    std::string node_format_key = "node-format";
    std::string bos_format_key  = "bos-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `node_format_key`

```

    std::string node_format_key = "node-format";
    std::string bos_format_key  = "bos-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `none`

```
    _write = &Writer::writeWakati;
  } else if (ostyle == "none") {
    _write = &Writer::writeNone;
```

[↑ Back to docs](writer_cpp_docs.md)

### `nothing`

```
bool Writer::writeNone(StringBuffer *, const char*, const Node *) {
  return true;  // do nothing
}
```

[↑ Back to docs](writer_cpp_docs.md)


## O

### `open`

```

bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
```

[↑ Back to docs](writer_cpp_docs.md)

### `option`

```
                CHECK_FALSE(node->lpath)
                    << "no path information, use -l option";
                for (Path *path = node->lpath; p...
```

[↑ Back to docs](writer_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_cpp_docs.md)

### `ostyle`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `otherwise`

```
                // node cost
                // * if best path, otherwise ' '
              case 'b': *os << (node->isbest ? '*' : ' '); break;
```

[↑ Back to docs](writer_cpp_docs.md)

### `out`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `output`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)


## P

### `Param`

```

bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
```

[↑ Back to docs](writer_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `Path`

```
    }
    for (const Path *path = node->lpath; path; path = path->lnext) {
      if (path->prob >= min_prob) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `param`

```
#include "writer.h"
#include "param.h"

```

[↑ Back to docs](writer_cpp_docs.md)

### `path`

```
    }
    for (const Path *path = node->lpath; path; path = path->lnext) {
      if (path->prob >= min_prob) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `posid`

```
        << ' ' << node->lcAttr
        << ' ' << node->posid
        << ' ' << static_cast<int>(node->char_type)
```

[↑ Back to docs](writer_cpp_docs.md)

### `position`

```
                break;  // space
                // start position
              case 's': *os << static_cast<int>(node->surface - sentence);
```

[↑ Back to docs](writer_cpp_docs.md)

### `prev`

```
              case 'C': *os << node->cost -
                    node->prev->cost - node->wcost;
                break;
```

[↑ Back to docs](writer_cpp_docs.md)

### `prob`

```
                     const Node *bosNode) {
  static const float min_prob = 0.0001;
  for (const Node *node = bosNode; node; node = node->next) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `psize`

```
  char *ptr[64];
  size_t psize = 0;

```

[↑ Back to docs](writer_cpp_docs.md)

### `ptr`

```
  char buf[BUF_SIZE];
  char *ptr[64];
  size_t psize = 0;
```

[↑ Back to docs](writer_cpp_docs.md)


## R

### `range`

```
                case ',': case ']':
                  CHECK_FALSE(n < psize) << "given index is out of range";
                  isfil = (ptr[n][0] !=...
```

[↑ Back to docs](writer_cpp_docs.md)

### `reinterpret_cast`

```
          case 'm': os->write(node->surface, node->length); break;
          case 'M': os->write(reinterpret_cast<const char *>
                      ...
```

[↑ Back to docs](writer_cpp_docs.md)

### `required`

```
              default: CHECK_FALSE(false)
                  << "[iseSCwcnblLh] is required after %p";
              case 'i': *os << node->id; break; ...
```

[↑ Back to docs](writer_cpp_docs.md)

### `reset_string`

```
      if (eon_format != eon_format2) eon_format = eon_format2;
      node_format_.reset_string(node_format.c_str());
      bos_format_.reset_string(bo...
```

[↑ Back to docs](writer_cpp_docs.md)

### `return`

```

  return true;
}
```

[↑ Back to docs](writer_cpp_docs.md)

### `rlength`

```
          case 'M': os->write(reinterpret_cast<const char *>
                              (node->surface - node->rlength + node->length),
           ...
```

[↑ Back to docs](writer_cpp_docs.md)


## S

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `StringBuffer`

```

bool Writer::write(StringBuffer *os, const char* str, const Node *bosNode) {
  return (this->*_write)(os, str, bosNode);
```

[↑ Back to docs](writer_cpp_docs.md)

### `sentence`

```

bool Writer::writeNode(StringBuffer *os, const char *sentence,
                       const Node *node) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `sep`

```
                char mode = *++p;
                char sep = *++p;
                if (sep == '\\') sep = getEscapedChar(*++p);
```

[↑ Back to docs](writer_cpp_docs.md)

### `separator`

```

            // separator
            char separator = '\t';  // default separator
```

[↑ Back to docs](writer_cpp_docs.md)

### `size_t`

```
  char *ptr[64];
  size_t psize = 0;

```

[↑ Back to docs](writer_cpp_docs.md)

### `sizeof`

```
            if (!psize) {
              std::strncpy(buf, node->feature, sizeof(buf));
              psize = tokenizeCSV(buf, ptr, sizeof(ptr));
```

[↑ Back to docs](writer_cpp_docs.md)

### `space`

```

namespace MeCab {

```

[↑ Back to docs](writer_cpp_docs.md)

### `spaces`

```
              case 'l': *os << node->length; break;  // length of morph
                // length of morph including the spaces
              case 'L'...
```

[↑ Back to docs](writer_cpp_docs.md)

### `start`

```
                break;  // space
                // start position
              case 's': *os << static_cast<int>(node->surface - sentence);
```

[↑ Back to docs](writer_cpp_docs.md)

### `stat`

```
  for (node = bosNode->next; node->next; node = node->next) {
    fmt = (node->stat == MECAB_UNK_NODE ? unk_format_.get() :
           node_format_.ge...
```

[↑ Back to docs](writer_cpp_docs.md)

### `static`

```
                     const Node *bosNode) {
  static const float min_prob = 0.0001;
  for (const Node *node = bosNode; node; node = node->next) {
```

[↑ Back to docs](writer_cpp_docs.md)

### `static_cast`

```
    *os << ' ' << node->feature
        << ' ' << static_cast<int>(node->surface - str)
        << ' ' << static_cast<int>(node->surface - str + node-...
```

[↑ Back to docs](writer_cpp_docs.md)

### `std`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
#include <cstring>
```

[↑ Back to docs](writer_cpp_docs.md)

### `str`

```
#include <cstdio>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](writer_cpp_docs.md)

### `string`

```
#include <cstdio>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](writer_cpp_docs.md)

### `string_buffer`

```
#include "utils.h"
#include "string_buffer.h"
#include "writer.h"
```

[↑ Back to docs](writer_cpp_docs.md)

### `strlen`

```
            // input sentence
          case 'S': os->write(sentence, std::strlen(sentence)); break;
            // sentence length
```

[↑ Back to docs](writer_cpp_docs.md)

### `strncpy`

```
            if (!psize) {
              std::strncpy(buf, node->feature, sizeof(buf));
              psize = tokenizeCSV(buf, ptr, sizeof(ptr));
```

[↑ Back to docs](writer_cpp_docs.md)

### `surface`

```
  for (const Node *node = bosNode->next; node->next; node = node->next) {
    os->write(node->surface, node->length);
    *os << '\t' << node->feature...
```

[↑ Back to docs](writer_cpp_docs.md)

### `switch`

```
                       const Node *node) {
  switch (node->stat) {
    case MECAB_BOS_NODE:
```

[↑ Back to docs](writer_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](writer_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
```

[↑ Back to docs](writer_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstdio>
```

[↑ Back to docs](writer_cpp_docs.md)

### `taku`

```
//
//  $Id: writer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `the`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `this`

```
bool Writer::write(StringBuffer *os, const char* str, const Node *bosNode) {
  return (this->*_write)(os, str, bosNode);
}
```

[↑ Back to docs](writer_cpp_docs.md)

### `tmp`

```
      eon_format_key += ostyle;
      const std::string tmp = param.get<std::string>(node_format_key.c_str());
      CHECK_FALSE(!tmp.empty())
```

[↑ Back to docs](writer_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](writer_cpp_docs.md)

### `type`

```
bool Writer::open(const Param &param) {
  const std::string ostyle = param.get<std::string>("output-format-type");
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)


## U

### `unk`

```
    std::string node_format = "%m\\t%H\\n";
    std::string unk_format  = "%m\\t%H\\n";
    std::string bos_format  = "";
```

[↑ Back to docs](writer_cpp_docs.md)

### `unk_format`

```
    std::string node_format = "%m\\t%H\\n";
    std::string unk_format  = "%m\\t%H\\n";
    std::string bos_format  = "";
```

[↑ Back to docs](writer_cpp_docs.md)

### `unk_format2`

```
        param.get<std::string>(eos_format_key.c_str());
    const std::string unk_format2 =
        param.get<std::string>(unk_format_key.c_str());
```

[↑ Back to docs](writer_cpp_docs.md)

### `unk_format_`

```
    std::string eos_format_key  = "eos-format";
    std::string unk_format_key  = "unk-format";
    std::string eon_format_key  = "eon-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `unk_format_key`

```
    std::string eos_format_key  = "eos-format";
    std::string unk_format_key  = "unk-format";
    std::string eon_format_key  = "eon-format";
```

[↑ Back to docs](writer_cpp_docs.md)

### `unknown`

```
      CHECK_FALSE(!tmp.empty())
          << "unknown format type [" << ostyle << "]";
    }
```

[↑ Back to docs](writer_cpp_docs.md)

### `unkonwn`

```
        switch (*++p) {
          default: CHECK_FALSE(false) << "unkonwn meta char " << *p;
            // input sentence
```

[↑ Back to docs](writer_cpp_docs.md)

### `unsigned`

```
          case 'H': *os << node->feature; break;
          case 't': *os << static_cast<unsigned int>(node->char_type); break;
          case 's': *os...
```

[↑ Back to docs](writer_cpp_docs.md)

### `use`

```
                CHECK_FALSE(node->lpath)
                    << "no path information, use -l option";
                for (Path *path = node->lpath; p...
```

[↑ Back to docs](writer_cpp_docs.md)

### `utils`

```
#include "common.h"
#include "utils.h"
#include "string_buffer.h"
```

[↑ Back to docs](writer_cpp_docs.md)


## V

### `values`

```
  } else {
    // default values
    std::string node_format = "%m\\t%H\\n";
```

[↑ Back to docs](writer_cpp_docs.md)

### `void`

```

void Writer::close() {
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)


## W

### `Writer`

```

void Writer::close() {
  _write = &Writer::writeLattice;
```

[↑ Back to docs](writer_cpp_docs.md)

### `wakati`

```

  if (ostyle == "wakati") {
    _write = &Writer::writeWakati;
```

[↑ Back to docs](writer_cpp_docs.md)

### `wcost`

```
          case '%': *os << '%'; break;         // %
          case 'c': *os << static_cast<int>(node->wcost); break;  // word cost
          case 'H':...
```

[↑ Back to docs](writer_cpp_docs.md)

### `word`

```
          case '%': *os << '%'; break;         // %
          case 'c': *os << static_cast<int>(node->wcost); break;  // word cost
          case 'H':...
```

[↑ Back to docs](writer_cpp_docs.md)

### `write`

```
//
//  $Id: writer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_cpp_docs.md)

### `writer`

```
//
//  $Id: writer.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](writer_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](writer_cpp_docs.md)


## _

### `_write`

```
void Writer::close() {
  _write = &Writer::writeLattice;
}
```

[↑ Back to docs](writer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
