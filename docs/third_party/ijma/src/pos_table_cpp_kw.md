# Keywords Index: pos_table.cpp

**Source:** `third_party/ijma/src/pos_table.cpp`
**Total Keywords:** 160

---


## A

### `AAA`

```
        else
            partPOS = fullPOS.substr(0, k - 1); // get "AAA" from "AAA,*"

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `AlphabetPOS`

```

    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `are`

```
    if (result)
        cout << result->level_ << " POSes are combined into " << strTableVec_[POS_FORMAT_ALPHABET][result->target_] << endl;
    else
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <fstream>
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `assigned`

```

        // save target only if not assigned before
        if (node->target_ < 0)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `assumed`

```

    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_cpp_docs.md)


## B

### `before`

```

        // save target only if not assigned before
        if (node->target_ < 0)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `begin`

```
#if JMA_DEBUG_PRINT
        for (it = posVec.begin(); it != posVec.end(); ++it) {
            cout << *it << "\t";
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `bool`

```

bool POSTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `break`

```
                isValid = false;
                break;
            }
```

[↑ Back to docs](pos_table_cpp_docs.md)


## C

### `c_str`

```

    return strTableVec_[format][index].c_str();
}
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `cannot`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `case`

```

        // in case of tokenNode is EOS node
        if (!tokenNode->next)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <fstream>
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `cerr`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `char`

```

bool POSTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `charset`

```
    cout << "load POS table: " << fileName << endl;
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `check`

```

    // check whether "compound.def" is loaded
    if (ruleRoot_)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `children_`

```

            if (!node->children_[posIndex])
                node->children_[posIndex] = new RuleNode(node->level_ + 1, tableSize_);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `class`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
 *
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `clear`

```
    for (unsigned int i = 0; i < strTableVec_.size(); ++i)
        strTableVec_[i].clear();

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `code`

```
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `combined`

```
    if (result)
        cout << result->level_ << " POSes are combined into " << strTableVec_[POS_FORMAT_ALPHABET][result->target_] << endl;
    else
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `compound`

```

    // check whether "compound.def" is loaded
    if (ruleRoot_)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `configuration`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `const`

```

bool POSTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `const_iterator`

```
    vector<string> posVec;
    vector<string>::const_iterator it;
    istringstream iss;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `continue`

```
        if (line.empty())
            continue;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `convert`

```

    // to convert from index string to int value
    istringstream iss;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `cout`

```
#if JMA_DEBUG_PRINT
    cout << "load POS table: " << fileName << endl;
    cout << "src charset: " << src << endl;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `cpp`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
```

[↑ Back to docs](pos_table_cpp_docs.md)


## D

### `DictUnit`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `def`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `define`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `delete`

```

POSTable::~POSTable() { delete ruleRoot_; }

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `dest`

```
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
    cout << "fullPOS\t\tindex\tAlphabet partPOS" << endl;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `dict`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](pos_table_cpp_docs.md)


## E

### `EOS`

```

        // in case of tokenNode is EOS node
        if (!tokenNode->next)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `each`

```

    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `else`

```
            partPOS = fullPOS;
        else if (k == 0)
            partPOS = "";
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `empty`

```
        line = line.substr(0, line.find('\r'));
        if (line.empty())
            continue;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `encoding`

```

        // convert encoding
        if (!iconv.convert(&fullPOS)) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `end`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `endif`

```
    cout << "fullPOS\t\tindex\tAlphabet partPOS" << endl;
#endif

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `endl`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `error`

```
        if (!iconv.convert(&fullPOS)) {
            cerr << "error to convert encoding for POS string " << fullPOS << endl;
            return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `exists`

```

    // remove the previous table if exists
    tableSize_ = 0;
```

[↑ Back to docs](pos_table_cpp_docs.md)


## F

### `false`

```
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
    }
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `file`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `find`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `find_first_not_of`

```
        // set index
        i = line.find_first_not_of(whitespaces, j + 1);
        if (i == string::npos)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `find_first_of`

```
        // set fullPOS
        j = line.find_first_of(whitespaces);
        if (j == string::npos)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `for`

```
    tableSize_ = 0;
    for (unsigned int i = 0; i < strTableVec_.size(); ++i)
        strTableVec_[i].clear();
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `format`

```

    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `found`

```
    else
        cout << "no rule found" << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `from`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `fstream`

```
#include <cassert>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](pos_table_cpp_docs.md)


## G

### `get`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `getline`

```
    // those lines not in this format would be ignored
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `good`

```
    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
        cerr << "cannot read configuration file: " << fileName << ...
```

[↑ Back to docs](pos_table_cpp_docs.md)


## I

### `Iconv`

```
#include "pos_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `Implementation`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
 *
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `iconv`

```
#include "pos_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `iconv_utils`

```
#include "pos_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `ifstream`

```
    // open file
    ifstream from(fileName);
    if (!from) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `ignore`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `ignored`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `include`

```

#include "pos_table.h"
#include "iconv_utils.h" // MeCab::Iconv
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `index`

```

    // to convert from index string to int value
    istringstream iss;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `instance`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `int`

```
    tableSize_ = 0;
    for (unsigned int i = 0; i < strTableVec_.size(); ++i)
        strTableVec_[i].clear();
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `into`

```
    if (result)
        cout << result->level_ << " POSes are combined into " << strTableVec_[POS_FORMAT_ALPHABET][result->target_] << endl;
    else
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `invalid`

```
        if (posVec.size() < 2) {
            cerr << "ignore invalid rule: " << line << endl;
            cerr << "it should be \"source1 source2 ... ...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <sstream>
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `iss`

```
    // to convert from index string to int value
    istringstream iss;
    int indexValue;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `istringstream`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](pos_table_cpp_docs.md)


## J

### `JMA_DEBUG_PRINT`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `JMA_DEBUG_PRINT_COMBINE`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `JMA_Dictionary`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `jma`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `jma_dictionary`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](pos_table_cpp_docs.md)


## K

### `Knowledge`

```
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `knowledge`

```
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()

```

[↑ Back to docs](pos_table_cpp_docs.md)


## L

### `length_`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `level_`

```
            if (!node->children_[posIndex])
                node->children_[posIndex] = new RuleNode(node->level_ + 1, tableSize_);

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `line`

```
    // read file
    string line, fullPOS, partPOS, alphabetPOS;
    string::size_type i, j, k;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `lines`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `load`

```

bool POSTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `loaded`

```
#if JMA_DEBUG_PRINT
    cout << "total " << tableSize_ << " POS loaded" << endl << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)


## M

### `MeCab`

```
#include "pos_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `map`

```
int POSTable::getIndexFromAlphaPOS(const std::string &posStr) const {
    map<std::string, int>::const_iterator it = alphaPOSMap_.find(posStr);
    if...
```

[↑ Back to docs](pos_table_cpp_docs.md)


## N

### `Node`

```
    delete ruleRoot_;
    ruleRoot_ = new RuleNode(0, tableSize_);

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `negative`

```
        if (indexValue < 0) {
            cerr << "the index code of POS (" << fullPOS << ", " << alphabetPOS << ") should not be a negative value: " ...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `new`

```
    delete ruleRoot_;
    ruleRoot_ = new RuleNode(0, tableSize_);

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `next`

```

const RuleNode *POSTable::getCombineRule(int startPOS, const MeCab::Node *nextNode) const {
    assert(startPOS >= 0 && nextNode);
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `node`

```

        RuleNode *node = ruleRoot_;
        bool isValid = true;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `not`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `npos`

```
        j = line.find_first_of(whitespaces);
        if (j == string::npos)
            continue;
```

[↑ Back to docs](pos_table_cpp_docs.md)


## O

### `only`

```

        // save target only if not assigned before
        if (node->target_ < 0)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `open`

```

    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
```

[↑ Back to docs](pos_table_cpp_docs.md)


## P

### `POS`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
 *
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POSFormat`

```

const char *POSTable::getPOS(int index, POSFormat format) const {
    if (index < 0 || index >= tableSize_)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POSTable`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
 *
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POS_FORMAT_ALPHABET`

```
        strTableVec_[POS_FORMAT_DEFAULT][indexValue] = partPOS;
        strTableVec_[POS_FORMAT_ALPHABET][indexValue] = alphabetPOS;
        strTableV...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POS_FORMAT_DEFAULT`

```

        strTableVec_[POS_FORMAT_DEFAULT][indexValue] = partPOS;
        strTableVec_[POS_FORMAT_ALPHABET][indexValue] = alphabetPOS;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POS_FORMAT_FULL_CATEGORY`

```
        strTableVec_[POS_FORMAT_ALPHABET][indexValue] = alphabetPOS;
        strTableVec_[POS_FORMAT_FULL_CATEGORY][indexValue] = fullPOS;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POS_FORMAT_NUM`

```
namespace jma {
POSTable::POSTable() : strTableVec_(POS_FORMAT_NUM), tableSize_(0), ruleRoot_(0) {}

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `POSes`

```
    if (result)
        cout << result->level_ << " POSes are combined into " << strTableVec_[POS_FORMAT_ALPHABET][result->target_] << endl;
    else
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `pos`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `pos_table`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `posid`

```

        ruleNode = ruleNode->children_[(int)tokenNode->posid];
        tokenNode = tokenNode->next;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `previous`

```

    // remove the previous table if exists
    tableSize_ = 0;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `push_back`

```
        while (iss >> pos) {
            posVec.push_back(pos);
        }
```

[↑ Back to docs](pos_table_cpp_docs.md)


## R

### `RuleNode`

```
    delete ruleRoot_;
    ruleRoot_ = new RuleNode(0, tableSize_);

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `read`

```
    if (!from.good()) {
        cerr << "cannot read configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `remove`

```

    // remove the previous table if exists
    tableSize_ = 0;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `resize`

```
            for (unsigned int i = 0; i < strTableVec_.size(); ++i)
                strTableVec_[i].resize(tableSize_);
        }
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `result`

```
    const RuleNode *ruleNode = 0;
    const RuleNode *result = 0;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `return`

```
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
    }
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `rule`

```
namespace jma {
POSTable::POSTable() : strTableVec_(POS_FORMAT_NUM), tableSize_(0), ruleRoot_(0) {}

```

[↑ Back to docs](pos_table_cpp_docs.md)


## S

### `save`

```

        // save target only if not assigned before
        if (node->target_ < 0)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `second`

```
    if (it != alphaPOSMap_.end())
        return it->second;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `set`

```
    cout << "load POS table: " << fileName << endl;
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `should`

```
        if (indexValue < 0) {
            cerr << "the index code of POS (" << fullPOS << ", " << alphabetPOS << ") should not be a negative value: " ...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `size`

```
    tableSize_ = 0;
    for (unsigned int i = 0; i < strTableVec_.size(); ++i)
        strTableVec_[i].clear();
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `size_type`

```
    string line, fullPOS, partPOS, alphabetPOS;
    string::size_type i, j, k;
    const char *whitespaces = " \t";
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `some`

```
            cerr << "ignore invalid rule: " << line << endl;
            cerr << "some POS string in this rule is unknown." << endl;
            conti...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `source1`

```
    cout << "load POS rule: " << fileName << endl;
    cout << "source1 source2 ... target" << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `source2`

```
    cout << "load POS rule: " << fileName << endl;
    cout << "source1 source2 ... target" << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `src`

```
    cout << "load POS table: " << fileName << endl;
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `sstream`

```
#include <iostream>
#include <sstream>

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `str`

```
#include <cassert>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `string`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `substr`

```
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
        if (line.empty())
```

[↑ Back to docs](pos_table_cpp_docs.md)


## T

### `Trie`

```

    // remove the previous rule Trie if exists
    delete ruleRoot_;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `table`

```
/** \file pos_table.cpp
 * Implementation of class POSTable.
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `target`

```
    cout << "load POS rule: " << fileName << endl;
    cout << "source1 source2 ... target" << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `target_`

```
        // save target only if not assigned before
        if (node->target_ < 0)
            node->target_ = targetPOS;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `text_`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `the`

```

    // remove the previous table if exists
    tableSize_ = 0;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `this`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `those`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `tindex`

```
    cout << "dest charset: " << dest << endl;
    cout << "fullPOS\t\tindex\tAlphabet partPOS" << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `total`

```
#if JMA_DEBUG_PRINT
    cout << "total " << tableSize_ << " POS loaded" << endl << endl;
#endif
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `true`

```

    return true;
}
```

[↑ Back to docs](pos_table_cpp_docs.md)


## U

### `unknown`

```
            cerr << "ignore invalid rule: " << line << endl;
            cerr << "some POS string in this rule is unknown." << endl;
            conti...
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `unsigned`

```
    tableSize_ = 0;
    for (unsigned int i = 0; i < strTableVec_.size(); ++i)
        strTableVec_[i].clear();
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](pos_table_cpp_docs.md)


## V

### `value`

```

    // to convert from index string to int value
    istringstream iss;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `vector`

```
    string line, pos;
    vector<string> posVec;
    vector<string>::const_iterator it;
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](pos_table_cpp_docs.md)


## W

### `whether`

```

    // check whether "compound.def" is loaded
    if (ruleRoot_)
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `while`

```
    // those lines not in this format would be ignored
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](pos_table_cpp_docs.md)

### `whitespaces`

```
    string::size_type i, j, k;
    const char *whitespaces = " \t";

```

[↑ Back to docs](pos_table_cpp_docs.md)

### `would`

```
    // each line is assumed in the format "fullPOS index AlphabetPOS",
    // those lines not in this format would be ignored
    while (getline(from,...
```

[↑ Back to docs](pos_table_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
