# Keywords Index: knowledge.h

**Source:** `third_party/ijma/include/knowledge.h`
**Total Keywords:** 153

---


## A

### `Add`

```
    /**
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in paramet...
```

[↑ Back to docs](knowledge_h_docs.md)

### `Analyzer`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](knowledge_h_docs.md)

### `added`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `after`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](knowledge_h_docs.md)

### `all`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `alphabet`

```
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags specified by this method.
     * \param posVec the...
```

[↑ Back to docs](knowledge_h_docs.md)

### `already`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)

### `also`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)

### `analysis`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `analyze`

```
protected:
    /** character encode type of binary system dicitonary, it is also the encode type of string/stream to analyze */
    EncodeType encodeT...
```

[↑ Back to docs](knowledge_h_docs.md)

### `and`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](knowledge_h_docs.md)

### `any`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](knowledge_h_docs.md)

### `are`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `assumed`

```
     * \param fileName the file path of user dictionary
     * \param type the source encoding type of user dictionary, UTF-8 is assumed if omitted
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `attention`

```
     * \return 0 for fail, 1 for success
     * \attention The encoding type of this file should be the same to the encoding type of system dictioanry...
```

[↑ Back to docs](knowledge_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_h_docs.md)


## B

### `binary`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `both`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)


## C

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `called`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `char`

```
    /**
     * Encode type of characters.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `character`

```
    /**
     * Encode type of characters.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `characters`

```
    /**
     * Encode type of characters.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `class`

```
/** \file knowledge.h
 * Definition of class Knowledge.
 *
```

[↑ Back to docs](knowledge_h_docs.md)

### `const`

```
     */
    void setSystemDict(const char *dirPath);

```

[↑ Back to docs](knowledge_h_docs.md)

### `contain`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](knowledge_h_docs.md)

### `could`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `count`

```
        ENCODE_TYPE_UTF8,  ///< UTF-8 character type
        ENCODE_TYPE_NUM    ///< the count of character types
    };
```

[↑ Back to docs](knowledge_h_docs.md)


## D

### `Definition`

```
/** \file knowledge.h
 * Definition of class Knowledge.
 *
```

[↑ Back to docs](knowledge_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `default`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)

### `define`

```
#ifndef JMA_KNOWLEDGE_H
#define JMA_KNOWLEDGE_H

```

[↑ Back to docs](knowledge_h_docs.md)

### `dicitonary`

```
protected:
    /** character encode type of binary system dicitonary, it is also the encode type of string/stream to analyze */
    EncodeType encodeT...
```

[↑ Back to docs](knowledge_h_docs.md)

### `dictioanry`

```
     * \return 0 for fail, 1 for success
     * \attention The encoding type of this file should be the same to the encoding type of system dictioanry...
```

[↑ Back to docs](knowledge_h_docs.md)

### `dictionaries`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `dictionary`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `directory`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `does`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)


## E

### `ENCODE_TYPE_EUCJP`

```
    enum EncodeType {
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
```

[↑ Back to docs](knowledge_h_docs.md)

### `ENCODE_TYPE_NUM`

```
        ENCODE_TYPE_UTF8,  ///< UTF-8 character type
        ENCODE_TYPE_NUM    ///< the count of character types
    };
```

[↑ Back to docs](knowledge_h_docs.md)

### `ENCODE_TYPE_SJIS`

```
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
        ENCODE_TYPE_UTF8,  ///< UTF-8 c...
```

[↑ Back to docs](knowledge_h_docs.md)

### `ENCODE_TYPE_UTF8`

```
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
        ENCODE_TYPE_UTF8,  ///< UTF-8 character type
        ENCODE_TYPE_NUM    ///< the coun...
```

[↑ Back to docs](knowledge_h_docs.md)

### `EUC`

```
    enum EncodeType {
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
```

[↑ Back to docs](knowledge_h_docs.md)

### `Encode`

```
    /**
     * Encode type of characters.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `EncodeType`

```
     */
    enum EncodeType {
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
```

[↑ Back to docs](knowledge_h_docs.md)

### `empty`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](knowledge_h_docs.md)

### `encode`

```
     */
    virtual int encodeSystemDict(const char *txtDirPath, const char *binDirPath, EncodeType binEncodeType) = 0;

```

[↑ Back to docs](knowledge_h_docs.md)

### `encoding`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)

### `endif`

```

#endif // JMA_KNOWLEDGE_H

```

[↑ Back to docs](knowledge_h_docs.md)

### `enum`

```
     */
    enum EncodeType {
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
```

[↑ Back to docs](knowledge_h_docs.md)

### `exist`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)

### `exists`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)


## F

### `fail`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](knowledge_h_docs.md)

### `file`

```
/** \file knowledge.h
 * Definition of class Knowledge.
```

[↑ Back to docs](knowledge_h_docs.md)

### `files`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `for`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `format`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `from`

```
    /**
     * Encode the system dictionary files from text to binary file.
     * \param txtDirPath the directory path of text files
```

[↑ Back to docs](knowledge_h_docs.md)

### `function`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)


## G

### `Get`

```
    /**
     * Get the character encode type.
     * \return the encode type
```

[↑ Back to docs](knowledge_h_docs.md)

### `given`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)


## I

### `ifndef`

```

#ifndef JMA_KNOWLEDGE_H
#define JMA_KNOWLEDGE_H
```

[↑ Back to docs](knowledge_h_docs.md)

### `ignored`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `include`

```

#include <string>
#include <utility> // std::pair
```

[↑ Back to docs](knowledge_h_docs.md)

### `information`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `int`

```
     */
    virtual int loadDict() = 0;

```

[↑ Back to docs](knowledge_h_docs.md)

### `its`

```

    /** user dictionary file type, it is a pair of file name and its encoding type */
    typedef std::pair<std::string, EncodeType> UserDictFileType...
```

[↑ Back to docs](knowledge_h_docs.md)


## J

### `JIS`

```
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
        ENCODE_TYPE_UTF8,  ///< UTF-8 c...
```

[↑ Back to docs](knowledge_h_docs.md)

### `JMA_KNOWLEDGE_H`

```

#ifndef JMA_KNOWLEDGE_H
#define JMA_KNOWLEDGE_H
```

[↑ Back to docs](knowledge_h_docs.md)

### `Japanese`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_h_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](knowledge_h_docs.md)


## K

### `Knowledge`

```
/** \file knowledge.h
 * Definition of class Knowledge.
 *
```

[↑ Back to docs](knowledge_h_docs.md)

### `keyword`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `keywords`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `knowledge`

```
/** \file knowledge.h
 * Definition of class Knowledge.
```

[↑ Back to docs](knowledge_h_docs.md)


## L

### `Load`

```
    /**
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](knowledge_h_docs.md)

### `linguistic`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `loaded`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](knowledge_h_docs.md)


## M

### `manages`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `method`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](knowledge_h_docs.md)

### `more`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `morphological`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `multiple`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)


## N

### `name`

```

namespace jma {

```

[↑ Back to docs](knowledge_h_docs.md)

### `names`

```

namespace jma {

```

[↑ Back to docs](knowledge_h_docs.md)

### `namespace`

```

namespace jma {

```

[↑ Back to docs](knowledge_h_docs.md)

### `need`

```
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any user dictionary file need to be loaded, th...
```

[↑ Back to docs](knowledge_h_docs.md)

### `not`

```
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*...
```

[↑ Back to docs](knowledge_h_docs.md)

### `note`

```
     * \param encodeStr encode type string
     * \return the encoding type, note that \e Knowledge::ENCODE_TYPE_NUM would be returned if the encoding...
```

[↑ Back to docs](knowledge_h_docs.md)

### `number`

```
     * \param posVec the vector of part-of-speech tags in alphabet format, such as "NC-G"
     * \return the number of part-of-speech tags successfull...
```

[↑ Back to docs](knowledge_h_docs.md)


## O

### `Otherwise`

```
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer:...
```

[↑ Back to docs](knowledge_h_docs.md)

### `omitted`

```
     * \param fileName the file path of user dictionary
     * \param type the source encoding type of user dictionary, UTF-8 is assumed if omitted
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `once`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `only`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](knowledge_h_docs.md)

### `otherwise`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](knowledge_h_docs.md)


## P

### `pair`

```
#include <string>
#include <utility> // std::pair
#include <vector>
```

[↑ Back to docs](knowledge_h_docs.md)

### `param`

```
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `parameter`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)

### `part`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `path`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `paths`

```
     * \return 0 for fail, 1 for success
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If a...
```

[↑ Back to docs](knowledge_h_docs.md)

### `pre`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](knowledge_h_docs.md)

### `protected`

```

protected:
    /** character encode type of binary system dicitonary, it is also the encode type of string/stream to analyze */
```

[↑ Back to docs](knowledge_h_docs.md)

### `public`

```
class Knowledge {
public:
    /**
```

[↑ Back to docs](knowledge_h_docs.md)


## R

### `result`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `results`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](knowledge_h_docs.md)

### `return`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](knowledge_h_docs.md)

### `returned`

```
     * \pre both \e txtDirPath and \e binDirPath are assumed as the directory paths that already exists. If any of the directory paths does not exist,...
```

[↑ Back to docs](knowledge_h_docs.md)


## S

### `SHIFT`

```
        ENCODE_TYPE_EUCJP, ///< EUC-JP character type
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
        ENCODE_TYPE_UTF8,  ///< UTF-8 c...
```

[↑ Back to docs](knowledge_h_docs.md)

### `Set`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `same`

```
     * \return 0 for fail, 1 for success
     * \attention The encoding type of this file should be the same to the encoding type of system dictioanry...
```

[↑ Back to docs](knowledge_h_docs.md)

### `set`

```
     */
    void setSystemDict(const char *dirPath);

```

[↑ Back to docs](knowledge_h_docs.md)

### `should`

```
     * \return 0 for fail, 1 for success
     * \pre the directory path of system dictionary should be set by \e setSystemDict().
     * \pre if any u...
```

[↑ Back to docs](knowledge_h_docs.md)

### `source`

```
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in parameter, whic...
```

[↑ Back to docs](knowledge_h_docs.md)

### `specified`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](knowledge_h_docs.md)

### `speech`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `static`

```
     */
    static EncodeType decodeEncodeType(const char *encodeStr);

```

[↑ Back to docs](knowledge_h_docs.md)

### `std`

```
#include <string>
#include <utility> // std::pair
#include <vector>
```

[↑ Back to docs](knowledge_h_docs.md)

### `stop`

```
    /**
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis re...
```

[↑ Back to docs](knowledge_h_docs.md)

### `stream`

```
protected:
    /** character encode type of binary system dicitonary, it is also the encode type of string/stream to analyze */
    EncodeType encodeT...
```

[↑ Back to docs](knowledge_h_docs.md)

### `string`

```

#include <string>
#include <utility> // std::pair
```

[↑ Back to docs](knowledge_h_docs.md)

### `success`

```
     * Load the dictionaries, which are set by \e setSystemDict() and \e addUserDict().
     * \return 0 for fail, 1 for success
     * \pre the direc...
```

[↑ Back to docs](knowledge_h_docs.md)

### `successfully`

```
     * \param posVec the vector of part-of-speech tags in alphabet format, such as "NC-G"
     * \return the number of part-of-speech tags successfull...
```

[↑ Back to docs](knowledge_h_docs.md)

### `such`

```
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags specified by this method.
     * \param posVec the...
```

[↑ Back to docs](knowledge_h_docs.md)

### `system`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)


## T

### `The`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `This`

```
     * \return the number of part-of-speech tags successfully set
     * \attention This method should be called after \e loadDict(), otherwise no key...
```

[↑ Back to docs](knowledge_h_docs.md)

### `tag`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `tags`

```
    /**
     * Set the part-of-speech tags as keywords.
     * If this method is not called or \e posVec is empty,
```

[↑ Back to docs](knowledge_h_docs.md)

### `text`

```
    /**
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in paramet...
```

[↑ Back to docs](knowledge_h_docs.md)

### `than`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `that`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `the`

```
/**
 * Knowledge manages the linguistic information for Japanese morphological analysis.
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `this`

```
     * the source encoding type of user dictionary file is also given in parameter, which is UTF-8 by default,
     * this function could be called mo...
```

[↑ Back to docs](knowledge_h_docs.md)

### `type`

```
    /**
     * Encode type of characters.
     */
```

[↑ Back to docs](knowledge_h_docs.md)

### `typedef`

```
    /** user dictionary file type, it is a pair of file name and its encoding type */
    typedef std::pair<std::string, EncodeType> UserDictFileType;...
```

[↑ Back to docs](knowledge_h_docs.md)

### `types`

```
        ENCODE_TYPE_UTF8,  ///< UTF-8 character type
        ENCODE_TYPE_NUM    ///< the count of character types
    };
```

[↑ Back to docs](knowledge_h_docs.md)


## U

### `UTF`

```
        ENCODE_TYPE_SJIS,  ///< SHIFT-JIS character type
        ENCODE_TYPE_UTF8,  ///< UTF-8 character type
        ENCODE_TYPE_NUM    ///< the coun...
```

[↑ Back to docs](knowledge_h_docs.md)

### `UserDictFileType`

```
    /** user dictionary file type, it is a pair of file name and its encoding type */
    typedef std::pair<std::string, EncodeType> UserDictFileType;...
```

[↑ Back to docs](knowledge_h_docs.md)

### `unkown`

```
     * \param encodeStr encode type string
     * \return the encoding type, note that \e Knowledge::ENCODE_TYPE_NUM would be returned if the encoding...
```

[↑ Back to docs](knowledge_h_docs.md)

### `user`

```
    /**
     * Add the user dictionary file, which is in text format,
     * the source encoding type of user dictionary file is also given in paramet...
```

[↑ Back to docs](knowledge_h_docs.md)

### `utility`

```
#include <string>
#include <utility> // std::pair
#include <vector>
```

[↑ Back to docs](knowledge_h_docs.md)


## V

### `vector`

```
#include <utility> // std::pair
#include <vector>

```

[↑ Back to docs](knowledge_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](knowledge_h_docs.md)

### `virtual`

```
     */
    virtual ~Knowledge();

```

[↑ Back to docs](knowledge_h_docs.md)

### `void`

```
     */
    void setSystemDict(const char *dirPath);

```

[↑ Back to docs](knowledge_h_docs.md)


## W

### `which`

```
    /**
     * Set the directory path of system dictionary files, which are in binary format.
     * \param dirPath the directory path
```

[↑ Back to docs](knowledge_h_docs.md)

### `with`

```
     * Otherwise, if \e posVec is not empty,
     * the results of \e Analyzer::runWith*() would only contain the words with part-of-speech tags speci...
```

[↑ Back to docs](knowledge_h_docs.md)

### `word`

```
    /**
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis re...
```

[↑ Back to docs](knowledge_h_docs.md)

### `words`

```
     * Load the stop-word dictionary file, which is in text format.
     * The words in this file are ignored in the morphological analysis result.
  ...
```

[↑ Back to docs](knowledge_h_docs.md)

### `would`

```
     * If this method is not called or \e posVec is empty,
     * the results of \e Analyzer::runWith*() would contain all words.
     * Otherwise, if...
```

[↑ Back to docs](knowledge_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
