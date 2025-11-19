# Keywords Index: file_utils.h

**Source:** `third_party/ijma/src/file_utils.h`
**Total Keywords:** 166

---


## A

### `after`

```
    if (!from.eof() || !to) {
        std::cerr << "invalid file state after copy from " << src << " to " << dest << std::endl;
        return false;
```

[↑ Back to docs](file_utils_h_docs.md)

### `and`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `assert`

```

#include <cassert>
#include <cstdlib> // mkstemp, atoi
```

[↑ Back to docs](file_utils_h_docs.md)

### `assumed`

```
 * \return the file path string consisting of directory path and file name.
 * \pre the file name \e file is assumed as non empty.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `atoi`

```
#include <cassert>
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
```

[↑ Back to docs](file_utils_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](file_utils_h_docs.md)


## B

### `backslash`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `between`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `bin`

```
    // open files
    std::ifstream from(src, std::ios::binary);
    if (!from) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `binary`

```
    // open files
    std::ifstream from(src, std::ios::binary);
    if (!from) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `bool`

```
 */
inline bool createTempFile(std::string &tempName) {
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](file_utils_h_docs.md)


## C

### `Check`

```
/**
 * Check whether the directory exists.
 * \param dirPath the directory path to be checked
```

[↑ Back to docs](file_utils_h_docs.md)

### `Copy`

```
/**
 * Copy a file from source path to destination path.
 * \param src the source path
```

[↑ Back to docs](file_utils_h_docs.md)

### `Create`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)

### `c_str`

```
inline bool removeFile(const std::string &fileName) {
    if (unlink(fileName.c_str()) == 0)
        return true;
```

[↑ Back to docs](file_utils_h_docs.md)

### `cannot`

```
    if (!from) {
        std::cerr << "cannot open source file: " << src << std::endl;
        return false;
```

[↑ Back to docs](file_utils_h_docs.md)

### `case`

```
        else
            return ""; // in case of invalid input of "/////";
    }
```

[↑ Back to docs](file_utils_h_docs.md)

### `cassert`

```

#include <cassert>
#include <cstdlib> // mkstemp, atoi
```

[↑ Back to docs](file_utils_h_docs.md)

### `cerr`

```
    if (dirResult == 0) {
        std::cerr << "fail in GetTempPath() to get the directory path for temporary file" << std::endl;
        return false...
```

[↑ Back to docs](file_utils_h_docs.md)

### `char`

```
    // directory name for temporary file
    char dirName[MAX_PATH];

```

[↑ Back to docs](file_utils_h_docs.md)

### `characters`

```

    // copy characters
    char ch;
```

[↑ Back to docs](file_utils_h_docs.md)

### `check`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `checked`

```
 * Check whether the directory exists.
 * \param dirPath the directory path to be checked
 * \return true for the direcotory exists, false for not exi...
```

[↑ Back to docs](file_utils_h_docs.md)

### `closedir`

```
#else
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
```

[↑ Back to docs](file_utils_h_docs.md)

### `commented`

```
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName t...
```

[↑ Back to docs](file_utils_h_docs.md)

### `complete`

```
/**
 * Create the complete file path from directory path and file name.
 * \param dir the directory path
```

[↑ Back to docs](file_utils_h_docs.md)

### `consisting`

```
 * \param file the file name
 * \return the file path string consisting of directory path and file name.
 * \pre the file name \e file is assumed as n...
```

[↑ Back to docs](file_utils_h_docs.md)

### `const`

```
 */
inline bool removeFile(const std::string &fileName) {
    if (unlink(fileName.c_str()) == 0)
```

[↑ Back to docs](file_utils_h_docs.md)

### `copy`

```
 * \param dest the destination path
 * \return true for copy successfully, false for copy failed.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `create`

```
 */
inline bool createTempFile(std::string &tempName) {
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](file_utils_h_docs.md)

### `cstdlib`

```
#include <cassert>
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
```

[↑ Back to docs](file_utils_h_docs.md)

### `cstring`

```
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
#include <fstream>
```

[↑ Back to docs](file_utils_h_docs.md)


## D

### `DIR`

```
#else
    DIR *dir = opendir(dirPath);
    if (dir)
```

[↑ Back to docs](file_utils_h_docs.md)

### `DWORD`

```
    // retrieve the directory path designated for temporary files
    DWORD dirResult = GetTempPath(MAX_PATH, dirName);
    if (dirResult == 0) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `Definition`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)

### `Delete`

```
/**
 * Delete the file on disk.
 * \param fileName the name of the file to be deleted
```

[↑ Back to docs](file_utils_h_docs.md)

### `define`

```
#ifndef JMA_FILE_UTILS_H
#define JMA_FILE_UTILS_H

```

[↑ Back to docs](file_utils_h_docs.md)

### `defined`

```

#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
```

[↑ Back to docs](file_utils_h_docs.md)

### `deleted`

```
 * Delete the file on disk.
 * \param fileName the name of the file to be deleted
 * \return true for success and false for fail.
```

[↑ Back to docs](file_utils_h_docs.md)

### `delimiter`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `designated`

```

    // retrieve the directory path designated for temporary files
    DWORD dirResult = GetTempPath(MAX_PATH, dirName);
```

[↑ Back to docs](file_utils_h_docs.md)

### `dest`

```
/**
 * Copy a file from source path to destination path.
 * \param src the source path
```

[↑ Back to docs](file_utils_h_docs.md)

### `destinatioin`

```
    if (!to) {
        std::cerr << "cannot open destinatioin file: " << dest << std::endl;
        return false;
```

[↑ Back to docs](file_utils_h_docs.md)

### `destination`

```
/**
 * Copy a file from source path to destination path.
 * \param src the source path
```

[↑ Back to docs](file_utils_h_docs.md)

### `dir`

```
#else
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
```

[↑ Back to docs](file_utils_h_docs.md)

### `direcotory`

```
 * \param dirPath the directory path to be checked
 * \return true for the direcotory exists, false for not exists.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `directories`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `directory`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
    // directory name for temporary file
    char dirName[MAX_PATH];
```

[↑ Back to docs](file_utils_h_docs.md)

### `dirent`

```
#else
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
```

[↑ Back to docs](file_utils_h_docs.md)

### `disk`

```
/**
 * Delete the file on disk.
 * \param fileName the name of the file to be deleted
```

[↑ Back to docs](file_utils_h_docs.md)


## E

### `Extract`

```
/**
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
```

[↑ Back to docs](file_utils_h_docs.md)

### `else`

```
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
#include <dirent.h> // opendir, closedir
```

[↑ Back to docs](file_utils_h_docs.md)

### `empty`

```
 * \return the file path string consisting of directory path and file name.
 * \pre the file name \e file is assumed as non empty.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `endif`

```
#include <unistd.h> // unlink
#endif

```

[↑ Back to docs](file_utils_h_docs.md)

### `endl`

```
    if (dirResult == 0) {
        std::cerr << "fail in GetTempPath() to get the directory path for temporary file" << std::endl;
        return false...
```

[↑ Back to docs](file_utils_h_docs.md)

### `ends`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `eof`

```
    // check file state
    if (!from.eof() || !to) {
        std::cerr << "invalid file state after copy from " << src << " to " << dest << std::endl...
```

[↑ Back to docs](file_utils_h_docs.md)

### `erase`

```
    if (len > 0 && strchr(PATH_DELIMIT_CHECK, dirPath[len - 1])) {
        dirStr.erase(len - 1, 1);
    }
```

[↑ Back to docs](file_utils_h_docs.md)

### `exe`

```
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
 * \return the file name s...
```

[↑ Back to docs](file_utils_h_docs.md)

### `exists`

```
/**
 * Check whether the directory exists.
 * \param dirPath the directory path to be checked
```

[↑ Back to docs](file_utils_h_docs.md)


## F

### `FindClose`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `FindFirstFile`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `fail`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)

### `failed`

```
 * \param dest the destination path
 * \return true for copy successfully, false for copy failed.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `false`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)

### `file`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
```

[↑ Back to docs](file_utils_h_docs.md)

### `file_utils`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
```

[↑ Back to docs](file_utils_h_docs.md)

### `files`

```

    // retrieve the directory path designated for temporary files
    DWORD dirResult = GetTempPath(MAX_PATH, dirName);
```

[↑ Back to docs](file_utils_h_docs.md)

### `find_last_not_of`

```

    last = filePath.find_last_not_of(PATH_DELIMIT_CHECK, last);
    if (last == std::string::npos)
```

[↑ Back to docs](file_utils_h_docs.md)

### `find_last_of`

```
inline std::string getFileName(const std::string &path) {
    size_t last = path.find_last_of(PATH_DELIMIT_CHECK);

```

[↑ Back to docs](file_utils_h_docs.md)

### `for`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)

### `from`

```
/**
 * Copy a file from source path to destination path.
 * \param src the source path
```

[↑ Back to docs](file_utils_h_docs.md)

### `fstream`

```
#include <cstring> // strchr
#include <fstream>
#include <iostream>
```

[↑ Back to docs](file_utils_h_docs.md)

### `function`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)

### `functions`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)


## G

### `GetTempFileName`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `GetTempPath`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `get`

```
    if (dirResult == 0) {
        std::cerr << "fail in GetTempPath() to get the directory path for temporary file" << std::endl;
        return false...
```

[↑ Back to docs](file_utils_h_docs.md)


## H

### `HANDLE`

```
    WIN32_FIND_DATA wfd;
    HANDLE hFind;

```

[↑ Back to docs](file_utils_h_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
    hFind = FindFirstFile(dirStr.c_str(), &wfd);
    if (hFind != INVALID_HANDLE_VALUE) {
        result = true;
```

[↑ Back to docs](file_utils_h_docs.md)

### `ifndef`

```

#ifndef JMA_FILE_UTILS_H
#define JMA_FILE_UTILS_H
```

[↑ Back to docs](file_utils_h_docs.md)

### `ifstream`

```
    // open files
    std::ifstream from(src, std::ios::binary);
    if (!from) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `include`

```

#include <cassert>
#include <cstdlib> // mkstemp, atoi
```

[↑ Back to docs](file_utils_h_docs.md)

### `inline`

```
 */
inline bool createTempFile(std::string &tempName) {
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](file_utils_h_docs.md)

### `input`

```
        else
            return ""; // in case of invalid input of "/////";
    }
```

[↑ Back to docs](file_utils_h_docs.md)

### `int`

```
    // create a unique temporary file
    int tempFd = mkstemp(fileName);
    if (tempFd == -1) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `invalid`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `ios`

```
#include <fstream>
#include <iostream>
#include <string>
```

[↑ Back to docs](file_utils_h_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <string>
```

[↑ Back to docs](file_utils_h_docs.md)

### `its`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)


## J

### `JMA_FILE_UTILS_H`

```

#ifndef JMA_FILE_UTILS_H
#define JMA_FILE_UTILS_H
```

[↑ Back to docs](file_utils_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](file_utils_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](file_utils_h_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](file_utils_h_docs.md)


## L

### `last`

```
inline std::string getFileName(const std::string &path) {
    size_t last = path.find_last_of(PATH_DELIMIT_CHECK);

```

[↑ Back to docs](file_utils_h_docs.md)

### `len`

```
    std::string dirStr(dirPath);
    size_t len = dirStr.size();
    if (len > 0 && strchr(PATH_DELIMIT_CHECK, dirPath[len - 1])) {
```

[↑ Back to docs](file_utils_h_docs.md)


## M

### `MAX_PATH`

```
    // directory name for temporary file
    char dirName[MAX_PATH];

```

[↑ Back to docs](file_utils_h_docs.md)

### `man`

```
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
 * \return the file name s...
```

[↑ Back to docs](file_utils_h_docs.md)

### `memory`

```
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName t...
```

[↑ Back to docs](file_utils_h_docs.md)

### `mkstemp`

```
#include <cassert>
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
```

[↑ Back to docs](file_utils_h_docs.md)

### `modified`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)


## N

### `NULL`

```

    if (result.size() && strchr(PATH_DELIMIT_CHECK, result[result.size() - 1]) == NULL) {
        result += PATH_DELIMIT_CREATE;
```

[↑ Back to docs](file_utils_h_docs.md)

### `Normalize`

```
/**
 * Normalize directory path.
 * \param dirPath the directory path such as "/usr/bin/", "/usr/bin", "c:\\windows\\", "c:\\windows", "./", "."
```

[↑ Back to docs](file_utils_h_docs.md)

### `name`

```

namespace jma {

```

[↑ Back to docs](file_utils_h_docs.md)

### `names`

```

namespace jma {

```

[↑ Back to docs](file_utils_h_docs.md)

### `namespace`

```

namespace jma {

```

[↑ Back to docs](file_utils_h_docs.md)

### `non`

```
 * \return the file path string consisting of directory path and file name.
 * \pre the file name \e file is assumed as non empty.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `normalized`

```
 * \param dirPath the directory path such as "/usr/bin/", "/usr/bin", "c:\\windows\\", "c:\\windows", "./", "."
 * \return the normalized directory pa...
```

[↑ Back to docs](file_utils_h_docs.md)

### `not`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)

### `npos`

```

    if (last == std::string::npos)
        return path;
```

[↑ Back to docs](file_utils_h_docs.md)


## O

### `ofstream`

```

    std::ofstream to(dest, std::ios::binary);
    if (!to) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `open`

```
#else
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
```

[↑ Back to docs](file_utils_h_docs.md)

### `opendir`

```
#else
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
```

[↑ Back to docs](file_utils_h_docs.md)

### `operations`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)

### `out`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)

### `output`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)


## P

### `PATH_DELIMIT_CHECK`

```
/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"

```

[↑ Back to docs](file_utils_h_docs.md)

### `PATH_DELIMIT_CREATE`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#define PATH_DELIMIT_CREATE '\\'
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `param`

```
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName the string to save the temporary file name
 * \return true fo...
```

[↑ Back to docs](file_utils_h_docs.md)

### `parameter`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `path`

```

    // retrieve the directory path designated for temporary files
    DWORD dirResult = GetTempPath(MAX_PATH, dirName);
```

[↑ Back to docs](file_utils_h_docs.md)

### `pre`

```
 * \return the file path string consisting of directory path and file name.
 * \pre the file name \e file is assumed as non empty.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `put`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)


## R

### `removed`

```
    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the traili...
```

[↑ Back to docs](file_utils_h_docs.md)

### `replaced`

```
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName t...
```

[↑ Back to docs](file_utils_h_docs.md)

### `result`

```

    bool result = false;

```

[↑ Back to docs](file_utils_h_docs.md)

### `retrieve`

```

    // retrieve the directory path designated for temporary files
    DWORD dirResult = GetTempPath(MAX_PATH, dirName);
```

[↑ Back to docs](file_utils_h_docs.md)

### `return`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)


## S

### `save`

```
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName the string to save the temporary file name
 * \return true fo...
```

[↑ Back to docs](file_utils_h_docs.md)

### `separate`

```

/** the delimiter used to separate directories and file names */
#if defined(_WIN32) && !defined(__CYGWIN__)
```

[↑ Back to docs](file_utils_h_docs.md)

### `separator`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `set`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)

### `size`

```
    std::string dirStr(dirPath);
    size_t len = dirStr.size();
    if (len > 0 && strchr(PATH_DELIMIT_CHECK, dirPath[len - 1])) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `size_t`

```
    std::string dirStr(dirPath);
    size_t len = dirStr.size();
    if (len > 0 && strchr(PATH_DELIMIT_CHECK, dirPath[len - 1])) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `slash`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `source`

```
/**
 * Copy a file from source path to destination path.
 * \param src the source path
```

[↑ Back to docs](file_utils_h_docs.md)

### `src`

```
 * Copy a file from source path to destination path.
 * \param src the source path
 * \param dest the destination path
```

[↑ Back to docs](file_utils_h_docs.md)

### `state`

```

    // check file state
    if (!from.eof() || !to) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `std`

```
#include <cassert>
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
```

[↑ Back to docs](file_utils_h_docs.md)

### `strchr`

```
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
#include <fstream>
```

[↑ Back to docs](file_utils_h_docs.md)

### `string`

```
#include <cstdlib> // mkstemp, atoi
#include <cstring> // strchr
#include <fstream>
```

[↑ Back to docs](file_utils_h_docs.md)

### `substr`

```

    return path.substr(last + 1);
}
```

[↑ Back to docs](file_utils_h_docs.md)

### `success`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)

### `successfully`

```
 * \param dest the destination path
 * \return true for copy successfully, false for copy failed.
 */
```

[↑ Back to docs](file_utils_h_docs.md)

### `such`

```
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
 * \return the file name s...
```

[↑ Back to docs](file_utils_h_docs.md)


## T

### `temporary`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)

### `the`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `tmp`

```
    // file name for temporary file
    char fileName[] = "/tmp/jmaXXXXXX";

```

[↑ Back to docs](file_utils_h_docs.md)

### `trailing`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)

### `true`

```
 * \param tempName the string to save the temporary file name
 * \return true for success and \e tempName is set as the temporary file name. false for...
```

[↑ Back to docs](file_utils_h_docs.md)


## U

### `UINT`

```
    // create a unique temporary file
    UINT nameResult = GetTempFileName(dirName, "jma", 0, fileName);
    if (nameResult == 0) {
```

[↑ Back to docs](file_utils_h_docs.md)

### `unique`

```
/**
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
```

[↑ Back to docs](file_utils_h_docs.md)

### `unistd`

```
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
#endif
```

[↑ Back to docs](file_utils_h_docs.md)

### `unlink`

```
#include <dirent.h> // opendir, closedir
#include <unistd.h> // unlink
#endif
```

[↑ Back to docs](file_utils_h_docs.md)

### `used`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `usr`

```
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
 * \return the file name s...
```

[↑ Back to docs](file_utils_h_docs.md)

### `utility`

```
/** \file file_utils.h
 * Definition of utility functions for file operations.
 *
```

[↑ Back to docs](file_utils_h_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](file_utils_h_docs.md)


## W

### `WIN32_FIND_DATA`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
    WIN32_FIND_DATA wfd;
    HANDLE hFind;
```

[↑ Back to docs](file_utils_h_docs.md)

### `wfd`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
    WIN32_FIND_DATA wfd;
    HANDLE hFind;
```

[↑ Back to docs](file_utils_h_docs.md)

### `whether`

```

/** the delimiter used to check whether is separator between directories and file names */
#define PATH_DELIMIT_CHECK "/\\"
```

[↑ Back to docs](file_utils_h_docs.md)

### `while`

```
    char ch;
    while (from.get(ch))
        to.put(ch);
```

[↑ Back to docs](file_utils_h_docs.md)

### `windows`

```
#if defined(_WIN32) && !defined(__CYGWIN__)
#include <windows.h> // GetTempPath, GetTempFileName, FindFirstFile, FindClose
#else
```

[↑ Back to docs](file_utils_h_docs.md)

### `winhelp`

```
 * Extract file name from path string.
 * \param path the path such as "/usr/bin/man", "c:\\windows\\winhelp.exe", or "man"
 * \return the file name s...
```

[↑ Back to docs](file_utils_h_docs.md)

### `with`

```
 * Create a unique temporary file and output its file name.
 * It is commented out as the temporary file is replaced with memory.
 * \param tempName t...
```

[↑ Back to docs](file_utils_h_docs.md)

### `would`

```

    // the parameter string in function "FindFirstFile()" would be invalid if it ends with a trailing backslash (\) or slash (/),
    // so the trail...
```

[↑ Back to docs](file_utils_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
