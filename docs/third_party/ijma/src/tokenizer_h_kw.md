# Keywords Index: tokenizer.h

**Source:** `third_party/ijma/src/tokenizer.h`
**Total Keywords:** 87

---


## A

### `afterward`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `assign`

```
 * // set the raw input string
 * tokenizer.assign("...");
 *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `attention`

```
     * \param str pointer to the raw input string
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e To...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `author`

```
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Vernkin
 * \version 0.1
```

[↑ Back to docs](tokenizer_h_docs.md)


## B

### `BUFFER_SIZE`

```
    /** size for character buffer of \e next() */
    enum { BUFFER_SIZE = 5 };

```

[↑ Back to docs](tokenizer_h_docs.md)

### `below`

```
 * Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `brief`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `buffer`

```

    /** size for character buffer of \e next() */
    enum { BUFFER_SIZE = 5 };
```

[↑ Back to docs](tokenizer_h_docs.md)

### `buffer_`

```
    /** character buffer for \e next() */
    char buffer_[BUFFER_SIZE];
};
```

[↑ Back to docs](tokenizer_h_docs.md)


## C

### `CTypeTokenizer`

```
 */
class CTypeTokenizer {
public:
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `caller`

```
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `calling`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `char`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `character`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `characters`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `class`

```

class JMA_CType;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `const`

```
 * // get each character
 * for(const char* p=tokenizer.next(); p; p=tokenizer.next())
 * {
```

[↑ Back to docs](tokenizer_h_docs.md)

### `construct`

```
    /*
     * construct with assign with initial string
     *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `copy`

```
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `cout`

```
 *      // print the character
 *      cout << p << endl;
 * }
```

[↑ Back to docs](tokenizer_h_docs.md)

### `create`

```
 *
 * // create instance of encoding type
 * JMA_CType* ctype = JMA_CType_EUCJP::instance();
```

[↑ Back to docs](tokenizer_h_docs.md)

### `ctype`

```

#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_h_docs.md)

### `ctype_`

```
     */
    const JMA_CType *getCType() const { return ctype_; }

```

[↑ Back to docs](tokenizer_h_docs.md)


## D

### `define`

```
#ifndef JMA_TOKENIZER_H
#define JMA_TOKENIZER_H

```

[↑ Back to docs](tokenizer_h_docs.md)

### `doesn`

```
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
...
```

[↑ Back to docs](tokenizer_h_docs.md)


## E

### `each`

```
 *
 * // get each character
 * for(const char* p=tokenizer.next(); p; p=tokenizer.next())
```

[↑ Back to docs](tokenizer_h_docs.md)

### `encoded`

```
     * \param str pointer to the raw input string
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e To...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `encoding`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `endif`

```

#endif // JMA_TOKENIZER_H

```

[↑ Back to docs](tokenizer_h_docs.md)

### `endl`

```
 *      // print the character
 *      cout << p << endl;
 * }
```

[↑ Back to docs](tokenizer_h_docs.md)

### `ensure`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `enum`

```
    /** size for character buffer of \e next() */
    enum { BUFFER_SIZE = 5 };

```

[↑ Back to docs](tokenizer_h_docs.md)


## F

### `file`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_h_docs.md)

### `for`

```
 * // get each character
 * for(const char* p=tokenizer.next(); p; p=tokenizer.next())
 * {
```

[↑ Back to docs](tokenizer_h_docs.md)


## G

### `Get`

```
    /**
     * Get the reference to the specific character encoding
     *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `get`

```
 *
 * // get each character
 * for(const char* p=tokenizer.next(); p; p=tokenizer.next())
```

[↑ Back to docs](tokenizer_h_docs.md)


## I

### `ifndef`

```

#ifndef JMA_TOKENIZER_H
#define JMA_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `include`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_h_docs.md)

### `initial`

```
    /*
     * construct with assign with initial string
     *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `input`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `instance`

```
 *
 * // create instance of encoding type
 * JMA_CType* ctype = JMA_CType_EUCJP::instance();
```

[↑ Back to docs](tokenizer_h_docs.md)


## J

### `JMA_CType`

```

class JMA_CType;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `JMA_CType_EUCJP`

```
 * // create instance of encoding type
 * JMA_CType* ctype = JMA_CType_EUCJP::instance();
 *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `JMA_TOKENIZER_H`

```

#ifndef JMA_TOKENIZER_H
#define JMA_TOKENIZER_H
```

[↑ Back to docs](tokenizer_h_docs.md)

### `jma`

```

#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_h_docs.md)

### `jma_ctype`

```

#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_h_docs.md)


## L

### `left`

```
     * \return pointer to the next character
     * \attention 0 is returned if there is no character left.
     */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `life`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `like`

```
 * Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](tokenizer_h_docs.md)


## M

### `make`

```
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `must`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)


## N

### `namespace`

```

namespace jma {

```

[↑ Back to docs](tokenizer_h_docs.md)

### `next`

```
 * // get each character
 * for(const char* p=tokenizer.next(); p; p=tokenizer.next())
 * {
```

[↑ Back to docs](tokenizer_h_docs.md)


## P

### `param`

```
     *
     * \param ctype reference to the specific character encoding
     */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `pointer`

```
     * Set a raw input string.
     * \param str pointer to the raw input string
     * \attention The raw input string should be encoded in \e ctype ...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `print`

```
 * {
 *      // print the character
 *      cout << p << endl;
```

[↑ Back to docs](tokenizer_h_docs.md)

### `private`

```

private:
    /** character encoding */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `public`

```
class CTypeTokenizer {
public:
    /**
```

[↑ Back to docs](tokenizer_h_docs.md)


## R

### `raw`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `raw_`

```
    /** raw string */
    const char *raw_;

```

[↑ Back to docs](tokenizer_h_docs.md)

### `reference`

```
     *
     * \param ctype reference to the specific character encoding
     */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `return`

```
     *
     * \return reference to the specific character encoding
     */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `returned`

```
     * \return pointer to the next character
     * \attention 0 is returned if there is no character left.
     */
```

[↑ Back to docs](tokenizer_h_docs.md)


## S

### `Set`

```
    /**
     * Set a raw input string.
     * \param str pointer to the raw input string
```

[↑ Back to docs](tokenizer_h_docs.md)

### `sequence`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `set`

```
 *
 * // set the raw input string
 * tokenizer.assign("...");
```

[↑ Back to docs](tokenizer_h_docs.md)

### `should`

```
     * \param str pointer to the raw input string
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e To...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `size`

```

    /** size for character buffer of \e next() */
    enum { BUFFER_SIZE = 5 };
```

[↑ Back to docs](tokenizer_h_docs.md)

### `source`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_h_docs.md)

### `specific`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `str`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `string`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)


## T

### `The`

```
     * \param str pointer to the raw input string
     * \attention The raw input string should be encoded in \e ctype of
     * Constructor. As \e To...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Tokenizer`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `Typically`

```
 * Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `the`

```
 * Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](tokenizer_h_docs.md)

### `there`

```
     * \return pointer to the next character
     * \attention 0 is returned if there is no character left.
     */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `time`

```
     * Constructor. As \e Tokenizer doesn't make a copy of \e str, the caller
     * must ensure the life time of \e str in the calling of \e next() a...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `tokenizer`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
```

[↑ Back to docs](tokenizer_h_docs.md)

### `tokenizes`

```
/** \file source/include/tokenizer.h
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Ver...
```

[↑ Back to docs](tokenizer_h_docs.md)

### `type`

```

#include "jma_ctype.h"

```

[↑ Back to docs](tokenizer_h_docs.md)


## U

### `usage`

```
 * Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](tokenizer_h_docs.md)


## V

### `Vernkin`

```
 * \brief Tokenizer tokenizes a raw input string in specific encoding to a sequence of characters.
 * \author Vernkin
 * \version 0.1
```

[↑ Back to docs](tokenizer_h_docs.md)

### `version`

```
 * \author Vernkin
 * \version 0.1
 */
```

[↑ Back to docs](tokenizer_h_docs.md)

### `void`

```
     */
    void assign(const char *str);

```

[↑ Back to docs](tokenizer_h_docs.md)


## W

### `with`

```
    /*
     * construct with assign with initial string
     *
```

[↑ Back to docs](tokenizer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
