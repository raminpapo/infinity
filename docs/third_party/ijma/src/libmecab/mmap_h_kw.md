# Keywords Index: mmap.h

**Source:** `third_party/ijma/src/libmecab/mmap.h`
**Total Keywords:** 173

---


## A

### `Analyzer`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `Another`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `allocate`

```

    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
```

[↑ Back to docs](mmap_h_docs.md)

### `and`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `archive`

```

  // for jma dictionary archive
  bool isArchiveSection;
```

[↑ Back to docs](mmap_h_docs.md)


## B

### `beg`

```
  const T& operator[](size_t n) const { return *(text + n); }
  T*       begin()           { return text; }
  const T* begin()    const  { return text...
```

[↑ Back to docs](mmap_h_docs.md)

### `begin`

```
  const T& operator[](size_t n) const { return *(text + n); }
  T*       begin()           { return text; }
  const T* begin()    const  { return text...
```

[↑ Back to docs](mmap_h_docs.md)

### `binary`

```
    /*std::ifstream ifs;
    ifs.open(filename, std::ios::binary);
    CHECK_CLOSE_FALSE(ifs) << "open failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)

### `block`

```

    // read data as a block
    ifs.read(reinterpret_cast<char *>(text),length);
```

[↑ Back to docs](mmap_h_docs.md)

### `bool`

```
  // for jma dictionary archive
  bool isArchiveSection;

```

[↑ Back to docs](mmap_h_docs.md)


## C

### `CHECK_CLOSE_FALSE`

```
    } else {
        CHECK_CLOSE_FALSE(false) << "unknown open mode:" << filename;
    }
```

[↑ Back to docs](mmap_h_docs.md)

### `CloseHandle`

```
    if (hFile != INVALID_HANDLE_VALUE) {
        CloseHandle(hFile);
        hFile = INVALID_HANDLE_VALUE;
```

[↑ Back to docs](mmap_h_docs.md)

### `Copyright`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)

### `Corporation`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `CreateFile`

```

    hFile = CreateFile(filename, mode1, FILE_SHARE_READ, 0,
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, 0);
```

[↑ Back to docs](mmap_h_docs.md)

### `CreateFileMapping`

```

    hMap = CreateFileMapping(hFile, 0, mode2, 0, 0, 0);
    CHECK_CLOSE_FALSE(hMap) << "CreateFileMapping() failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)

### `c_str`

```
  const char *what()          { return what_.str(); }
  const char *file_name()     { return fileName.c_str(); }
  size_t file_size()          { retur...
```

[↑ Back to docs](mmap_h_docs.md)

### `char`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)

### `chasen`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)

### `check`

```
  void close() {
    // check jma dictionary archive
    if (isArchiveSection) {
```

[↑ Back to docs](mmap_h_docs.md)

### `class`

```

template <class T> class Mmap {
 private:
```

[↑ Back to docs](mmap_h_docs.md)

### `close`

```
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
}
```

[↑ Back to docs](mmap_h_docs.md)

### `close__`

```
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
}
```

[↑ Back to docs](mmap_h_docs.md)

### `code`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `common`

```

#include "common.h"

```

[↑ Back to docs](mmap_h_docs.md)

### `config`

```
#ifdef HAVE_CONFIG_H
#include "config.h"
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `const`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)


## D

### `DictUnit`

```

#include "jma_dictionary.h" // DictUnit

```

[↑ Back to docs](mmap_h_docs.md)

### `data`

```

    // read data as a block
    ifs.read(reinterpret_cast<char *>(text),length);
```

[↑ Back to docs](mmap_h_docs.md)

### `define`

```
#ifndef MECAB_MMAP_H
#define MECAB_MMAP_H

```

[↑ Back to docs](mmap_h_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(__CYGWIN__)
#include <fstream>
```

[↑ Back to docs](mmap_h_docs.md)

### `delete`

```
    /*if (text) {
        delete [] text;
        text = 0;
```

[↑ Back to docs](mmap_h_docs.md)

### `develoved`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `dict`

```

#include "jma_dictionary.h" // DictUnit

```

[↑ Back to docs](mmap_h_docs.md)

### `dictionary`

```

#include "jma_dictionary.h" // DictUnit

```

[↑ Back to docs](mmap_h_docs.md)

### `directly`

```

    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
```

[↑ Back to docs](mmap_h_docs.md)


## E

### `else`

```
#endif
#else

```

[↑ Back to docs](mmap_h_docs.md)

### `empty`

```
  size_t file_size()          { return length; }
  bool empty()                { return(length == 0); }

```

[↑ Back to docs](mmap_h_docs.md)

### `end`

```
#include <fstream>
#endif

```

[↑ Back to docs](mmap_h_docs.md)

### `endif`

```
#include <fstream>
#endif

```

[↑ Back to docs](mmap_h_docs.md)

### `errno`

```

#include <errno.h>
#include <string>
```

[↑ Back to docs](mmap_h_docs.md)

### `extern`

```

extern "C" {

```

[↑ Back to docs](mmap_h_docs.md)


## F

### `FILE_ATTRIBUTE_NORMAL`

```
    hFile = CreateFile(filename, mode1, FILE_SHARE_READ, 0,
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, 0);
    CHECK_CLOSE_FALSE(hFile != INVAL...
```

[↑ Back to docs](mmap_h_docs.md)

### `FILE_MAP_ALL_ACCESS`

```
        mode2 = PAGE_READWRITE;
        mode3 = FILE_MAP_ALL_ACCESS;
    } else {
```

[↑ Back to docs](mmap_h_docs.md)

### `FILE_MAP_READ`

```
        mode2 = PAGE_READONLY;
        mode3 = FILE_MAP_READ;
    } else if (std::strcmp(mode, "r+") == 0) {
```

[↑ Back to docs](mmap_h_docs.md)

### `FILE_SHARE_READ`

```

    hFile = CreateFile(filename, mode1, FILE_SHARE_READ, 0,
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, 0);
```

[↑ Back to docs](mmap_h_docs.md)

### `failed`

```
    CHECK_CLOSE_FALSE(hFile != INVALID_HANDLE_VALUE)
        << "CreateFile() failed: " << filename;

```

[↑ Back to docs](mmap_h_docs.md)

### `false`

```
    } else {
        CHECK_CLOSE_FALSE(false) << "unknown open mode:" << filename;
    }
```

[↑ Back to docs](mmap_h_docs.md)

### `fcntl`

```
#ifdef HAVE_FCNTL_H
#include <fcntl.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `fd2`

```
      if (flag == O_RDWR) {
        int fd2;
        if ((fd2 = open__(fileName.c_str(), O_RDWR)) >= 0) {
```

[↑ Back to docs](mmap_h_docs.md)

### `file`

```
  size_t       length;
  std::string  fileName;
  whatlog what_;
```

[↑ Back to docs](mmap_h_docs.md)

### `file_name`

```
  const char *what()          { return what_.str(); }
  const char *file_name()     { return fileName.c_str(); }
  size_t file_size()          { retur...
```

[↑ Back to docs](mmap_h_docs.md)

### `file_size`

```
  const char *file_name()     { return fileName.c_str(); }
  size_t file_size()          { return length; }
  bool empty()                { return(len...
```

[↑ Back to docs](mmap_h_docs.md)

### `filename`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  bool open(const char *filename, const char *mode = "r") {
    this->close();
```

[↑ Back to docs](mmap_h_docs.md)

### `flag`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)

### `for`

```

  // for jma dictionary archive
  bool isArchiveSection;
```

[↑ Back to docs](mmap_h_docs.md)

### `free`

```

    // free memory directly instead of mmap
    /*if (text) {
```

[↑ Back to docs](mmap_h_docs.md)

### `from`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `fstat`

```

    CHECK_CLOSE_FALSE(fstat(fd, &st) >= 0)
        << "failed to get file size: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)

### `fstream`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <fstream>
#endif
```

[↑ Back to docs](mmap_h_docs.md)


## G

### `GENERIC_READ`

```
    if (std::strcmp(mode, "r") == 0) {
        mode1 = GENERIC_READ;
        mode2 = PAGE_READONLY;
```

[↑ Back to docs](mmap_h_docs.md)

### `GENERIC_WRITE`

```
    } else if (std::strcmp(mode, "r+") == 0) {
        mode1 = GENERIC_READ | GENERIC_WRITE;
        mode2 = PAGE_READWRITE;
```

[↑ Back to docs](mmap_h_docs.md)

### `GetFileSize`

```

    length = GetFileSize(hFile, 0);

```

[↑ Back to docs](mmap_h_docs.md)

### `gcount`

```
    ifs.read(reinterpret_cast<char *>(text),length);
    CHECK_CLOSE_FALSE(ifs.gcount() == length) << "read() failed: " << filename;
    ifs.close();*...
```

[↑ Back to docs](mmap_h_docs.md)

### `get`

```

    // get length of file
    ifs.seekg(0, std::ios::end);
```

[↑ Back to docs](mmap_h_docs.md)


## H

### `HANDLE`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  HANDLE hFile;
  HANDLE hMap;
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_CONFIG_H`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#include <fcntl.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_MMAP`

```

#ifdef HAVE_MMAP
    int prot = PROT_READ;
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_STRING_H`

```

#ifdef HAVE_STRING_H
#include <string.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_SYS_MMAN_H`

```

#ifdef HAVE_SYS_MMAN_H
#include <sys/mman.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_SYS_STAT_H`

```

#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_SYS_TYPES_H`

```

#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_UNISTD_H`

```

#ifdef HAVE_UNISTD_H
#include <unistd.h>
```

[↑ Back to docs](mmap_h_docs.md)

### `HAVE_WINDOWS_H`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#ifdef HAVE_WINDOWS_H
#include <windows.h>
```

[↑ Back to docs](mmap_h_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, 0);
    CHECK_CLOSE_FALSE(hFile != INVALID_HANDLE_VALUE)
        << "CreateFile() failed: " << filen...
```

[↑ Back to docs](mmap_h_docs.md)

### `ifdef`

```

#ifdef HAVE_CONFIG_H
#include "config.h"
```

[↑ Back to docs](mmap_h_docs.md)

### `ifndef`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
#define MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `ifs`

```
    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
    ifs.open(filename, std::ios::binary);
```

[↑ Back to docs](mmap_h_docs.md)

### `ifstream`

```
    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
    ifs.open(filename, std::ios::binary);
```

[↑ Back to docs](mmap_h_docs.md)

### `imported`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `include`

```

#include <errno.h>
#include <string>
```

[↑ Back to docs](mmap_h_docs.md)

### `instead`

```

    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
```

[↑ Back to docs](mmap_h_docs.md)

### `int`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)

### `ios`

```
    /*std::ifstream ifs;
    ifs.open(filename, std::ios::binary);
    CHECK_CLOSE_FALSE(ifs) << "open failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)


## J

### `jma`

```

#include "jma_dictionary.h" // DictUnit

```

[↑ Back to docs](mmap_h_docs.md)

### `jma_dictionary`

```

#include "jma_dictionary.h" // DictUnit

```

[↑ Back to docs](mmap_h_docs.md)


## K

### `Kudo`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)


## L

### `length`

```
  T            *text;
  size_t       length;
  std::string  fileName;
```

[↑ Back to docs](mmap_h_docs.md)

### `length_`

```
  bool isArchive() const { return isArchiveSection; }
  Mmap(const jma::DictUnit& dict): text(reinterpret_cast<T *>(dict.text_)), length(dict.length_)...
```

[↑ Back to docs](mmap_h_docs.md)

### `long`

```

    unsigned long mode1, mode2, mode3;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)


## M

### `MAP_FAILED`

```
                       (mmap(0, length, prot, MAP_SHARED, fd, 0)))
                      != MAP_FAILED)
        << "mmap() failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)

### `MAP_SHARED`

```
    CHECK_CLOSE_FALSE((p = reinterpret_cast<char *>
                       (mmap(0, length, prot, MAP_SHARED, fd, 0)))
                      != MAP_FA...
```

[↑ Back to docs](mmap_h_docs.md)

### `MECAB_MMAP_H`

```
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
#define MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `MapViewOfFile`

```

    text = reinterpret_cast<T *>(MapViewOfFile(hMap, mode3, 0, 0, 0));
    CHECK_CLOSE_FALSE(text) << "MapViewOfFile() failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)

### `MeCab`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `Mmap`

```

template <class T> class Mmap {
 private:
```

[↑ Back to docs](mmap_h_docs.md)

### `Morphological`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `memory`

```

    // allocate memory directly instead of mmap
    /*std::ifstream ifs;
```

[↑ Back to docs](mmap_h_docs.md)

### `mman`

```
#ifdef HAVE_SYS_MMAN_H
#include <sys/mman.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `mmap`

```
//
//  $Id: mmap.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mmap_h_docs.md)

### `mode`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
  bool open(const char *filename, const char *mode = "r") {
    this->close();
```

[↑ Back to docs](mmap_h_docs.md)

### `mode1`

```

    unsigned long mode1, mode2, mode3;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)

### `mode2`

```

    unsigned long mode1, mode2, mode3;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)

### `mode3`

```

    unsigned long mode1, mode2, mode3;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)

### `munmap`

```
#ifdef HAVE_MMAP
      munmap(reinterpret_cast<char *>(text), length);
      text = 0;
```

[↑ Back to docs](mmap_h_docs.md)


## N

### `Nippon`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `nais`

```
  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mmap_h_docs.md)

### `name`

```
#if !defined(_WIN32) || defined(__CYGWIN__)
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
```

[↑ Back to docs](mmap_h_docs.md)

### `namespace`

```
#if !defined(_WIN32) || defined(__CYGWIN__)
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
```

[↑ Back to docs](mmap_h_docs.md)

### `new`

```
    // allocate memory
    text = new T[length];
    CHECK_CLOSE_FALSE(text) << "new[" << length << "] failed: " << filename;
```

[↑ Back to docs](mmap_h_docs.md)


## O

### `OPEN_EXISTING`

```
    hFile = CreateFile(filename, mode1, FILE_SHARE_READ, 0,
            OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, 0);
    CHECK_CLOSE_FALSE(hFile != INVAL...
```

[↑ Back to docs](mmap_h_docs.md)

### `O_BINARY`

```

#ifndef O_BINARY
#define O_BINARY 0
```

[↑ Back to docs](mmap_h_docs.md)

### `O_RDONLY`

```
    if      (std::strcmp(mode, "r") == 0)
      flag = O_RDONLY;
    else if (std::strcmp(mode, "r+") == 0)
```

[↑ Back to docs](mmap_h_docs.md)

### `O_RDWR`

```
    else if (std::strcmp(mode, "r+") == 0)
      flag = O_RDWR;
    else
```

[↑ Back to docs](mmap_h_docs.md)

### `open`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)

### `open__`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)

### `operator`

```
 public:
  T&       operator[](size_t n)       { return *(text + n); }
  const T& operator[](size_t n) const { return *(text + n); }
```

[↑ Back to docs](mmap_h_docs.md)

### `org`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)


## P

### `PAGE_READONLY`

```
        mode1 = GENERIC_READ;
        mode2 = PAGE_READONLY;
        mode3 = FILE_MAP_READ;
```

[↑ Back to docs](mmap_h_docs.md)

### `PAGE_READWRITE`

```
        mode1 = GENERIC_READ | GENERIC_WRITE;
        mode2 = PAGE_READWRITE;
        mode3 = FILE_MAP_ALL_ACCESS;
```

[↑ Back to docs](mmap_h_docs.md)

### `PROT_READ`

```
#ifdef HAVE_MMAP
    int prot = PROT_READ;
    if (flag == O_RDWR) prot |= PROT_WRITE;
```

[↑ Back to docs](mmap_h_docs.md)

### `PROT_WRITE`

```
    int prot = PROT_READ;
    if (flag == O_RDWR) prot |= PROT_WRITE;
    char *p;
```

[↑ Back to docs](mmap_h_docs.md)

### `Part`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `private`

```
template <class T> class Mmap {
 private:
  T            *text;
```

[↑ Back to docs](mmap_h_docs.md)

### `prot`

```
#ifdef HAVE_MMAP
    int prot = PROT_READ;
    if (flag == O_RDWR) prot |= PROT_WRITE;
```

[↑ Back to docs](mmap_h_docs.md)

### `public`

```

 public:
  T&       operator[](size_t n)       { return *(text + n); }
```

[↑ Back to docs](mmap_h_docs.md)


## R

### `read`

```

    // read data as a block
    ifs.read(reinterpret_cast<char *>(text),length);
```

[↑ Back to docs](mmap_h_docs.md)

### `reinterpret_cast`

```
  bool isArchive() const { return isArchiveSection; }
  Mmap(const jma::DictUnit& dict): text(reinterpret_cast<T *>(dict.text_)), length(dict.length_)...
```

[↑ Back to docs](mmap_h_docs.md)

### `return`

```
namespace {
int open__(const char* name, int flag) { return open(name, flag); }
int close__(int fd) { return close(fd); }
```

[↑ Back to docs](mmap_h_docs.md)


## S

### `Speech`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `seekg`

```
    // get length of file
    ifs.seekg(0, std::ios::end);
    length = ifs.tellg();
```

[↑ Back to docs](mmap_h_docs.md)

### `size`

```
  T            *text;
  size_t       length;
  std::string  fileName;
```

[↑ Back to docs](mmap_h_docs.md)

### `size_t`

```
  T            *text;
  size_t       length;
  std::string  fileName;
```

[↑ Back to docs](mmap_h_docs.md)

### `sizeof`

```
  const T* end()    const  { return text + size(); }
  size_t size()               { return length/sizeof(T); }
  const char *what()          { return...
```

[↑ Back to docs](mmap_h_docs.md)

### `st_size`

```

    length = st.st_size;

```

[↑ Back to docs](mmap_h_docs.md)

### `stat`

```
#ifdef HAVE_SYS_STAT_H
#include <sys/stat.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `std`

```
#ifdef HAVE_UNISTD_H
#include <unistd.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `str`

```
#include <errno.h>
#include <string>

```

[↑ Back to docs](mmap_h_docs.md)

### `strcmp`

```

    if (std::strcmp(mode, "r") == 0) {
        mode1 = GENERIC_READ;
```

[↑ Back to docs](mmap_h_docs.md)

### `string`

```
#include <errno.h>
#include <string>

```

[↑ Back to docs](mmap_h_docs.md)

### `struct`

```

    struct stat st;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)

### `sufary`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `sys`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)


## T

### `T`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)

### `TATUO`

```
  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mmap_h_docs.md)

### `Taku`

```
//
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
```

[↑ Back to docs](mmap_h_docs.md)

### `Telegraph`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `Telephone`

```
//  Copyright(C) 2001-2006 Taku Kudo <taku@chasen.org>
//  Copyright(C) 2004-2006 Nippon Telegraph and Telephone Corporation
#ifndef MECAB_MMAP_H
```

[↑ Back to docs](mmap_h_docs.md)

### `Thanks`

```
  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mmap_h_docs.md)

### `This`

```

  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
```

[↑ Back to docs](mmap_h_docs.md)

### `taku`

```
//
//  $Id: mmap.h 173 2009-04-18 08:10:57Z taku-ku $;
//
```

[↑ Back to docs](mmap_h_docs.md)

### `tellg`

```
    ifs.seekg(0, std::ios::end);
    length = ifs.tellg();
    ifs.seekg(0, std::ios::beg);
```

[↑ Back to docs](mmap_h_docs.md)

### `template`

```

template <class T> class Mmap {
 private:
```

[↑ Back to docs](mmap_h_docs.md)

### `text`

```
 private:
  T            *text;
  size_t       length;
```

[↑ Back to docs](mmap_h_docs.md)

### `text_`

```
  bool isArchive() const { return isArchiveSection; }
  Mmap(const jma::DictUnit& dict): text(reinterpret_cast<T *>(dict.text_)), length(dict.length_)...
```

[↑ Back to docs](mmap_h_docs.md)

### `this`

```
  bool open(const char *filename, const char *mode = "r") {
    this->close();

```

[↑ Back to docs](mmap_h_docs.md)

### `true`

```
  bool isArchive() const { return isArchiveSection; }
  Mmap(const jma::DictUnit& dict): text(reinterpret_cast<T *>(dict.text_)), length(dict.length_)...
```

[↑ Back to docs](mmap_h_docs.md)

### `types`

```
#ifdef HAVE_SYS_TYPES_H
#include <sys/types.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)


## U

### `UnmapViewOfFile`

```

    if (text) { UnmapViewOfFile(text); }
    if (hFile != INVALID_HANDLE_VALUE) {
```

[↑ Back to docs](mmap_h_docs.md)

### `unistd`

```
#ifdef HAVE_UNISTD_H
#include <unistd.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `unknown`

```
    } else {
        CHECK_CLOSE_FALSE(false) << "unknown open mode:" << filename;
    }
```

[↑ Back to docs](mmap_h_docs.md)

### `unsigned`

```

    unsigned long mode1, mode2, mode3;
    fileName = std::string(filename);
```

[↑ Back to docs](mmap_h_docs.md)


## V

### `virtual`

```

  virtual ~Mmap() { this->close(); }
};
```

[↑ Back to docs](mmap_h_docs.md)

### `void`

```

  void close() {
    // check jma dictionary archive
```

[↑ Back to docs](mmap_h_docs.md)


## W

### `what`

```
  std::string  fileName;
  whatlog what_;

```

[↑ Back to docs](mmap_h_docs.md)

### `what_`

```
  std::string  fileName;
  whatlog what_;

```

[↑ Back to docs](mmap_h_docs.md)

### `whatlog`

```
  std::string  fileName;
  whatlog what_;

```

[↑ Back to docs](mmap_h_docs.md)

### `windows`

```
#ifdef HAVE_WINDOWS_H
#include <windows.h>
#endif
```

[↑ Back to docs](mmap_h_docs.md)

### `write`

```
        if ((fd2 = open__(fileName.c_str(), O_RDWR)) >= 0) {
          write(fd2, text, length);
          close__(fd2);
```

[↑ Back to docs](mmap_h_docs.md)


## Y

### `Yamashita`

```
  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mmap_h_docs.md)

### `Yet`

```
// MeCab -- Yet Another Part-of-Speech and Morphological Analyzer
//
```

[↑ Back to docs](mmap_h_docs.md)

### `yto`

```
  // This code is imported from sufary, develoved by
  //  TATUO Yamashita <yto@nais.to> Thanks!
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](mmap_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
