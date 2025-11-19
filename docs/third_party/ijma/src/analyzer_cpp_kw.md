# Keywords Index: analyzer.cpp

**Source:** `third_party/ijma/src/analyzer.cpp`
**Total Keywords:** 71

---


## A

### `Analyzer`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
 *
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `alphabet`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `analyzer`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `and`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_cpp_docs.md)


## B

### `between`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## C

### `candidate`

```
    options_[OPTION_TYPE_POS_TAGGING] = 1;         // tag part-of-speech tags defaultly
    options_[OPTION_TYPE_NBEST] = 1;               // set the ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](analyzer_cpp_docs.md)

### `category`

```
    options_[OPTION_TYPE_POS_FORMAT_ALPHABET] = 0; // disable output part-of-speech tags in alphabet format defaultly, use Japanese format instead.
  ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `char`

```
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAULT_POS_DELIMI...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `characters`

```
    options_[OPTION_TYPE_COMPOUND_MORPHOLOGY] = 1; // enable combining into compound words defaultly
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `check`

```
void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
    if (nOption == OPTION_TYPE_NBEST && nValue < 1)
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `class`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
 *
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `combining`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `compound`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `const`

```
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAULT_POS_DELIMI...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `conversion`

```
    options_[OPTION_TYPE_COMPOUND_MORPHOLOGY] = 1; // enable combining into compound words defaultly
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `cpp`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
```

[↑ Back to docs](analyzer_cpp_docs.md)


## D

### `DEFAULT_POS_DELIMITER`

```
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAULT_POS_DELIMI...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `DEFAULT_WORD_DELIMITER`

```
/** the default delimiter between the pairs (word and POS tag) in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `default`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `defaultly`

```
Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_T...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `delimiter`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `disable`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `double`

```

void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
```

[↑ Back to docs](analyzer_cpp_docs.md)


## E

### `enable`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## F

### `file`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `format`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `full`

```
    options_[OPTION_TYPE_POS_FORMAT_ALPHABET] = 0; // disable output part-of-speech tags in alphabet format defaultly, use Japanese format instead.
  ...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## H

### `Hiragana`

```
    options_[OPTION_TYPE_COMPOUND_MORPHOLOGY] = 1; // enable combining into compound words defaultly
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## I

### `Implementation`

```
/** \file analyzer.cpp
 * Implementation of class Analyzer.
 *
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `include`

```

#include "analyzer.h"

```

[↑ Back to docs](analyzer_cpp_docs.md)

### `instead`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `into`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## J

### `Japanese`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](analyzer_cpp_docs.md)


## K

### `Katakana`

```
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0; // disable conversion to Hiragana characters defaultly
    options_[OPTION_TYPE_CONVERT_TO_KATAKANA...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## N

### `namespace`

```

namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `nbest`

```
void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
    if (nOption == OPTION_TYPE_NBEST && nValue < 1)
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `number`

```
    options_[OPTION_TYPE_POS_TAGGING] = 1;         // tag part-of-speech tags defaultly
    options_[OPTION_TYPE_NBEST] = 1;               // set the ...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## O

### `OPTION_TYPE_COMPOUND_MORPHOLOGY`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_HIRAGANA`

```
    options_[OPTION_TYPE_COMPOUND_MORPHOLOGY] = 1; // enable combining into compound words defaultly
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_KATAKANA`

```
    options_[OPTION_TYPE_CONVERT_TO_HIRAGANA] = 0; // disable conversion to Hiragana characters defaultly
    options_[OPTION_TYPE_CONVERT_TO_KATAKANA...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_NBEST`

```
    options_[OPTION_TYPE_POS_TAGGING] = 1;         // tag part-of-speech tags defaultly
    options_[OPTION_TYPE_NBEST] = 1;               // set the ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_NUM`

```

Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_FORMAT_ALPHABET`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_FULL_CATEGORY`

```
    options_[OPTION_TYPE_POS_FORMAT_ALPHABET] = 0; // disable output part-of-speech tags in alphabet format defaultly, use Japanese format instead.
  ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_TAGGING`

```
Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_T...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `OptionType`

```

void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `options_`

```

Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `output`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## P

### `POS`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `pairs`

```

/** the default delimiter between the pairs (word and POS tag) in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAU...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `part`

```
Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_T...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## R

### `range`

```
void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
    if (nOption == OPTION_TYPE_NBEST && nValue < 1)
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `result`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `results`

```
    options_[OPTION_TYPE_POS_TAGGING] = 1;         // tag part-of-speech tags defaultly
    options_[OPTION_TYPE_NBEST] = 1;               // set the ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `return`

```
    if (nOption == OPTION_TYPE_NBEST && nValue < 1)
        return;

```

[↑ Back to docs](analyzer_cpp_docs.md)


## S

### `set`

```
    options_[OPTION_TYPE_POS_TAGGING] = 1;         // tag part-of-speech tags defaultly
    options_[OPTION_TYPE_NBEST] = 1;               // set the ...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `speech`

```
Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_T...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## T

### `tag`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `tags`

```
Analyzer::Analyzer() : options_(OPTION_TYPE_NUM), posDelimiter_(DEFAULT_POS_DELIMITER), wordDelimiter_(DEFAULT_WORD_DELIMITER) {
    options_[OPTION_T...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `the`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## U

### `use`

```
    options_[OPTION_TYPE_NBEST] = 1;               // set the default number of candidate results of runWithSentence()
    options_[OPTION_TYPE_POS_FO...
```

[↑ Back to docs](analyzer_cpp_docs.md)


## V

### `value`

```
void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
    if (nOption == OPTION_TYPE_NBEST && nValue < 1)
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `void`

```

void Analyzer::setOption(OptionType nOption, double nValue) {
    // check nbest value range
```

[↑ Back to docs](analyzer_cpp_docs.md)


## W

### `word`

```
namespace {
/** the default delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream() */
const char *DEFAUL...
```

[↑ Back to docs](analyzer_cpp_docs.md)

### `words`

```
    options_[OPTION_TYPE_POS_FULL_CATEGORY] = 0;   // disable output part-of-speech tags in Japanese full category format
    options_[OPTION_TYPE_COM...
```

[↑ Back to docs](analyzer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
