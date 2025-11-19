# Keywords Index: dictionary_compiler.cpp

**Source:** `third_party/ijma/src/libmecab/dictionary_compiler.cpp`
**Total Keywords:** 181

---


## A

### `ADD`

```

// ADD START - JUN
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `alias`

```
        MECAB_DEFAULT_CHARSET ")"  },
      { "charset",   't',  MECAB_DEFAULT_CHARSET, "ENC", "alias of -c"  },
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `are`

```
    if (!userdic.empty()) {
      CHECK_DIE(dic.size()) << "no dictionaries are specified";

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `argc`

```
 public:
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `argv`

```
 public:
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `assign`

```
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `assume`

```
// MODIFY END - JUN
        "ENC", "assume charset of input CSVs as ENC (default "
        MECAB_DEFAULT_CHARSET ")"  },
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## B

### `before`

```
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
// it would be reset to "MECAB_DEFAULT_CHARSET" before dictiona...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `below`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `binary`

```
      { "charset",   'c',  MECAB_DEFAULT_CHARSET, "ENC",
        "make charset of binary dictionary ENC (default "
        MECAB_DEFAULT_CHARSET ")"  ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `bool`

```
    const std::string outdir = param.get<std::string>("outdir");
    bool opt_unknown = param.get<bool>("unknown");
    bool opt_matrix = param.get<bo...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `build`

```
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## C

### `CHAR_PROPERTY_DEF_FILE`

```
      if (opt_charcategory || opt_unknown) {
        CharProperty::compile(DCONF(CHAR_PROPERTY_DEF_FILE),
                              DCONF(UNK_DEF_...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `CHAR_PROPERTY_FILE`

```
                              DCONF(UNK_DEF_FILE),
                              OCONF(CHAR_PROPERTY_FILE));
      }
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `CHECK_DIE`

```

    CHECK_DIE(param.load(DCONF(DICRC)))
        << "no such file or directory: " << DCONF(DICRC);
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `COPYRIGHT`

```
    if (!param.open(argc, argv, long_options)) {
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more i...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `CSVs`

```
// MODIFY END - JUN
        "ENC", "assume charset of input CSVs as ENC (default "
        MECAB_DEFAULT_CHARSET ")"  },
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `CharProperty`

```
      if (opt_charcategory || opt_unknown) {
        CharProperty::compile(DCONF(CHAR_PROPERTY_DEF_FILE),
                              DCONF(UNK_DEF_...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Connector`

```
      if (opt_matrix) {
        Connector::compile(DCONF(MATRIX_DEF_FILE),
                           OCONF(MATRIX_FILE));
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `c_str`

```

#define DCONF(file) create_filename(dicdir, std::string(file)).c_str()
#define OCONF(file) create_filename(outdir, std::string(file)).c_str()
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `category`

```
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `char`

```
#include "dictionary_rewriter.h"
#include "char_property.h"
#include "param.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `char_property`

```
#include "dictionary_rewriter.h"
#include "char_property.h"
#include "param.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `character`

```
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `charcategory`

```
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `charset`

```
      { "matrix",    'm',  0,   0,   "build connection matrix" },
      { "charset",   'c',  MECAB_DEFAULT_CHARSET, "ENC",
        "make charset of bi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `class`

```

class DictionaryComplier {
 public:
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `command`

```
// ADD START - JUN
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
// it would be reset to "MECAB_DEFAULT_CHARS...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `commented`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "\ndone!\n";
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `compile`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `compiling`

```
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
// it would be reset to "MECAB_DEFAULT_CHARSET" before dictiona...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `connection`

```
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "matrix",    'm',  0,   0,   "build connection matrix" },
      { "cha...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `connector`

```
#include "param.h"
#include "connector.h"
#include "dictionary.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `const`

```
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `cout`

```
    if (!param.open(argc, argv, long_options)) {
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more i...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `cpp`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `create_filename`

```

#define DCONF(file) create_filename(dicdir, std::string(file)).c_str()
#define OCONF(file) create_filename(outdir, std::string(file)).c_str()
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## D

### `DCONF`

```

#define DCONF(file) create_filename(dicdir, std::string(file)).c_str()
#define OCONF(file) create_filename(outdir, std::string(file)).c_str()
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `DICRC`

```

    CHECK_DIE(param.load(DCONF(DICRC)))
        << "no such file or directory: " << DCONF(DICRC);
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `DIR`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Dictionary`

```

class DictionaryComplier {
 public:
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `DictionaryComplier`

```

class DictionaryComplier {
 public:
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `default`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `define`

```
      { "node-format", 'F', 0,  "STR",
        "use STR as the user defined node format" },
      { "version",   'v',  0,   0,   "show the version and...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `defined`

```
      { "node-format", 'F', 0,  "STR",
        "use STR as the user defined node format" },
      { "version",   'v',  0,   0,   "show the version and...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dic`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dicdi`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dicdir`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dicrc`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dictionaries`

```
    if (userdic.empty())
      enum_csv_dictionaries(dicdir.c_str(), &dic);
    else
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dictionary`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dictionary_compiler`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dictionary_rewriter`

```
#include "mecab.h"
#include "dictionary_rewriter.h"
#include "char_property.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `dir`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `directory`

```
    CHECK_DIE(param.load(DCONF(DICRC)))
        << "no such file or directory: " << DCONF(DICRC);

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `disable`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "\ndone!\n";
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## E

### `ENC`

```
      { "matrix",    'm',  0,   0,   "build connection matrix" },
      { "charset",   'c',  MECAB_DEFAULT_CHARSET, "ENC",
        "make charset of bi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `END`

```
      { "dictionary-charset",  'f',  0,
// MODIFY END - JUN
        "ENC", "assume charset of input CSVs as ENC (default "
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `else`

```
      enum_csv_dictionaries(dicdir.c_str(), &dic);
    else
      dic = param.rest_args();
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `empty`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `enable`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `endif`

```
#include "config.h"
#endif

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `endl`

```
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more information." << std::endl;
      return -1;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `entry`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `enum_csv_dictionaries`

```
    if (userdic.empty())
      enum_csv_dictionaries(dicdir.c_str(), &dic);
    else
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `exit`

```
        "use STR as the user defined node format" },
      { "version",   'v',  0,   0,   "show the version and exit."  },
      { "help",      'h',  ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## F

### `FILE`

```
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
    ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `file`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `for`

```
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `format`

```
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      { "node-format", 'F', 0,  "STR",
        "use STR as the user defined node fo...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## G

### `gaki`

```
        MECAB_DEFAULT_CHARSET ")"  },
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0, ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `get`

```

    const std::string dicdir = param.get<std::string>("dicdir");
    const std::string outdir = param.get<std::string>("outdir");
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## H

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `help`

```
      { "version",   'v',  0,   0,   "show the version and exit."  },
      { "help",      'h',  0,   0,   "show this help and exit."  },
      { 0, 0...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `help_version`

```

    if (!param.help_version()) return 0;

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## I

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <map>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `information`

```
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more information." << std::endl;
      return -1;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `input`

```
// MODIFY END - JUN
        "ENC", "assume charset of input CSVs as ENC (default "
        MECAB_DEFAULT_CHARSET ")"  },
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `int`

```
 public:
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `iostream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
#include <map>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## J

### `JUN`

```
      { "charset",   't',  MECAB_DEFAULT_CHARSET, "ENC", "alias of -c"  },
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## L

### `LEFT_ID_FILE`

```
                          DCONF(MATRIX_FILE),
                          DCONF(LEFT_ID_FILE),
                          DCONF(RIGHT_ID_FILE),
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `load`

```

    CHECK_DIE(param.load(DCONF(DICRC)))
        << "no such file or directory: " << DCONF(DICRC);
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `long_options`

```
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## M

### `MATRIX_DEF_FILE`

```
      Dictionary::compile(param, dic,
                          DCONF(MATRIX_DEF_FILE),
                          DCONF(MATRIX_FILE),
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MATRIX_FILE`

```
                          DCONF(MATRIX_DEF_FILE),
                          DCONF(MATRIX_FILE),
                          DCONF(LEFT_ID_FILE),
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MECAB_DEFAULT_CHARSET`

```
      { "matrix",    'm',  0,   0,   "build connection matrix" },
      { "charset",   'c',  MECAB_DEFAULT_CHARSET, "ENC",
        "make charset of bi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MECAB_SYS_DIC`

```
        CHECK_DIE(dic.size()) << "no dictionaries are specified";
        param.set("type", MECAB_SYS_DIC);
        Dictionary::compile(param, dic,
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MECAB_UNK_DIC`

```
        tmp.push_back(DCONF(UNK_DEF_FILE));
        param.set("type", MECAB_UNK_DIC);
        Dictionary::compile(param, tmp,
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MECAB_USR_DIC`

```

      param.set("type", MECAB_USR_DIC);
      Dictionary::compile(param, dic,
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MODIFY`

```
      { "charset",   't',  MECAB_DEFAULT_CHARSET, "ENC", "alias of -c"  },
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `make`

```
      { "charset",   'c',  MECAB_DEFAULT_CHARSET, "ENC",
        "make charset of binary dictionary ENC (default "
        MECAB_DEFAULT_CHARSET ")"  ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `map`

```
#include <iostream>
#include <map>
#include <vector>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `maps`

```
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `matrix`

```
      { "charcategory", 'C', 0, 0,   "build character category maps" },
      { "matrix",    'm',  0,   0,   "build connection matrix" },
      { "cha...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `mecab`

```
#include <string>
#include "mecab.h"
#include "dictionary_rewriter.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `mecab_dict_index`

```

int mecab_dict_index(int argc, char **argv) {
  return MeCab::DictionaryComplier::run(argc, argv);
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `more`

```
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more information." << std::endl;
      return -1;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `ndone`

```
// below is commented out to disable print
//std::cout << "\ndone!\n";
// MODIFY END - JUN
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `node`

```
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      { "node-format", 'F', 0,  "STR",
        "use STR as the user defined node fo...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `ntry`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## O

### `OCONF`

```
#define DCONF(file) create_filename(dicdir, std::string(file)).c_str()
#define OCONF(file) create_filename(outdir, std::string(file)).c_str()

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Option`

```
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `only`

```
        MECAB_DEFAULT_CHARSET ")"  },
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0, ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `open`

```

    if (!param.open(argc, argv, long_options)) {
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `opt_charcategory`

```
    bool opt_matrix = param.get<bool>("matrix");
    bool opt_charcategory = param.get<bool>("charcategory");
    bool opt_sysdic = param.get<bool>("s...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `opt_matrix`

```
    bool opt_unknown = param.get<bool>("unknown");
    bool opt_matrix = param.get<bool>("matrix");
    bool opt_charcategory = param.get<bool>("charc...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `opt_sysdic`

```
    bool opt_charcategory = param.get<bool>("charcategory");
    bool opt_sysdic = param.get<bool>("sysdic");
    const std::string userdic = param.ge...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `opt_unknown`

```
    const std::string outdir = param.get<std::string>("outdir");
    bool opt_unknown = param.get<bool>("unknown");
    bool opt_matrix = param.get<bo...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `option`

```
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `out`

```
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   'o',   ".",   "DIR",
        "set DIR as output dir...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `outdir`

```
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   'o',   ".",   "DIR",
        "set DIR as output dir...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `output`

```
      { "outdir",   'o',   ".",   "DIR",
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## P

### `POS_ID_FILE`

```
                          DCONF(REWRITE_FILE),
                          DCONF(POS_ID_FILE),
                          userdic.c_str());
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Param`

```

    Param param;

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `param`

```
#include "char_property.h"
#include "param.h"
#include "connector.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `parameters`

```
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `posid`

```
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `print`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "\ndone!\n";
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `public`

```
class DictionaryComplier {
 public:
  static int run(int argc, char **argv) {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> tmp;
        tmp.push_back(DCONF(UNK_DEF_FILE));
        param.set("type", MECAB_UNK_DIC);
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## R

### `REWRITE_FILE`

```
                          DCONF(RIGHT_ID_FILE),
                          DCONF(REWRITE_FILE),
                          DCONF(POS_ID_FILE),
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `RIGHT_ID_FILE`

```
                          DCONF(LEFT_ID_FILE),
                          DCONF(RIGHT_ID_FILE),
                          DCONF(REWRITE_FILE),
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `reset`

```
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
// it would be reset to "MECAB_DEFAULT_CHARSET" before dictiona...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `rest_args`

```
    else
      dic = param.rest_args();

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `return`

```
                << "\ntry '--help' for more information." << std::endl;
      return -1;
    }
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `run`

```
 public:
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## S

### `START`

```
      { "charset",   't',  MECAB_DEFAULT_CHARSET, "ENC", "alias of -c"  },
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `STR`

```
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      { "node-format", 'F', 0,  "STR",
        "use STR as the user defined node fo...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `SYS_DIC_FILE`

```
                            DCONF(POS_ID_FILE),
                            OCONF(SYS_DIC_FILE));
      }
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `set`

```
    static const MeCab::Option long_options[] = {
      { "dicdir",   'd',   ".",   "DIR", "set DIR as dicdi (default \".\")" },
      { "outdir",   '...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `show`

```
        "use STR as the user defined node format" },
      { "version",   'v',  0,   0,   "show the version and exit."  },
      { "help",      'h',  ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `size`

```
    if (!userdic.empty()) {
      CHECK_DIE(dic.size()) << "no dictionaries are specified";

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `specified`

```
    if (!userdic.empty()) {
      CHECK_DIE(dic.size()) << "no dictionaries are specified";

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `speech`

```
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0,   "assign Part-of-speech id" },
      ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `static`

```
 public:
  static int run(int argc, char **argv) {
    static const MeCab::Option long_options[] = {
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `std`

```
    if (!param.open(argc, argv, long_options)) {
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more i...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `string`

```
#include <vector>
#include <string>
#include "mecab.h"
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `such`

```
    CHECK_DIE(param.load(DCONF(DICRC)))
        << "no such file or directory: " << DCONF(DICRC);

```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `sysdic`

```
    bool opt_charcategory = param.get<bool>("charcategory");
    bool opt_sysdic = param.get<bool>("sysdic");
    const std::string userdic = param.ge...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <iostream>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `taku`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `the`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `this`

```
      { "version",   'v',  0,   0,   "show the version and exit."  },
      { "help",      'h',  0,   0,   "show this help and exit."  },
      { 0, 0...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `tmp`

```
      if (opt_unknown) {
        std::vector<std::string> tmp;
        tmp.push_back(DCONF(UNK_DEF_FILE));
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `true`

```
      if (!opt_unknown && !opt_matrix && !opt_charcategory && !opt_sysdic) {
        opt_unknown = opt_matrix = opt_charcategory = opt_sysdic = true;
...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `type`

```

      param.set("type", MECAB_USR_DIC);
      Dictionary::compile(param, dic,
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## U

### `UNK_DEF_FILE`

```
        CharProperty::compile(DCONF(CHAR_PROPERTY_DEF_FILE),
                              DCONF(UNK_DEF_FILE),
                              OCONF(CH...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `UNK_DIC_FILE`

```
                            DCONF(POS_ID_FILE),
                            OCONF(UNK_DIC_FILE));
      }
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `undef`

```

#undef DCONF
#undef OCONF
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `unknown`

```
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `use`

```
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
    ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `user`

```
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
    ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `userdic`

```
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u',   0,   "FILE",   "build user dictionary" },
    ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## V

### `value`

```
// MODIFY START - JUN
// to enable the "dictionary-charset" entry in "dicrc" file, set the default value to empty below.
      //{ "dictionary-charset...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `vector`

```
#include <map>
#include <vector>
#include <string>
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `version`

```
        "use STR as the user defined node format" },
      { "version",   'v',  0,   0,   "show the version and exit."  },
      { "help",      'h',  ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## W

### `wakati`

```
        MECAB_DEFAULT_CHARSET ")"  },
      { "wakati",    'w',  0,   0,   "build wakati-gaki only dictionary", },
      { "posid",     'p',  0,   0, ...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `what`

```
    if (!param.open(argc, argv, long_options)) {
      std::cout << param.what() << "\n\n" <<  COPYRIGHT
                << "\ntry '--help' for more i...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `words`

```
        "set DIR as output dir (default \".\")" },
      { "unknown",  'U',   0,   0,   "build parameters for unknown words" },
      { "userdic",  'u...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)

### `would`

```
// if the "dictionary-charset" entry is not defined in "dicrc" file or command option,
// it would be reset to "MECAB_DEFAULT_CHARSET" before dictiona...
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//  $Id: dictionary_compiler.cpp 173 2009-04-18 08:10:57Z taku-ku $;
```

[↑ Back to docs](dictionary_compiler_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
