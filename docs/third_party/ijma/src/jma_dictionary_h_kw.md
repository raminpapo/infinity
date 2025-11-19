# Keywords Index: jma_dictionary.h

**Source:** `third_party/ijma/src/jma_dictionary.h`
**Total Keywords:** 132

---


## A

### `ArchiveMap`

```
    /** mapping from directory name to archive instance */
    typedef std::map<std::string, DictArchive> ArchiveMap;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `address`

```
struct DictUnit {
    /** start address */
    char *text_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `archive`

```
/**
 * DictUnit is a dictionary file in archive.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## B

### `bin`

```
    /**
     * Load the archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `bool`

```
     */
    bool open(const char *dirName);

```

[↑ Back to docs](jma_dictionary_h_docs.md)


## C

### `Close`

```
    /**
     * Close the opened archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Complile`

```
    /**
     * Complile dictionary files \e srcVec into archive \e destFile.
     * \param srcFiles the file names of dictionary files
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Copy`

```
    /**
     * Copy the string content to dictionary.
     * \param str the string content
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Create`

```
    /**
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `char`

```
    /** start address */
    char *text_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `class`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `close`

```
     * incremented by JMA_Dictionary::open(),
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `collection`

```
/**
 * JMA_Dictionary is a collection of \e DictArchive shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `compile`

```
     */
    static bool compile(const std::vector<std::string> &srcFiles, const char *destFile);

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `const`

```
     */
    bool open(const char *dirName);

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `content`

```
    /**
     * Copy the string content to dictionary.
     * \param str the string content
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `count`

```
struct DictArchive {
    /** reference count,
     * incremented by JMA_Dictionary::open(),
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `create`

```
     */
    bool create(std::string &newName);

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `created`

```
    /**
     * Destroy the created file.
     * \param fileName the file name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `critical`

```

    /** mutex for lock critical section */
    mutable MeCab::Mutex mutex_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## D

### `Definition`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Destroy`

```
    /**
     * Destroy the created file.
     * \param fileName the file name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `DictArchive`

```
/**
 * DictArchive is a system dictionary as an archive of dictionary files.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `DictMap`

```
/** mapping from dictionary file name to dictionary instance */
typedef std::map<std::string, DictUnit> DictMap;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `DictUnit`

```
/**
 * DictUnit is a dictionary file in archive.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `debug`

```
    /**
     * Print status for debug use.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `decremented`

```
     * incremented by JMA_Dictionary::open(),
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `define`

```
#ifndef JMA_DICTIONARY_H
#define JMA_DICTIONARY_H

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `deleted`

```
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
    int refCount_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `dictionaries`

```
/**
 * JMA_UserDictionary is a collection of user dictionaries shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `dictionary`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `directory`

```
     * Load the archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
     * \return true for success, false for failure
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## E

### `each`

```
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
    int refCount_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `empty`

```
    /**
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `endif`

```

#endif // JMA_DICTIONARY

```

[↑ Back to docs](jma_dictionary_h_docs.md)


## F

### `failure`

```
     * \param dirName the directory name
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `false`

```
     * \param dirName the directory name
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `file`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `files`

```
/**
 * DictArchive is a system dictionary as an archive of dictionary files.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `for`

```
     * \param dirName the directory name
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `friend`

```
private:
    friend class JMA_KnowledgeTest;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `from`

```

/** mapping from dictionary file name to dictionary instance */
typedef std::map<std::string, DictUnit> DictMap;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `full`

```
     * Get a dictionary file.
     * \param fileName the full file name including path
     * \return the pointer to dictionary file, 0 is returned if...
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## G

### `Get`

```
    /**
     * Get the instance of \e JMA_Dictionary.
     * \return the pointer to instance
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## I

### `ifndef`

```

#ifndef JMA_DICTIONARY_H
#define JMA_DICTIONARY_H
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `include`

```

#include "mutex.h" // MeCab::Mutex

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `including`

```
     * Get a dictionary file.
     * \param fileName the full file name including path
     * \return the pointer to dictionary file, 0 is returned if...
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `incremented`

```
    /** reference count,
     * incremented by JMA_Dictionary::open(),
     * decremented by JMA_Dictionary::close(),
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `index`

```

    /** index number for each user file created */
    unsigned int index_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `index_`

```
    /** index number for each user file created */
    unsigned int index_;
};
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `initialized`

```
     * Constructor.
     * The reference count is initialized to 1.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `instance`

```

/** mapping from dictionary file name to dictionary instance */
typedef std::map<std::string, DictUnit> DictMap;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `instance_`

```
    /** the instance of dictionary */
    static JMA_Dictionary *instance_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `int`

```
    /** total length */
    unsigned int length_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `into`

```
    /**
     * Complile dictionary files \e srcVec into archive \e destFile.
     * \param srcFiles the file names of dictionary files
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## J

### `JMA_DICTIONARY`

```

#ifndef JMA_DICTIONARY_H
#define JMA_DICTIONARY_H
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `JMA_DICTIONARY_H`

```

#ifndef JMA_DICTIONARY_H
#define JMA_DICTIONARY_H
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `JMA_Dictionary`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `JMA_KnowledgeTest`

```
private:
    friend class JMA_KnowledgeTest;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `JMA_UserDictionary`

```
/**
 * JMA_UserDictionary is a collection of user dictionaries shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `jma`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `jma_dictionary`

```
/** \file jma_dictionary.h
 * Definition of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## L

### `Load`

```
    /**
     * Load the archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `length`

```

    /** total length */
    unsigned int length_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `length_`

```
    /** total length */
    unsigned int length_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `loaded`

```
     * \param fileName the full file name including path
     * \return the pointer to dictionary file, 0 is returned if not loaded
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `lock`

```

    /** mutex for lock critical section */
    mutable MeCab::Mutex mutex_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## M

### `MeCab`

```

#include "mutex.h" // MeCab::Mutex

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `Mutex`

```

#include "mutex.h" // MeCab::Mutex

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `mapping`

```

/** mapping from dictionary file name to dictionary instance */
typedef std::map<std::string, DictUnit> DictMap;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `memory`

```
    /**
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `multiple`

```
/**
 * JMA_Dictionary is a collection of \e DictArchive shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `mutable`

```
    /** mutex for lock critical section */
    mutable MeCab::Mutex mutex_;
};
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `mutex`

```

#include "mutex.h" // MeCab::Mutex

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `mutex_`

```
    /** mutex for lock critical section */
    mutable MeCab::Mutex mutex_;
};
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## N

### `name`

```

namespace jma {

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `names`

```

namespace jma {

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `namespace`

```

namespace jma {

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `new`

```
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
     * \return true for success, false...
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `not`

```
     * \param fileName the full file name including path
     * \return the pointer to dictionary file, 0 is returned if not loaded
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `number`

```

    /** index number for each user file created */
    unsigned int index_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## O

### `open`

```
    /** reference count,
     * incremented by JMA_Dictionary::open(),
     * decremented by JMA_Dictionary::close(),
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `opened`

```
    /**
     * Close the opened archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## P

### `Print`

```
    /**
     * Print status for debug use.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `param`

```
     * Load the archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
     * \return true for success, false for failure
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `path`

```

    /** file name (without path) */
    std::string fileName_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `pointer`

```
     * Get the instance of \e JMA_Dictionary.
     * \return the pointer to instance
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `private`

```

private:
    friend class JMA_KnowledgeTest;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `protected`

```

protected:
    /**
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `public`

```
class JMA_Dictionary {
public:
    /**
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## R

### `reached`

```
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
    int refCount_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `reference`

```
struct DictArchive {
    /** reference count,
     * incremented by JMA_Dictionary::open(),
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `release`

```
     */
    bool release(const char *fileName);

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `return`

```
     * Get the instance of \e JMA_Dictionary.
     * \return the pointer to instance
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `returned`

```
     * \param fileName the full file name including path
     * \return the pointer to dictionary file, 0 is returned if not loaded
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## S

### `section`

```

    /** mutex for lock critical section */
    mutable MeCab::Mutex mutex_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `set`

```
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
     * \return true for success, false...
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `shared`

```
/**
 * JMA_Dictionary is a collection of \e DictArchive shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `start`

```
struct DictUnit {
    /** start address */
    char *text_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `static`

```
     */
    static JMA_Dictionary *instance();

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `status`

```
    /**
     * Print status for debug use.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `std`

```
    /** file name (without path) */
    std::string fileName_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `str`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `struct`

```
 */
struct DictUnit {
    /** start address */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `success`

```
     * \param dirName the directory name
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `sys`

```
/**
 * DictArchive is a system dictionary as an archive of dictionary files.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `system`

```
/**
 * DictArchive is a system dictionary as an archive of dictionary files.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## T

### `The`

```
     * Constructor.
     * The reference count is initialized to 1.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `text_`

```
    /** start address */
    char *text_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `the`

```

    /** the start address */
    char *startAddr_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `threads`

```
/**
 * JMA_Dictionary is a collection of \e DictArchive shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `total`

```

    /** total length */
    unsigned int length_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `true`

```
     * \param dirName the directory name
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `typedef`

```
/** mapping from dictionary file name to dictionary instance */
typedef std::map<std::string, DictUnit> DictMap;

```

[↑ Back to docs](jma_dictionary_h_docs.md)


## U

### `under`

```
    /**
     * Load the archive file "sys.bin" under \e dirName.
     * \param dirName the directory name
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `unsigned`

```
    /** total length */
    unsigned int length_;

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `use`

```
    /**
     * Print status for debug use.
     */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `user`

```
/**
 * JMA_UserDictionary is a collection of user dictionaries shared by multiple threads.
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)


## V

### `value`

```
     * Create an empty file in memory.
     * \param newName the new file name is set when return value is true
     * \return true for success, false...
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `virtual`

```
     */
    virtual ~JMA_Dictionary();

```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `void`

```
     */
    void debugPrint() const;

```

[↑ Back to docs](jma_dictionary_h_docs.md)


## W

### `when`

```
     * decremented by JMA_Dictionary::close(),
     * deleted when reached to 0 */
    int refCount_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)

### `without`

```

    /** file name (without path) */
    std::string fileName_;
```

[↑ Back to docs](jma_dictionary_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
