# Keywords Index: jma_knowledge.h

**Source:** `third_party/ijma/src/jma_knowledge.h`
**Total Keywords:** 265

---


## A

### `Analyzer`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `added`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `after`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `all`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `alphabet`

```
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags specified by this method.
     * \param posVec the...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `already`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `analysis`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `and`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `any`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `are`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `assumed`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `attention`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## B

### `base`

```
    /**
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `before`

```
     * \return true for success, false for failure
     * \attention if this function is already called before, the separator previously loaded would ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `between`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `binary`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `bool`

```
     */
    bool isStopWord(const std::string &word) const;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `both`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## C

### `CSV`

```
    /**
     * Convert the User's txt file to CSV format, which includes word, POS, read form.
     * \param userDicFile user dictionary file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `CharTable`

```
     */
    const CharTable &getKanaTable() const;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Character`

```

    /** The Character Type */
    JMA_CType *ctype_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Check`

```
    /**
     * Check whether is a seperator of sentence.
     * \param p pointer to the character string, it would check all the characters until null...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Compile`

```
    /**
     * Compile the user dictionary file from text to binary format.
     * \return true for success, false for fail.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Convert`

```
    /**
     * Convert the User's txt file to CSV format, which includes word, POS, read form.
     * \param userDicFile user dictionary file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Create`

```
    /**
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `called`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `caller`

```
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should be maint...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `case`

```
    /**
     * Get the mapping table to convert between lower and upper case characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `category`

```

    /** whether POS result is in the format of full category */
    bool isOutputFullPOS_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `char`

```

#include "char_table.h"
#include "jma_ctype.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `char_table`

```

#include "char_table.h"
#include "jma_ctype.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `character`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `characters`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `charset`

```
    /**
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `check`

```
     * Whether the specific word is stop word.
     * \param word the word to be checked
     * \return whether the word is in the stop word list
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `checked`

```
     * Whether the specific word is stop word.
     * \param word the word to be checked
     * \return whether the word is in the stop word list
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `class`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `code`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `codes`

```

    /** the part-of-speech index codes as keywords */
    std::set<int> keywordPOSSet_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `compilation`

```
     * \pre \e userDictNames_ is assumed as file names of user dictionaries in text format.
     * \post as the compilation result, \e binUserDic_ is ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `config`

```
    /**
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \atten...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `config_charset`

```
    /** character encode type of dictionary config files.
     * It is set by "config_charset" item in "dicrc" file.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `configuration`

```
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \attention if ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `const`

```
     */
    virtual int loadStopWordDict(const char *fileName);

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `contain`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `contains`

```
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動詞,自立,*,*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `convert`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `csv`

```
     * \param userDicFile user dictionary file
     * \param ost csv output stream
     * \return how many entries are written into \e ost
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `ctype_`

```
    /** The Character Type */
    JMA_CType *ctype_;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `current`

```
    /**
     * Get the current JMA_CType
     * \return the current JMA_CType
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `cycle`

```
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should be maint...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## D

### `DecompMap`

```
     */
    typedef std::map<std::string, MorphemeList> DecompMap;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Definition`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `decompose`

```
    /**
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `decomposed`

```
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `decomposition`

```

    /** the instance of decomposition map */
    DecompMap decompMap_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `def`

```

#ifndef JMA_KNOWLEDGE_IMPL_H
#define JMA_KNOWLEDGE_IMPL_H
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `default`

```
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \attention if ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `define`

```
#ifndef JMA_KNOWLEDGE_IMPL_H
#define JMA_KNOWLEDGE_IMPL_H

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `defined`

```
    /**
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `dest`

```
    /**
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `destination`

```
    /**
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `dicrc`

```
    /**
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \atten...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `dictionaries`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `dictionary`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `dictionary_`

```
    /** the system dictionary instance */
    JMA_Dictionary *dictionary_;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `directory`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `does`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## E

### `Encode`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `EncodeType`

```
     * \param binDirPath the directory path of binary files
     * \param binEncodeType the encoding type of binary system dictionary
     * \return 0...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `each`

```
     * Load the sentence separator configuration file, which is in text format.
     * This file each separator character(only one character) per line...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `empty`

```
     * the decomposed morpheme includes Morpheme::lexicon_ and Morpheme::readForm_,
     * if Morpheme::readForm_ is an empty string, no read form is ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `encode`

```
     */
    virtual int encodeSystemDict(const char *txtDirPath, const char *binDirPath, EncodeType binEncodeType);

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `encoding`

```
     * \param binDirPath the directory path of binary files
     * \param binEncodeType the encoding type of binary system dictionary
     * \return 0...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `endif`

```

#endif // JMA_KNOWLEDGE_IMPL_H

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `entries`

```
     * \param ost csv output stream
     * \return how many entries are written into \e ost
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `entry`

```
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動詞,自立,*,*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `example`

```
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動詞,自立,*,*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `exist`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `exists`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## F

### `Fill`

```
    /**
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `For`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `fail`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `failure`

```
     * \param binEncodeType the binary encoding type
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `false`

```
     * \param p pointer to the character string, it would check all the characters until null character
     * \return true for separator, false for n...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `feature`

```
    /**
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `features`

```
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動詞,自立,*,*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `file`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `files`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `for`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `form`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `format`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `from`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `full`

```
     * \param posVec the vector of part-of-speech tags in alphabet format, such as "NC-G"
     * \return the number of part-of-speech tags successfull...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `function`

```
     * \return true for success, false for failure
     * \attention if this function is already called before, the separator previously loaded would ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## G

### `Get`

```
    /**
     * Get the part-of-speech tags table.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `get`

```
     */
    const POSTable &getPOSTable() const;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `got`

```

    /** POS category number, which value is got from "pos-id.def" in the directory of system dictionary in binary type */
    int posCatNum_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## H

### `Hiragana`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `half`

```
    /**
     * Get the mapping table to convert between half and full width characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `how`

```
     * \param ost csv output stream
     * \return how many entries are written into \e ost
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## I

### `Iconv`

```
class Tagger;
class Iconv;
} // namespace MeCab
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `iconv`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `ifndef`

```

#ifndef JMA_KNOWLEDGE_IMPL_H
#define JMA_KNOWLEDGE_IMPL_H
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `ignored`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `include`

```

#include "char_table.h"
#include "jma_ctype.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `includes`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `index`

```
     *
     * \param pos the index code of part-of-speech tag
     * \return whether is keyword
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `indexed`

```
    /**
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `information`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `input`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `instance`

```
     * Get the part-of-speech tags table.
     * \return reference to the table instance.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `int`

```
     */
    virtual int loadDict();

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `into`

```
     * \param ost csv output stream
     * \return how many entries are written into \e ost
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `is`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `item`

```
    /** character encode type of dictionary config files.
     * It is set by "config_charset" item in "dicrc" file.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## J

### `JMA_CType`

```
    /**
     * Get the current JMA_CType
     * \return the current JMA_CType
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `JMA_Dictionary`

```

class JMA_Dictionary;
class JMA_UserDictionary;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `JMA_KNOWLEDGE_IMPL_H`

```

#ifndef JMA_KNOWLEDGE_IMPL_H
#define JMA_KNOWLEDGE_IMPL_H
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `JMA_Knowledge`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `JMA_UserDictionary`

```
class JMA_Dictionary;
class JMA_UserDictionary;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Japanese`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `jma`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `jma_ctype`

```
#include "char_table.h"
#include "jma_ctype.h"
#include "knowledge.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `jma_knowledge`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## K

### `Katakana`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Knowledge`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `key`

```
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a l...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `keyword`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `keywords`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `knowledge`

```
/** \file jma_knowledge.h
 * Definition of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## L

### `Load`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `lexicon_`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `life`

```
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should be maint...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `like`

```
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動詞,自立,*,*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `line`

```
     * Load the sentence separator configuration file, which is in text format.
     * This file each separator character(only one character) per line...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `linguistic`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `list`

```
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `loaded`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `loading`

```
    /**
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `lower`

```
    /**
     * Get the mapping table to convert between lower and upper case characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## M

### `MeCab`

```

namespace MeCab {
class Tagger;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Morpheme`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `MorphemeList`

```
     */
    typedef std::map<std::string, MorphemeList> DecompMap;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `maintained`

```
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should be maint...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `manages`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `many`

```
     * \param ost csv output stream
     * \return how many entries are written into \e ost
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `map`

```

#include <map>
#include <ostream>
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `mapping`

```
    /**
     * Get the mapping table to convert between Hiragana and Katakana characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `memory`

```

    /** file name for binary user dictionary in memory */
    std::string binUserDic_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `method`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `morpheme`

```
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `morphemes`

```
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `morphological`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## N

### `name`

```

namespace MeCab {
class Tagger;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `names`

```

namespace MeCab {
class Tagger;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `namespace`

```

namespace MeCab {
class Tagger;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `need`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `non`

```
     * \param p pointer to the character string, it would check all the characters until null character
     * \return true for separator, false for n...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `norm`

```
    /**
     * Get the feature offset of normalized form indexed from zero.
     * For example, if an entry in dictionary file contains the features l...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `normalized`

```
    /**
     * Get the feature offset of normalized form indexed from zero.
     * For example, if an entry in dictionary file contains the features l...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `not`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `noun`

```
    /**
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `nouns`

```

    /** the POS of user defined nouns */
    std::string userNounPOS_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `null`

```
     * Check whether is a seperator of sentence.
     * \param p pointer to the character string, it would check all the characters until null charact...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `number`

```
     * \param posVec the vector of part-of-speech tags in alphabet format, such as "NC-G"
     * \return the number of part-of-speech tags successfull...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## O

### `Otherwise`

```
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer:...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `offset`

```
    /**
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `one`

```
     * Load the sentence separator configuration file, which is in text format.
     * This file each separator character(only one character) per line...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `only`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `ost`

```
#include <map>
#include <ostream>
#include <set>
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `ostream`

```
#include <map>
#include <ostream>
#include <set>
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `otherwise`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `output`

```
     * \param userDicFile user dictionary file
     * \param ost csv output stream
     * \return how many entries are written into \e ost
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## P

### `POS`

```
     */
    virtual int setKeywordPOS(const std::vector<std::string> &posVec);

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `POSTable`

```
     */
    const POSTable &getPOSTable() const;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `param`

```
     * The words in this file are ignored in the morphological analysis result.
     * \param fileName the file name
     * \return 0 for fail, 1 for ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `part`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `path`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `paths`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `per`

```
    /**
     * Get the mapping table to convert between lower and upper case characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `pointer`

```
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should be maint...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `pos`

```
#include "knowledge.h"
#include "pos_table.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `pos_table`

```
#include "knowledge.h"
#include "pos_table.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `post`

```
     * \pre \e userDictNames_ is assumed as file names of user dictionaries in text format.
     * \post as the compilation result, \e binUserDic_ is ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `pre`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `previously`

```
     * \return true for success, false for failure
     * \attention if this function is already called before, the separator previously loaded would ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `private`

```

private:
    /**
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `public`

```
 */
class JMA_Knowledge : public Knowledge {
public:
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## R

### `read`

```
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎",
     * the decomposed morpheme includes Morpheme::lexicon_ and Mor...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `reading`

```
    /**
     * Get the feature offset of reading form indexed from zero.
     * For example, if an entry in dictionary file contains the features like...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `reference`

```
     * Get the part-of-speech tags table.
     * \return reference to the table instance.
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `removed`

```
     * \return true for success, false for failure
     * \attention if this function is already called before, the separator previously loaded would ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `result`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `results`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `return`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `returned`

```
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If any of the directory paths does not exist,...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `run`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## S

### `Set`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `sentence`

```
#include "pos_table.h"
#include "sentence.h"

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `separator`

```
     * \param p pointer to the character string, it would check all the characters until null character
     * \return true for separator, false for n...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `separators`

```

    /** sentence separators */
    std::set<std::string> sentSeps_;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `seperator`

```
    /**
     * Check whether is a seperator of sentence.
     * \param p pointer to the character string, it would check all the characters until null...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `set`

```
#include <ostream>
#include <set>
#include <string>
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `should`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `source`

```
    /**
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `specific`

```
    /**
     * Whether the specific word is stop word.
     * \param word the word to be checked
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `specified`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `speech`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `src`

```
     * Fill the binary encoding type of "binary-charset" from source "dicrc" to destination file.
     * \param src the source "dicrc" file
     * \pa...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `starting`

```

    /** the feature offset (starting from zero) of base form, which value is got from entry "base-form-feature-offset" in "dicrc" in the directory of...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `std`

```
     */
    typedef std::map<std::string, MorphemeList> DecompMap;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `stop`

```
    /**
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis re...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `stream`

```
#include <map>
#include <ostream>
#include <set>
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `string`

```
#include <set>
#include <string>

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `success`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `successfully`

```
     * \param posVec the vector of part-of-speech tags in alphabet format, such as "NC-G"
     * \return the number of part-of-speech tags successfull...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `such`

```
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a l...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `system`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## T

### `Tagger`

```
namespace MeCab {
class Tagger;
class Iconv;
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `The`

```
    /**
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `This`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `Type`

```
     * \param binDirPath the directory path of binary files
     * \param binEncodeType the encoding type of binary system dictionary
     * \return 0...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `table`

```

#include "char_table.h"
#include "jma_ctype.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `tag`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `tagger`

```
    /**
     * Create tagger by loading dictionary files.
     * \return pointer to tagger. 0 for fail, otherwise the life cycle of the tagger should ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `tags`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `temporary`

```
     * \pre \e userDictNames_ is assumed as file names of user dictionaries in text format.
     * \post as the compilation result, \e binUserDic_ is ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `text`

```
    /**
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis re...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `that`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `the`

```
/**
 * JMA_Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `this`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `time`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `true`

```
     * \param p pointer to the character string, it would check all the characters until null character
     * \return true for separator, false for n...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `txt`

```
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
     * \param binDirPath...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `type`

```
#include "char_table.h"
#include "jma_ctype.h"
#include "knowledge.h"
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `typedef`

```
     */
    typedef std::map<std::string, MorphemeList> DecompMap;

```

[↑ Back to docs](jma_knowledge_h_docs.md)


## U

### `User`

```
class JMA_Dictionary;
class JMA_UserDictionary;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `UserDictFileType`

```
     */
    unsigned int convertTxtToCSV(const UserDictFileType &userDicFile, std::ostream &ost);

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `unsigned`

```
     */
    unsigned int stopWordCount() const;

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `until`

```
     * Check whether is a seperator of sentence.
     * \param p pointer to the character string, it would check all the characters until null charact...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `upper`

```
    /**
     * Get the mapping table to convert between lower and upper case characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `used`

```
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \attention if ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `user`

```
    /**
     * The map to decompose user defined noun.
     * The key of the map is the user defined noun, such as "本田総一郎",
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## V

### `value`

```
     * The key of the map is the user defined noun, such as "本田総一郎",
     * the value of the map is a list of decomposed morphemes, such as "本田", "総一郎...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `values`

```
    /**
     * Load dictionary config file "dicrc" to get the values of entry defined by iJMA, such as "base-form-feature-offset" entry.
     * \atten...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `vector`

```
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags specified by this method.
     * \param posVec the...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `virtual`

```
     */
    virtual ~JMA_Knowledge();

```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `void`

```
     */
    void loadDictConfig();

```

[↑ Back to docs](jma_knowledge_h_docs.md)


## W

### `Whether`

```
    /**
     * Whether the specific word is stop word.
     * \param word the word to be checked
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `whether`

```
     * \param word the word to be checked
     * \return whether the word is in the stop word list
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `which`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `width`

```
    /**
     * Get the mapping table to convert between half and full width characters.
     * \return reference to the table instance.
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `with`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `word`

```
    /**
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis re...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `words`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `would`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](jma_knowledge_h_docs.md)

### `written`

```
     * \param ost csv output stream
     * \return how many entries are written into \e ost
     */
```

[↑ Back to docs](jma_knowledge_h_docs.md)


## Z

### `zero`

```
    /**
     * Get the feature offset of base form indexed from zero.
     * For example, if an entry in dictionary file contains the features like "動...
```

[↑ Back to docs](jma_knowledge_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
