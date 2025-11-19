# Keywords Index: jma_ctype.cpp

**Source:** `third_party/ijma/src/jma_ctype.cpp`
**Total Keywords:** 50

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `author`

```
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## B

### `brief`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## C

### `can`

```
        unsigned int len = getByteCount(p);
        // len can be 0
        if (!len)
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `case`

```
    switch (type) {
        case Knowledge::ENCODE_TYPE_EUCJP:
            return JMA_CType_EUCJP::instance();
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `char`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `character`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `const`

```

size_t JMA_CType::length(const char *p) const {
    size_t ret = 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `cpp`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## D

### `default`

```

        default:
            assert(false && "Unknown character encode type");
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## E

### `ENCODE_TYPE_EUCJP`

```
    switch (type) {
        case Knowledge::ENCODE_TYPE_EUCJP:
            return JMA_CType_EUCJP::instance();
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `ENCODE_TYPE_SJIS`

```

        case Knowledge::ENCODE_TYPE_SJIS:
            return JMA_CType_SJIS::instance();
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `ENCODE_TYPE_UTF8`

```

        case Knowledge::ENCODE_TYPE_UTF8:
            return JMA_CType_UTF8::instance();
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `EncodeType`

```

JMA_CType *JMA_CType::instance(Knowledge::EncodeType type) {
    switch (type) {
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `encode`

```
        default:
            assert(false && "Unknown character encode type");
            return 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## F

### `false`

```
        default:
            assert(false && "Unknown character encode type");
            return 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `file`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## G

### `gives`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## I

### `include`

```

#include "jma_ctype.h"
#include "jma_ctype_eucjp.h"
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `information`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `instance`

```

JMA_CType *JMA_CType::instance(Knowledge::EncodeType type) {
    switch (type) {
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `int`

```
    while (p) {
        unsigned int len = getByteCount(p);
        // len can be 0
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## J

### `JMA_CType`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `JMA_CType_EUCJP`

```
        case Knowledge::ENCODE_TYPE_EUCJP:
            return JMA_CType_EUCJP::instance();

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `JMA_CType_SJIS`

```
        case Knowledge::ENCODE_TYPE_SJIS:
            return JMA_CType_SJIS::instance();

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `JMA_CType_UTF8`

```
        case Knowledge::ENCODE_TYPE_UTF8:
            return JMA_CType_UTF8::instance();

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `Jiang`

```
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `Jun`

```
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `jma`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `jma_ctype`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `jma_ctype_eucjp`

```
#include "jma_ctype.h"
#include "jma_ctype_eucjp.h"
#include "jma_ctype_sjis.h"
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `jma_ctype_sjis`

```
#include "jma_ctype_eucjp.h"
#include "jma_ctype_sjis.h"
#include "jma_ctype_utf8.h"
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `jma_ctype_utf8`

```
#include "jma_ctype_sjis.h"
#include "jma_ctype_utf8.h"

```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## K

### `Knowledge`

```

JMA_CType *JMA_CType::instance(Knowledge::EncodeType type) {
    switch (type) {
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## L

### `len`

```

size_t JMA_CType::length(const char *p) const {
    size_t ret = 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `length`

```

size_t JMA_CType::length(const char *p) const {
    size_t ret = 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## N

### `namespace`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## R

### `ret`

```
        case Knowledge::ENCODE_TYPE_EUCJP:
            return JMA_CType_EUCJP::instance();

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `return`

```
        case Knowledge::ENCODE_TYPE_EUCJP:
            return JMA_CType_EUCJP::instance();

```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## S

### `size_t`

```

size_t JMA_CType::length(const char *p) const {
    size_t ret = 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `switch`

```
JMA_CType *JMA_CType::instance(Knowledge::EncodeType type) {
    switch (type) {
        case Knowledge::ENCODE_TYPE_EUCJP:
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## T

### `the`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
 * \author Jun Jiang
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `type`

```
/** \file jma_ctype.cpp
 * \brief JMA_CType gives the character type information.
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## U

### `Unknown`

```
        default:
            assert(false && "Unknown character encode type");
            return 0;
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `unsigned`

```
    while (p) {
        unsigned int len = getByteCount(p);
        // len can be 0
```

[↑ Back to docs](jma_ctype_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


## W

### `while`

```
    size_t ret = 0;
    while (p) {
        unsigned int len = getByteCount(p);
```

[↑ Back to docs](jma_ctype_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
