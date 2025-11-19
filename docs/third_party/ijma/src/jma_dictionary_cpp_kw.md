# Keywords Index: jma_dictionary.cpp

**Source:** `third_party/ijma/src/jma_dictionary.cpp`
**Total Keywords:** 255

---


## A

### `All`

```
 * Archive format.
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Archive`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ArchiveMap`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `address`

```
    /**
     * Get the block start address.
     * \return the start address
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `advance`

```
     */
    void advance(unsigned int len) { pos_ += len; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `all`

```
    }
    // allocate memory
    MeCab::scoped_array<char> compressBuffer(new char[compressBufferSize]);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `allcate`

```
    if (!sysDictBuffer.get()) {
        cerr << "error: fail to allcate memory " << totalSize << " bytes to uncompress file " << archiveName << endl;
...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `allocate`

```
    }
    // allocate memory
    MeCab::scoped_array<char> compressBuffer(new char[compressBufferSize]);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `allocated`

```

        // in case of already allocated
        delete[] dict->text_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `already`

```
    /**
     * Get the number of bytes already copied into block.
     * \return the number of bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `and`

```
 * \param index the unique index of user dictionary
 * \return the file name combining prefix and index, such as "userdic_1"
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `any`

```
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
 * \return the rounded value such as 1024
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `archive`

```
namespace {
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `are`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `assign`

```
    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successfull...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ate`

```
/**
 * Create file name from user dictionary.
 * \param prefix the prefix of file name, such as "userdic_"
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `available`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## B

### `Buffer`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `beg`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `begin`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `below`

```
 * Archive format.
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `bin`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `binary`

```
    // load compressed file into memory
    ifstream ifs(archiveName.c_str(), ios::binary);
    if (!ifs) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `block`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `bool`

```

bool JMA_Dictionary::open(const char *dirName) {
    assert(dirName);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `broken`

```
    if (compressBufferSize < JMA_DICT_BLOCK_SIZE) {
        cerr << "error: dictionary file " << archiveName << " is broken." << endl;
        mutex_....
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `buffer`

```
    Buffer(unsigned int s) : size_(s) {
        buffer_ = new char[size_];
        reset();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `buffer_`

```
    Buffer(unsigned int s) : size_(s) {
        buffer_ = new char[size_];
        reset();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `bytes`

```
    /**
     * Get the number of bytes already copied into block.
     * \return the number of bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## C

### `CONTENT`

```
 *
 * multiple [FILE CONTENT] (compressed)
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     * \param s the block size
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Copy`

```
    /**
     * Copy the content into block, the content size is decided by its type.
     * \param p the pointer to content
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Create`

```
/**
 * Create file name from user dictionary.
 * \param prefix the prefix of file name, such as "userdic_"
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `c_str`

```
    // load compressed file into memory
    ifstream ifs(archiveName.c_str(), ios::binary);
    if (!ifs) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cannot`

```
        if (!ifs) {
            cerr << "error: cannot open source file " << srcFiles[i] << endl;
            return false;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `case`

```

        // in case of already allocated
        delete[] dict->text_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cerr`

```
    if (!ifs) {
        cerr << "error: fail to open file " << archiveName << endl;
        mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `char`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `check`

```

    // check end position
    if (content != sysDictBuffer.get() + totalSize) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `class`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `clear`

```
    }
    archiveMap_.clear();
    mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `close`

```

bool JMA_Dictionary::close(const char *dirName) {
    assert(dirName);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `combining`

```
 * \param index the unique index of user dictionary
 * \return the file name combining prefix and index, such as "userdic_1"
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `compile`

```
 */
bool JMA_Dictionary::compile(const std::vector<std::string> &srcFiles, const char *destFile) {
    assert(destFile);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `compress`

```

    // load compressed file into memory
    ifstream ifs(archiveName.c_str(), ios::binary);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `compressed`

```

    // load compressed file into memory
    ifstream ifs(archiveName.c_str(), ios::binary);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `compressor`

```

    // compressor
    zlib::ZWrapper zwrap;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `const`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `const_cast`

```

        dict.text_ = const_cast<char *>(content);

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `const_iterator`

```
    string dirStr = getDirPath(fileName);
    ArchiveMap::const_iterator archiveIt = archiveMap_.find(dirStr);
    if (archiveIt != archiveMap_.end())...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `content`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `contents`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `copied`

```
    /**
     * Get the number of bytes already copied into block.
     * \return the number of bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `copy`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `count`

```
        ifs.read(buffer_ + pos_, size_ - pos_);
        pos_ += ifs.gcount();
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cout`

```
void JMA_Dictionary::debugPrint() const {
    cout << "JMA_Dictionary::debugPrint()" << endl;
    cout << "archiveMap_.size(): " << archiveMap_.size()...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cpp`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `create`

```
 */
inline string createFileName(const char *prefix, unsigned int index) {
    ostringstream ost;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `cstring`

```
#include <cassert>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## D

### `DICT_ARCHIVE_FILE`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `DictArchive`

```

    DictArchive archive; // reference count is initialized to 1

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `DictMap`

```
        string fileStr = getFileName(fileName);
        DictMap::const_iterator dictIt = archiveIt->second.dictMap_.find(fileStr);
        if (dictIt ...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `DictUnit`

```
        const char *head = ptr;
        DictUnit &dict = archive.dictMap_[head];
        dict.fileName_ = head;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `data`

```
    }
    // read file data
    ifs.read(compressBuffer.get(), compressBufferSize);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `decided`

```
    /**
     * Copy the content into block, the content size is decided by its type.
     * \param p the pointer to content
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `delete`

```
     */
    ~Buffer() { delete[] buffer_; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `dict`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `dictionary`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## E

### `each`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `else`

```
            buffer.advance(JMA_DICT_FILE_NAME_SIZE - fileName.length());
        } else {
            // terminated with null
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `empty`

```

    if (srcFiles.empty()) {
        cerr << "error: no dictionary files to compile into archive." << endl;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `end`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `endl`

```
    if (!ifs) {
        cerr << "error: fail to open file " << archiveName << endl;
        mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `eof`

```
    void put(const T *p) {
        put(p, sizeof(T));
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `erase`

```
            delete[] it->second.startAddr_;
            archiveMap_.erase(it);
        }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `error`

```
    if (!ifs) {
        cerr << "error: fail to open file " << archiveName << endl;
        mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `extra`

```
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## F

### `FILE`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `fail`

```
    if (!ifs) {
        cerr << "error: fail to open file " << archiveName << endl;
        mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `false`

```
        mutex_.unlock();
        return false;
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `field`

```
    for (unsigned int i = 0; i < fileCount; ++i) {
        // file name is the 1st field in head section
        const char *head = ptr;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `file`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `file_utils`

```
#include "jma_dictionary.h"
#include "file_utils.h"

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `files`

```
    if (srcFiles.empty()) {
        cerr << "error: no dictionary files to compile into archive." << endl;
        return false;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `filled`

```
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `find`

```
    mutex_.lock();
    ArchiveMap::iterator it = archiveMap_.find(dirPath);
    if (it != archiveMap_.end()) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `first`

```
    if (ret.second)
        ret.first->second.startAddr_ = sysDictBuffer.unbind();

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `for`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `format`

```
/**
 * Archive format.
 * All the [SECTION] below are rounded up to 512 bytes,
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `free`

```
    if (!zwrap.deflateEnd()) {
        cerr << "error: fail to free compress state." << endl;
        return false;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `from`

```
/**
 * Create file name from user dictionary.
 * \param prefix the prefix of file name, such as "userdic_"
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `fstream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## G

### `Get`

```
    /**
     * Get the block start address.
     * \return the start address
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Gigabytes`

```
 * file name, 500 bytes (terminated with null)
 * file size in bytes, 4 bytes (maximum file size is 4 Gigabytes)
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `gcount`

```
        ifs.read(buffer_ + pos_, size_ - pos_);
        pos_ += ifs.gcount();
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `get`

```
     */
    const char *get() const { return buffer_; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## H

### `HEAD`

```
 *
 * [TOTAL HEAD]
 * version, 4 bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `head`

```

    // read total head
    unsigned int version, fileCount, totalSize;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## I

### `Implementation`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Increase`

```
    /**
     * Increase the number of bytes already copied into block.
     * \param len the number to increase
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ifs`

```
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the block.
     ...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ifstream`

```
     */
    void read(ifstream &ifs) {
        if (!ifs)
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `include`

```

#include "jma_dictionary.h"
#include "file_utils.h"
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `increase`

```
     * Increase the number of bytes already copied into block.
     * \param len the number to increase
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `index`

```
 * \param prefix the prefix of file name, such as "userdic_"
 * \param index the unique index of user dictionary
 * \return the file name combining pr...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `index_`

```

JMA_UserDictionary::JMA_UserDictionary() : index_(0) {}

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `initialize`

```

    DictArchive archive; // reference count is initialized to 1

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `initialized`

```

    DictArchive archive; // reference count is initialized to 1

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `inline`

```
 */
inline unsigned int roundBlockSize(unsigned int value) { return (value + JMA_DICT_BLOCK_MASK) & ~JMA_DICT_BLOCK_MASK; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `input`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `insert`

```

    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successful...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `inserted`

```
    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successfull...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `instance`

```

JMA_Dictionary *JMA_Dictionary::instance_;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `instance_`

```

JMA_Dictionary *JMA_Dictionary::instance_;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `int`

```

const unsigned int JMA_DICT_VERSION = 100;
const unsigned int JMA_DICT_BLOCK_SIZE = 512;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `into`

```
    /**
     * Get the number of bytes already copied into block.
     * \return the number of bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ios`

```
#include <fstream>
#include <iostream>
#include <utility> // make_pair
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <utility> // make_pair
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `iterator`

```
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `its`

```
    /**
     * Copy the content into block, the content size is decided by its type.
     * \param p the pointer to content
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## J

### `JMA_DICT_BLOCK_MASK`

```
const unsigned int JMA_DICT_BLOCK_SIZE = 512;
const unsigned int JMA_DICT_BLOCK_MASK = JMA_DICT_BLOCK_SIZE - 1;
const unsigned int JMA_DICT_FILE_NAME_...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `JMA_DICT_BLOCK_SIZE`

```
const unsigned int JMA_DICT_VERSION = 100;
const unsigned int JMA_DICT_BLOCK_SIZE = 512;
const unsigned int JMA_DICT_BLOCK_MASK = JMA_DICT_BLOCK_SIZE ...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `JMA_DICT_FILE_NAME_SIZE`

```
const unsigned int JMA_DICT_BLOCK_MASK = JMA_DICT_BLOCK_SIZE - 1;
const unsigned int JMA_DICT_FILE_NAME_SIZE = 500;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `JMA_DICT_VERSION`

```

const unsigned int JMA_DICT_VERSION = 100;
const unsigned int JMA_DICT_BLOCK_SIZE = 512;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `JMA_Dictionary`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `JMA_UserDictionary`

```

JMA_UserDictionary *JMA_UserDictionary::instance_;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `jma`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `jma_dictionary`

```
/** \file jma_dictionary.cpp
 * Implementation of class JMA_Dictionary.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## L

### `least`

```
    ifs.seekg(0, ios::beg);
    // at least one block size
    if (compressBufferSize < JMA_DICT_BLOCK_SIZE) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `len`

```
     * Increase the number of bytes already copied into block.
     * \param len the number to increase
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `length`

```
    }
    // get length of compressed file
    ifs.seekg(0, ios::end);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `length_`

```
        ptr += JMA_DICT_FILE_NAME_SIZE;
        MeCab::read_static<unsigned int>(&ptr, dict.length_);

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `load`

```

    // load compressed file into memory
    ifstream ifs(archiveName.c_str(), ios::binary);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `loading`

```
    if (!compressBuffer.get()) {
        cerr << "error: fail to allocate memory in loading file " << archiveName << endl;
        mutex_.unlock();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `lock`

```
 */
inline unsigned int roundBlockSize(unsigned int value) { return (value + JMA_DICT_BLOCK_MASK) & ~JMA_DICT_BLOCK_MASK; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## M

### `MeCab`

```

#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `make_pair`

```
#include <iostream>
#include <utility> // make_pair

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `maximum`

```
 * file name, 500 bytes (terminated with null)
 * file size in bytes, 4 bytes (maximum file size is 4 Gigabytes)
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `memcpy`

```

        memcpy(buffer_ + pos_, p, len);
        pos_ += len;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `memory`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `memset`

```
        pos_ = 0;
        memset(buffer_, 0, size_);
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `multiple`

```
/**
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `must`

```
    for (DictMap::const_iterator it = userDictMap_.begin(); it != userDictMap_.end(); ++it) {
        cout << it->first << ", ref count must be 1." <<...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `mutex_`

```
JMA_Dictionary::~JMA_Dictionary() {
    mutex_.lock();
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## N

### `name`

```

using namespace std;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `new`

```
    Buffer(unsigned int s) : size_(s) {
        buffer_ = new char[size_];
        reset();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `null`

```
    /**
     * Reset block contents to null.
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `number`

```
    /**
     * Get the number of bytes already copied into block.
     * \return the number of bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## O

### `ofs`

```

    ofstream ofs(destFile, ios::binary);
    if (!ofs) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ofstream`

```

    ofstream ofs(destFile, ios::binary);
    if (!ofs) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `one`

```
    ifs.seekg(0, ios::beg);
    // at least one block size
    if (compressBufferSize < JMA_DICT_BLOCK_SIZE) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `only`

```
    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successfull...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `open`

```

bool JMA_Dictionary::open(const char *dirName) {
    assert(dirName);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ost`

```
#include <fstream>
#include <iostream>
#include <utility> // make_pair
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ostringstream`

```
inline string createFileName(const char *prefix, unsigned int index) {
    ostringstream ost;
    ost << prefix << index;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `output`

```
        if (!zwrap.deflateToStream(buffer.get(), buffer.size(), ofs, false)) {
            cerr << "error: fail to compress into output file " << dest...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## P

### `Prefix`

```

/** Prefix of user dictionary file name */
const char *USER_DICT_PREFIX = "userdic_";
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `pair`

```
#include <iostream>
#include <utility> // make_pair

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `param`

```
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
 * \return the rounded value such as 1024
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `paramter`

```
    /**
     * Copy the content into block, the content size is decided by paramter \e len.
     * \param p the pointer to content
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `pointer`

```
     * Copy the content into block, the content size is decided by its type.
     * \param p the pointer to content
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `pos`

```
     */
    unsigned int pos() const { return pos_; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `pos_`

```
     */
    unsigned int pos() const { return pos_; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `position`

```

    // check end position
    if (content != sysDictBuffer.get() + totalSize) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `prefix`

```
 * Create file name from user dictionary.
 * \param prefix the prefix of file name, such as "userdic_"
 * \param index the unique index of user dictio...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `private`

```

private:
    /** the block address */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ptr`

```

#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `public`

```
class Buffer {
public:
    /**
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `put`

```
    template <class T>
    void put(const T *p) {
        put(p, sizeof(T));
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## R

### `Reset`

```
    /**
     * Reset block contents to null.
     */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `Round`

```
/**
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `reaches`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `read`

```
#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `read_static`

```
#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ref`

```

/** Prefix of user dictionary file name */
const char *USER_DICT_PREFIX = "userdic_";
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `reference`

```

    DictArchive archive; // reference count is initialized to 1

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `reinterpret_cast`

```
    ofs.seekp(totalSizePos);
    ofs.write(reinterpret_cast<char *>(&totalSize), sizeof(totalSize));

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `release`

```

bool JMA_UserDictionary::release(const char *fileName) {
    assert(fileName);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `reset`

```
        buffer_ = new char[size_];
        reset();
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `result`

```

    bool result = false;
    string dirPath = normalizeDirPath(dirName);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `ret`

```
 * \param value any size such as 514
 * \return the rounded value such as 1024
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `return`

```
 * \param value any size such as 514
 * \return the rounded value such as 1024
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `round`

```
 * \param value any size such as 514
 * \return the rounded value such as 1024
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `rounded`

```
 * \param value any size such as 514
 * \return the rounded value such as 1024
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## S

### `SECTION`

```
 * Archive format.
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `System`

```
namespace {
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `scoped_array`

```

#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `scoped_ptr`

```

#include "scoped_ptr.h" // MeCab::scoped_array
#include "utils.h"      // MeCab::read_static
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `second`

```
    for (ArchiveMap::iterator it = archiveMap_.begin(); it != archiveMap_.end(); ++it) {
        delete[] it->second.startAddr_;
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `section`

```
    for (unsigned int i = 0; i < fileCount; ++i) {
        // file name is the 1st field in head section
        const char *head = ptr;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `sections`

```
 * file count, 4 bytes
 * total size, 4 bytes (the uncompressed size of all sections below)
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `seekg`

```
    // get length of compressed file
    ifs.seekg(0, ios::end);
    streampos compressBufferSize = ifs.tellg();
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `seekp`

```

    ofs.seekp(totalSizePos);
    ofs.write(reinterpret_cast<char *>(&totalSize), sizeof(totalSize));
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `should`

```
    if (uncompSize != totalSize) {
        cerr << "error: uncompress size " << uncompSize << " , while it should be " << totalSize << endl;
        m...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `size`

```
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
 * \return the rounded value such as 1024
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `size_`

```
     */
    Buffer(unsigned int s) : size_(s) {
        buffer_ = new char[size_];
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `sizeof`

```
    void put(const T *p) {
        put(p, sizeof(T));
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `source`

```
        if (!ifs) {
            cerr << "error: cannot open source file " << srcFiles[i] << endl;
            return false;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `space`

```

using namespace std;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `start`

```
    /**
     * Get the block start address.
     * \return the start address
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `state`

```
    if (!zwrap.defalteInit()) {
        cerr << "error: fail to initialize compress state." << endl;
        return false;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `str`

```
#include <cassert>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `stream`

```
#include <cstring>
#include <fstream>
#include <iostream>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `streampos`

```
    ifs.seekg(0, ios::end);
    streampos compressBufferSize = ifs.tellg();
    ifs.seekg(0, ios::beg);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `string`

```
#include <cassert>
#include <cstring>
#include <fstream>
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `successfully`

```
    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successfull...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `such`

```
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
 * \return the rounded value such as 1024
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `sys`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## T

### `T`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `TOTAL`

```
 *
 * [TOTAL HEAD]
 * version, 4 bytes
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `tellg`

```
    ifs.seekg(0, ios::end);
    streampos compressBufferSize = ifs.tellg();
    ifs.seekg(0, ios::beg);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `template`

```
     */
    template <class T>
    void put(const T *p) {
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `terminated`

```
 * multiple [FILE HEAD] (compressed)
 * file name, 500 bytes (terminated with null)
 * file size in bytes, 4 bytes (maximum file size is 4 Gigabytes)
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `text_`

```

        dict.text_ = const_cast<char *>(content);

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `the`

```
 * \param value any size such as 514
 * \return the rounded value such as 1024
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `total`

```

    // read total head
    unsigned int version, fileCount, totalSize;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `true`

```
        mutex_.unlock();
        return true;
    }
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `type`

```
    /**
     * Copy the content into block, the content size is decided by its type.
     * \param p the pointer to content
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## U

### `USER_DICT_PREFIX`

```
/** Prefix of user dictionary file name */
const char *USER_DICT_PREFIX = "userdic_";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `unbind`

```
    if (ret.second)
        ret.first->second.startAddr_ = sysDictBuffer.unbind();

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `uncompress`

```

    // uncompress
    MeCab::scoped_array<char> sysDictBuffer(new char[totalSize]);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `uncompressed`

```
 * file count, 4 bytes
 * total size, 4 bytes (the uncompressed size of all sections below)
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `unique`

```
 * \param prefix the prefix of file name, such as "userdic_"
 * \param index the unique index of user dictionary
 * \return the file name combining pr...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `unlock`

```
    archiveMap_.clear();
    mutex_.unlock();
}
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `unsigned`

```

const unsigned int JMA_DICT_VERSION = 100;
const unsigned int JMA_DICT_BLOCK_SIZE = 512;
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `unsupported`

```
    if (version != JMA_DICT_VERSION) {
        cerr << "error: dictionary file " << archiveName << " is broken or its version is unsupported." << endl...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `until`

```
    /**
     * Copy contents from input stream, the contents are copied until it reaches the end of input stream, or no space is available in the bloc...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `user`

```

/** Prefix of user dictionary file name */
const char *USER_DICT_PREFIX = "userdic_";
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `userdic_`

```
/** Prefix of user dictionary file name */
const char *USER_DICT_PREFIX = "userdic_";

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `userdic_1`

```
 * \param index the unique index of user dictionary
 * \return the file name combining prefix and index, such as "userdic_1"
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `utility`

```
#include <iostream>
#include <utility> // make_pair

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `utils`

```
#include "jma_dictionary.h"
#include "file_utils.h"

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## V

### `value`

```
 * Round to multiple of JMA_DICT_BLOCK_SIZE.
 * \param value any size such as 514
 * \return the rounded value such as 1024
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `variables`

```
/**
 * Buffer is a memory block to copy contents from variables.
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `vector`

```
 */
bool JMA_Dictionary::compile(const std::vector<std::string> &srcFiles, const char *destFile) {
    assert(destFile);
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `void`

```
     */
    void advance(unsigned int len) { pos_ += len; }

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## W

### `when`

```
    pair<ArchiveMap::iterator, bool> ret = archiveMap_.insert(make_pair(dirPath, archive));
    // assign start address only when inserted successfull...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `while`

```
    if (uncompSize != totalSize) {
        cerr << "error: uncompress size " << uncompSize << " , while it should be " << totalSize << endl;
        m...
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `with`

```
 * multiple [FILE HEAD] (compressed)
 * file name, 500 bytes (terminated with null)
 * file size in bytes, 4 bytes (maximum file size is 4 Gigabytes)
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `write`

```
    const streampos totalSizePos = buffer.pos();
    ofs.write(buffer.get(), buffer.size());

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


## Z

### `ZWrapper`

```

#include "zwrapper.h" // zlib::ZWrapper

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `zero`

```
 * All the [SECTION] below are rounded up to 512 bytes,
 * the extra space is zero filled.
 *
```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `zlib`

```

#include "zwrapper.h" // zlib::ZWrapper

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `zwrap`

```

#include "zwrapper.h" // zlib::ZWrapper

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)

### `zwrapper`

```

#include "zwrapper.h" // zlib::ZWrapper

```

[↑ Back to docs](jma_dictionary_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
