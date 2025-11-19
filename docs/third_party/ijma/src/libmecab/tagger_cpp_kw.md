# Keywords Index: tagger.cpp

**Source:** `third_party/ijma/src/libmecab/tagger.cpp`
**Total Keywords:** 270

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `after`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `all`

```
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" }...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `all_morphs`

```
  int                   lattice_level() const;
  void                  set_all_morphs(bool all_morphs);
  bool                  all_morphs() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `allocate`

```
    "open dictioanry with mutable mode (experimental)" },
  { "allocate-sentence",  'C', 0, 0,
    "allocate new memory for input sentence" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `analyze`

```
  CHECK_RETURN(str, static_cast<Node *>(0)) << "NULL pointer is given";
  const Node *bosNode = viterbi_.analyze(str, len);
  CHECK_RETURN(bosNode, st...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `arg`

```

bool TaggerImpl::open(int argc, char **argv) {
  Param param;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `argc`

```

bool TaggerImpl::open(int argc, char **argv) {
  Param param;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `argv`

```

bool TaggerImpl::open(int argc, char **argv) {
  Param param;
```

[↑ Back to docs](tagger_cpp_docs.md)


## B

### `BUF_SIZE`

```
        std::string sentence;
        char line[BUF_SIZE];
        for (;;) {
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Best`

```
  { "eon-format",        'S',  "", "STR",
    "use STR as the user-defined end-of-NBest format"   },
  { "unk-feature",       'x',  0, "STR",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `badbit`

```
          if (!ifs->getline(line, sizeof(line))) {
            ifs->clear(std::ios::eofbit|std::ios::badbit);
            break;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `begin_`

```
  scoped_ptr<NBestGenerator> nbest_;
  const char*                begin_;
  whatlog                    what_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `beginning`

```
  { "bos-format",        'B',  "", "STR",
    "use STR as the user-defined beginning-of-sentence format"   },
  { "eos-format",        'E',  "EOS\\n",...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `best`

```
#include "connector.h"
#include "nbest_generator.h"
#include "stream_wrapper.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `bool`

```
 public:
  bool                  open(Param *);
  bool                  open(int, char**);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `bos`

```
    "use STR as the user-defined unknown node format"   },
  { "bos-format",        'B',  "", "STR",
    "use STR as the user-defined beginning-of-sen...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `break`

```
    const Node *n = nextNode();
    if (!n) break;
    CHECK_0(writer_.write(&ostrs_, str, n)) << writer_.what();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `buffer`

```
#include "mecab.h"
#include "string_buffer.h"
#include "writer.h"
```

[↑ Back to docs](tagger_cpp_docs.md)


## C

### `CHECK_0`

```
  ostrs_.clear();
  CHECK_0(writer_.write(&ostrs_, str, n)) << writer_.what();
  ostrs_ << '\0';
```

[↑ Back to docs](tagger_cpp_docs.md)

### `CHECK_CLOSE_FALSE`

```
  Param param;
  CHECK_CLOSE_FALSE(param.open(argc, argv, long_options)) << param.what();
  return open(&param);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `CHECK_FALSE`

```
bool TaggerImpl::parseNBestInit(const char *str, size_t len) {
  CHECK_FALSE(viterbi_.lattice_level() >= 1) <<
      "use -l option to obtain N-Best r...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `CHECK_RETURN`

```
const Node *TaggerImpl::parseToNode(const char *str, size_t len) {
  CHECK_RETURN(str, static_cast<Node *>(0)) << "NULL pointer is given";
  const Nod...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Connector`

```
  Tokenizer                  tokenizer_;
  Connector                  connector_;
  Viterbi                    viterbi_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `c_str`

```

  MeCab::ostream_wrapper ofs(ofilename.c_str());
  if (!*ofs)
```

[↑ Back to docs](tagger_cpp_docs.md)

### `cerr`

```
      if (ifs->fail()) {
        std::cerr << "input-buffer overflow. "
                  << "The line is splitted. use -b #SIZE option." << std::endl...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `char`

```

const char *getGlobalError();
void setGlobalError(const char *str);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `charset`

```
      *ofs << "version:\t" << d->version << std::endl;
      *ofs << "charset:\t" << d->charset << std::endl;
      *ofs << "type:\t" << d->type   << ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)

### `class`

```
namespace MeCab {
class TaggerImpl: public Tagger {
 private:
```

[↑ Back to docs](tagger_cpp_docs.md)

### `clear`

```
  if (!n) return 0;
  ostrs_.clear();
  CHECK_0(writer_.write(&ostrs_, str, n)) << writer_.what();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `close`

```
  bool                  open(const char*);
  void                  close();
  const char*           parse(const char*);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `common`

```
#include "viterbi.h"
#include "common.h"
#include "param.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](tagger_cpp_docs.md)

### `connector`

```
#include "writer.h"
#include "connector.h"
#include "nbest_generator.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `connector_`

```
  Tokenizer                  tokenizer_;
  Connector                  connector_;
  Viterbi                    viterbi_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `const`

```

const char *getGlobalError();
void setGlobalError(const char *str);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `const_cast`

```
  if (!nbest_.get()) nbest_.reset(new NBestGenerator);
  nbest_->set(const_cast<Node *>(n));
  return true;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `cost`

```
    "set temparature parameter theta (default 0.75)"  },
  { "cost-factor",        'c',  "700",  "INT",
    "set cost factor (default 700)"  },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `cout`

```
#define WHAT_ERROR(msg) do {                    \
    std::cout << msg << std::endl;              \
    return EXIT_FAILURE; }                      \
```

[↑ Back to docs](tagger_cpp_docs.md)

### `cpp`

```
//
//  $Id: tagger.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `create`

```

Tagger *Tagger::create(int argc, char **argv) {
  return createTagger(argc, argv);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `cstring`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <iostream>
```

[↑ Back to docs](tagger_cpp_docs.md)


## D

### `DIR`

```
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `DictionaryInfo`

```
  const char           *formatNode(const Node *, char *, size_t);
  const DictionaryInfo *dictionary_info() const;
  void                  set_partial...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `default`

```
  { "lattice-level",      'l', "0", "INT",
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary informat...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `define`

```
  { "node-format",        'F',  "%m\\t%H\\n", "STR",
    "use STR as the user-defined node format" },
  { "unk-format",        'U',  "%m\\t%H\\n", "ST...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `defined`

```
  { "node-format",        'F',  "%m\\t%H\\n", "STR",
    "use STR as the user-defined node format" },
  { "unk-format",        'U',  "%m\\t%H\\n", "ST...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `delete`

```
    setGlobalError(tagger->what());
    delete tagger;
    return 0;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dicdir`

```
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dictioanry`

```
  { "open-mutable-dictionary", 'M', 0, 0,
    "open dictioanry with mutable mode (experimental)" },
  { "allocate-sentence",  'C', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dictionary`

```
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dictionary_info`

```
  const char           *formatNode(const Node *, char *, size_t);
  const DictionaryInfo *dictionary_info() const;
  void                  set_partial...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `directory`

```
  if (!*ofs)
    WHAT_ERROR("no such file or directory: " << ofilename);

```

[↑ Back to docs](tagger_cpp_docs.md)

### `dummy`

```

  // make a dummy node for EON
  Node eon_node;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dump`

```
    "set input buffer size (default 8192)" },
  { "dump-config", 'P', 0, 0, "dump MeCab parameters" },
  { "open-mutable-dictionary", 'M', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)

### `dump_config`

```
  if (param.get<bool>("dump-config")) {
    param.dump_config(&*ofs);
    return EXIT_FAILURE;
```

[↑ Back to docs](tagger_cpp_docs.md)


## E

### `EON`

```

  // make a dummy node for EON
  Node eon_node;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `EOS`

```
    "use STR as the user-defined beginning-of-sentence format"   },
  { "eos-format",        'E',  "EOS\\n", "STR",
    "use STR as the user-defined e...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `EXIT_FAILURE`

```
    std::cout << msg << std::endl;              \
    return EXIT_FAILURE; }                      \
  while (0);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `EXIT_SUCCESS`

```
    std::cout << param.what() << std::endl;
    return EXIT_SUCCESS;
  }
```

[↑ Back to docs](tagger_cpp_docs.md)

### `else`

```
        ifs->getline(ibuf, ibufsize);
      } else {
        std::string sentence;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `empty`

```
  std::string ofilename = param.get<std::string>("output");
  if (ofilename.empty()) ofilename = "-";

```

[↑ Back to docs](tagger_cpp_docs.md)

### `end`

```
#include "config.h"
#endif

```

[↑ Back to docs](tagger_cpp_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](tagger_cpp_docs.md)

### `endl`

```
#define WHAT_ERROR(msg) do {                    \
    std::cout << msg << std::endl;              \
    return EXIT_FAILURE; }                      \
```

[↑ Back to docs](tagger_cpp_docs.md)

### `eof`

```
  Node eon_node;
  memset(&eon_node, 0, sizeof(eon_node));
  eon_node.stat = MECAB_EON_NODE;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `eofbit`

```
          if (!ifs->getline(line, sizeof(line))) {
            ifs->clear(std::ios::eofbit|std::ios::badbit);
            break;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `eon`

```
    "use STR as the user-defined end-of-sentence format"   },
  { "eon-format",        'S',  "", "STR",
    "use STR as the user-defined end-of-NBest ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `eon_node`

```
  // make a dummy node for EON
  Node eon_node;
  memset(&eon_node, 0, sizeof(eon_node));
```

[↑ Back to docs](tagger_cpp_docs.md)

### `eos`

```
    "use STR as the user-defined beginning-of-sentence format"   },
  { "eos-format",        'E',  "EOS\\n", "STR",
    "use STR as the user-defined e...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `exit`

```
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a'...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `experimental`

```
  { "open-mutable-dictionary", 'M', 0, 0,
    "open dictioanry with mutable mode (experimental)" },
  { "allocate-sentence",  'C', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)


## F

### `FILE`

```
const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",   ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `FLOAT`

```
    "output N best results (default 1)" },
  { "theta",        't',  "0.75",  "FLOAT",
    "set temparature parameter theta (default 0.75)"  },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `factor`

```
    "set temparature parameter theta (default 0.75)"  },
  { "cost-factor",        'c',  "700",  "INT",
    "set cost factor (default 700)"  },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `fail`

```
      if (ifs->eof() && !ibuf[0]) return false;
      if (ifs->fail()) {
        std::cerr << "input-buffer overflow. "
```

[↑ Back to docs](tagger_cpp_docs.md)

### `false`

```
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" }...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `feature`

```
    "use STR as the user-defined end-of-NBest format"   },
  { "unk-feature",       'x',  0, "STR",
    "use STR as the feature for unknown word" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `file`

```
const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",   ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `filename`

```

  std::string ofilename = param.get<std::string>("output");
  if (ofilename.empty()) ofilename = "-";
```

[↑ Back to docs](tagger_cpp_docs.md)

### `float`

```
  bool                  partial() const;
  void                  set_theta(float theta);
  float                 theta() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `flush`

```
      if (!r)  WHAT_ERROR(tagger.what());
      *ofs << r << std::flush;
    }
```

[↑ Back to docs](tagger_cpp_docs.md)

### `for`

```
  { "lattice-level",      'l', "0", "INT",
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary informat...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `format`

```
  { "lattice-level",      'l', "0", "INT",
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary informat...
```

[↑ Back to docs](tagger_cpp_docs.md)


## G

### `get`

```

const char *getGlobalError();
void setGlobalError(const char *str);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `getline`

```
      if (!partial) {
        ifs->getline(ibuf, ibufsize);
      } else {
```

[↑ Back to docs](tagger_cpp_docs.md)

### `given`

```
const Node *TaggerImpl::parseToNode(const char *str, size_t len) {
  CHECK_RETURN(str, static_cast<Node *>(0)) << "NULL pointer is given";
  const Nod...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `global`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  std::locale::global(std::locale("C"));
#endif
```

[↑ Back to docs](tagger_cpp_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `help`

```
  { "version",        'v',  0, 0,     "show the version and exit." },
  { "help",          'h',  0, 0,     "show this help and exit." },
  { 0, 0, 0, ...
```

[↑ Back to docs](tagger_cpp_docs.md)


## I

### `INT`

```
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
  { "lattice-level",      'l', "0", "INT",
    "lattice information level...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Invoke`

```
  /**
   * Invoke after invoking nextNode();
   */
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ibuf`

```

  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ibuf_`

```

  MeCab::scoped_array<char> ibuf_(new char[ibufsize]);
  char *ibuf =ibuf_.get();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ibufsize`

```

  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ifs`

```
  for (size_t i = 0; i < rest.size(); ++i) {
    MeCab::istream_wrapper ifs(rest[i].c_str());
    if (!*ifs) WHAT_ERROR("no such file or directory: " ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <iostream>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `info`

```
  { "lattice-level",      'l', "0", "INT",
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary informat...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `information`

```
  { "lattice-level",      'l', "0", "INT",
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary informat...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `input`

```
    "use STR as the feature for unknown word" },
  { "input-buffer-size",  'b',  0, "INT",
    "set input buffer size (default 8192)" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `int`

```
  bool                  open(Param *);
  bool                  open(int, char**);
  bool                  open(const char*);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `invalid`

```
  if (nbest <= 0 || nbest > NBEST_MAX)
    WHAT_ERROR("invalid N value");

```

[↑ Back to docs](tagger_cpp_docs.md)

### `invoke`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `invoking`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `ios`

```
#include <cstring>
#include <iostream>

```

[↑ Back to docs](tagger_cpp_docs.md)

### `iostream`

```
#include <cstring>
#include <iostream>

```

[↑ Back to docs](tagger_cpp_docs.md)

### `istream_wrapper`

```
  for (size_t i = 0; i < rest.size(); ++i) {
    MeCab::istream_wrapper ifs(rest[i].c_str());
    if (!*ifs) WHAT_ERROR("no such file or directory: " ...
```

[↑ Back to docs](tagger_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)


## L

### `lattice`

```
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
  { "lattice-level",      'l', "0", "INT",
    "lattice information level...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `lattice_level`

```
  float                 theta() const;
  void                  set_lattice_level(int level);
  int                   lattice_level() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `left`

```
      *ofs << "size:\t" << d->size << std::endl;
      *ofs << "left size:\t" << d->lsize << std::endl;
      *ofs << "right size:\t" << d->rsize << s...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `len`

```
const char *TaggerImpl::parse(const char *str) {
  return parse(str, std::strlen(str));
}
```

[↑ Back to docs](tagger_cpp_docs.md)

### `len2`

```
const char *TaggerImpl::parse(const char *str, size_t len,
                              char *out, size_t len2) {
  const Node *n = parseToNode(str, ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `level`

```
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
  { "lattice-level",      'l', "0", "INT",
    "lattice information level...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `line`

```
      if (!partial) {
        ifs->getline(ibuf, ibufsize);
      } else {
```

[↑ Back to docs](tagger_cpp_docs.md)

### `load_dictionary_resource`

```

  CHECK_CLOSE_FALSE(load_dictionary_resource(param)) << param->what();

```

[↑ Back to docs](tagger_cpp_docs.md)

### `locale`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  std::locale::global(std::locale("C"));
#endif
```

[↑ Back to docs](tagger_cpp_docs.md)

### `long`

```

const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `long_options`

```

const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `lsize`

```
      *ofs << "size:\t" << d->size << std::endl;
      *ofs << "left size:\t" << d->lsize << std::endl;
      *ofs << "right size:\t" << d->rsize << s...
```

[↑ Back to docs](tagger_cpp_docs.md)


## M

### `MAX_INPUT_BUFFER_SIZE`

```

  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `MECAB_EON_NODE`

```
  memset(&eon_node, 0, sizeof(eon_node));
  eon_node.stat = MECAB_EON_NODE;
  eon_node.next = 0;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `MIN_INPUT_BUFFER_SIZE`

```
                                            ("input-buffer-size"),
                                            MIN_INPUT_BUFFER_SIZE));

```

[↑ Back to docs](tagger_cpp_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `make`

```

  // make a dummy node for EON
  Node eon_node;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `mecab`

```
#include "param.h"
#include "mecab.h"
#include "string_buffer.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `mecab_do`

```

int mecab_do(int argc, char **argv) {
#define WHAT_ERROR(msg) do {                    \
```

[↑ Back to docs](tagger_cpp_docs.md)

### `memory`

```
  { "allocate-sentence",  'C', 0, 0,
    "allocate new memory for input sentence" },
  { "nbest",        'N', "1",    "INT",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `memset`

```
  Node eon_node;
  memset(&eon_node, 0, sizeof(eon_node));
  eon_node.stat = MECAB_EON_NODE;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `mode`

```
    "set output format type (wakati,none,...)" },
  { "partial",            'p',  0, 0,      "partial parsing mode" },
  { "node-format",        'F', ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `more`

```
  const Node *n = nbest_->next();
  CHECK_RETURN(n, static_cast<const Node*>(0)) << "no more results";
  score = n ? nbest_->nextScore() : 0;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `morphs`

```
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" }...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `msg`

```
int mecab_do(int argc, char **argv) {
#define WHAT_ERROR(msg) do {                    \
    std::cout << msg << std::endl;              \
```

[↑ Back to docs](tagger_cpp_docs.md)

### `mutable`

```
  { "dump-config", 'P', 0, 0, "dump MeCab parameters" },
  { "open-mutable-dictionary", 'M', 0, 0,
    "open dictioanry with mutable mode (experimenta...
```

[↑ Back to docs](tagger_cpp_docs.md)


## N

### `N10`

```
      "use -l option to obtain N-Best results"
      ". e.g., mecab -N10 -l1";
  const Node *n = parseToNode(str, len);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `NBEST_MAX`

```
  const int nbest = param.get<int>("nbest");
  if (nbest <= 0 || nbest > NBEST_MAX)
    WHAT_ERROR("invalid N value");
```

[↑ Back to docs](tagger_cpp_docs.md)

### `NBest`

```
  { "eon-format",        'S',  "", "STR",
    "use STR as the user-defined end-of-NBest format"   },
  { "unk-feature",       'x',  0, "STR",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `NBestGenerator`

```
  Writer                     writer_;
  scoped_ptr<NBestGenerator> nbest_;
  const char*                begin_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `NULL`

```
const Node *TaggerImpl::parseToNode(const char *str, size_t len) {
  CHECK_RETURN(str, static_cast<Node *>(0)) << "NULL pointer is given";
  const Nod...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Node`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `name`

```

namespace {

```

[↑ Back to docs](tagger_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](tagger_cpp_docs.md)

### `nbest`

```
#include "connector.h"
#include "nbest_generator.h"
#include "stream_wrapper.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `nbest_`

```
#include "connector.h"
#include "nbest_generator.h"
#include "stream_wrapper.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `nbest_generator`

```
#include "connector.h"
#include "nbest_generator.h"
#include "stream_wrapper.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `new`

```
  { "allocate-sentence",  'C', 0, 0,
    "allocate new memory for input sentence" },
  { "nbest",        'N', "1",    "INT",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `next`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `node`

```
  { "partial",            'p',  0, 0,      "partial parsing mode" },
  { "node-format",        'F',  "%m\\t%H\\n", "STR",
    "use STR as the user-def...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `none`

```
  { "output-format-type", 'O',  0, "TYPE",
    "set output format type (wakati,none,...)" },
  { "partial",            'p',  0, 0,      "partial parsi...
```

[↑ Back to docs](tagger_cpp_docs.md)


## O

### `Option`

```

const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `obtain`

```
  CHECK_FALSE(viterbi_.lattice_level() >= 1) <<
      "use -l option to obtain N-Best results"
      ". e.g., mecab -N10 -l1";
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ofilename`

```

  std::string ofilename = param.get<std::string>("output");
  if (ofilename.empty()) ofilename = "-";
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ofs`

```

  MeCab::ostream_wrapper ofs(ofilename.c_str());
  if (!*ofs)
```

[↑ Back to docs](tagger_cpp_docs.md)

### `open`

```
  { "dump-config", 'P', 0, 0, "dump MeCab parameters" },
  { "open-mutable-dictionary", 'M', 0, 0,
    "open dictioanry with mutable mode (experimenta...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `option`

```

const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ostream_wrapper`

```

  MeCab::ostream_wrapper ofs(ofilename.c_str());
  if (!*ofs)
```

[↑ Back to docs](tagger_cpp_docs.md)

### `ostrs_`

```
  Viterbi                    viterbi_;
  StringBuffer               ostrs_;
  Writer                     writer_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `out`

```
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" }...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `output`

```
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" }...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `overflow`

```
  os << '\0';
  CHECK_0(os.str()) << "output buffer overflow";
  return os.str();
```

[↑ Back to docs](tagger_cpp_docs.md)


## P

### `Param`

```
 public:
  bool                  open(Param *);
  bool                  open(int, char**);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `param`

```
#include "common.h"
#include "param.h"
#include "mecab.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `parameter`

```
    "set input buffer size (default 8192)" },
  { "dump-config", 'P', 0, 0, "dump MeCab parameters" },
  { "open-mutable-dictionary", 'M', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)

### `parameters`

```
    "set input buffer size (default 8192)" },
  { "dump-config", 'P', 0, 0, "dump MeCab parameters" },
  { "open-mutable-dictionary", 'M', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)

### `parse`

```
  void                  close();
  const char*           parse(const char*);
  const char*           parse(const char*, size_t);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `parsing`

```
    "set output format type (wakati,none,...)" },
  { "partial",            'p',  0, 0,      "partial parsing mode" },
  { "node-format",        'F', ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `partial`

```
    "set output format type (wakati,none,...)" },
  { "partial",            'p',  0, 0,      "partial parsing mode" },
  { "node-format",        'F', ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `pointer`

```
const Node *TaggerImpl::parseToNode(const char *str, size_t len) {
  CHECK_RETURN(str, static_cast<Node *>(0)) << "NULL pointer is given";
  const Nod...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `private`

```
class TaggerImpl: public Tagger {
 private:
  Tokenizer                  tokenizer_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `public`

```
namespace MeCab {
class TaggerImpl: public Tagger {
 private:
```

[↑ Back to docs](tagger_cpp_docs.md)

### `push_back`

```

  if (rest.empty()) rest.push_back("-");

```

[↑ Back to docs](tagger_cpp_docs.md)


## R

### `rcfile`

```
const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",   ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `reset`

```
  if (!n) return false;
  if (!nbest_.get()) nbest_.reset(new NBestGenerator);
  nbest_->set(const_cast<Node *>(n));
```

[↑ Back to docs](tagger_cpp_docs.md)

### `resource`

```
const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",   ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `rest`

```

  const std::vector<std::string>& rest_ = param.rest_args();
  std::vector<std::string> rest = rest_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `rest_`

```

  const std::vector<std::string>& rest_ = param.rest_args();
  std::vector<std::string> rest = rest_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `rest_args`

```

  const std::vector<std::string>& rest_ = param.rest_args();
  std::vector<std::string> rest = rest_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `results`

```
  { "nbest",        'N', "1",    "INT",
    "output N best results (default 1)" },
  { "theta",        't',  "0.75",  "FLOAT",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `return`

```
const char *TaggerImpl::what() {
  return what_.str();
}
```

[↑ Back to docs](tagger_cpp_docs.md)

### `right`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)

### `rsize`

```
      *ofs << "left size:\t" << d->lsize << std::endl;
      *ofs << "right size:\t" << d->rsize << std::endl;
      *ofs << std::endl;
```

[↑ Back to docs](tagger_cpp_docs.md)


## S

### `SIZE`

```

  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `STR`

```
  { "partial",            'p',  0, 0,      "partial parsing mode" },
  { "node-format",        'F',  "%m\\t%H\\n", "STR",
    "use STR as the user-def...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `StringBuffer`

```
  Viterbi                    viterbi_;
  StringBuffer               ostrs_;
  Writer                     writer_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `scoped_array`

```

  MeCab::scoped_array<char> ibuf_(new char[ibufsize]);
  char *ibuf =ibuf_.get();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `scoped_ptr`

```
  Writer                     writer_;
  scoped_ptr<NBestGenerator> nbest_;
  const char*                begin_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `score`

```
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode

```

[↑ Back to docs](tagger_cpp_docs.md)

### `sentence`

```
  { "bos-format",        'B',  "", "STR",
    "use STR as the user-defined beginning-of-sentence format"   },
  { "eos-format",        'E',  "EOS\\n",...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `set`

```
const char *getGlobalError();
void setGlobalError(const char *str);

```

[↑ Back to docs](tagger_cpp_docs.md)

### `set_all_morphs`

```
  int                   lattice_level() const;
  void                  set_all_morphs(bool all_morphs);
  bool                  all_morphs() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `set_lattice_level`

```
  float                 theta() const;
  void                  set_lattice_level(int level);
  int                   lattice_level() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `set_partial`

```
  const DictionaryInfo *dictionary_info() const;
  void                  set_partial(bool partial);
  bool                  partial() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `set_theta`

```
  bool                  partial() const;
  void                  set_theta(float theta);
  float                 theta() const;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `show`

```
    "lattice information level (default 0)" },
  { "dictionary-info",  'D', 0, 0, "show dictionary information and exit" },
  { "all-morphs",      'a'...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `size`

```
    "use STR as the feature for unknown word" },
  { "input-buffer-size",  'b',  0, "INT",
    "set input buffer size (default 8192)" },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `size_t`

```
  const char*           parse(const char*);
  const char*           parse(const char*, size_t);
  const char*           parse(const char*, size_t, cha...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `sizeof`

```
  Node eon_node;
  memset(&eon_node, 0, sizeof(eon_node));
  eon_node.stat = MECAB_EON_NODE;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `splitted`

```
        std::cerr << "input-buffer overflow. "
                  << "The line is splitted. use -b #SIZE option." << std::endl;
        ifs->clear();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `stat`

```
  CHECK_0(writer_.writeNode(&ostrs_,
                            static_cast<const char *>(begin_), node))
      <<  writer_.what();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `static_cast`

```
  CHECK_0(writer_.writeNode(&ostrs_,
                            static_cast<const char *>(begin_), node))
      <<  writer_.what();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `std`

```

  if (param->get<std::string>("output-format-type") == "dump") {
    set_lattice_level(3);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <iostream>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `strcmp`

```
          sentence += '\n';
          if (std::strcmp(line, "EOS") == 0 || line[0] == '\0')
            break;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `stream_wrapper`

```
#include "nbest_generator.h"
#include "stream_wrapper.h"

```

[↑ Back to docs](tagger_cpp_docs.md)

### `string`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
#include <iostream>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `string_buffer`

```
#include "mecab.h"
#include "string_buffer.h"
#include "writer.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `strlen`

```
const char *TaggerImpl::parse(const char *str) {
  return parse(str, std::strlen(str));
}
```

[↑ Back to docs](tagger_cpp_docs.md)

### `strncpy`

```
        }
        std::strncpy(ibuf, sentence.c_str(), ibufsize);
      }
```

[↑ Back to docs](tagger_cpp_docs.md)

### `such`

```
  if (!*ofs)
    WHAT_ERROR("no such file or directory: " << ofilename);

```

[↑ Back to docs](tagger_cpp_docs.md)

### `surface`

```
  eon_node.next = 0;
  eon_node.surface = "";
  writer_.writeNode(&ostrs_, str, &eon_node);
```

[↑ Back to docs](tagger_cpp_docs.md)

### `system`

```
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "...
```

[↑ Back to docs](tagger_cpp_docs.md)


## T

### `TYPE`

```
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" },
  { "output-format-type", 'O',  0, "TYPE",
    "set output format type (wak...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Tagger`

```
namespace MeCab {
class TaggerImpl: public Tagger {
 private:
```

[↑ Back to docs](tagger_cpp_docs.md)

### `TaggerImpl`

```
namespace MeCab {
class TaggerImpl: public Tagger {
 private:
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <cstring>
```

[↑ Back to docs](tagger_cpp_docs.md)

### `The`

```
        std::cerr << "input-buffer overflow. "
                  << "The line is splitted. use -b #SIZE option." << std::endl;
        ifs->clear();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Tokenizer`

```
 private:
  Tokenizer                  tokenizer_;
  Connector                  connector_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `tagger`

```
//
//  $Id: tagger.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `taku`

```
//
//  $Id: tagger.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `temparature`

```
  { "theta",        't',  "0.75",  "FLOAT",
    "set temparature parameter theta (default 0.75)"  },
  { "cost-factor",        'c',  "700",  "INT",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `the`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)

### `theta`

```
    "output N best results (default 1)" },
  { "theta",        't',  "0.75",  "FLOAT",
    "set temparature parameter theta (default 0.75)"  },
```

[↑ Back to docs](tagger_cpp_docs.md)

### `this`

```
  { "version",        'v',  0, 0,     "show the version and exit." },
  { "help",          'h',  0, 0,     "show this help and exit." },
  { 0, 0, 0, ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `tokenizer_`

```
 private:
  Tokenizer                  tokenizer_;
  Connector                  connector_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `true`

```
    set_lattice_level(3);
    set_all_morphs(true);
  }
```

[↑ Back to docs](tagger_cpp_docs.md)

### `type`

```
  { "all-morphs",      'a', 0, 0,    "output all morphs(default false)" },
  { "output-format-type", 'O',  0, "TYPE",
    "set output format type (wak...
```

[↑ Back to docs](tagger_cpp_docs.md)


## U

### `undef`

```

#undef WHAT_ERROR
}
```

[↑ Back to docs](tagger_cpp_docs.md)

### `unk`

```
    "use STR as the user-defined node format" },
  { "unk-format",        'U',  "%m\\t%H\\n", "STR",
    "use STR as the user-defined unknown node for...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `unknown`

```
  { "unk-format",        'U',  "%m\\t%H\\n", "STR",
    "use STR as the user-defined unknown node format"   },
  { "bos-format",        'B',  "", "STR...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `use`

```
const MeCab::Option long_options[] = {
  { "rcfile",        'r',  0, "FILE",    "use FILE as resource file" },
  { "dicdir",        'd',  0, "DIR",   ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `user`

```
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `userdic`

```
  { "dicdir",        'd',  0, "DIR",    "set DIR  as a system dicdir" },
  { "userdic",        'u',  0, "FILE",    "use FILE as a user dictionary" },
...
```

[↑ Back to docs](tagger_cpp_docs.md)


## V

### `VERSION`

```
const char *Tagger::version() {
  return VERSION;
}
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Viterbi`

```
  Connector                  connector_;
  Viterbi                    viterbi_;
  StringBuffer               ostrs_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `value`

```
  if (nbest <= 0 || nbest > NBEST_MAX)
    WHAT_ERROR("invalid N value");

```

[↑ Back to docs](tagger_cpp_docs.md)

### `vector`

```

  const std::vector<std::string>& rest_ = param.rest_args();
  std::vector<std::string> rest = rest_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `version`

```
  { "output",        'o',  0,    "FILE",  "set the output file name" },
  { "version",        'v',  0, 0,     "show the version and exit." },
  { "hel...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `virtual`

```
  TaggerImpl() {}
  virtual ~TaggerImpl() { this->close(); }
};
```

[↑ Back to docs](tagger_cpp_docs.md)

### `viterbi`

```

#include "viterbi.h"
#include "common.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `viterbi_`

```
  Connector                  connector_;
  Viterbi                    viterbi_;
  StringBuffer               ostrs_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `void`

```
const char *getGlobalError();
void setGlobalError(const char *str);

```

[↑ Back to docs](tagger_cpp_docs.md)


## W

### `WHAT`

```
  if (param->get<bool>("help")) {
    WHAT << param->help();
    close();
```

[↑ Back to docs](tagger_cpp_docs.md)

### `WHAT_ERROR`

```
int mecab_do(int argc, char **argv) {
#define WHAT_ERROR(msg) do {                    \
    std::cout << msg << std::endl;              \
```

[↑ Back to docs](tagger_cpp_docs.md)

### `Writer`

```
  StringBuffer               ostrs_;
  Writer                     writer_;
  scoped_ptr<NBestGenerator> nbest_;
```

[↑ Back to docs](tagger_cpp_docs.md)

### `wakati`

```
  { "output-format-type", 'O',  0, "TYPE",
    "set output format type (wakati,none,...)" },
  { "partial",            'p',  0, 0,      "partial parsi...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `what`

```
  const char*                begin_;
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode
```

[↑ Back to docs](tagger_cpp_docs.md)

### `what_`

```
  const char*                begin_;
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode
```

[↑ Back to docs](tagger_cpp_docs.md)

### `whatlog`

```
  const char*                begin_;
  whatlog                    what_;
  long                       score; //invoke after invoking nextNode
```

[↑ Back to docs](tagger_cpp_docs.md)

### `while`

```
    return EXIT_FAILURE; }                      \
  while (0);

```

[↑ Back to docs](tagger_cpp_docs.md)

### `with`

```
  { "open-mutable-dictionary", 'M', 0, 0,
    "open dictioanry with mutable mode (experimental)" },
  { "allocate-sentence",  'C', 0, 0,
```

[↑ Back to docs](tagger_cpp_docs.md)

### `word`

```
  { "unk-feature",       'x',  0, "STR",
    "use STR as the feature for unknown word" },
  { "input-buffer-size",  'b',  0, "INT",
```

[↑ Back to docs](tagger_cpp_docs.md)

### `write`

```
#include "string_buffer.h"
#include "writer.h"
#include "connector.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `writer`

```
#include "string_buffer.h"
#include "writer.h"
#include "connector.h"
```

[↑ Back to docs](tagger_cpp_docs.md)

### `writer_`

```
  StringBuffer               ostrs_;
  Writer                     writer_;
  scoped_ptr<NBestGenerator> nbest_;
```

[↑ Back to docs](tagger_cpp_docs.md)


## Y

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](tagger_cpp_docs.md)


## _

### `_max`

```
  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
                                    ...
```

[↑ Back to docs](tagger_cpp_docs.md)

### `_min`

```

  size_t ibufsize = MeCab::_min(MAX_INPUT_BUFFER_SIZE,
                                MeCab::_max(param.get<int>
```

[↑ Back to docs](tagger_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
