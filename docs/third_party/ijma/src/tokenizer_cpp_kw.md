# Keywords Index: tokenizer.cpp

**Source:** `third_party/ijma/src/tokenizer.cpp`
**Total Keywords:** 54

---


## A

### `append`

```

    // append 0 as end of string
    buffer_[bc] = 0;
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `assign`

```

void CTypeTokenizer::assign(const char *str) {
    assert(str);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `author`

```
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## B

### `BUFFER_SIZE`

```
    unsigned int bc = ctype_->getByteCount(raw_);
    assert(bc > 0 && bc < BUFFER_SIZE);

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `brief`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `buffer`

```
CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
    memset(buffer_, 0, siz...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `buffer_`

```
    // initialize character buffer with 0
    memset(buffer_, 0, sizeof(buffer_));
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## C

### `CTypeTokenizer`

```

CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cstring>
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `char`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `character`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `characters`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `const`

```

CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cpp`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `cstring`

```
#include <cassert>
#include <cstring>

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `ctype`

```
#include "tokenizer.h"
#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `ctype_`

```

CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## E

### `encoding`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `end`

```

    // append 0 as end of string
    buffer_[bc] = 0;
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## F

### `file`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `for`

```

    for (unsigned int i = 0; i < bc; ++i)
        buffer_[i] = *(raw_ + i);
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## I

### `include`

```

#include "tokenizer.h"
#include "jma_ctype.h"
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `initialize`

```
CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
    memset(buffer_, 0, siz...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `input`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `int`

```
        return 0;
    unsigned int bc = ctype_->getByteCount(raw_);
    assert(bc > 0 && bc < BUFFER_SIZE);
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## J

### `JMA_CType`

```

CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Jiang`

```
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `Jun`

```
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `jma`

```
#include "tokenizer.h"
#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `jma_ctype`

```
#include "tokenizer.h"
#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## M

### `memset`

```
    // initialize character buffer with 0
    memset(buffer_, 0, sizeof(buffer_));
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `move`

```

    // move to next character
    raw_ += bc;
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## N

### `namespace`

```

using namespace std;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `next`

```

const char *CTypeTokenizer::next() {
    if (raw_ == 0 || *raw_ == 0)
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## R

### `raw`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `raw_`

```

CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `return`

```
    if (raw_ == 0 || *raw_ == 0)
        return 0;
    unsigned int bc = ctype_->getByteCount(raw_);
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## S

### `sequence`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `sizeof`

```
    // initialize character buffer with 0
    memset(buffer_, 0, sizeof(buffer_));
}
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `source`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `specific`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `src`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `str`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `string`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## T

### `Tokenizer`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `tokenizer`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `tokenizes`

```
/** \file source/src/tokenizer.cpp
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Jun J...
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## U

### `unsigned`

```
        return 0;
    unsigned int bc = ctype_->getByteCount(raw_);
    assert(bc > 0 && bc < BUFFER_SIZE);
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](tokenizer_cpp_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](tokenizer_cpp_docs.md)

### `void`

```

void CTypeTokenizer::assign(const char *str) {
    assert(str);
```

[↑ Back to docs](tokenizer_cpp_docs.md)


## W

### `with`

```
CTypeTokenizer::CTypeTokenizer(const JMA_CType *ctype) : ctype_(ctype), raw_(0) {
    // initialize character buffer with 0
    memset(buffer_, 0, siz...
```

[↑ Back to docs](tokenizer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
