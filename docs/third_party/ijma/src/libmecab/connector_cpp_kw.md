# Keywords Index: connector.cpp

**Source:** `third_party/ijma/src/libmecab/connector.cpp`
**Total Keywords:** 127

---


## A

### `Analyzer`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `Another`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `and`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `are`

```
    const int    c = std::atoi(column[2]);
    CHECK_DIE(l < lsize && r < rsize) << "index values are out of range";
// MODIFY START - JUN
```

[↑ Back to docs](connector_cpp_docs.md)

### `atoi`

```
      << "format error: " << buf;
  lsize_ = std::atoi(column[0]);
  rsize_ = std::atoi(column[1]);
```

[↑ Back to docs](connector_cpp_docs.md)


## B

### `BUF_SIZE`

```
  char *column[2];
  char buf[BUF_SIZE];
  ifs.getline(buf, sizeof(buf));
```

[↑ Back to docs](connector_cpp_docs.md)

### `begin`

```

  matrix_ = cmmap_->begin();

```

[↑ Back to docs](connector_cpp_docs.md)

### `below`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)

### `binary`

```

  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](connector_cpp_docs.md)

### `bool`

```

bool Connector::open(const Param &param) {
  const std::string filename = create_filename
```

[↑ Back to docs](connector_cpp_docs.md)

### `buf`

```
  char *column[2];
  char buf[BUF_SIZE];
  ifs.getline(buf, sizeof(buf));
```

[↑ Back to docs](connector_cpp_docs.md)


## C

### `CHECK_CLOSE_FALSE`

```

  CHECK_CLOSE_FALSE(matrix_) << "matrix is NULL" ;
  CHECK_CLOSE_FALSE(cmmap_->size() >= 2)
```

[↑ Back to docs](connector_cpp_docs.md)

### `CHECK_DIE`

```
  ifs.getline(buf, sizeof(buf));
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
      << "format error: " << buf;
```

[↑ Back to docs](connector_cpp_docs.md)

### `Connector`

```

bool Connector::open(const Param &param) {
  const std::string filename = create_filename
```

[↑ Back to docs](connector_cpp_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_cpp_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](connector_cpp_docs.md)

### `c_str`

```
      "r+" : "r";
  return open(filename.c_str(), mode);
}
```

[↑ Back to docs](connector_cpp_docs.md)

### `cerr`

```
  if (!ifs) {
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
```

[↑ Back to docs](connector_cpp_docs.md)

### `char`

```
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](connector_cpp_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_cpp_docs.md)

### `close`

```

void Connector::close() {
  MMAP_CLOSE(short, cmmap_);
```

[↑ Back to docs](connector_cpp_docs.md)

### `cmmap_`

```
                     const char *mode) {
  MMAP_OPEN(short, cmmap_, std::string(filename), mode);

```

[↑ Back to docs](connector_cpp_docs.md)

### `column`

```
      "no such file or directory: " << filename;
  char *column[2];
  char buf[BUF_SIZE];
```

[↑ Back to docs](connector_cpp_docs.md)

### `commented`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)

### `common`

```
#include "mmap.h"
#include "common.h"
#include "param.h"
```

[↑ Back to docs](connector_cpp_docs.md)

### `compile`

```

bool Connector::compile(const char *ifile, const char *ofile) {
  std::ifstream ifs(ifile);
```

[↑ Back to docs](connector_cpp_docs.md)

### `connector`

```
//
//  $Id: connector.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `const`

```

bool Connector::open(const Param &param) {
  const std::string filename = create_filename
```

[↑ Back to docs](connector_cpp_docs.md)

### `cout`

```
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
//<< lsize << "x" << rsize << std::endl;
```

[↑ Back to docs](connector_cpp_docs.md)

### `cpp`

```
//
//  $Id: connector.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `create_filename`

```
bool Connector::open(const Param &param) {
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
```

[↑ Back to docs](connector_cpp_docs.md)


## D

### `denied`

```
  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
  ofs.write(reinterpret_cast<const cha...
```

[↑ Back to docs](connector_cpp_docs.md)

### `dicdir`

```
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutab...
```

[↑ Back to docs](connector_cpp_docs.md)

### `dictionary`

```
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](connector_cpp_docs.md)

### `directory`

```
  CHECK_CLOSE_FALSE(ifs) <<
      "no such file or directory: " << filename;
  char *column[2];
```

[↑ Back to docs](connector_cpp_docs.md)

### `disable`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)


## E

### `END`

```
//<< lsize << "x" << rsize << std::endl;
// MODIFY END - JUN

```

[↑ Back to docs](connector_cpp_docs.md)

### `emitting`

```
// below is commented out to disable print
//progress_bar("emitting matrix      ", l + 1, lsize);
// MODIFY END - JUN
```

[↑ Back to docs](connector_cpp_docs.md)

### `end`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `endl`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `error`

```
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
      << "format error: " << buf;
  lsize_ = std::atoi(column[0]);
```

[↑ Back to docs](connector_cpp_docs.md)


## F

### `file`

```
bool Connector::open(const Param &param) {
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
```

[↑ Back to docs](connector_cpp_docs.md)

### `filename`

```
bool Connector::open(const Param &param) {
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
```

[↑ Back to docs](connector_cpp_docs.md)

### `fill`

```
  std::vector<short> matrix(lsize * rsize);
  std::fill(matrix.begin(), matrix.end(), 0);

```

[↑ Back to docs](connector_cpp_docs.md)

### `format`

```
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
      << "format error: " << buf;
  lsize_ = std::atoi(column[0]);
```

[↑ Back to docs](connector_cpp_docs.md)

### `found`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `fstream`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include <sstream>
```

[↑ Back to docs](connector_cpp_docs.md)


## G

### `get`

```
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutab...
```

[↑ Back to docs](connector_cpp_docs.md)

### `getline`

```
  char buf[BUF_SIZE];
  ifs.getline(buf, sizeof(buf));
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
```

[↑ Back to docs](connector_cpp_docs.md)


## I

### `ifile`

```

bool Connector::compile(const char *ifile, const char *ofile) {
  std::ifstream ifs(ifile);
```

[↑ Back to docs](connector_cpp_docs.md)

### `ifs`

```
bool Connector::openText(const char *filename) {
  std::ifstream ifs(filename);
  CHECK_CLOSE_FALSE(ifs) <<
```

[↑ Back to docs](connector_cpp_docs.md)

### `ifstream`

```
bool Connector::openText(const char *filename) {
  std::ifstream ifs(filename);
  CHECK_CLOSE_FALSE(ifs) <<
```

[↑ Back to docs](connector_cpp_docs.md)

### `include`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
#include <sstream>
```

[↑ Back to docs](connector_cpp_docs.md)

### `index`

```
    const int    c = std::atoi(column[2]);
    CHECK_DIE(l < lsize && r < rsize) << "index values are out of range";
// MODIFY START - JUN
```

[↑ Back to docs](connector_cpp_docs.md)

### `int`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)

### `invalid`

```
  CHECK_CLOSE_FALSE(cmmap_->size() >= 2)
      << "file size is invalid: " << filename;

```

[↑ Back to docs](connector_cpp_docs.md)

### `ios`

```

  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](connector_cpp_docs.md)

### `iss`

```
  std::ifstream ifs(ifile);
  std::istringstream iss(MATRIX_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](connector_cpp_docs.md)

### `istream`

```
  std::istringstream iss(MATRIX_DEF_DEFAULT);
  std::istream *is = &ifs;

```

[↑ Back to docs](connector_cpp_docs.md)

### `istringstream`

```
  std::ifstream ifs(ifile);
  std::istringstream iss(MATRIX_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](connector_cpp_docs.md)


## J

### `JUN`

```

// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](connector_cpp_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_cpp_docs.md)


## L

### `lsize`

```

  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);
```

[↑ Back to docs](connector_cpp_docs.md)

### `lsize_`

```

  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);
```

[↑ Back to docs](connector_cpp_docs.md)


## M

### `MATRIX_DEF_DEFAULT`

```
  std::ifstream ifs(ifile);
  std::istringstream iss(MATRIX_DEF_DEFAULT);
  std::istream *is = &ifs;
```

[↑ Back to docs](connector_cpp_docs.md)

### `MATRIX_FILE`

```
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutab...
```

[↑ Back to docs](connector_cpp_docs.md)

### `MMAP_CLOSE`

```
void Connector::close() {
  MMAP_CLOSE(short, cmmap_);
}
```

[↑ Back to docs](connector_cpp_docs.md)

### `MMAP_OPEN`

```
                     const char *mode) {
  MMAP_OPEN(short, cmmap_, std::string(filename), mode);

```

[↑ Back to docs](connector_cpp_docs.md)

### `MODIFY`

```

// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](connector_cpp_docs.md)

### `MeCab`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `Morphological`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `matrix`

```

  matrix_ = cmmap_->begin();

```

[↑ Back to docs](connector_cpp_docs.md)

### `matrix_`

```

  matrix_ = cmmap_->begin();

```

[↑ Back to docs](connector_cpp_docs.md)

### `mempool`

```
#include <sstream>
#include "mempool.h"
#include "connector.h"
```

[↑ Back to docs](connector_cpp_docs.md)

### `minimum`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `mmap`

```
#include "connector.h"
#include "mmap.h"
#include "common.h"
```

[↑ Back to docs](connector_cpp_docs.md)

### `mode`

```
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](connector_cpp_docs.md)

### `mutable`

```
      (param.get<std::string>("dicdir"), MATRIX_FILE);
  const char *mode = param.get<bool>("open-mutable-dictionary") ?
      "r+" : "r";
```

[↑ Back to docs](connector_cpp_docs.md)


## N

### `NULL`

```

  CHECK_CLOSE_FALSE(matrix_) << "matrix is NULL" ;
  CHECK_CLOSE_FALSE(cmmap_->size() >= 2)
```

[↑ Back to docs](connector_cpp_docs.md)

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](connector_cpp_docs.md)

### `namespace`

```

namespace MeCab {

```

[↑ Back to docs](connector_cpp_docs.md)

### `not`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)


## O

### `ofile`

```

bool Connector::compile(const char *ifile, const char *ofile) {
  std::ifstream ifs(ifile);
```

[↑ Back to docs](connector_cpp_docs.md)

### `ofs`

```

  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](connector_cpp_docs.md)

### `ofstream`

```

  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
```

[↑ Back to docs](connector_cpp_docs.md)

### `open`

```

bool Connector::open(const Param &param) {
  const std::string filename = create_filename
```

[↑ Back to docs](connector_cpp_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_cpp_docs.md)

### `out`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)


## P

### `Param`

```

bool Connector::open(const Param &param) {
  const std::string filename = create_filename
```

[↑ Back to docs](connector_cpp_docs.md)

### `Part`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `param`

```
#include "common.h"
#include "param.h"
#include "utils.h"
```

[↑ Back to docs](connector_cpp_docs.md)

### `permission`

```
  std::ofstream ofs(ofile, std::ios::binary|std::ios::out);
  CHECK_DIE(ofs) << "permission denied: " << ofile;
  ofs.write(reinterpret_cast<const cha...
```

[↑ Back to docs](connector_cpp_docs.md)

### `print`

```
// MODIFY START - JUN
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
```

[↑ Back to docs](connector_cpp_docs.md)

### `progress_bar`

```
// below is commented out to disable print
//progress_bar("emitting matrix      ", l + 1, lsize);
// MODIFY END - JUN
```

[↑ Back to docs](connector_cpp_docs.md)


## R

### `range`

```
    const int    c = std::atoi(column[2]);
    CHECK_DIE(l < lsize && r < rsize) << "index values are out of range";
// MODIFY START - JUN
```

[↑ Back to docs](connector_cpp_docs.md)

### `reading`

```
// below is commented out to disable print
//std::cout << "reading " << ifile << " ... "
//<< lsize << "x" << rsize << std::endl;
```

[↑ Back to docs](connector_cpp_docs.md)

### `reinterpret_cast`

```
  CHECK_DIE(ofs) << "permission denied: " << ofile;
  ofs.write(reinterpret_cast<const char*>(&lsize), sizeof(unsigned short));
  ofs.write(reinterpre...
```

[↑ Back to docs](connector_cpp_docs.md)

### `return`

```
      "r+" : "r";
  return open(filename.c_str(), mode);
}
```

[↑ Back to docs](connector_cpp_docs.md)

### `rsize`

```
  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);

```

[↑ Back to docs](connector_cpp_docs.md)

### `rsize_`

```
  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);

```

[↑ Back to docs](connector_cpp_docs.md)


## S

### `START`

```

// MODIFY START - JUN
// below is commented out to disable print
```

[↑ Back to docs](connector_cpp_docs.md)

### `Speech`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `setting`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `short`

```
                     const char *mode) {
  MMAP_OPEN(short, cmmap_, std::string(filename), mode);

```

[↑ Back to docs](connector_cpp_docs.md)

### `size`

```
  CHECK_CLOSE_FALSE(matrix_) << "matrix is NULL" ;
  CHECK_CLOSE_FALSE(cmmap_->size() >= 2)
      << "file size is invalid: " << filename;
```

[↑ Back to docs](connector_cpp_docs.md)

### `size_t`

```

  CHECK_CLOSE_FALSE(static_cast<size_t>(lsize_ * rsize_ + 2)
                    == cmmap_->size())
```

[↑ Back to docs](connector_cpp_docs.md)

### `sizeof`

```
  char buf[BUF_SIZE];
  ifs.getline(buf, sizeof(buf));
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
```

[↑ Back to docs](connector_cpp_docs.md)

### `sstream`

```
#include <fstream>
#include <sstream>
#include "mempool.h"
```

[↑ Back to docs](connector_cpp_docs.md)

### `static_cast`

```

  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);
```

[↑ Back to docs](connector_cpp_docs.md)

### `std`

```
bool Connector::open(const Param &param) {
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
```

[↑ Back to docs](connector_cpp_docs.md)

### `string`

```
bool Connector::open(const Param &param) {
  const std::string filename = create_filename
      (param.get<std::string>("dicdir"), MATRIX_FILE);
```

[↑ Back to docs](connector_cpp_docs.md)

### `such`

```
  CHECK_CLOSE_FALSE(ifs) <<
      "no such file or directory: " << filename;
  char *column[2];
```

[↑ Back to docs](connector_cpp_docs.md)


## T

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](connector_cpp_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](connector_cpp_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#include <fstream>
```

[↑ Back to docs](connector_cpp_docs.md)

### `taku`

```
//
//  $Id: connector.cpp 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](connector_cpp_docs.md)

### `tokenize2`

```
  ifs.getline(buf, sizeof(buf));
  CHECK_DIE(tokenize2(buf, "\t ", column, 2) == 2)
      << "format error: " << buf;
```

[↑ Back to docs](connector_cpp_docs.md)

### `true`

```
  matrix_ = cmmap_->begin() + 2;
  return true;
}
```

[↑ Back to docs](connector_cpp_docs.md)


## U

### `unsigned`

```

  lsize_ = static_cast<unsigned short>((*cmmap_)[0]);
  rsize_ = static_cast<unsigned short>((*cmmap_)[1]);
```

[↑ Back to docs](connector_cpp_docs.md)

### `used`

```
    std::cerr << ifile
              << " is not found. minimum setting is used." << std::endl;
    is = &iss;
```

[↑ Back to docs](connector_cpp_docs.md)

### `utils`

```
#include "param.h"
#include "utils.h"

```

[↑ Back to docs](connector_cpp_docs.md)


## V

### `values`

```
    const int    c = std::atoi(column[2]);
    CHECK_DIE(l < lsize && r < rsize) << "index values are out of range";
// MODIFY START - JUN
```

[↑ Back to docs](connector_cpp_docs.md)

### `vector`

```
  const unsigned short rsize = std::atoi(column[1]);
  std::vector<short> matrix(lsize * rsize);
  std::fill(matrix.begin(), matrix.end(), 0);
```

[↑ Back to docs](connector_cpp_docs.md)

### `void`

```

void Connector::close() {
  MMAP_CLOSE(short, cmmap_);
```

[↑ Back to docs](connector_cpp_docs.md)


## W

### `while`

```

  while (is->getline(buf, sizeof(buf))) {
    CHECK_DIE(tokenize2(buf, "\t ", column, 3) == 3)
```

[↑ Back to docs](connector_cpp_docs.md)

### `write`

```
  CHECK_DIE(ofs) << "permission denied: " << ofile;
  ofs.write(reinterpret_cast<const char*>(&lsize), sizeof(unsigned short));
  ofs.write(reinterpre...
```

[↑ Back to docs](connector_cpp_docs.md)


## Y

### `Yet`

```
//  MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](connector_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
