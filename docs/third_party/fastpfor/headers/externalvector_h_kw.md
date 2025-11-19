# Keywords Index: externalvector.h

**Source:** `third_party/fastpfor/headers/externalvector.h`
**Total Keywords:** 198

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `abusing`

```
                << std::endl;
      throw std::runtime_error("you are abusing copy constructor");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `add`

```
      if (!bfb.empty()) {
        pq.push(bfb); // add it back
      }
```

[↑ Back to docs](externalvector_h_docs.md)

### `ans`

```
    }
    DataType ans(sizeofdata);
    int result = fseek(fd, pos * sizeofdata * sizeof(Type), SEEK_SET);
```

[↑ Back to docs](externalvector_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `append`

```
      if (result != sizeofdata) {
        std::cerr << "Error appending to the file " << std::endl;
        break;
```

[↑ Back to docs](externalvector_h_docs.md)

### `appending`

```
      if (result != sizeofdata) {
        std::cerr << "Error appending to the file " << std::endl;
        break;
```

[↑ Back to docs](externalvector_h_docs.md)

### `are`

```
                << std::endl;
      throw std::runtime_error("you are abusing copy constructor");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `assert`

```
  void reload() {
    assert(currentpointer <= mEnd);
    size_t howmanycanIread = BUFFERSIZE;
```

[↑ Back to docs](externalvector_h_docs.md)

### `assignment`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use assignment for non-trivial things"
                << std::endl;
```

[↑ Back to docs](externalvector_h_docs.md)


## B

### `BLOCKSIZE`

```

  enum { DEFAULTBLOCKSIZE = 4194304, verbose = false, vverbose = false };

```

[↑ Back to docs](externalvector_h_docs.md)

### `BUFFERSIZE`

```

  enum { BUFFERSIZE = 512 };
  FILE *fd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `BinaryFileBuffer`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `Buf`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `back`

```
      if (!bfb.empty()) {
        pq.push(bfb); // add it back
      }
```

[↑ Back to docs](externalvector_h_docs.md)

### `bad`

```
      std::cerr << "could not seek to end of file" << std::endl;
      throw std::runtime_error("bad seek");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `basic`

```

// Lexico (basic)
class Cmp {
```

[↑ Back to docs](externalvector_h_docs.md)

### `begin`

```
        loadACopy(buffer, k, k + BLOCKSIZE);
        std::shuffle(buffer.begin(), buffer.end(), g);
        copyAt(buffer, k);
```

[↑ Back to docs](externalvector_h_docs.md)

### `bfb`

```

  bool operator<(const BinaryFileBuffer<CMP> &bfb) const {
    return mCmp(this->peek(), bfb.peek());
```

[↑ Back to docs](externalvector_h_docs.md)

### `bfbparanoid`

```
    DataType container;
    const bool bfbparanoid = false;
    DataType lastentry;
```

[↑ Back to docs](externalvector_h_docs.md)

### `block`

```

  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
```

[↑ Back to docs](externalvector_h_docs.md)

### `blocks`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `bool`

```
  size_t localpointer;
  bool valid;
  CMP mCmp;
```

[↑ Back to docs](externalvector_h_docs.md)

### `break`

```
        std::cerr << "Error appending to the file " << std::endl;
        break;
      }
```

[↑ Back to docs](externalvector_h_docs.md)

### `buf`

```
  FILE *fd;
  std::vector<DataType> buf;
  size_t currentpointer, mEnd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `buffer`

```
  void shuffle(const size_t BLOCKSIZE = DEFAULTBLOCKSIZE) {
    std::vector<DataType> buffer;
    std::random_device rd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `buffercounter`

```
    std::vector<std::vector<DataType>> buffers(howmanybuffers);
    size_t buffercounter = 0;

```

[↑ Back to docs](externalvector_h_docs.md)

### `buffers`

```

    const size_t howmanybuffers = N / BLOCKSIZE + (N % BLOCKSIZE == 0 ? 0 : 1);

```

[↑ Back to docs](externalvector_h_docs.md)

### `but`

```
      if (howmany != sizeofdata) {
        std::cerr << " Expected to read " << sizeofdata << " but found "
                  << howmany << std::endl;
```

[↑ Back to docs](externalvector_h_docs.md)


## C

### `CMP`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `Can`

```
    if (fd == NULL) {
      std::cerr << "Can't create a temp file" << std::endl;
      throw std::runtime_error("could not open temp file");
```

[↑ Back to docs](externalvector_h_docs.md)

### `Cmp`

```
  bool valid;
  CMP mCmp;
  size_t sizeofdata;
```

[↑ Back to docs](externalvector_h_docs.md)

### `caller`

```

  // caller is responsible for calling close
  void open() {
```

[↑ Back to docs](externalvector_h_docs.md)

### `calling`

```

  // caller is responsible for calling close
  void open() {
```

[↑ Back to docs](externalvector_h_docs.md)

### `cerr`

```
    if (result != 0) {
      std::cerr << "failed to seek" << std::endl;
      throw std::runtime_error("failed to seek");
```

[↑ Back to docs](externalvector_h_docs.md)

### `class`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `close`

```
    }
    ::fclose(fd);
    fd = newfd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `cmp`

```
  }
  BinaryFileBuffer(FILE *f, size_t start, size_t end, CMP cmp,
                   std::vector<DataType> &Buf, size_t datasize)
```

[↑ Back to docs](externalvector_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](externalvector_h_docs.md)

### `common`

```
#include <random>
#include "common.h"

```

[↑ Back to docs](externalvector_h_docs.md)

### `comparator`

```
  template <class CMP>
  void sort(CMP &comparator, const size_t BLOCKSIZE = DEFAULTBLOCKSIZE) {
    std::priority_queue<BinaryFileBuffer<CMP>,
```

[↑ Back to docs](externalvector_h_docs.md)

### `const`

```

  BinaryFileBuffer(const BinaryFileBuffer &o)
      : fd(o.fd), buf(o.buf), currentpointer(o.currentpointer), mEnd(o.mEnd),
```

[↑ Back to docs](externalvector_h_docs.md)

### `const_iterator`

```
                                        const std::vector<uint32_t> &b) const {
    for (std::vector<size_t>::const_iterator i = mIndexes.begin();
   ...
```

[↑ Back to docs](externalvector_h_docs.md)

### `constructor`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `container`

```
  }
  void pop(DataType &container) {
    ++currentpointer;
```

[↑ Back to docs](externalvector_h_docs.md)

### `copy`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `could`

```
    if (newfd == NULL) {
      throw std::runtime_error("could not open temp file");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `counter`

```
    std::vector<std::vector<DataType>> buffers(howmanybuffers);
    size_t buffercounter = 0;

```

[↑ Back to docs](externalvector_h_docs.md)

### `cout`

```
          if (comparator(container, lastentry))
            std::cout << " we have a problem at counter = " << counter
                      << std::e...
```

[↑ Back to docs](externalvector_h_docs.md)

### `create`

```
    if (fd == NULL) {
      std::cerr << "Can't create a temp file" << std::endl;
      throw std::runtime_error("could not open temp file");
```

[↑ Back to docs](externalvector_h_docs.md)

### `currentpointer`

```
  std::vector<DataType> buf;
  size_t currentpointer, mEnd;
  size_t localpointer;
```

[↑ Back to docs](externalvector_h_docs.md)


## D

### `DEFAULTBLOCKSIZE`

```

  enum { DEFAULTBLOCKSIZE = 4194304, verbose = false, vverbose = false };

```

[↑ Back to docs](externalvector_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](externalvector_h_docs.md)

### `DataType`

```
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;

```

[↑ Back to docs](externalvector_h_docs.md)

### `dangerouslyfastappend`

```
  }
  void dangerouslyfastappend(const DataType &d) {
    assert(d.size() == sizeofdata);
```

[↑ Back to docs](externalvector_h_docs.md)

### `datasize`

```
  BinaryFileBuffer(FILE *f, size_t start, size_t end, CMP cmp,
                   std::vector<DataType> &Buf, size_t datasize)
      : fd(f), buf(Buf)...
```

[↑ Back to docs](externalvector_h_docs.md)

### `define`

```
#ifndef EXTERNALVECTOR_H_
#define EXTERNALVECTOR_H_
#include <vector>
```

[↑ Back to docs](externalvector_h_docs.md)

### `descriptor`

```
private:
  FILE *fd; // file descriptor
  size_t N;
```

[↑ Back to docs](externalvector_h_docs.md)

### `did`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `don`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `done`

```
    if (howmanybuffers == 1)
      return; // we are done
    // we must merge which requires a new file
```

[↑ Back to docs](externalvector_h_docs.md)


## E

### `EXTERNALVECTOR_H_`

```

#ifndef EXTERNALVECTOR_H_
#define EXTERNALVECTOR_H_
```

[↑ Back to docs](externalvector_h_docs.md)

### `Error`

```
      if (result != sizeofdata) {
        std::cerr << "Error appending to the file " << std::endl;
        break;
```

[↑ Back to docs](externalvector_h_docs.md)

### `Expected`

```
      if (howmany != sizeofdata) {
        std::cerr << " Expected to read " << sizeofdata << " but found "
                  << howmany << std::endl;
```

[↑ Back to docs](externalvector_h_docs.md)

### `else`

```
        copyAt(buffer, k);
      } else {
        loadACopy(buffer, k, size());
```

[↑ Back to docs](externalvector_h_docs.md)

### `empty`

```
  bool hasMore() { return valid; }
  bool empty() { return !valid; }

```

[↑ Back to docs](externalvector_h_docs.md)

### `end`

```
  }
  BinaryFileBuffer(FILE *f, size_t start, size_t end, CMP cmp,
                   std::vector<DataType> &Buf, size_t datasize)
```

[↑ Back to docs](externalvector_h_docs.md)

### `endif`

```

#endif /* EXTERNALVECTOR_H_ */

```

[↑ Back to docs](externalvector_h_docs.md)

### `endl`

```
    if (result != 0) {
      std::cerr << "failed to seek" << std::endl;
      throw std::runtime_error("failed to seek");
```

[↑ Back to docs](externalvector_h_docs.md)

### `enum`

```

  enum { BUFFERSIZE = 512 };
  FILE *fd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `errno`

```
      std::cerr << "Error reading from file " << std::endl;
      // cerr << strerror(errno) << std::endl;
      throw std::runtime_error("bad read");
```

[↑ Back to docs](externalvector_h_docs.md)

### `expected`

```
                  << howmany << std::endl;
        throw std::runtime_error("failed to read the number expected");
      }
```

[↑ Back to docs](externalvector_h_docs.md)

### `externalvector`

```

class externalvector {

```

[↑ Back to docs](externalvector_h_docs.md)


## F

### `FILE`

```
  enum { BUFFERSIZE = 512 };
  FILE *fd;
  std::vector<DataType> buf;
```

[↑ Back to docs](externalvector_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](externalvector_h_docs.md)

### `For`

```

namespace FastPForLib {

```

[↑ Back to docs](externalvector_h_docs.md)

### `failed`

```
    if (result != 0) {
      std::cerr << "failed to seek" << std::endl;
      throw std::runtime_error("failed to seek");
```

[↑ Back to docs](externalvector_h_docs.md)

### `false`

```
      : fd(NULL), buf(), currentpointer(0), mEnd(0), localpointer(0),
        valid(false), mCmp(CMP()), sizeofdata(0) {}

```

[↑ Back to docs](externalvector_h_docs.md)

### `fclose`

```
    }
    ::fclose(fd);
    fd = newfd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `file`

```
      return; // we are done
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)

### `first`

```
    DataType lastentry;
    bool first = true;

```

[↑ Back to docs](externalvector_h_docs.md)

### `for`

```
    }
    for (size_t k = 0; k < howmanycanIread; ++k) {
      buf[k].resize(sizeofdata);
```

[↑ Back to docs](externalvector_h_docs.md)

### `found`

```
      if (howmany != sizeofdata) {
        std::cerr << " Expected to read " << sizeofdata << " but found "
                  << howmany << std::endl;
```

[↑ Back to docs](externalvector_h_docs.md)

### `fread`

```
      buf[k].resize(sizeofdata);
      size_t howmany = fread(&(buf[k][0]), sizeof(Type), sizeofdata, fd);
      if (howmany != sizeofdata) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `from`

```
      if (result2 != sizeofdata) {
        std::cerr << "Error reading from file " << std::endl;
        throw std::runtime_error("bad read");
```

[↑ Back to docs](externalvector_h_docs.md)

### `fseek`

```
    int result =
        fseek(fd, currentpointer * sizeofdata * sizeof(Type), SEEK_SET);
    if (result != 0) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `ftell`

```
    fseek(fd, 0L, SEEK_END);
    return ftell(fd);
  }
```

[↑ Back to docs](externalvector_h_docs.md)

### `fwrite`

```

      size_t result = fwrite(&container[0], sizeof(Type), sizeofdata, newfd);
      if (result != sizeofdata) {
```

[↑ Back to docs](externalvector_h_docs.md)


## G

### `get`

```

  off_t getFileSize() {
    fseek(fd, 0L, SEEK_END);
```

[↑ Back to docs](externalvector_h_docs.md)

### `greater`

```
                        std::vector<BinaryFileBuffer<CMP>>,
                        std::greater<BinaryFileBuffer<CMP>>> pq;

```

[↑ Back to docs](externalvector_h_docs.md)


## H

### `happen`

```
    if (buffercounter != buffers.size())
      throw std::runtime_error("This should never happen.");
    if (howmanybuffers == 1)
```

[↑ Back to docs](externalvector_h_docs.md)

### `have`

```
          if (comparator(container, lastentry))
            std::cout << " we have a problem at counter = " << counter
                      << std::e...
```

[↑ Back to docs](externalvector_h_docs.md)

### `howmany`

```
    assert(currentpointer <= mEnd);
    size_t howmanycanIread = BUFFERSIZE;
    if (howmanycanIread > mEnd - currentpointer)
```

[↑ Back to docs](externalvector_h_docs.md)

### `howmanybuffers`

```

    const size_t howmanybuffers = N / BLOCKSIZE + (N % BLOCKSIZE == 0 ? 0 : 1);

```

[↑ Back to docs](externalvector_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)


## I

### `ifndef`

```

#ifndef EXTERNALVECTOR_H_
#define EXTERNALVECTOR_H_
```

[↑ Back to docs](externalvector_h_docs.md)

### `include`

```
#define EXTERNALVECTOR_H_
#include <vector>
#include <queue>
```

[↑ Back to docs](externalvector_h_docs.md)

### `indexes`

```
public:
  Cmp(std::vector<size_t> &indexes) : mIndexes(indexes) {}
  Cmp() : mIndexes() {}
```

[↑ Back to docs](externalvector_h_docs.md)

### `int`

```
public:
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;
```

[↑ Back to docs](externalvector_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](externalvector_h_docs.md)

### `Lexico`

```

// Lexico (basic)
class Cmp {
```

[↑ Back to docs](externalvector_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `lastentry`

```
    const bool bfbparanoid = false;
    DataType lastentry;
    bool first = true;
```

[↑ Back to docs](externalvector_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](externalvector_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `localpointer`

```
  size_t currentpointer, mEnd;
  size_t localpointer;
  bool valid;
```

[↑ Back to docs](externalvector_h_docs.md)


## M

### `merge`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `merged`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 g(rd());
    for (size_t k = 0; k < size(); k += BLOCKSIZE) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `must`

```
      return; // we are done
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)


## N

### `NULL`

```
  BinaryFileBuffer()
      : fd(NULL), buf(), currentpointer(0), mEnd(0), localpointer(0),
        valid(false), mCmp(CMP()), sizeofdata(0) {}
```

[↑ Back to docs](externalvector_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](externalvector_h_docs.md)

### `need`

```
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
  void shuffle(const size_t BLOCKSIZE = DEFAULTBLOCKSIZE) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `never`

```
    if (buffercounter != buffers.size())
      throw std::runtime_error("This should never happen.");
    if (howmanybuffers == 1)
```

[↑ Back to docs](externalvector_h_docs.md)

### `new`

```
      return; // we are done
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)

### `newfd`

```
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
    if (newfd == NULL) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `non`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `not`

```

  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
```

[↑ Back to docs](externalvector_h_docs.md)

### `number`

```
                  << howmany << std::endl;
        throw std::runtime_error("failed to read the number expected");
      }
```

[↑ Back to docs](externalvector_h_docs.md)


## O

### `Open`

```
    if (fd == NULL) {
      std::cerr << "no file to read from! Open the file first!" << std::endl;
      throw std::runtime_error("file not open");
```

[↑ Back to docs](externalvector_h_docs.md)

### `off_t`

```

  off_t getFileSize() {
    fseek(fd, 0L, SEEK_END);
```

[↑ Back to docs](externalvector_h_docs.md)

### `open`

```
    if (newfd == NULL) {
      throw std::runtime_error("could not open temp file");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `opening`

```
    if (vverbose)
      std::cout << "opening..." << std::endl;
    fd = tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)

### `operator`

```

  BinaryFileBuffer<CMP> &operator=(const BinaryFileBuffer<CMP> &o) {
    fd = o.fd;
```

[↑ Back to docs](externalvector_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `other`

```
  ~externalvector() {}
  externalvector(const externalvector &other)
      : fd(NULL), N(0), sizeofdata(other.sizeofdata) {
```

[↑ Back to docs](externalvector_h_docs.md)


## P

### `peek`

```

  const DataType &peek() const { return buf[localpointer]; }

```

[↑ Back to docs](externalvector_h_docs.md)

### `please`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `pop`

```
  }
  void pop(DataType &container) {
    ++currentpointer;
```

[↑ Back to docs](externalvector_h_docs.md)

### `pos`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `priority_queue`

```
  void sort(CMP &comparator, const size_t BLOCKSIZE = DEFAULTBLOCKSIZE) {
    std::priority_queue<BinaryFileBuffer<CMP>,
                        std::...
```

[↑ Back to docs](externalvector_h_docs.md)

### `private`

```

private:
};
```

[↑ Back to docs](externalvector_h_docs.md)

### `problem`

```
          if (comparator(container, lastentry))
            std::cout << " we have a problem at counter = " << counter
                      << std::e...
```

[↑ Back to docs](externalvector_h_docs.md)

### `public`

```
template <class CMP> class BinaryFileBuffer {
public:
  typedef uint32_t Type;
```

[↑ Back to docs](externalvector_h_docs.md)

### `pure`

```

  __attribute__((pure)) bool operator>(const BinaryFileBuffer<CMP> &bfb) const {
    return mCmp(bfb.peek(), this->peek());
```

[↑ Back to docs](externalvector_h_docs.md)

### `purposes`

```
  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
  // need a true shuffle.
```

[↑ Back to docs](externalvector_h_docs.md)

### `push`

```

      pq.push(bfb);
    }
```

[↑ Back to docs](externalvector_h_docs.md)


## Q

### `queue`

```
#include <vector>
#include <queue>
#include <random>
```

[↑ Back to docs](externalvector_h_docs.md)


## R

### `random`

```
#include <queue>
#include <random>
#include "common.h"
```

[↑ Back to docs](externalvector_h_docs.md)

### `random_device`

```
    std::vector<DataType> buffer;
    std::random_device rd;
    std::mt19937 g(rd());
```

[↑ Back to docs](externalvector_h_docs.md)

### `read`

```
    assert(currentpointer <= mEnd);
    size_t howmanycanIread = BUFFERSIZE;
    if (howmanycanIread > mEnd - currentpointer)
```

[↑ Back to docs](externalvector_h_docs.md)

### `reading`

```
      if (result2 != sizeofdata) {
        std::cerr << "Error reading from file " << std::endl;
        throw std::runtime_error("bad read");
```

[↑ Back to docs](externalvector_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](externalvector_h_docs.md)

### `reload`

```
    buf.reserve(BUFFERSIZE);
    reload();
  }
```

[↑ Back to docs](externalvector_h_docs.md)

### `requires`

```
      return; // we are done
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)

### `reserve`

```
        valid(true), mCmp(cmp), sizeofdata(datasize) {
    buf.reserve(BUFFERSIZE);
    reload();
```

[↑ Back to docs](externalvector_h_docs.md)

### `reset`

```

  void reset(size_t start) {
    currentpointer = start;
```

[↑ Back to docs](externalvector_h_docs.md)

### `resize`

```
    if (howmanycanIread == 0) {
      buf.resize(0);
      valid = false;
```

[↑ Back to docs](externalvector_h_docs.md)

### `responsible`

```

  // caller is responsible for calling close
  void open() {
```

[↑ Back to docs](externalvector_h_docs.md)

### `result`

```

    int result =
        fseek(fd, currentpointer * sizeofdata * sizeof(Type), SEEK_SET);
```

[↑ Back to docs](externalvector_h_docs.md)

### `result2`

```
      assert(buffer[k].size() == sizeofdata);
      size_t result2 = fread(&(buffer[k][0]), sizeof(Type), sizeofdata, fd);

```

[↑ Back to docs](externalvector_h_docs.md)

### `results`

```
    assert(d.size() == sizeofdata);
    int results = fseek(fd, 0, SEEK_END);
    if (results != 0) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `return`

```
    sizeofdata = o.sizeofdata;
    return *this;
  }
```

[↑ Back to docs](externalvector_h_docs.md)

### `rowindex`

```
    buffer.reserve(BLOCKSIZE);
    for (size_t rowindex = 0; rowindex < size(); rowindex += BLOCKSIZE) {

```

[↑ Back to docs](externalvector_h_docs.md)

### `runtime_error`

```
      std::cerr << "failed to seek" << std::endl;
      throw std::runtime_error("failed to seek");
    }
```

[↑ Back to docs](externalvector_h_docs.md)


## S

### `SEEK_END`

```
  off_t getFileSize() {
    fseek(fd, 0L, SEEK_END);
    return ftell(fd);
```

[↑ Back to docs](externalvector_h_docs.md)

### `SEEK_SET`

```
    int result =
        fseek(fd, currentpointer * sizeofdata * sizeof(Type), SEEK_SET);
    if (result != 0) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `seek`

```
    int result =
        fseek(fd, currentpointer * sizeofdata * sizeof(Type), SEEK_SET);
    if (result != 0) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `should`

```
    if (buffercounter != buffers.size())
      throw std::runtime_error("This should never happen.");
    if (howmanybuffers == 1)
```

[↑ Back to docs](externalvector_h_docs.md)

### `shuffle`

```

  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
```

[↑ Back to docs](externalvector_h_docs.md)

### `shuffles`

```

  // this is not a true shuffle, it shuffles by block,
  // blocks are *not* merged. For my purposes, I did not
```

[↑ Back to docs](externalvector_h_docs.md)

### `size`

```
  std::vector<DataType> buf;
  size_t currentpointer, mEnd;
  size_t localpointer;
```

[↑ Back to docs](externalvector_h_docs.md)

### `size_t`

```
  std::vector<DataType> buf;
  size_t currentpointer, mEnd;
  size_t localpointer;
```

[↑ Back to docs](externalvector_h_docs.md)

### `sizeof`

```
  CMP mCmp;
  size_t sizeofdata;

```

[↑ Back to docs](externalvector_h_docs.md)

### `sizeofdata`

```
  CMP mCmp;
  size_t sizeofdata;

```

[↑ Back to docs](externalvector_h_docs.md)

### `sort`

```
  template <class CMP>
  void sort(CMP &comparator, const size_t BLOCKSIZE = DEFAULTBLOCKSIZE) {
    std::priority_queue<BinaryFileBuffer<CMP>,
```

[↑ Back to docs](externalvector_h_docs.md)

### `start`

```
  }
  BinaryFileBuffer(FILE *f, size_t start, size_t end, CMP cmp,
                   std::vector<DataType> &Buf, size_t datasize)
```

[↑ Back to docs](externalvector_h_docs.md)

### `std`

```
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;

```

[↑ Back to docs](externalvector_h_docs.md)

### `strerror`

```
      std::cerr << "Error reading from file " << std::endl;
      // cerr << strerror(errno) << std::endl;
      throw std::runtime_error("bad read");
```

[↑ Back to docs](externalvector_h_docs.md)

### `swap`

```

  void swap(externalvector &o) {
    FILE *const tmpfd = fd;
```

[↑ Back to docs](externalvector_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](externalvector_h_docs.md)

### `Type`

```
public:
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;
```

[↑ Back to docs](externalvector_h_docs.md)

### `temp`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `template`

```

template <class CMP> class BinaryFileBuffer {
public:
```

[↑ Back to docs](externalvector_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](externalvector_h_docs.md)

### `things`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `this`

```
    sizeofdata = o.sizeofdata;
    return *this;
  }
```

[↑ Back to docs](externalvector_h_docs.md)

### `throw`

```
      std::cerr << "failed to seek" << std::endl;
      throw std::runtime_error("failed to seek");
    }
```

[↑ Back to docs](externalvector_h_docs.md)

### `tmpfd`

```
  void swap(externalvector &o) {
    FILE *const tmpfd = fd;
    const size_t tmpN = N;
```

[↑ Back to docs](externalvector_h_docs.md)

### `tmpfile`

```
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
    if (newfd == NULL) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `top`

```
    while (!pq.empty()) {
      bfb = pq.top();
      pq.pop();
```

[↑ Back to docs](externalvector_h_docs.md)

### `trivial`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)

### `true`

```
      : fd(f), buf(Buf), currentpointer(start), mEnd(end), localpointer(0),
        valid(true), mCmp(cmp), sizeofdata(datasize) {
    buf.reserve(BUF...
```

[↑ Back to docs](externalvector_h_docs.md)

### `typedef`

```
public:
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;
```

[↑ Back to docs](externalvector_h_docs.md)


## U

### `uint32_t`

```
public:
  typedef uint32_t Type;
  typedef std::vector<Type> DataType;
```

[↑ Back to docs](externalvector_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](externalvector_h_docs.md)

### `use`

```
    if ((other.fd != NULL) or (fd != NULL)) {
      std::cerr << "please don't use copy constructor for non-trivial things"
                << std::en...
```

[↑ Back to docs](externalvector_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)

### `valid`

```
  size_t localpointer;
  bool valid;
  CMP mCmp;
```

[↑ Back to docs](externalvector_h_docs.md)

### `vector`

```
#define EXTERNALVECTOR_H_
#include <vector>
#include <queue>
```

[↑ Back to docs](externalvector_h_docs.md)

### `verbose`

```

  enum { DEFAULTBLOCKSIZE = 4194304, verbose = false, vverbose = false };

```

[↑ Back to docs](externalvector_h_docs.md)

### `void`

```

  void reset(size_t start) {
    currentpointer = start;
```

[↑ Back to docs](externalvector_h_docs.md)

### `vverbose`

```

  enum { DEFAULTBLOCKSIZE = 4194304, verbose = false, vverbose = false };

```

[↑ Back to docs](externalvector_h_docs.md)


## W

### `which`

```
      return; // we are done
    // we must merge which requires a new file
    FILE *newfd = ::tmpfile();
```

[↑ Back to docs](externalvector_h_docs.md)

### `while`

```
    BinaryFileBuffer<CMP> bfb;
    while (!pq.empty()) {
      bfb = pq.top();
```

[↑ Back to docs](externalvector_h_docs.md)

### `write`

```

      size_t result = fwrite(&container[0], sizeof(Type), sizeofdata, newfd);
      if (result != sizeofdata) {
```

[↑ Back to docs](externalvector_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](externalvector_h_docs.md)


## Y

### `you`

```
                << std::endl;
      throw std::runtime_error("you are abusing copy constructor");
    }
```

[↑ Back to docs](externalvector_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
