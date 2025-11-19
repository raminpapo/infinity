# Keywords Index: csv.h

**Source:** `third_party/fastpfor/headers/csv.h`
**Total Keywords:** 161

---


## A

### `AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan`

```
  std::set<size_t>
  AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan(
      size_t topcolumns, size_t threshold) {
```

[↑ Back to docs](csv_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)

### `allcards`

```
    }
    std::vector<size_t> allcards;
    for (size_t k = 0; k < mapping.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)

### `already`

```
    mapping.resize(histograms.size());
    // the values are already sorted lexicographically
    for (size_t k = 0; k < histograms.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)

### `answer`

```
      sort(cardinalitiesindex.rbegin(), cardinalitiesindex.rend());
    std::vector<size_t> answer(getNumberOfColumns());
    for (size_t k = 0; k < a...
```

[↑ Back to docs](csv_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)

### `are`

```
    mapping.resize(histograms.size());
    // the values are already sorted lexicographically
    for (size_t k = 0; k < histograms.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)

### `awkward`

```

  // a bit awkward... but convenient:
  std::set<size_t>
```

[↑ Back to docs](csv_h_docs.md)


## B

### `begin`

```
    if (order == INCREASINGCARDINALITY)
      sort(cardinalitiesindex.begin(), cardinalitiesindex.end());
    else
```

[↑ Back to docs](csv_h_docs.md)

### `bit`

```

  // a bit awkward... but convenient:
  std::set<size_t>
```

[↑ Back to docs](csv_h_docs.md)

### `bool`

```

  inline bool hasNext() {
    while (getline(*mIn, line)) {
```

[↑ Back to docs](csv_h_docs.md)

### `but`

```

  size_t numberOfAttributeValues() {
    size_t sum = 0;
```

[↑ Back to docs](csv_h_docs.md)


## C

### `C`

```

#ifndef CVS_H_
#define CVS_H_
```

[↑ Back to docs](csv_h_docs.md)

### `CSVFlatFile`

```

class CSVFlatFile {
public:
```

[↑ Back to docs](csv_h_docs.md)

### `CSVReader`

```
 */
class CSVReader {
public:
```

[↑ Back to docs](csv_h_docs.md)

### `CVS_H_`

```

#ifndef CVS_H_
#define CVS_H_
```

[↑ Back to docs](csv_h_docs.md)

### `Comma`

```
/**
 * Comma-Separate Values
 */
```

[↑ Back to docs](csv_h_docs.md)

### `can`

```
    if (!fsin) {
      std::cerr << "can't open " << filename << std::endl;
      return;
```

[↑ Back to docs](csv_h_docs.md)

### `cardinalities`

```

  std::vector<size_t> cardinalities() {
    std::vector<size_t> cardinalities;
```

[↑ Back to docs](csv_h_docs.md)

### `cardinalitiesindex`

```
    }
    std::vector<std::pair<size_t, size_t>> cardinalitiesindex;
    for (size_t k = 0; k < cardinalities.size(); ++k)
```

[↑ Back to docs](csv_h_docs.md)

### `cardinality`

```
        allcards[std::min(topcolumns - 1, allcards.size() - 1)];
    std::cout << "# top " << topcolumns << " columns selected with cardinality "
    ...
```

[↑ Back to docs](csv_h_docs.md)

### `cerr`

```
    } else {
      std::cerr << "could open the file, but couldn't even read the first line"
                << std::endl;
```

[↑ Back to docs](csv_h_docs.md)

### `char`

```
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
      : line(), mDelimiter(delimiter), mD...
```

[↑ Back to docs](csv_h_docs.md)

### `class`

```
 */
class CSVReader {
public:
```

[↑ Back to docs](csv_h_docs.md)

### `clear`

```
  }
  void clear() { mapping.clear(); }
  void close() { in.close(); }
```

[↑ Back to docs](csv_h_docs.md)

### `close`

```
  void clear() { mapping.clear(); }
  void close() { in.close(); }

```

[↑ Back to docs](csv_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](csv_h_docs.md)

### `columns`

```
  AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan(
      size_t topcolumns, size_t threshold) {
    if (mapping.empty()) {
```

[↑ Back to docs](csv_h_docs.md)

### `commentmarker`

```
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
      : line(), mDelimiter(delimiter), mD...
```

[↑ Back to docs](csv_h_docs.md)

### `common`

```
#include <vector>
#include "common.h"

```

[↑ Back to docs](csv_h_docs.md)

### `computing`

```
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing normalization of file " << filename << std::endl;
    if (...
```

[↑ Back to docs](csv_h_docs.md)

### `const`

```
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
```

[↑ Back to docs](csv_h_docs.md)

### `container`

```
  // size_t getCardinalityOfColumn(size_t k) {return mapping[k].size();}
  template <class C> bool nextRow(C &container) {
    if (mainreader.hasNext(...
```

[↑ Back to docs](csv_h_docs.md)

### `continue`

```
      if (line.size() == 0)
        continue;
      if (line[0] == mCommentMarker)
```

[↑ Back to docs](csv_h_docs.md)

### `convenient`

```

  // a bit awkward... but convenient:
  std::set<size_t>
```

[↑ Back to docs](csv_h_docs.md)

### `could`

```
    } else {
      std::cerr << "could open the file, but couldn't even read the first line"
                << std::endl;
```

[↑ Back to docs](csv_h_docs.md)

### `couldn`

```
    } else {
      std::cerr << "could open the file, but couldn't even read the first line"
                << std::endl;
```

[↑ Back to docs](csv_h_docs.md)

### `counter`

```
      maptype &thismap = mapping[k];
      size_t counter = 0;
      for (std::set<std::string>::iterator i = myvalues.begin();
```

[↑ Back to docs](csv_h_docs.md)

### `cout`

```
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing normalization of file " << filename << std::endl;
    if (...
```

[↑ Back to docs](csv_h_docs.md)

### `csvfile`

```
    NumberOfLines = 0;
    CSVReader csvfile(&fsin);
    if (csvfile.hasNext()) {
```

[↑ Back to docs](csv_h_docs.md)


## D

### `DECREASINGCARDINALITY`

```

enum { INCREASINGCARDINALITY, DECREASINGCARDINALITY };

```

[↑ Back to docs](csv_h_docs.md)

### `DOMAINNORMALISATION`

```

  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
```

[↑ Back to docs](csv_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](csv_h_docs.md)

### `define`

```
#ifndef CVS_H_
#define CVS_H_

```

[↑ Back to docs](csv_h_docs.md)

### `delimiter`

```
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
```

[↑ Back to docs](csv_h_docs.md)


## E

### `else`

```
      computeFreqNormalization(filename);
    else if (normtype == DOMAINNORMALISATION)
      computeDomainNormalization(filename);
```

[↑ Back to docs](csv_h_docs.md)

### `empty`

```
      size_t topcolumns, size_t threshold) {
    if (mapping.empty()) {
      std::set<size_t> answer;
```

[↑ Back to docs](csv_h_docs.md)

### `end`

```
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing normalization of file " << filename << std::endl;
    if (...
```

[↑ Back to docs](csv_h_docs.md)

### `endif`

```

#endif /* CVS_H_ */

```

[↑ Back to docs](csv_h_docs.md)

### `endl`

```
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing normalization of file " << filename << std::endl;
    if (...
```

[↑ Back to docs](csv_h_docs.md)

### `enum`

```

enum { INCREASINGCARDINALITY, DECREASINGCARDINALITY };

```

[↑ Back to docs](csv_h_docs.md)

### `even`

```
    } else {
      std::cerr << "could open the file, but couldn't even read the first line"
                << std::endl;
```

[↑ Back to docs](csv_h_docs.md)


## F

### `FREQNORMALISATION`

```

  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
```

[↑ Back to docs](csv_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](csv_h_docs.md)

### `false`

```
    }
    return false;
  }
```

[↑ Back to docs](csv_h_docs.md)

### `fieldlength`

```
    while (std::string::npos != pos || std::string::npos != lastPos) {
      const std::string::size_type fieldlength =
          pos == std::string::...
```

[↑ Back to docs](csv_h_docs.md)

### `file`

```
  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), ...
```

[↑ Back to docs](csv_h_docs.md)

### `filename`

```
  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), ...
```

[↑ Back to docs](csv_h_docs.md)

### `find_first_not_of`

```
    std::string::size_type lastPos =
        str.find_first_not_of(mDelimiterPlusSpace, 0);
    std::string::size_type pos = str.find_first_of(mDelimi...
```

[↑ Back to docs](csv_h_docs.md)

### `find_first_of`

```
        str.find_first_not_of(mDelimiterPlusSpace, 0);
    std::string::size_type pos = str.find_first_of(mDelimiter, lastPos);
    std::string::size_...
```

[↑ Back to docs](csv_h_docs.md)

### `find_last_not_of`

```
    std::string::size_type pos = str.find_first_of(mDelimiter, lastPos);
    std::string::size_type pos_w = str.find_last_not_of(' ', pos);
    while ...
```

[↑ Back to docs](csv_h_docs.md)

### `first`

```
    std::string::size_type lastPos =
        str.find_first_not_of(mDelimiterPlusSpace, 0);
    std::string::size_type pos = str.find_first_of(mDelimi...
```

[↑ Back to docs](csv_h_docs.md)

### `for`

```
    size_t sum = 0;
    for (size_t k = 0; k < mapping.size(); ++k) {
      sum += mapping[k].size();
```

[↑ Back to docs](csv_h_docs.md)

### `free`

```
      }
      histograms[k].clear(); // free the memory
      sort(tobesorted.rbegin(), tobesorted.rend());
```

[↑ Back to docs](csv_h_docs.md)

### `frequency`

```
  }
  // map the string values to integer per frequency
  void computeFreqNormalization(const char *filename) {
```

[↑ Back to docs](csv_h_docs.md)

### `fsin`

```

  void computeHisto(std::ifstream &fsin, std::vector<umaptype> &histograms) {
    NumberOfLines = 0;
```

[↑ Back to docs](csv_h_docs.md)

### `fstream`

```

#include <fstream>
#include <map>
```

[↑ Back to docs](csv_h_docs.md)


## G

### `getline`

```
  inline bool hasNext() {
    while (getline(*mIn, line)) {
      if (line.size() == 0)
```

[↑ Back to docs](csv_h_docs.md)


## H

### `histograms`

```

  void computeHisto(std::ifstream &fsin, std::vector<umaptype> &histograms) {
    NumberOfLines = 0;
```

[↑ Back to docs](csv_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)


## I

### `INCREASINGCARDINALITY`

```

enum { INCREASINGCARDINALITY, DECREASINGCARDINALITY };

```

[↑ Back to docs](csv_h_docs.md)

### `ifndef`

```

#ifndef CVS_H_
#define CVS_H_
```

[↑ Back to docs](csv_h_docs.md)

### `ifstream`

```

  void computeHisto(std::ifstream &fsin, std::vector<umaptype> &histograms) {
    NumberOfLines = 0;
```

[↑ Back to docs](csv_h_docs.md)

### `include`

```

#include <fstream>
#include <map>
```

[↑ Back to docs](csv_h_docs.md)

### `inline`

```

  inline bool hasNext() {
    while (getline(*mIn, line)) {
```

[↑ Back to docs](csv_h_docs.md)

### `insert`

```
      if (mapping[k].size() < mythreshold) {
        answer.insert(k);
      }
```

[↑ Back to docs](csv_h_docs.md)

### `int`

```
  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), ...
```

[↑ Back to docs](csv_h_docs.md)

### `integer`

```
  }
  // map the string values to integer per frequency
  void computeFreqNormalization(const char *filename) {
```

[↑ Back to docs](csv_h_docs.md)

### `integers`

```

  // map the string values to integers in lexicographical order
  void computeDomainNormalization(const char *filename) {
```

[↑ Back to docs](csv_h_docs.md)

### `istream`

```
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
```

[↑ Back to docs](csv_h_docs.md)

### `iterator`

```
      tobesorted.reserve(histograms[k].size());
      for (umaptype::iterator i = histograms[k].begin();
           i != histograms[k].end(); ++i) {
```

[↑ Back to docs](csv_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](csv_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](csv_h_docs.md)

### `lexicographical`

```

  // map the string values to integers in lexicographical order
  void computeDomainNormalization(const char *filename) {
```

[↑ Back to docs](csv_h_docs.md)

### `lexicographically`

```
    mapping.resize(histograms.size());
    // the values are already sorted lexicographically
    for (size_t k = 0; k < histograms.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)

### `line`

```
            const char commentmarker = '#')
      : line(), mDelimiter(delimiter), mDelimiterPlusSpace(delimiter),
        mCommentMarker(commentmarke...
```

[↑ Back to docs](csv_h_docs.md)


## M

### `mainreader`

```
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing no...
```

[↑ Back to docs](csv_h_docs.md)

### `map`

```
#include <fstream>
#include <map>
#include <set>
```

[↑ Back to docs](csv_h_docs.md)

### `mapping`

```
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing no...
```

[↑ Back to docs](csv_h_docs.md)

### `maptype`

```
public:
  typedef std::map<std::string, size_t> maptype;
  typedef std::map<std::string, size_t> umaptype;
```

[↑ Back to docs](csv_h_docs.md)

### `memory`

```
      }
      histograms[k].clear(); // free the memory
      sort(tobesorted.rbegin(), tobesorted.rend());
```

[↑ Back to docs](csv_h_docs.md)

### `min`

```
    size_t mythreshold =
        allcards[std::min(topcolumns - 1, allcards.size() - 1)];
    std::cout << "# top " << topcolumns << " columns selecte...
```

[↑ Back to docs](csv_h_docs.md)

### `mythreshold`

```
    sort(allcards.rbegin(), allcards.rend());
    size_t mythreshold =
        allcards[std::min(topcolumns - 1, allcards.size() - 1)];
```

[↑ Back to docs](csv_h_docs.md)

### `myvalues`

```
    for (size_t k = 0; k < histograms.size(); ++k) {
      std::set<std::string> &myvalues = histograms[k];
      maptype &thismap = mapping[k];
```

[↑ Back to docs](csv_h_docs.md)


## N

### `NULL`

```
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing no...
```

[↑ Back to docs](csv_h_docs.md)

### `NumberOfLines`

```
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing no...
```

[↑ Back to docs](csv_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](csv_h_docs.md)

### `next`

```

  inline const std::vector<std::string> &nextRow() const { return currentData; }

```

[↑ Back to docs](csv_h_docs.md)

### `normalization`

```
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing normalization of file " << filename << std::endl;
    if (...
```

[↑ Back to docs](csv_h_docs.md)

### `normtype`

```
  enum { FREQNORMALISATION, DOMAINNORMALISATION };
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), ...
```

[↑ Back to docs](csv_h_docs.md)

### `npos`

```
    std::string::size_type pos_w = str.find_last_not_of(' ', pos);
    while (std::string::npos != pos || std::string::npos != lastPos) {
      const ...
```

[↑ Back to docs](csv_h_docs.md)


## O

### `open`

```
      computeDomainNormalization(filename);
    in.open(filename);
    mainreader.linkStream(&in);
```

[↑ Back to docs](csv_h_docs.md)

### `operator`

```
        currentData(o.currentData) {}
  CSVReader &operator=(const CSVReader &o) {
    line = o.line;
```

[↑ Back to docs](csv_h_docs.md)

### `order`

```
  std::vector<size_t>
  computeColumnOrderAndReturnColumnIndexes(int order = INCREASINGCARDINALITY) {
    std::vector<size_t> cardinalities;
```

[↑ Back to docs](csv_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)


## P

### `pair`

```
    }
    std::vector<std::pair<size_t, size_t>> cardinalitiesindex;
    for (size_t k = 0; k < cardinalities.size(); ++k)
```

[↑ Back to docs](csv_h_docs.md)

### `per`

```
        currentData(o.currentData) {}
  CSVReader &operator=(const CSVReader &o) {
    line = o.line;
```

[↑ Back to docs](csv_h_docs.md)

### `pos`

```
        str.find_first_not_of(mDelimiterPlusSpace, 0);
    std::string::size_type pos = str.find_first_of(mDelimiter, lastPos);
    std::string::size_...
```

[↑ Back to docs](csv_h_docs.md)

### `pos_w`

```
    std::string::size_type pos = str.find_first_of(mDelimiter, lastPos);
    std::string::size_type pos_w = str.find_last_not_of(' ', pos);
    while ...
```

[↑ Back to docs](csv_h_docs.md)

### `private`

```

private:
  inline void tokenize(const std::string &str) {
```

[↑ Back to docs](csv_h_docs.md)

### `public`

```
class CSVReader {
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
```

[↑ Back to docs](csv_h_docs.md)

### `push_back`

```
          pos == std::string::npos ? pos_w + 1 - lastPos : pos_w - lastPos;
      currentData.push_back(str.substr(lastPos, fieldlength));
      lastP...
```

[↑ Back to docs](csv_h_docs.md)


## R

### `rbegin`

```
    else
      sort(cardinalitiesindex.rbegin(), cardinalitiesindex.rend());
    std::vector<size_t> answer(getNumberOfColumns());
```

[↑ Back to docs](csv_h_docs.md)

### `read`

```
  CSVFlatFile(const char *filename, const int normtype)
      : in(), mainreader(NULL), mapping(), NumberOfLines(0) {
    std::cout << "# computing no...
```

[↑ Back to docs](csv_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](csv_h_docs.md)

### `rend`

```
    else
      sort(cardinalitiesindex.rbegin(), cardinalitiesindex.rend());
    std::vector<size_t> answer(getNumberOfColumns());
```

[↑ Back to docs](csv_h_docs.md)

### `reserve`

```
      std::vector<std::pair<size_t, std::string>> tobesorted;
      tobesorted.reserve(histograms[k].size());
      for (umaptype::iterator i = histog...
```

[↑ Back to docs](csv_h_docs.md)

### `resize`

```
      const std::vector<std::string> &row = csvfile.nextRow();
      histograms.resize(row.size());
      for (size_t k = 0; k < row.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)

### `return`

```
    currentData = o.currentData;
    return *this;
  }
```

[↑ Back to docs](csv_h_docs.md)

### `row`

```
    if (mainreader.hasNext()) {
      const std::vector<std::string> &row = mainreader.nextRow();
      for (size_t k = 0; k < row.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)


## S

### `Separate`

```
/**
 * Comma-Separate Values
 */
```

[↑ Back to docs](csv_h_docs.md)

### `second`

```
    for (size_t k = 0; k < answer.size(); ++k)
      answer[k] = cardinalitiesindex[k].second;
    return answer;
```

[↑ Back to docs](csv_h_docs.md)

### `selected`

```
        allcards[std::min(topcolumns - 1, allcards.size() - 1)];
    std::cout << "# top " << topcolumns << " columns selected with cardinality "
    ...
```

[↑ Back to docs](csv_h_docs.md)

### `set`

```
#include <map>
#include <set>
#include <vector>
```

[↑ Back to docs](csv_h_docs.md)

### `size`

```
    while (getline(*mIn, line)) {
      if (line.size() == 0)
        continue;
```

[↑ Back to docs](csv_h_docs.md)

### `size_t`

```
  inline void tokenize(const std::string &str) {
    std::string::size_type lastPos =
        str.find_first_not_of(mDelimiterPlusSpace, 0);
```

[↑ Back to docs](csv_h_docs.md)

### `size_type`

```
  inline void tokenize(const std::string &str) {
    std::string::size_type lastPos =
        str.find_first_not_of(mDelimiterPlusSpace, 0);
```

[↑ Back to docs](csv_h_docs.md)

### `sort`

```
    if (order == INCREASINGCARDINALITY)
      sort(cardinalitiesindex.begin(), cardinalitiesindex.end());
    else
```

[↑ Back to docs](csv_h_docs.md)

### `sorted`

```
    for (size_t k = 0; k < histograms.size(); ++k) {
      std::vector<std::pair<size_t, std::string>> tobesorted;
      tobesorted.reserve(histograms...
```

[↑ Back to docs](csv_h_docs.md)

### `static_cast`

```
      for (size_t k = 0; k < row.size(); ++k) {
        container[k] = static_cast<uint32_t>(mapping[k][row[k]]);
      }
```

[↑ Back to docs](csv_h_docs.md)

### `std`

```
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
```

[↑ Back to docs](csv_h_docs.md)

### `str`

```

#include <fstream>
#include <map>
```

[↑ Back to docs](csv_h_docs.md)

### `string`

```
public:
  CSVReader(std::istream *in, const std::string delimiter = ",",
            const char commentmarker = '#')
```

[↑ Back to docs](csv_h_docs.md)

### `substr`

```
          pos == std::string::npos ? pos_w + 1 - lastPos : pos_w - lastPos;
      currentData.push_back(str.substr(lastPos, fieldlength));
      lastP...
```

[↑ Back to docs](csv_h_docs.md)

### `sum`

```
  size_t numberOfAttributeValues() {
    size_t sum = 0;
    for (size_t k = 0; k < mapping.size(); ++k) {
```

[↑ Back to docs](csv_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](csv_h_docs.md)

### `template`

```
  // size_t getCardinalityOfColumn(size_t k) {return mapping[k].size();}
  template <class C> bool nextRow(C &container) {
    if (mainreader.hasNext(...
```

[↑ Back to docs](csv_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](csv_h_docs.md)

### `this`

```
    currentData = o.currentData;
    return *this;
  }
```

[↑ Back to docs](csv_h_docs.md)

### `thismap`

```
      sort(tobesorted.rbegin(), tobesorted.rend());
      maptype &thismap = mapping[k];
      for (size_t k = 0; k < tobesorted.size(); ++k)
```

[↑ Back to docs](csv_h_docs.md)

### `threshold`

```
  AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan(
      size_t topcolumns, size_t threshold) {
    if (mapping.empty()) {
```

[↑ Back to docs](csv_h_docs.md)

### `tobesorted`

```
    for (size_t k = 0; k < histograms.size(); ++k) {
      std::vector<std::pair<size_t, std::string>> tobesorted;
      tobesorted.reserve(histograms...
```

[↑ Back to docs](csv_h_docs.md)

### `tokenize`

```
        continue;
      tokenize(line);
      return true;
```

[↑ Back to docs](csv_h_docs.md)

### `top`

```
  AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan(
      size_t topcolumns, size_t threshold) {
    if (mapping.empty()) {
```

[↑ Back to docs](csv_h_docs.md)

### `topcolumns`

```
  AllButTopCardinalityColumnsExceptThoseWithCardinalityLowerThan(
      size_t topcolumns, size_t threshold) {
    if (mapping.empty()) {
```

[↑ Back to docs](csv_h_docs.md)

### `true`

```
      tokenize(line);
      return true;
    }
```

[↑ Back to docs](csv_h_docs.md)

### `typedef`

```
public:
  typedef std::map<std::string, size_t> maptype;
  typedef std::map<std::string, size_t> umaptype;
```

[↑ Back to docs](csv_h_docs.md)


## U

### `uint32_t`

```
      for (size_t k = 0; k < row.size(); ++k) {
        container[k] = static_cast<uint32_t>(mapping[k][row[k]]);
      }
```

[↑ Back to docs](csv_h_docs.md)

### `umaptype`

```
  typedef std::map<std::string, size_t> maptype;
  typedef std::map<std::string, size_t> umaptype;

```

[↑ Back to docs](csv_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](csv_h_docs.md)


## V

### `Values`

```
/**
 * Comma-Separate Values
 */
```

[↑ Back to docs](csv_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)

### `values`

```
  }
  // map the string values to integer per frequency
  void computeFreqNormalization(const char *filename) {
```

[↑ Back to docs](csv_h_docs.md)

### `vector`

```
#include <set>
#include <vector>
#include "common.h"
```

[↑ Back to docs](csv_h_docs.md)

### `virtual`

```

  virtual ~CSVReader() {}

```

[↑ Back to docs](csv_h_docs.md)

### `void`

```

  void linkStream(std::istream *in) { mIn = in; }

```

[↑ Back to docs](csv_h_docs.md)


## W

### `while`

```
  inline bool hasNext() {
    while (getline(*mIn, line)) {
      if (line.size() == 0)
```

[↑ Back to docs](csv_h_docs.md)

### `with`

```
        allcards[std::min(topcolumns - 1, allcards.size() - 1)];
    std::cout << "# top " << topcolumns << " columns selected with cardinality "
    ...
```

[↑ Back to docs](csv_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](csv_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
