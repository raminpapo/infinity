# Keywords Index: zwrapper.cpp

**Source:** `third_party/ijma/src/zwrapper.cpp`
**Total Keywords:** 71

---


## A

### `all`

```
bool ZWrapper::defalteInit() {
    zstrm_.zalloc = Z_NULL;
    zstrm_.zfree = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `avail_in`

```
    zstrm_.next_in = (Bytef *)source;
    zstrm_.avail_in = sourceLen;

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `avail_out`

```
        zstrm_.next_out = (Bytef *)outBuffer_;
        zstrm_.avail_out = OUT_BUFFER_SIZE;

```

[↑ Back to docs](zwrapper_cpp_docs.md)


## B

### `Bytef`

```
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
    zstrm_.next_in = (Bytef *)source;
    zstrm_.avail_in = sourceLen;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `bad`

```

        ret = ::deflate(&zstrm_, flush); // no bad return value
        assert(ret != Z_STREAM_ERROR);   // state not clobbered
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `been`

```
    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
    do {
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `bool`

```

bool ZWrapper::defalteInit() {
    zstrm_.zalloc = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `buffer`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `char`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `class`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
 *
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `clobbered`

```
        ret = ::deflate(&zstrm_, flush); // no bad return value
        assert(ret != Z_STREAM_ERROR);   // state not clobbered

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `compression`

```
    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
    do {
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `const`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `cpp`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## D

### `date`

```
 * \version 0.1
 * \date Jun 12, 2009
 */
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `deflate`

```
    if (isDeflate_)
        deflateEnd();
}
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `dest`

```

bool ZWrapper::uncompress(const char *source, unsigned int sourceLen, char *dest, unsigned int &destLen) {
    uLongf tempLen = destLen;
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## F

### `false`

```

ZWrapper::ZWrapper() : isDeflate_(false) {}

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `file`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `finish`

```
    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
    do {
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `flush`

```
    unsigned int have;
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
    zstrm_.next_in = (Bytef *)source;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `full`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## H

### `has`

```
    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
    do {
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `have`

```
    int ret;
    unsigned int have;
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## I

### `Implementation`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
 *
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `include`

```

#include "zwrapper.h"

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `input`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `int`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## J

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## N

### `namespace`

```

using namespace std;

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `next_in`

```
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
    zstrm_.next_in = (Bytef *)source;
    zstrm_.avail_in = sourceLen;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `next_out`

```
    do {
        zstrm_.next_out = (Bytef *)outBuffer_;
        zstrm_.avail_out = OUT_BUFFER_SIZE;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `not`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## O

### `OUT_BUFFER_SIZE`

```
        zstrm_.next_out = (Bytef *)outBuffer_;
        zstrm_.avail_out = OUT_BUFFER_SIZE;

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `opaque`

```
    zstrm_.zfree = Z_NULL;
    zstrm_.opaque = Z_NULL;

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `ostream`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `output`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## R

### `read`

```
    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
    do {
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `ret`

```
        isDeflate_ = true;
        return true;
    }
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `return`

```
        isDeflate_ = true;
        return true;
    }
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `run`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## S

### `source`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `state`

```
        ret = ::deflate(&zstrm_, flush); // no bad return value
        assert(ret != Z_STREAM_ERROR);   // state not clobbered

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](zwrapper_cpp_docs.md)


## T

### `true`

```
    if (::deflateInit(&zstrm_, Z_DEFAULT_COMPRESSION) == Z_OK) {
        isDeflate_ = true;
        return true;
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## U

### `uncompress`

```

bool ZWrapper::uncompress(const char *source, unsigned int sourceLen, char *dest, unsigned int &destLen) {
    uLongf tempLen = destLen;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `unsigned`

```

bool ZWrapper::deflateToStream(const char *source, unsigned int sourceLen, std::ostream &os, bool isFlush) {
    if (!isDeflate_)
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `until`

```

    // run deflate() on input until output buffer not full,
    // finish compression if all of source has been read in
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `used`

```
    } while (zstrm_.avail_out == 0);
    assert(zstrm_.avail_in == 0); // all input will be used

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](zwrapper_cpp_docs.md)


## V

### `value`

```

        ret = ::deflate(&zstrm_, flush); // no bad return value
        assert(ret != Z_STREAM_ERROR);   // state not clobbered
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 * \date Jun 12, 2009
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## W

### `while`

```
        }
    } while (zstrm_.avail_out == 0);
    assert(zstrm_.avail_in == 0); // all input will be used
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `will`

```
    } while (zstrm_.avail_out == 0);
    assert(zstrm_.avail_in == 0); // all input will be used

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `write`

```
        have = OUT_BUFFER_SIZE - zstrm_.avail_out;
        if (!os.write(outBuffer_, have)) {
            return false;
```

[↑ Back to docs](zwrapper_cpp_docs.md)


## Z

### `ZWrapper`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
 *
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_DEFAULT_COMPRESSION`

```

    if (::deflateInit(&zstrm_, Z_DEFAULT_COMPRESSION) == Z_OK) {
        isDeflate_ = true;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_FINISH`

```
    unsigned int have;
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
    zstrm_.next_in = (Bytef *)source;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_NO_FLUSH`

```
    unsigned int have;
    int flush = isFlush ? Z_FINISH : Z_NO_FLUSH;
    zstrm_.next_in = (Bytef *)source;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_NULL`

```
bool ZWrapper::defalteInit() {
    zstrm_.zalloc = Z_NULL;
    zstrm_.zfree = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_OK`

```

    if (::deflateInit(&zstrm_, Z_DEFAULT_COMPRESSION) == Z_OK) {
        isDeflate_ = true;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `Z_STREAM_ERROR`

```
        ret = ::deflate(&zstrm_, flush); // no bad return value
        assert(ret != Z_STREAM_ERROR);   // state not clobbered

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `zalloc`

```
bool ZWrapper::defalteInit() {
    zstrm_.zalloc = Z_NULL;
    zstrm_.zfree = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `zfree`

```
    zstrm_.zalloc = Z_NULL;
    zstrm_.zfree = Z_NULL;
    zstrm_.opaque = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `zlib`

```

namespace zlib {

```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `zstrm_`

```
bool ZWrapper::defalteInit() {
    zstrm_.zalloc = Z_NULL;
    zstrm_.zfree = Z_NULL;
```

[↑ Back to docs](zwrapper_cpp_docs.md)

### `zwrapper`

```
/** \file zwrapper.cpp
 * Implementation of class ZWrapper.
```

[↑ Back to docs](zwrapper_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
