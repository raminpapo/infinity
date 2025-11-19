# Keywords Index: jma_ctype_utf8.cpp

**Source:** `third_party/ijma/src/jma_ctype_utf8.cpp`
**Total Keywords:** 125

---


## A

### `ASCII`

```
            else
                result = 1; // ASCII

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `above`

```
                printByte(cerr, first);
                cerr << ", it is a start of 4-byte sequence, but its code point is above 0x10FFFF." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `accessible`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `are`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <iostream>
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `available`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## B

### `base`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `below`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `binary`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `bit`

```
/**
 * Get the number of the continuous bit 1 in the head of byte \e b.
 * \param b the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `bits`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `bool`

```

bool JMA_CType_UTF8::isSpace(const char *p) const {
    assert(p);
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `break`

```
        if ((b & mask) == 0)
            break;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `but`

```
                printByte(cerr, first);
                cerr << ", it is a start of 2-byte sequence, but its code point is less than 0x80." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `byte`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `bytes`

```
        case 4:
            // check the subsequent bytes
            for (unsigned int i = 1; i < bitCount; ++i) {
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## C

### `Char`

```
 *
 * Char. number range  |        UTF-8 octet sequence
 *    (hexadecimal)    |              (binary)
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `case`

```
    switch (bitCount) {
        case 0:
            if (first == 0)
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <iostream>
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `cerr`

```
        case 1:
            cerr << "invalid byte: ";
            printByte(cerr, first);
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `char`

```
 */
void printByte(ostream &stream, unsigned char byte) { stream << hex << showbase << static_cast<unsigned int>(byte) << dec; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `character`

```
/**
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `characters`

```
/**
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `check`

```
        case 2:
            // check the first byte in 2-byte sequence
            if (first == 0xC0 || first == 0xC1) {
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `class`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
 *
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `code`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `const`

```
 */
unsigned int JMA_CType_UTF8::getByteCount(const char *p) const {
    assert(p);
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `continuous`

```
/**
 * Get the number of the continuous bit 1 in the head of byte \e b.
 * \param b the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `could`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `count`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `cpp`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## D

### `dec`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `default`

```

        default:
            cerr << "invalid byte: ";
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `defined`

```
            printByte(cerr, first);
            cerr << ", it is not defined in a multi-byte sequnce of UTF-8." << endl;
            result = 1; // ig...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `different`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## E

### `else`

```
                result = 0; // NULL
            else
                result = 1; // ASCII
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `encoded`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `encoding`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `endl`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `example`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## F

### `FFFF`

```
/**
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `For`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `false`

```

    return false;
}
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `file`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `first`

```
    const unsigned char *uc = (const unsigned char *)p; // byte sequence
    const unsigned char first = uc[0];                  // the first byte
   ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `followed`

```
                    printByte(cerr, first);
                    cerr << ", it is followed by the " << i << "th byte: ";
                    printByte(...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `for`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `form`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `format`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `fourth`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `from`

```
/**
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `full`

```
    if (getByteCount(p) == 3) {
        if ((uc[0] == 0xE3 && uc[1] == 0x80 && uc[2] == 0x80)     // UTF-8 full-width space
            || (uc[0] == 0...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## G

### `Get`

```
/**
 * Get the number of the continuous bit 1 in the head of byte \e b.
 * \param b the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## H

### `head`

```
/**
 * Get the number of the continuous bit 1 in the head of byte \e b.
 * \param b the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `hex`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `hexadecimal`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## I

### `Implementation`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
 *
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `ignore`

```
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << endl;
            result = 1; // ignor...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `include`

```

#include "jma_ctype_utf8.h"

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `indicates`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `instance`

```

JMA_CType_UTF8 *JMA_CType_UTF8::instance() { return new JMA_CType_UTF8; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `int`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `invalid`

```
        case 1:
            cerr << "invalid byte: ";
            printByte(cerr, first);
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `iostream`

```
#include <cassert>
#include <iostream>

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `isspace`

```
    if (uc[0] < 0x80)
        return isspace(uc[0]); // check by std library

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `its`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## J

### `JMA_CType_UTF8`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
 *
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `jma`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `jma_ctype_utf8`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## L

### `less`

```
                printByte(cerr, first);
                cerr << ", it is a start of 2-byte sequence, but its code point is less than 0x80." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `letter`

```
 * The table below summarizes the format of these different octet types.
 * The letter x indicates bits available for encoding bits of the
 * characte...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `library`

```
    if (uc[0] < 0x80)
        return isspace(uc[0]); // check by std library

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## M

### `mark`

```
        if ((uc[0] == 0xE3 && uc[1] == 0x80 && uc[2] == 0x80)     // UTF-8 full-width space
            || (uc[0] == 0xEF && uc[1] == 0xBB && uc[2] ==...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `mask`

```

    for (unsigned char mask = 0x80; mask > 0; mask >>= 1) {
        if ((b & mask) == 0)
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `multi`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## N

### `NULL`

```
            if (first == 0)
                result = 0; // NULL
            else
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `new`

```

JMA_CType_UTF8 *JMA_CType_UTF8::instance() { return new JMA_CType_UTF8; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `not`

```
            printByte(cerr, first);
            cerr << ", it is not defined in a multi-byte sequnce of UTF-8." << endl;
            result = 1; // ig...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `number`

```
/**
 * Get the number of the continuous bit 1 in the head of byte \e b.
 * \param b the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## O

### `octet`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `octets`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `only`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `order`

```
        if ((uc[0] == 0xE3 && uc[1] == 0x80 && uc[2] == 0x80)     // UTF-8 full-width space
            || (uc[0] == 0xEF && uc[1] == 0xBB && uc[2] ==...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `ostream`

```
#include <cassert>
#include <iostream>

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `output`

```
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
 * \param byte the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## P

### `Print`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `param`

```
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
 * \param byte the byte value
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `point`

```
                printByte(cerr, first);
                cerr << ", it is a start of 2-byte sequence, but its code point is less than 0x80." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## R

### `range`

```
/**
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `result`

```
unsigned int countBitOne(unsigned char b) {
    unsigned int result = 0;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `return`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## S

### `second`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `sequence`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `sequences`

```
 * In UTF-8, characters from the U+0000..U+10FFFF range (the UTF-16
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table be...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `sequnce`

```
                    printByte(cerr, uc[i]);
                    cerr << " in a multi-byte sequnce of UTF-8." << endl;
                    result = 1; ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `showbase`

```
 */
void printByte(ostream &stream, unsigned char byte) { stream << hex << showbase << static_cast<unsigned int>(byte) << dec; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `space`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `start`

```
                printByte(cerr, first);
                cerr << ", it is a start of 2-byte sequence, but its code point is less than 0x80." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `static_cast`

```
 */
void printByte(ostream &stream, unsigned char byte) { stream << hex << showbase << static_cast<unsigned int>(byte) << dec; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `stream`

```
#include <cassert>
#include <iostream>

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `subsequent`

```
        case 4:
            // check the subsequent bytes
            for (unsigned int i = 1; i < bitCount; ++i) {
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `summarizes`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `switch`

```

    switch (bitCount) {
        case 0:
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## T

### `The`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `table`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `than`

```
                printByte(cerr, first);
                cerr << ", it is a start of 2-byte sequence, but its code point is less than 0x80." << endl;
 ...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `the`

```
/**
 * Print the \e byte to \e stream in hexadecimal base.
 * \param stream the stream to output
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `these`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `third`

```
            printByte(cerr, first);
            cerr << ", it could only be the second, third or fourth byte of a multi-byte sequence of UTF-8." << en...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `true`

```
            || (uc[0] == 0xEF && uc[1] == 0xBB && uc[2] == 0xBF)) // UTF-8 byte-order mark
            return true;
    }
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `types`

```
 * accessible range) are encoded using sequences of 1 to 4 octets.
 * The table below summarizes the format of these different octet types.
 * The let...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## U

### `UTF`

```
/** \file jma_ctype_utf8.cpp
 * Implementation of class JMA_CType_UTF8.
 *
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `unsigned`

```
 */
void printByte(ostream &stream, unsigned char byte) { stream << hex << showbase << static_cast<unsigned int>(byte) << dec; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## V

### `value`

```
 * \param stream the stream to output
 * \param byte the byte value
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `void`

```
 */
void printByte(ostream &stream, unsigned char byte) { stream << hex << showbase << static_cast<unsigned int>(byte) << dec; }

```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


## W

### `when`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `width`

```
    if (getByteCount(p) == 3) {
        if ((uc[0] == 0xE3 && uc[1] == 0x80 && uc[2] == 0x80)     // UTF-8 full-width space
            || (uc[0] == 0...
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)

### `would`

```
 * \param b the byte value
 * \return the count number. For example, the return value would be 2 when \e b is 11011010 in binary form.
 */
```

[↑ Back to docs](jma_ctype_utf8_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
