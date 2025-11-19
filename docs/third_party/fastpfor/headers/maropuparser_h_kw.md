# Keywords Index: maropuparser.h

**Source:** `third_party/fastpfor/headers/maropuparser.h`
**Total Keywords:** 97

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)


## B

### `bad`

```
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime_error("bad read");
    }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `binary`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `bit`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `bool`

```
  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `buffer`

```
  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)


## C

### `Can`

```
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Can't open " << mFilename << std::endl;
      throw std::runtime...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `Coders`

```
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_i...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `c_str`

```
    close();
    fd = ::fopen(mFilename.c_str(), "rb");
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `can`

```

  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `cerr`

```
    if (fd == NULL) {
      std::cerr << "You forgot to open the file." << std::endl;
      return false;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `class`

```
 */
class MaropuGapReader {
public:
```

[↑ Back to docs](maropuparser_h_docs.md)

### `close`

```
  MaropuGapReader &operator=(const MaropuGapReader &mgr) {
    close();
    mFilename = mgr.mFilename;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `cnr`

```
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_id=8
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](maropuparser_h_docs.md)

### `common`

```

#include "common.h"
#include <iostream>
```

[↑ Back to docs](maropuparser_h_docs.md)

### `const`

```
public:
  MaropuGapReader(const std::string &filename)
      : mFilename(filename), fd(NULL) {}
```

[↑ Back to docs](maropuparser_h_docs.md)

### `container`

```
  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `could`

```
      std::cerr << "Can't open " << mFilename << std::endl;
      throw std::runtime_error("could not open temp file");
    }
```

[↑ Back to docs](maropuparser_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `data`

```

  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `define`

```
#ifndef MAROPUPARSER_H_
#define MAROPUPARSER_H_

```

[↑ Back to docs](maropuparser_h_docs.md)


## E

### `Error`

```
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `endif`

```

#endif /* MAROPUPARSER_H_ */

```

[↑ Back to docs](maropuparser_h_docs.md)

### `endl`

```
    if (fd == NULL) {
      std::cerr << "You forgot to open the file." << std::endl;
      return false;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `errno`

```
    if (result != buffer.size()) {
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << ...
```

[↑ Back to docs](maropuparser_h_docs.md)


## F

### `FILE`

```
  std::string mFilename;
  FILE *fd;

```

[↑ Back to docs](maropuparser_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](maropuparser_h_docs.md)

### `false`

```

  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `fclose`

```
    if (fd != NULL) {
      ::fclose(fd);
      fd = NULL;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `file`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `filename`

```
public:
  MaropuGapReader(const std::string &filename)
      : mFilename(filename), fd(NULL) {}
```

[↑ Back to docs](maropuparser_h_docs.md)

### `files`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `fopen`

```
    close();
    fd = ::fopen(mFilename.c_str(), "rb");
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `forgot`

```
    if (fd == NULL) {
      std::cerr << "You forgot to open the file." << std::endl;
      return false;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `fread`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `from`

```
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime...
```

[↑ Back to docs](maropuparser_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)


## I

### `ifndef`

```

#ifndef MAROPUPARSER_H_
#define MAROPUPARSER_H_
```

[↑ Back to docs](maropuparser_h_docs.md)

### `include`

```

#include "common.h"
#include <iostream>
```

[↑ Back to docs](maropuparser_h_docs.md)

### `integerencoding`

```
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_id=8
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `iostream`

```
#include "common.h"
#include <iostream>

```

[↑ Back to docs](maropuparser_h_docs.md)

### `isti`

```
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_id=8
 */
```

[↑ Back to docs](maropuparser_h_docs.md)


## J

### `just`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)

### `large`

```
    }
    setvbuf(fd, NULL, _IOFBF, 1024 * 4); // large buffer
  }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `library`

```
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_i...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)

### `loaded`

```

  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
```

[↑ Back to docs](maropuparser_h_docs.md)


## M

### `MAROPUPARSER_H_`

```

#ifndef MAROPUPARSER_H_
#define MAROPUPARSER_H_
```

[↑ Back to docs](maropuparser_h_docs.md)

### `Maropu`

```
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_i...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `MaropuGapReader`

```
 */
class MaropuGapReader {
public:
```

[↑ Back to docs](maropuparser_h_docs.md)

### `mgr`

```
      : mFilename(filename), fd(NULL) {}
  MaropuGapReader(const MaropuGapReader &mgr)
      : mFilename(mgr.mFilename), fd(NULL) {}
```

[↑ Back to docs](maropuparser_h_docs.md)

### `more`

```

  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
```

[↑ Back to docs](maropuparser_h_docs.md)


## N

### `NULL`

```
  MaropuGapReader(const std::string &filename)
      : mFilename(filename), fd(NULL) {}
  MaropuGapReader(const MaropuGapReader &mgr)
```

[↑ Back to docs](maropuparser_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](maropuparser_h_docs.md)

### `not`

```
      std::cerr << "Can't open " << mFilename << std::endl;
      throw std::runtime_error("could not open temp file");
    }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `number`

```
    }
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
```

[↑ Back to docs](maropuparser_h_docs.md)


## O

### `Open`

```
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_i...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `open`

```
    if (fd == NULL) {
      std::cerr << "You forgot to open the file." << std::endl;
      return false;
```

[↑ Back to docs](maropuparser_h_docs.md)

### `operator`

```
      : mFilename(mgr.mFilename), fd(NULL) {}
  MaropuGapReader &operator=(const MaropuGapReader &mgr) {
    close();
```

[↑ Back to docs](maropuparser_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)


## P

### `page_id`

```
 * Maropu-Open-Coders library at
 * http://integerencoding.isti.cnr.it/?page_id=8
 */
```

[↑ Back to docs](maropuparser_h_docs.md)

### `parse`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `provided`

```
/**
 * This is just a bit of code to parse the binary files provided by the
 * Maropu-Open-Coders library at
```

[↑ Back to docs](maropuparser_h_docs.md)

### `public`

```
class MaropuGapReader {
public:
  MaropuGapReader(const std::string &filename)
```

[↑ Back to docs](maropuparser_h_docs.md)


## R

### `read`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `reading`

```
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](maropuparser_h_docs.md)

### `resize`

```
    }
    buffer.resize(number);
    result = fread(&(buffer[0]), sizeof(uint32_t), buffer.size(), fd);
```

[↑ Back to docs](maropuparser_h_docs.md)

### `result`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `return`

```
    mFilename = mgr.mFilename;
    return *this;
  }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `runtime_error`

```
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime_error("bad read");
    }
```

[↑ Back to docs](maropuparser_h_docs.md)


## S

### `setvbuf`

```
    }
    setvbuf(fd, NULL, _IOFBF, 1024 * 4); // large buffer
  }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `size`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `size_t`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `sizeof`

```
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
    if (result != 1) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `status`

```
    if (result != buffer.size()) {
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << ...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `std`

```
public:
  MaropuGapReader(const std::string &filename)
      : mFilename(filename), fd(NULL) {}
```

[↑ Back to docs](maropuparser_h_docs.md)

### `strerror`

```
    if (result != buffer.size()) {
      std::cerr << "IO status: " << strerror(errno) << std::endl;
      std::cerr << "Error reading from file " << ...
```

[↑ Back to docs](maropuparser_h_docs.md)

### `string`

```
public:
  MaropuGapReader(const std::string &filename)
      : mFilename(filename), fd(NULL) {}
```

[↑ Back to docs](maropuparser_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](maropuparser_h_docs.md)

### `temp`

```
  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `template`

```
  // return false if no more data can be loaded
  template <class container> bool loadIntegers(container &buffer) {
    if (fd == NULL) {
```

[↑ Back to docs](maropuparser_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](maropuparser_h_docs.md)

### `this`

```
    mFilename = mgr.mFilename;
    return *this;
  }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `throw`

```
      std::cerr << "Error reading from file " << std::endl;
      throw std::runtime_error("bad read");
    }
```

[↑ Back to docs](maropuparser_h_docs.md)

### `true`

```
    }
    return true;
  }
```

[↑ Back to docs](maropuparser_h_docs.md)


## U

### `uint32_t`

```
    }
    uint32_t number;
    size_t result = fread(&number, sizeof(number), 1, fd);
```

[↑ Back to docs](maropuparser_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](maropuparser_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)

### `void`

```

  void open() {
    close();
```

[↑ Back to docs](maropuparser_h_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](maropuparser_h_docs.md)


## Y

### `You`

```
    if (fd == NULL) {
      std::cerr << "You forgot to open the file." << std::endl;
      return false;
```

[↑ Back to docs](maropuparser_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
