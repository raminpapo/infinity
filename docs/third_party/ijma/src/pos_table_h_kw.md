# Keywords Index: pos_table.h

**Source:** `third_party/ijma/src/pos_table.h`
**Total Keywords:** 177

---


## A

### `Alphabet`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)

### `AlphabetPOS`

```
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which format is ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `alphabet`

```
    /**
     * Get POS index code from POS string in alphabet format.
     * \param posStr POS string in alphabet format
```

[↑ Back to docs](pos_table_h_docs.md)

### `already`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `and`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `are`

```
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
     * the left two columns are POS to combine from,
     * the last column is PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `attention`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_h_docs.md)

### `available`

```
     * \param format the POS string format
     * \return POS string, if non POS is available, the empty string is returned.
     */
```

[↑ Back to docs](pos_table_h_docs.md)


## B

### `before`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `begin`

```
    ~RuleNode() {
        for (std::vector<RuleNode *>::iterator it = children_.begin(); it != children_.end(); ++it)
            delete *it;
```

[↑ Back to docs](pos_table_h_docs.md)

### `below`

```
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
 * src1 src2 ... srcN => target,
```

[↑ Back to docs](pos_table_h_docs.md)

### `bool`

```
     */
    bool loadConfig(const char *fileName, MeCab::Iconv &iconv);

```

[↑ Back to docs](pos_table_h_docs.md)


## C

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `called`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `category`

```
        POS_FORMAT_ALPHABET,      ///< Alphabet format such like "NC-G".
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `char`

```
     */
    bool loadConfig(const char *fileName, MeCab::Iconv &iconv);

```

[↑ Back to docs](pos_table_h_docs.md)

### `child`

```
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;            ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `children_`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)

### `class`

```
/** \file pos_table.h
 * Definition of class POSTable.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `code`

```

#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node
```

[↑ Back to docs](pos_table_h_docs.md)

### `column`

```
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
     * the left two columns are POS to combine from,
     * the last column is PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `columns`

```
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
     * the left two columns are POS to combine from,
     * the last column is PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `combination`

```
    /**
     * Load the combination rule file "compound.def", which is in text format.
     * Each entry in this file would be like "NC-G    NS-G    N...
```

[↑ Back to docs](pos_table_h_docs.md)

### `combine`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `compound`

```
    /**
     * Load the combination rule file "compound.def", which is in text format.
     * Each entry in this file would be like "NC-G    NS-G    N...
```

[↑ Back to docs](pos_table_h_docs.md)

### `configuration`

```
    /**
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which fo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `const`

```
     */
    bool loadConfig(const char *fileName, MeCab::Iconv &iconv);

```

[↑ Back to docs](pos_table_h_docs.md)

### `contains`

```
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which format is ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `convert`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)

### `corresponding`

```
 *
 * The corresponding path would be:
 * root src1Node src2Node ... srcNNode,
```

[↑ Back to docs](pos_table_h_docs.md)

### `count`

```
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such like "名詞,一般,*,*".
        POS_FORMAT_NUM            ///< the count of for...
```

[↑ Back to docs](pos_table_h_docs.md)


## D

### `Definition`

```
/** \file pos_table.h
 * Definition of class POSTable.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `def`

```

#ifndef JMA_POS_TABLE_H
#define JMA_POS_TABLE_H
```

[↑ Back to docs](pos_table_h_docs.md)

### `default`

```
    enum POSFormat {
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
        POS_FORMAT_ALPHABET,      ///< Alphabet...
```

[↑ Back to docs](pos_table_h_docs.md)

### `define`

```
#ifndef JMA_POS_TABLE_H
#define JMA_POS_TABLE_H

```

[↑ Back to docs](pos_table_h_docs.md)

### `defined`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `delete`

```
        for (std::vector<RuleNode *>::iterator it = children_.begin(); it != children_.end(); ++it)
            delete *it;
    }
```

[↑ Back to docs](pos_table_h_docs.md)

### `does`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)


## E

### `Each`

```
     * Load the combination rule file "compound.def", which is in text format.
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
  ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `EncodeType`

```

#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node
```

[↑ Back to docs](pos_table_h_docs.md)

### `each`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)

### `empty`

```
     * \param format the POS string format
     * \return POS string, if non POS is available, the empty string is returned.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `encoding`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)

### `end`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `endif`

```

#endif // JMA_POS_TABLE_H

```

[↑ Back to docs](pos_table_h_docs.md)

### `ending`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `ends`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `entry`

```
     * Load the combination rule file "compound.def", which is in text format.
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
  ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `enum`

```
     */
    enum POSFormat {
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
```

[↑ Back to docs](pos_table_h_docs.md)

### `etc`

```
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;            ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `example`

```
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
 * src1 src2 ... srcN => target,
```

[↑ Back to docs](pos_table_h_docs.md)

### `exist`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)


## F

### `For`

```
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
 * src1 src2 ... srcN => target,
```

[↑ Back to docs](pos_table_h_docs.md)

### `From`

```
    /**
     * From POS index code, get POS string in specific format.
     * \param index the POS index code
```

[↑ Back to docs](pos_table_h_docs.md)

### `fail`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](pos_table_h_docs.md)

### `false`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](pos_table_h_docs.md)

### `file`

```
/** \file pos_table.h
 * Definition of class POSTable.
```

[↑ Back to docs](pos_table_h_docs.md)

### `for`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `format`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)

### `found`

```
     * \param nextNode the node next to the start node, the matching process ends before the end-of-sentence node is reached.
     * \return the leaf ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `from`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `function`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `furl`

```
        POS_FORMAT_ALPHABET,      ///< Alphabet format such like "NC-G".
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such ...
```

[↑ Back to docs](pos_table_h_docs.md)


## G

### `Get`

```
    /**
     * Get the longest matched rule to combine the nodes.
     * \param startPOS the POS index code of the start node
```

[↑ Back to docs](pos_table_h_docs.md)

### `get`

```
 * For example, the rule below:
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
```

[↑ Back to docs](pos_table_h_docs.md)


## I

### `Iconv`

```
namespace MeCab {
class Iconv;
} // namespace MeCab
```

[↑ Back to docs](pos_table_h_docs.md)

### `iconv`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)

### `ifndef`

```

#ifndef JMA_POS_TABLE_H
#define JMA_POS_TABLE_H
```

[↑ Back to docs](pos_table_h_docs.md)

### `include`

```

#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node
```

[↑ Back to docs](pos_table_h_docs.md)

### `includes`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `index`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `input`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)

### `int`

```
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `into`

```
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `is`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `iterator`

```
    ~RuleNode() {
        for (std::vector<RuleNode *>::iterator it = children_.begin(); it != children_.end(); ++it)
            delete *it;
```

[↑ Back to docs](pos_table_h_docs.md)

### `its`

```
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;            ...
```

[↑ Back to docs](pos_table_h_docs.md)


## J

### `JMA_POS_TABLE_H`

```

#ifndef JMA_POS_TABLE_H
#define JMA_POS_TABLE_H
```

[↑ Back to docs](pos_table_h_docs.md)

### `Japanese`

```
    enum POSFormat {
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
        POS_FORMAT_ALPHABET,      ///< Alphabet...
```

[↑ Back to docs](pos_table_h_docs.md)

### `JapanesePOS`

```
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which format is ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](pos_table_h_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](pos_table_h_docs.md)


## K

### `Knowledge`

```

#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node
```

[↑ Back to docs](pos_table_h_docs.md)

### `knowledge`

```

#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node
```

[↑ Back to docs](pos_table_h_docs.md)


## L

### `Load`

```
    /**
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which fo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `last`

```
     * the left two columns are POS to combine from,
     * the last column is POS as combination result.
     * \param fileName the file name
```

[↑ Back to docs](pos_table_h_docs.md)

### `leaf`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `left`

```
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
     * the left two columns are POS to combine from,
     * the last column is PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `level`

```
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;            ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `level_`

```
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;            ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `like`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)

### `loaded`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `longest`

```
    /**
     * Get the longest matched rule to combine the nodes.
     * \param startPOS the POS index code of the start node
```

[↑ Back to docs](pos_table_h_docs.md)


## M

### `MeCab`

```
#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node

```

[↑ Back to docs](pos_table_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](pos_table_h_docs.md)

### `matched`

```
    /**
     * Get the longest matched rule to combine the nodes.
     * \param startPOS the POS index code of the start node
```

[↑ Back to docs](pos_table_h_docs.md)

### `matching`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `means`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `mecab`

```
#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node

```

[↑ Back to docs](pos_table_h_docs.md)


## N

### `Node`

```
#include "knowledge.h" // Knowledge::EncodeType
#include "mecab.h"     // MeCab::Node

```

[↑ Back to docs](pos_table_h_docs.md)

### `Note`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)

### `name`

```

namespace MeCab {
class Iconv;
```

[↑ Back to docs](pos_table_h_docs.md)

### `namespace`

```

namespace MeCab {
class Iconv;
```

[↑ Back to docs](pos_table_h_docs.md)

### `next`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `node`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `nodes`

```
    /**
     * Get the longest matched rule to combine the nodes.
     * \param startPOS the POS index code of the start node
```

[↑ Back to docs](pos_table_h_docs.md)

### `non`

```
     * \param format the POS string format
     * \return POS string, if non POS is available, the empty string is returned.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `not`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)


## P

### `POS`

```
/** \file pos_table.h
 * Definition of class POSTable.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `POSFormat`

```
     */
    enum POSFormat {
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
```

[↑ Back to docs](pos_table_h_docs.md)

### `POSTable`

```
/** \file pos_table.h
 * Definition of class POSTable.
 *
```

[↑ Back to docs](pos_table_h_docs.md)

### `POS_FORMAT_ALPHABET`

```
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
        POS_FORMAT_ALPHABET,      ///< Alphabet format such like "NC...
```

[↑ Back to docs](pos_table_h_docs.md)

### `POS_FORMAT_DEFAULT`

```
    enum POSFormat {
        POS_FORMAT_DEFAULT,       ///< default Japanese format such like "名詞,一般".
        POS_FORMAT_ALPHABET,      ///< Alphabet...
```

[↑ Back to docs](pos_table_h_docs.md)

### `POS_FORMAT_FULL_CATEGORY`

```
        POS_FORMAT_ALPHABET,      ///< Alphabet format such like "NC-G".
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `POS_FORMAT_NUM`

```
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such like "名詞,一般,*,*".
        POS_FORMAT_NUM            ///< the count of for...
```

[↑ Back to docs](pos_table_h_docs.md)

### `param`

```
     * This file contains the part-of-speech configuration, which format is "JapanesePOS index AlphabetPOS".
     * \param fileName the file name
    ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `part`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `path`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `pointer`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)

### `pointers`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)

### `pos`

```
/** \file pos_table.h
 * Definition of class POSTable.
```

[↑ Back to docs](pos_table_h_docs.md)

### `pos_table`

```
/** \file pos_table.h
 * Definition of class POSTable.
```

[↑ Back to docs](pos_table_h_docs.md)

### `previously`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `private`

```

private:
    /** the POS tag tables for each format type */
```

[↑ Back to docs](pos_table_h_docs.md)

### `process`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `public`

```
class POSTable {
public:
    /**
```

[↑ Back to docs](pos_table_h_docs.md)


## R

### `RuleNode`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `reached`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `removed`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `result`

```
     * the left two columns are POS to combine from,
     * the last column is POS as combination result.
     * \param fileName the file name
```

[↑ Back to docs](pos_table_h_docs.md)

### `return`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](pos_table_h_docs.md)

### `returned`

```
     * \param format the POS string format
     * \return POS string, if non POS is available, the empty string is returned.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `root`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `rule`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `rules`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the rules previously loaded would be remo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `run`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)


## S

### `saved`

```
 * root src1Node src2Node ... srcNNode,
 * the target value is saved in srcNNode.
 */
```

[↑ Back to docs](pos_table_h_docs.md)

### `sentence`

```
     * \param startPOS the POS index code of the start node
     * \param nextNode the node next to the start node, the matching process ends before t...
```

[↑ Back to docs](pos_table_h_docs.md)

### `size`

```

    /** the size of each POS tag table */
    int tableSize_;
```

[↑ Back to docs](pos_table_h_docs.md)

### `specific`

```
    /**
     * From POS index code, get POS string in specific format.
     * \param index the POS index code
```

[↑ Back to docs](pos_table_h_docs.md)

### `speech`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `src1`

```
 * For example, the rule below:
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
```

[↑ Back to docs](pos_table_h_docs.md)

### `src2`

```
 * For example, the rule below:
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
```

[↑ Back to docs](pos_table_h_docs.md)

### `start`

```
     * Get the longest matched rule to combine the nodes.
     * \param startPOS the POS index code of the start node
     * \param nextNode the node ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `std`

```
    int target_;                       ///< POS index code of target, -1 for no rule is defined with this ending node
    std::vector<RuleNode *> chil...
```

[↑ Back to docs](pos_table_h_docs.md)

### `stores`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](pos_table_h_docs.md)

### `struct`

```
 */
struct RuleNode {
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
```

[↑ Back to docs](pos_table_h_docs.md)

### `success`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](pos_table_h_docs.md)

### `such`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)


## T

### `The`

```
 *
 * The corresponding path would be:
 * root src1Node src2Node ... srcNNode,
```

[↑ Back to docs](pos_table_h_docs.md)

### `This`

```
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which format is ...
```

[↑ Back to docs](pos_table_h_docs.md)

### `Trie`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `table`

```
/** \file pos_table.h
 * Definition of class POSTable.
```

[↑ Back to docs](pos_table_h_docs.md)

### `tables`

```
private:
    /** the POS tag tables for each format type */
    std::vector<std::vector<std::string>> strTableVec_;
```

[↑ Back to docs](pos_table_h_docs.md)

### `tag`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `tags`

```
/**
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of...
```

[↑ Back to docs](pos_table_h_docs.md)

### `target`

```
 * For example, the rule below:
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
```

[↑ Back to docs](pos_table_h_docs.md)

### `target_`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `text`

```
    /**
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which fo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `that`

```
 * POSTable stores the table of part-of-speech tags, each tag includes a string value and its index code.
 * Note that the string value of part-of-spe...
```

[↑ Back to docs](pos_table_h_docs.md)

### `the`

```
/**
 * RuleNode is a Trie node, the path from root to leaf means a rule to combine POS.
 * For example, the rule below:
```

[↑ Back to docs](pos_table_h_docs.md)

### `this`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `time`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](pos_table_h_docs.md)

### `true`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](pos_table_h_docs.md)

### `two`

```
     * Each entry in this file would be like "NC-G    NS-G    NC-G",
     * the left two columns are POS to combine from,
     * the last column is PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `type`

```
    /**
     * POS format type.
     */
```

[↑ Back to docs](pos_table_h_docs.md)

### `types`

```
        POS_FORMAT_FULL_CATEGORY, ///< Japanese format of furl category such like "名詞,一般,*,*".
        POS_FORMAT_NUM            ///< the count of for...
```

[↑ Back to docs](pos_table_h_docs.md)


## V

### `value`

```
 * root src1Node src2Node ... srcNNode,
 * the target value is saved in srcNNode.
 */
```

[↑ Back to docs](pos_table_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](pos_table_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](pos_table_h_docs.md)


## W

### `which`

```
    /**
     * Load the configuration file "pos-id.def", which is in text format.
     * This file contains the part-of-speech configuration, which fo...
```

[↑ Back to docs](pos_table_h_docs.md)

### `with`

```
    int level_;                        ///< the node level in Trie, root node is 0, its child is 1, etc
    int target_;                       ///< PO...
```

[↑ Back to docs](pos_table_h_docs.md)

### `would`

```
 * src1 src2 ... srcN => target,
 * would combine src1, src2, ..., srcN (N >= 1) into target.
 *
```

[↑ Back to docs](pos_table_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
