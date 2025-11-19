# Keywords Index: char_table.cpp

**Source:** `third_party/ijma/src/char_table.cpp`
**Total Keywords:** 109

---


## A

### `are`

```
#if JMA_DEBUG_PRINT
    cout << "total " << mapToLeft_.size() << " <=> " << mapToRight_.size() << " char mapping are loaded" << endl << endl;
#endif
```

[↑ Back to docs](char_table_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <fstream>
```

[↑ Back to docs](char_table_cpp_docs.md)

### `assumed`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_cpp_docs.md)


## B

### `bool`

```

bool CharTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](char_table_cpp_docs.md)


## C

### `CharMap`

```
const char *CharTable::toLeft(const char *str) const {
    CharMap::const_iterator it = mapToLeft_.find(str);
    if (it == mapToLeft_.end())
```

[↑ Back to docs](char_table_cpp_docs.md)

### `CharTable`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
 *
```

[↑ Back to docs](char_table_cpp_docs.md)

### `c_str`

```

    return it->second.c_str();
}
```

[↑ Back to docs](char_table_cpp_docs.md)

### `cannot`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <fstream>
```

[↑ Back to docs](char_table_cpp_docs.md)

### `cerr`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `char`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
```

[↑ Back to docs](char_table_cpp_docs.md)

### `char_table`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
```

[↑ Back to docs](char_table_cpp_docs.md)

### `character`

```
        if (!iconv.convert(&left)) {
            cerr << "error to convert encoding for character " << left << endl;
            return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `charset`

```
    cout << "load char mapping table: " << fileName << endl;
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `class`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
 *
```

[↑ Back to docs](char_table_cpp_docs.md)

### `clear`

```
    // remove the previous tables if exist
    mapToLeft_.clear();
    mapToRight_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `configuration`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `const`

```

bool CharTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](char_table_cpp_docs.md)

### `const_iterator`

```
const char *CharTable::toLeft(const char *str) const {
    CharMap::const_iterator it = mapToLeft_.find(str);
    if (it == mapToLeft_.end())
```

[↑ Back to docs](char_table_cpp_docs.md)

### `continue`

```
        if (line.empty() || line[0] == ';' || line[0] == '#')
            continue;

```

[↑ Back to docs](char_table_cpp_docs.md)

### `convert`

```

        // convert encoding
        if (!iconv.convert(&left)) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `cout`

```
#if JMA_DEBUG_PRINT
    cout << "load char mapping table: " << fileName << endl;
    cout << "src charset: " << src << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `cpp`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
```

[↑ Back to docs](char_table_cpp_docs.md)


## D

### `DictUnit`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `dest`

```
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
    cout << "Left\tRight" << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `dict`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](char_table_cpp_docs.md)


## E

### `each`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `empty`

```
        line = line.substr(0, line.find('\r'));
        if (line.empty() || line[0] == ';' || line[0] == '#')
            continue;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `encoding`

```

        // convert encoding
        if (!iconv.convert(&left)) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `end`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `endif`

```
    cout << "Left\tRight" << endl;
#endif

```

[↑ Back to docs](char_table_cpp_docs.md)

### `endl`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `error`

```
        if (!iconv.convert(&left)) {
            cerr << "error to convert encoding for character " << left << endl;
            return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `exist`

```

    // remove the previous tables if exist
    mapToLeft_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `exists`

```

        // only insert when not exists
        mapToLeft_.insert(make_pair(right, left));
```

[↑ Back to docs](char_table_cpp_docs.md)


## F

### `false`

```
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
    }
```

[↑ Back to docs](char_table_cpp_docs.md)

### `file`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
```

[↑ Back to docs](char_table_cpp_docs.md)

### `find`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `for`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `format`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `from`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `fstream`

```
#include <cassert>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](char_table_cpp_docs.md)


## G

### `getline`

```
    // those lines not in this format would be ignored
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](char_table_cpp_docs.md)

### `good`

```
    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
        cerr << "cannot read configuration file: " << fileName << ...
```

[↑ Back to docs](char_table_cpp_docs.md)


## I

### `Iconv`

```
#include "char_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](char_table_cpp_docs.md)

### `Implementation`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
 *
```

[↑ Back to docs](char_table_cpp_docs.md)

### `iconv`

```
#include "char_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](char_table_cpp_docs.md)

### `iconv_utils`

```
#include "char_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](char_table_cpp_docs.md)

### `ignore`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)

### `ignored`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)

### `include`

```

#include "char_table.h"
#include "iconv_utils.h" // MeCab::Iconv
```

[↑ Back to docs](char_table_cpp_docs.md)

### `insert`

```

        // only insert when not exists
        mapToLeft_.insert(make_pair(right, left));
```

[↑ Back to docs](char_table_cpp_docs.md)

### `instance`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `invalid`

```
        if (!iss) {
            cerr << "ignore the invalid char mapping line: " << line << endl;
            continue;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <sstream>
```

[↑ Back to docs](char_table_cpp_docs.md)

### `iss`

```
    string line, left, right;
    istringstream iss;

```

[↑ Back to docs](char_table_cpp_docs.md)

### `istringstream`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](char_table_cpp_docs.md)


## J

### `JMA_DEBUG_PRINT`

```

#if JMA_DEBUG_PRINT
    cout << "load char mapping table: " << fileName << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `JMA_Dictionary`

```
    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
    if (!dict) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_cpp_docs.md)

### `jma`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](char_table_cpp_docs.md)

### `jma_dictionary`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()
```

[↑ Back to docs](char_table_cpp_docs.md)


## K

### `Knowledge`

```
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()

```

[↑ Back to docs](char_table_cpp_docs.md)

### `knowledge`

```
#include "jma_dictionary.h"
#include "knowledge.h" // Knowledge::encodeStr()

```

[↑ Back to docs](char_table_cpp_docs.md)


## L

### `Left`

```
    // remove the previous tables if exist
    mapToLeft_.clear();
    mapToRight_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `LeftType`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `left`

```
    // read file
    string line, left, right;
    istringstream iss;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `length_`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `line`

```
    // read file
    string line, left, right;
    istringstream iss;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `lines`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)

### `load`

```

bool CharTable::loadConfig(const char *fileName, MeCab::Iconv &iconv) {
    assert(fileName);
```

[↑ Back to docs](char_table_cpp_docs.md)

### `loaded`

```
#if JMA_DEBUG_PRINT
    cout << "total " << mapToLeft_.size() << " <=> " << mapToRight_.size() << " char mapping are loaded" << endl << endl;
#endif
```

[↑ Back to docs](char_table_cpp_docs.md)


## M

### `MeCab`

```
#include "char_table.h"
#include "iconv_utils.h" // MeCab::Iconv
#include "jma_dictionary.h"
```

[↑ Back to docs](char_table_cpp_docs.md)

### `make_pair`

```
#include <sstream>
#include <utility> // make_pair

```

[↑ Back to docs](char_table_cpp_docs.md)

### `mapping`

```
#if JMA_DEBUG_PRINT
    cout << "load char mapping table: " << fileName << endl;
    cout << "src charset: " << src << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)


## N

### `namespace`

```

using namespace std;

```

[↑ Back to docs](char_table_cpp_docs.md)

### `not`

```
    if (!dict) {
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)


## O

### `only`

```

        // only insert when not exists
        mapToLeft_.insert(make_pair(right, left));
```

[↑ Back to docs](char_table_cpp_docs.md)

### `open`

```

    // open file
    const DictUnit *dict = JMA_Dictionary::instance()->getDict(fileName);
```

[↑ Back to docs](char_table_cpp_docs.md)


## P

### `previous`

```

    // remove the previous tables if exist
    mapToLeft_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)


## R

### `RightType`

```

    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
```

[↑ Back to docs](char_table_cpp_docs.md)

### `read`

```
    if (!from.good()) {
        cerr << "cannot read configuration file: " << fileName << endl;
        return false;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `remove`

```

    // remove the previous tables if exist
    mapToLeft_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `return`

```
        cerr << "cannot find configuration file: " << fileName << endl;
        return false;
    }
```

[↑ Back to docs](char_table_cpp_docs.md)

### `right`

```
    // read file
    string line, left, right;
    istringstream iss;
```

[↑ Back to docs](char_table_cpp_docs.md)


## S

### `second`

```

    return it->second.c_str();
}
```

[↑ Back to docs](char_table_cpp_docs.md)

### `size`

```
#if JMA_DEBUG_PRINT
    cout << "total " << mapToLeft_.size() << " <=> " << mapToRight_.size() << " char mapping are loaded" << endl << endl;
#endif
```

[↑ Back to docs](char_table_cpp_docs.md)

### `src`

```
    cout << "load char mapping table: " << fileName << endl;
    cout << "src charset: " << src << endl;
    cout << "dest charset: " << dest << endl;
```

[↑ Back to docs](char_table_cpp_docs.md)

### `sstream`

```
#include <iostream>
#include <sstream>
#include <utility> // make_pair
```

[↑ Back to docs](char_table_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](char_table_cpp_docs.md)

### `str`

```
#include <cassert>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](char_table_cpp_docs.md)

### `string`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `substr`

```
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
        if (line.empty() || line[0] == ';' || line[0] == '#')
```

[↑ Back to docs](char_table_cpp_docs.md)


## T

### `table`

```
/** \file char_table.cpp
 * Implementation of class CharTable.
```

[↑ Back to docs](char_table_cpp_docs.md)

### `tables`

```

    // remove the previous tables if exist
    mapToLeft_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `text_`

```

    istringstream from(string(dict->text_, dict->length_));
    if (!from.good()) {
```

[↑ Back to docs](char_table_cpp_docs.md)

### `the`

```

    // remove the previous tables if exist
    mapToLeft_.clear();
```

[↑ Back to docs](char_table_cpp_docs.md)

### `this`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)

### `those`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)

### `total`

```
#if JMA_DEBUG_PRINT
    cout << "total " << mapToLeft_.size() << " <=> " << mapToRight_.size() << " char mapping are loaded" << endl << endl;
#endif
```

[↑ Back to docs](char_table_cpp_docs.md)

### `true`

```

    return true;
}
```

[↑ Back to docs](char_table_cpp_docs.md)


## U

### `using`

```

using namespace std;

```

[↑ Back to docs](char_table_cpp_docs.md)

### `utility`

```
#include <sstream>
#include <utility> // make_pair

```

[↑ Back to docs](char_table_cpp_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](char_table_cpp_docs.md)


## W

### `when`

```

        // only insert when not exists
        mapToLeft_.insert(make_pair(right, left));
```

[↑ Back to docs](char_table_cpp_docs.md)

### `while`

```
    // those lines not in this format would be ignored
    while (getline(from, line)) {
        line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](char_table_cpp_docs.md)

### `would`

```
    // each line is assumed in the format "LeftType RightType",
    // those lines not in this format would be ignored
    while (getline(from, line))...
```

[↑ Back to docs](char_table_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
