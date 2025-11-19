# Keywords Index: dictionary.cpp

**Source:** `third_party/ijma/src/libmecab/dictionary.cpp`
**Total Keywords:** 281

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `aligned`

```

  // needs to be 8byte(64bit) aligned
  while (tbuf.size() % 8 != 0) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `allocate`

```

  // allocate memory for user dict, and copy its content from stream to memory
  if(dict) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `append`

```

      // append to output buffer
      if (!wakati) fbuf.append(key.data(), key.size());
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `are`

```
      CHECK_DIE(lid >= 0 && rid >= 0 && matrix.is_valid(lid, rid))
          << "invalid ids are found lid=" << lid << " rid=" << rid;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `array`

```
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
    return 1;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `atoi`

```
      w = col[0];
      lid = std::atoi(col[1]);
      rid = std::atoi(col[2]);
```

[↑ Back to docs](dictionary_cpp_docs.md)


## B

### `BUF_SIZE`

```

    char line[BUF_SIZE];
    size_t num = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `backward`

```

  // for backward compatibility
  std::string config_charset = param.get<std::string>("config-charset");
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `begin`

```

  const char *ptr = dmmap_->begin();

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `below`

```
// MODIFY START - JUN
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `binary`

```
  if(dict) {
    p_strstream = new std::ostringstream(std::ios::binary|std::ios::out);
    p_ost.reset(p_strstream);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `bool`

```

bool Dictionary::open(const char *file,
                      const char *mode) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `broken`

```
  CHECK_CLOSE_FALSE(dmmap_->size() >= 100)
      << "dictionary file is broken: " << file;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `bsize`

```

  size_t bsize = 0;
  size_t idx = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `buffer`

```

      // append to output buffer
      if (!wakati) fbuf.append(key.data(), key.size());
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `build`

```
  Darts::DoubleArray da;
  CHECK_DIE(da.build(str.size(), const_cast<char **>(&str[0]),
                     &len[0], &val[0], &progress_bar_darts) ==...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `building`

```
                     &len[0], &val[0], &progress_bar_darts) == 0)
      << "unkown error in building double-array";

```

[↑ Back to docs](dictionary_cpp_docs.md)


## C

### `CHECK_CLOSE_FALSE`

```

  CHECK_CLOSE_FALSE(dmmap_->size() >= 100)
      << "dictionary file is broken: " << file;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `CHECK_DIE`

```

  CHECK_DIE(!from.empty()) << "input dictionary charset is empty";
  CHECK_DIE(!to.empty())   << "output dictionary charset is empty";
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Connector`

```
                         const char *output) {
  Connector matrix;
  scoped_ptr<DictionaryRewriter> rewrite(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Context`

```
  scoped_ptr<POSIDGenerator> posid(0);
  scoped_ptr<ContextID> cid(0);
  scoped_ptr<Writer> writer(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ContextID`

```
  scoped_ptr<POSIDGenerator> posid(0);
  scoped_ptr<ContextID> cid(0);
  scoped_ptr<Writer> writer(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `c_str`

```
  Iconv iconv;
  CHECK_DIE(iconv.open(from.c_str(), to.c_str()))
      << "iconv_open() failed with from=" << from << " to=" << to;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `cerr`

```
      if (type == MECAB_UNK_DIC) {
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `char`

```

bool Dictionary::open(const char *file,
                      const char *mode) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `charset`

```

  charset_ = ptr;
  ptr += 32;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `charset_`

```

  charset_ = ptr;
  ptr += 32;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `check`

```
  std::ostringstream* p_strstream = 0;
  // check whether is user dict
  const jma::DictUnit* dict = jmaUserDictionary->getDict(output);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `cid`

```
  scoped_ptr<POSIDGenerator> posid(0);
  scoped_ptr<ContextID> cid(0);
  scoped_ptr<Writer> writer(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `clear`

```
        CHECK_DIE(writer.get());
        os->clear();
        CHECK_DIE(writer->writeNode(&*os,
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `close`

```

void Dictionary::close() {
  MMAP_CLOSE(char, dmmap_);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `col`

```
    while (is->getline(line, sizeof(line))) {
      char *col[8];
      const size_t n = tokenizeCSV(line, col, 5);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `commented`

```
// MODIFY START - JUN
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `common`

```
#include "dictionary.h"
#include "common.h"
#include "mempool.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `compatibility`

```

  // for backward compatibility
  std::string config_charset = param.get<std::string>("config-charset");
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `compile`

```

bool Dictionary::compile(const Param &param,
                         const std::vector<std::string> &dics,
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `compound`

```
      token->feature = offset;
      token->compound = 0;
      dic.push_back(std::pair<std::string, Token*>(w, token));
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `config`

```
  // for backward compatibility
  std::string config_charset = param.get<std::string>("config-charset");
  if (config_charset.empty()) config_charset ...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `config_charset`

```
  // for backward compatibility
  std::string config_charset = param.get<std::string>("config-charset");
  if (config_charset.empty()) config_charset ...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `config_iconv`

```

  Iconv config_iconv;
  CHECK_DIE(config_iconv.open(config_charset.c_str(), from.c_str()))
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `connector`

```
#include "dictionary_rewriter.h"
#include "connector.h"
#include "context_id.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `const`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `const_cast`

```
  ptr += 32;
  da_.set_array(reinterpret_cast<void *>(const_cast<char*>(ptr)));

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `content`

```

  // allocate memory for user dict, and copy its content from stream to memory
  if(dict) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `context_id`

```
#include "connector.h"
#include "context_id.h"
#include "utils.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `continue`

```
        std::cerr << "empty word is found, discard this line" << std::endl;
        continue;
      }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `conversion`

```
      if (!iconv.convert(&feature)) {
        std::cerr << "iconv conversion failed. skip this entry"
                  << std::endl;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `convert`

```

      if (!iconv.convert(&feature)) {
        std::cerr << "iconv conversion failed. skip this entry"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `copy`

```

  // allocate memory for user dict, and copy its content from stream to memory
  if(dict) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `cost`

```
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `cout`

```
// below is commented out to disable print
//std::cout << "reading " << dics[i] << " ... ";
// MODIFY END - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `cpp`

```
//
//  $Id: dictionary.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `current`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)


## D

### `DIC_VERSION`

```
  read_static<unsigned int>(&ptr, version_);
  CHECK_CLOSE_FALSE(version_ == DIC_VERSION)
      << "incompatible version: " << version_;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Darts`

```
  std::vector<size_t> len;
  std::vector<Darts::DoubleArray::result_type> val;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `DictUnit`

```
    const char* filename = dics[i].c_str();
    const jma::DictUnit* dict = jmaUserDictionary->getDict(filename);
    if(dict) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Dictionary`

```
#include <string> // string
#include "jma_dictionary.h" // JMA_UserDictionary

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `DictionaryMagicID`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `DictionaryRewriter`

```
  Connector matrix;
  scoped_ptr<DictionaryRewriter> rewrite(0);
  scoped_ptr<POSIDGenerator> posid(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `DoubleArray`

```
  std::vector<size_t> len;
  std::vector<Darts::DoubleArray::result_type> val;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `da_`

```
  ptr += 32;
  da_.set_array(reinterpret_cast<void *>(const_cast<char*>(ptr)));

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `data`

```
      // append to output buffer
      if (!wakati) fbuf.append(key.data(), key.size());
      offset += key.size();
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `delete`

```
                sizeof(Token));
    delete dic[i].second;
  }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `denied`

```

  CHECK_DIE(*p_ost) << "permission denied: " << output;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dic`

```
//
//  $Id: dictionary.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dics`

```
bool Dictionary::compile(const Param &param,
                         const std::vector<std::string> &dics,
                         const char *matri...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dict`

```
//
//  $Id: dictionary.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dictionary`

```
//
//  $Id: dictionary.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dictionary_rewriter`

```
#include "mempool.h"
#include "dictionary_rewriter.h"
#include "connector.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `directory`

```
      } else {
        CHECK_DIE(*is) << "no such file or directory: " << dics[i];
      }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `disable`

```
// MODIFY START - JUN
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `discard`

```
      if (w.empty()) {
        std::cerr << "empty word is found, discard this line" << std::endl;
        continue;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dmmap_`

```
  filename_ = file;
  MMAP_OPEN(char, dmmap_, filename_, mode);

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `double`

```
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
    return 1;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dsize`

```

  unsigned int dsize;
  unsigned int tsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `dummy`

```
  unsigned int magic;
  unsigned int dummy;

```

[↑ Back to docs](dictionary_cpp_docs.md)


## E

### `END`

```
    return 1;
// MODIFY END - JUN
}
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `else`

```
        is = &user_iss;
    } else {
        ifs.open(filename);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `emitting`

```
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
    return 1;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `empty`

```
  std::string config_charset = param.get<std::string>("config-charset");
  if (config_charset.empty()) config_charset = from;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `end`

```

  CHECK_CLOSE_FALSE(ptr == dmmap_->end())
      << "dictionary file is broken: " << file;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `endl`

```
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
        is = &iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `entry`

```
      if (!iconv.convert(&feature)) {
        std::cerr << "iconv conversion failed. skip this entry"
                  << std::endl;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `error`

```
      const size_t n = tokenizeCSV(line, col, 5);
      CHECK_DIE(n == 5) << "format error: " << line;

```

[↑ Back to docs](dictionary_cpp_docs.md)


## F

### `failed`

```
  CHECK_DIE(iconv.open(from.c_str(), to.c_str()))
      << "iconv_open() failed with from=" << from << " to=" << to;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `fbuf`

```
  unsigned int lexsize = 0;
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `feature`

```

  feature_ = ptr;
  ptr += fsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `feature_`

```

  feature_ = ptr;
  ptr += fsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `file`

```

bool Dictionary::open(const char *file,
                      const char *mode) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `filename`

```
                      const char *mode) {
  filename_ = file;
  MMAP_OPEN(char, dmmap_, filename_, mode);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `filename_`

```
                      const char *mode) {
  filename_ = file;
  MMAP_OPEN(char, dmmap_, filename_, mode);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `files`

```
                    cid->right_size() == matrix.right_size())
              << "Context ID files("
              << left_id_file
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `fill`

```
  char charset[32];
  std::fill(charset, charset + sizeof(charset), '\0');
  std::strncpy(charset, to.c_str(), 31);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `first`

```
  for (size_t i = 0; i < dic.size(); ++i) {
    if (i != 0 && prev != dic[i].first) {
      str.push_back(dic[idx].first.c_str());
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `for`

```
  const int type = param.get<int>("type");
  const std::string node_format = param.get<std::string>("node-format");

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `format`

```
  const int type = param.get<int>("type");
  const std::string node_format = param.get<std::string>("node-format");

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `found`

```
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
        is = &iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `from`

```

  const std::string from = param.get<std::string>("dictionary-charset");
  const std::string to = param.get<std::string>("charset");
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `fsize`

```
  unsigned int tsize;
  unsigned int fsize;
  unsigned int magic;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `fstream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "param.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)


## G

### `get`

```

  const std::string from = param.get<std::string>("dictionary-charset");
  const std::string to = param.get<std::string>("charset");
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `getline`

```

    while (is->getline(line, sizeof(line))) {
      char *col[8];
```

[↑ Back to docs](dictionary_cpp_docs.md)


## I

### `Iconv`

```

  Iconv iconv;
  CHECK_DIE(iconv.open(from.c_str(), to.c_str()))
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `iconv`

```
#include "utils.h"
#include "iconv_utils.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `iconv_open`

```
  CHECK_DIE(iconv.open(from.c_str(), to.c_str()))
      << "iconv_open() failed with from=" << from << " to=" << to;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `iconv_utils`

```
#include "utils.h"
#include "iconv_utils.h"
#include "scoped_ptr.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ids`

```
      CHECK_DIE(lid >= 0 && rid >= 0 && matrix.is_valid(lid, rid))
          << "invalid ids are found lid=" << lid << " rid=" << rid;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `idx`

```
  size_t bsize = 0;
  size_t idx = 0;
  std::string prev;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ifs`

```
  for (size_t i = 0; i < dics.size(); ++i) {
    std::ifstream ifs;
    std::istringstream user_iss; // for iJMA user dictionary in memory
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ifstream`

```
  for (size_t i = 0; i < dics.size(); ++i) {
    std::ifstream ifs;
    std::istringstream user_iss; // for iJMA user dictionary in memory
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "param.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `incompatible`

```
  CHECK_CLOSE_FALSE(version_ == DIC_VERSION)
      << "incompatible version: " << version_;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `input`

```

  CHECK_DIE(!from.empty()) << "input dictionary charset is empty";
  CHECK_DIE(!to.empty())   << "output dictionary charset is empty";
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `instance`

```

  jma::JMA_UserDictionary* jmaUserDictionary = jma::JMA_UserDictionary::instance();
  for (size_t i = 0; i < dics.size(); ++i) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `int`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `invalid`

```
      CHECK_DIE(lid >= 0 && rid >= 0 && matrix.is_valid(lid, rid))
          << "invalid ids are found lid=" << lid << " rid=" << rid;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ios`

```
  if(dict) {
    p_strstream = new std::ostringstream(std::ios::binary|std::ios::out);
    p_ost.reset(p_strstream);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `is_valid`

```

      CHECK_DIE(lid >= 0 && rid >= 0 && matrix.is_valid(lid, rid))
          << "invalid ids are found lid=" << lid << " rid=" << rid;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `iss`

```

  std::istringstream iss(UNK_DEF_DEFAULT);

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `istream`

```
    std::istringstream user_iss; // for iJMA user dictionary in memory
    std::istream *is = 0;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `istringstream`

```

#include <sstream> // ostringstream, istringstream
#include <string> // string
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `its`

```

  // allocate memory for user dict, and copy its content from stream to memory
  if(dict) {
```

[↑ Back to docs](dictionary_cpp_docs.md)


## J

### `JMA_UserDictionary`

```
#include <string> // string
#include "jma_dictionary.h" // JMA_UserDictionary

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `JUN`

```
int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `jma`

```
#include <string> // string
#include "jma_dictionary.h" // JMA_UserDictionary

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `jma_dictionary`

```
#include <string> // string
#include "jma_dictionary.h" // JMA_UserDictionary

```

[↑ Back to docs](dictionary_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `key`

```
  unsigned int lexsize = 0;
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;
```

[↑ Back to docs](dictionary_cpp_docs.md)


## L

### `left_id_file`

```
                         const char *matrix_bin_file,
                         const char *left_id_file,
                         const char *right_id...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `left_size`

```
      !matrix.open(matrix_bin_file)) {
    matrix.set_left_size(1);
    matrix.set_right_size(1);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `len`

```
                      const char *mode) {
  filename_ = file;
  MMAP_OPEN(char, dmmap_, filename_, mode);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `length`

```
    if(dict) {
        user_iss.str(std::string(dict->text_, dict->length_));
        is = &user_iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `length_`

```
    if(dict) {
        user_iss.str(std::string(dict->text_, dict->length_));
        is = &user_iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lexsize`

```
  read_static<unsigned int>(&ptr, type_);
  read_static<unsigned int>(&ptr, lexsize_);
  read_static<unsigned int>(&ptr, lsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lexsize_`

```
  read_static<unsigned int>(&ptr, type_);
  read_static<unsigned int>(&ptr, lexsize_);
  read_static<unsigned int>(&ptr, lsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lfeature`

```
  unsigned int lexsize = 0;
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lid`

```
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `line`

```

    char line[BUF_SIZE];
    size_t num = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lsize`

```
  read_static<unsigned int>(&ptr, lexsize_);
  read_static<unsigned int>(&ptr, lsize_);
  read_static<unsigned int>(&ptr, rsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `lsize_`

```
  read_static<unsigned int>(&ptr, lexsize_);
  read_static<unsigned int>(&ptr, lsize_);
  read_static<unsigned int>(&ptr, rsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)


## M

### `MECAB_NOR_NODE`

```
        node.posid   = pid;
        node.stat    = MECAB_NOR_NODE;
        CHECK_DIE(os.get());
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `MECAB_UNK_DIC`

```
    if (! *is) {
      if (type == MECAB_UNK_DIC) {
        std::cerr << dics[i]
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `MMAP_CLOSE`

```
void Dictionary::close() {
  MMAP_CLOSE(char, dmmap_);
}
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `MMAP_OPEN`

```
  filename_ = file;
  MMAP_OPEN(char, dmmap_, filename_, mode);

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `MODIFY`

```
int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `magic`

```
  unsigned int fsize;
  unsigned int magic;
  unsigned int dummy;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `matrix`

```
                         const std::vector<std::string> &dics,
                         const char *matrix_file,
                         const char *...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `matrix_bin_file`

```
                         const char *matrix_file,
                         const char *matrix_bin_file,
                         const char *left_id_f...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `matrix_file`

```
                         const std::vector<std::string> &dics,
                         const char *matrix_file,
                         const char *...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `may`

```
              << " or "
              << right_id_file << " may be broken";
        }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `memory`

```
    std::ifstream ifs;
    std::istringstream user_iss; // for iJMA user dictionary in memory
    std::istream *is = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `mempool`

```
#include "common.h"
#include "mempool.h"
#include "dictionary_rewriter.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `memset`

```
    os.reset(new StringBuffer);
    memset(&node, 0, sizeof(node));
  }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `minimum`

```
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
        is = &iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `mmap`

```
#include "writer.h"
#include "mmap.h"

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `mode`

```
bool Dictionary::open(const char *file,
                      const char *mode) {
  filename_ = file;
```

[↑ Back to docs](dictionary_cpp_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Node`

```
  scoped_ptr<StringBuffer> os(0);
  Node node;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `needs`

```

  // needs to be 8byte(64bit) aligned
  while (tbuf.size() % 8 != 0) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `new`

```
  if (!node_format.empty()) {
    writer.reset(new Writer);
    os.reset(new StringBuffer);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `node`

```
  scoped_ptr<StringBuffer> os(0);
  Node node;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `node_format`

```
  const int type = param.get<int>("type");
  const std::string node_format = param.get<std::string>("node-format");

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `num`

```
    char line[BUF_SIZE];
    size_t num = 0;

```

[↑ Back to docs](dictionary_cpp_docs.md)


## O

### `offset`

```

  size_t offset  = 0;
  unsigned int lexsize = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ofstream`

```
  } else
    p_ost.reset(new std::ofstream(output, std::ios::binary|std::ios::out));

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `open`

```

bool Dictionary::open(const char *file,
                      const char *mode) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ostream`

```

  scoped_ptr<std::ostream> p_ost;
  std::ostringstream* p_strstream = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ostringstream`

```

#include <sstream> // ostringstream, istringstream
#include <string> // string
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `out`

```
// MODIFY START - JUN
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `output`

```
                         const char *pos_id_file,
                         const char *output) {
  Connector matrix;
```

[↑ Back to docs](dictionary_cpp_docs.md)


## P

### `POSIDGenerator`

```
  scoped_ptr<DictionaryRewriter> rewrite(0);
  scoped_ptr<POSIDGenerator> posid(0);
  scoped_ptr<ContextID> cid(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Param`

```

bool Dictionary::compile(const Param &param,
                         const std::vector<std::string> &dics,
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `p_ost`

```

  scoped_ptr<std::ostream> p_ost;
  std::ostringstream* p_strstream = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `p_strstream`

```
  scoped_ptr<std::ostream> p_ost;
  std::ostringstream* p_strstream = 0;
  // check whether is user dict
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `pair`

```

  std::vector<std::pair<std::string, Token*> > dic;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `param`

```
#include <fstream>
#include "param.h"
#include "dictionary.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `permission`

```

  CHECK_DIE(*p_ost) << "permission denied: " << output;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `pid`

```
      feature = col[4];
      int pid = posid->id(feature.c_str());

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `pos_id_file`

```
                         const char *rewrite_file,
                         const char *pos_id_file,
                         const char *output) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `posid`

```
  scoped_ptr<DictionaryRewriter> rewrite(0);
  scoped_ptr<POSIDGenerator> posid(0);
  scoped_ptr<ContextID> cid(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `prev`

```
  size_t idx = 0;
  std::string prev;
  std::vector<const char *> str;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `print`

```
// MODIFY START - JUN
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `progress_bar`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `progress_bar_darts`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ptr`

```
#include "iconv_utils.h"
#include "scoped_ptr.h"
#include "writer.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `push_back`

```
      token->compound = 0;
      dic.push_back(std::pair<std::string, Token*>(w, token));

```

[↑ Back to docs](dictionary_cpp_docs.md)


## R

### `read_static`

```

  read_static<unsigned int>(&ptr, magic);
  CHECK_CLOSE_FALSE((magic ^ DictionaryMagicID) == dmmap_->size())
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `reading`

```
// below is commented out to disable print
//std::cout << "reading " << dics[i] << " ... ";
// MODIFY END - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `reinterpret_cast`

```
  ptr += 32;
  da_.set_array(reinterpret_cast<void *>(const_cast<char*>(ptr)));

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `reset`

```
  if (!node_format.empty()) {
    writer.reset(new Writer);
    os.reset(new StringBuffer);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `result`

```
  std::vector<size_t> len;
  std::vector<Darts::DoubleArray::result_type> val;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `result_type`

```
  std::vector<size_t> len;
  std::vector<Darts::DoubleArray::result_type> val;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `return`

```
// below is commented out to disable print
//return progress_bar("emitting double-array", current, total);
    return 1;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rewrite`

```
#include "mempool.h"
#include "dictionary_rewriter.h"
#include "connector.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rewrite_file`

```
                         const char *right_id_file,
                         const char *rewrite_file,
                         const char *pos_id_fil...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rfeature`

```
  unsigned int lexsize = 0;
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rid`

```
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `right_id_file`

```
                         const char *left_id_file,
                         const char *right_id_file,
                         const char *rewrite_fi...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `right_size`

```
    matrix.set_left_size(1);
    matrix.set_right_size(1);
  }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rlength`

```
        node.length  = w.size();
        node.rlength = w.size();
        node.posid   = pid;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rsize`

```
  read_static<unsigned int>(&ptr, lsize_);
  read_static<unsigned int>(&ptr, rsize_);
  read_static<unsigned int>(&ptr, dsize);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `rsize_`

```
  read_static<unsigned int>(&ptr, lsize_);
  read_static<unsigned int>(&ptr, rsize_);
  read_static<unsigned int>(&ptr, dsize);
```

[↑ Back to docs](dictionary_cpp_docs.md)


## S

### `START`

```
int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `StringBuffer`

```
  scoped_ptr<Writer> writer(0);
  scoped_ptr<StringBuffer> os(0);
  Node node;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `save`

```

  // save magic id
  magic = static_cast<unsigned int>(p_ost->tellp());
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `scoped_ptr`

```
#include "iconv_utils.h"
#include "scoped_ptr.h"
#include "writer.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `second`

```
  for (size_t i = 0; i < dic.size(); ++i) {
    tbuf.append(reinterpret_cast<const char*>(dic[i].second),
                sizeof(Token));
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `seekp`

```
  magic ^= DictionaryMagicID;
  p_ost->seekp(0);
  p_ost->write(reinterpret_cast<const char *>(&magic), sizeof(unsigned int));
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `set_array`

```
  ptr += 32;
  da_.set_array(reinterpret_cast<void *>(const_cast<char*>(ptr)));

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `set_left_size`

```
      !matrix.open(matrix_bin_file)) {
    matrix.set_left_size(1);
    matrix.set_right_size(1);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `set_right_size`

```
    matrix.set_left_size(1);
    matrix.set_right_size(1);
  }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `setting`

```
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
        is = &iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `size`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `size_t`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `sizeof`

```
    os.reset(new StringBuffer);
    memset(&node, 0, sizeof(node));
  }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `skip`

```
      if (!iconv.convert(&feature)) {
        std::cerr << "iconv conversion failed. skip this entry"
                  << std::endl;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `sort`

```

  std::sort(dic.begin(), dic.end());

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `sstream`

```

#include <sstream> // ostringstream, istringstream
#include <string> // string
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `stat`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `static`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `static_cast`

```
  // save magic id
  magic = static_cast<unsigned int>(p_ost->tellp());
  magic ^= DictionaryMagicID;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `std`

```
bool Dictionary::compile(const Param &param,
                         const std::vector<std::string> &dics,
                         const char *matri...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `str`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "param.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `stream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include "param.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `string`

```

#include <sstream> // ostringstream, istringstream
#include <string> // string
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `strncpy`

```
  std::fill(charset, charset + sizeof(charset), '\0');
  std::strncpy(charset, to.c_str(), 31);

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `such`

```
      } else {
        CHECK_DIE(*is) << "no such file or directory: " << dics[i];
      }
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `surface`

```
      if (!node_format.empty()) {
        node.surface = w.c_str();
        node.feature = feature.c_str();
```

[↑ Back to docs](dictionary_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `Token`

```

  token_ = reinterpret_cast<const Token *>(ptr);
  ptr += tsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `taku`

```
//
//  $Id: dictionary.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `tbuf`

```

  std::string tbuf;
  for (size_t i = 0; i < dic.size(); ++i) {
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `tellp`

```
  // save magic id
  magic = static_cast<unsigned int>(p_ost->tellp());
  magic ^= DictionaryMagicID;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `text_`

```
#include "connector.h"
#include "context_id.h"
#include "utils.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `this`

```
      if (w.empty()) {
        std::cerr << "empty word is found, discard this line" << std::endl;
        continue;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `token`

```

  token_ = reinterpret_cast<const Token *>(ptr);
  ptr += tsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `token_`

```

  token_ = reinterpret_cast<const Token *>(ptr);
  ptr += tsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `total`

```

int progress_bar_darts(size_t current, size_t total) {
// MODIFY START - JUN
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `true`

```

  return true;
}
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `tsize`

```
  unsigned int dsize;
  unsigned int tsize;
  unsigned int fsize;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `type`

```

  read_static<unsigned int>(&ptr, type_);
  read_static<unsigned int>(&ptr, lexsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `type_`

```

  read_static<unsigned int>(&ptr, type_);
  read_static<unsigned int>(&ptr, lexsize_);
```

[↑ Back to docs](dictionary_cpp_docs.md)


## U

### `UNK_DEF_DEFAULT`

```

  std::istringstream iss(UNK_DEF_DEFAULT);

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `ufeature`

```
  unsigned int lexsize = 0;
  std::string w, feature, ufeature, lfeature, rfeature, fbuf, key;
  int lid, rid, cost;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `unit_size`

```
  unsigned int rsize = matrix.right_size();
  unsigned int dsize = da.unit_size() * da.size();
  unsigned int tsize = tbuf.size();
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `unkown`

```
                     &len[0], &val[0], &progress_bar_darts) == 0)
      << "unkown error in building double-array";

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `unsigned`

```

static const unsigned int DictionaryMagicID = 0xef718f77u;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `used`

```
        std::cerr << dics[i]
                  << " is not found. minimum setting is used." << std::endl;
        is = &iss;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `user`

```
    std::ifstream ifs;
    std::istringstream user_iss; // for iJMA user dictionary in memory
    std::istream *is = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `user_iss`

```
    std::ifstream ifs;
    std::istringstream user_iss; // for iJMA user dictionary in memory
    std::istream *is = 0;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `utils`

```
#include "context_id.h"
#include "utils.h"
#include "iconv_utils.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)


## V

### `val`

```

      CHECK_DIE(lid >= 0 && rid >= 0 && matrix.is_valid(lid, rid))
          << "invalid ids are found lid=" << lid << " rid=" << rid;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `vector`

```
bool Dictionary::compile(const Param &param,
                         const std::vector<std::string> &dics,
                         const char *matri...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `version`

```

  read_static<unsigned int>(&ptr, version_);
  CHECK_CLOSE_FALSE(version_ == DIC_VERSION)
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `version_`

```

  read_static<unsigned int>(&ptr, version_);
  CHECK_CLOSE_FALSE(version_ == DIC_VERSION)
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `void`

```
  ptr += 32;
  da_.set_array(reinterpret_cast<void *>(const_cast<char*>(ptr)));

```

[↑ Back to docs](dictionary_cpp_docs.md)


## W

### `Writer`

```
  scoped_ptr<ContextID> cid(0);
  scoped_ptr<Writer> writer(0);
  scoped_ptr<StringBuffer> os(0);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `wakati`

```
  const std::string to = param.get<std::string>("charset");
  const bool wakati = param.get<bool>("wakati");
  const int type = param.get<int>("type")...
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `wcost`

```
      token->posid  = pid;
      token->wcost = cost;
      token->feature = offset;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `whether`

```
  std::ostringstream* p_strstream = 0;
  // check whether is user dict
  const jma::DictUnit* dict = jmaUserDictionary->getDict(output);
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `while`

```

    while (is->getline(line, sizeof(line))) {
      char *col[8];
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `with`

```
  CHECK_DIE(iconv.open(from.c_str(), to.c_str()))
      << "iconv_open() failed with from=" << from << " to=" << to;

```

[↑ Back to docs](dictionary_cpp_docs.md)

### `word`

```
      if (w.empty()) {
        std::cerr << "empty word is found, discard this line" << std::endl;
        continue;
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `write`

```
#include "mempool.h"
#include "dictionary_rewriter.h"
#include "connector.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)

### `writer`

```
#include "mempool.h"
#include "dictionary_rewriter.h"
#include "connector.h"
```

[↑ Back to docs](dictionary_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](dictionary_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
