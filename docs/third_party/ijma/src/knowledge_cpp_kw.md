# Keywords Index: knowledge.cpp

**Source:** `third_party/ijma/src/knowledge.cpp`
**Total Keywords:** 64

---


## A

### `alphabets`

```
/**
 * Get a string in lower alphabets.
 * \param s the original string
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <string>
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>
#include <string>
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `char`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `character`

```

    // unknown character encoding type
    return Knowledge::ENCODE_TYPE_NUM;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `class`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
 *
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `const`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `converted`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `cpp`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
```

[↑ Back to docs](knowledge_cpp_docs.md)


## E

### `ENCODE_TYPE_EUCJP`

```
    if (lower == "euc-jp" || lower == "eucjp") {
        return Knowledge::ENCODE_TYPE_EUCJP;
    } else if (lower == "shift-jis" || lower == "sjis") ...
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `ENCODE_TYPE_NUM`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `ENCODE_TYPE_SJIS`

```
    } else if (lower == "shift-jis" || lower == "sjis") {
        return Knowledge::ENCODE_TYPE_SJIS;
    } else if (lower == "utf-8" || lower == "utf...
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `ENCODE_TYPE_STR`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `ENCODE_TYPE_UTF8`

```
    } else if (lower == "utf-8" || lower == "utf8") {
        return Knowledge::ENCODE_TYPE_UTF8;
    }
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `EUC`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `EncodeType`

```

Knowledge::EncodeType Knowledge::getEncodeType() const { return encodeType_; }

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `each`

```
namespace {
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `else`

```
        return Knowledge::ENCODE_TYPE_EUCJP;
    } else if (lower == "shift-jis" || lower == "sjis") {
        return Knowledge::ENCODE_TYPE_SJIS;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `encoding`

```
namespace {
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `euc`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `eucjp`

```
    string lower = toLower(encodeStr);
    if (lower == "euc-jp" || lower == "eucjp") {
        return Knowledge::ENCODE_TYPE_EUCJP;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `example`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)


## F

### `For`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `file`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `for`

```
    string str(s);
    for (size_t i = 0; i < str.size(); ++i) {
        char c = str[i];
```

[↑ Back to docs](knowledge_cpp_docs.md)


## G

### `Get`

```
/**
 * Get a string in lower alphabets.
 * \param s the original string
```

[↑ Back to docs](knowledge_cpp_docs.md)


## I

### `Implementation`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
 *
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `include`

```

#include "knowledge.h"

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `input`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)


## J

### `JIS`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `jis`

```
        return Knowledge::ENCODE_TYPE_EUCJP;
    } else if (lower == "shift-jis" || lower == "sjis") {
        return Knowledge::ENCODE_TYPE_SJIS;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `jma`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)


## K

### `Knowledge`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
 *
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `knowledge`

```
/** \file knowledge.cpp
 * Implementation of class Knowledge.
```

[↑ Back to docs](knowledge_cpp_docs.md)


## L

### `lower`

```
/**
 * Get a string in lower alphabets.
 * \param s the original string
```

[↑ Back to docs](knowledge_cpp_docs.md)


## N

### `namespace`

```

using namespace std;

```

[↑ Back to docs](knowledge_cpp_docs.md)


## O

### `original`

```
 * Get a string in lower alphabets.
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is ret...
```

[↑ Back to docs](knowledge_cpp_docs.md)


## P

### `param`

```
 * Get a string in lower alphabets.
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is ret...
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `push_back`

```

    userDictNames_.push_back(UserDictFileType(fileName, type));
}
```

[↑ Back to docs](knowledge_cpp_docs.md)


## R

### `return`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `returned`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)


## S

### `SHIFT`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `shift`

```
        return Knowledge::ENCODE_TYPE_EUCJP;
    } else if (lower == "shift-jis" || lower == "sjis") {
        return Knowledge::ENCODE_TYPE_SJIS;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `size`

```
    string str(s);
    for (size_t i = 0; i < str.size(); ++i) {
        char c = str[i];
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `size_t`

```
    string str(s);
    for (size_t i = 0; i < str.size(); ++i) {
        char c = str[i];
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `sjis`

```
        return Knowledge::ENCODE_TYPE_EUCJP;
    } else if (lower == "shift-jis" || lower == "sjis") {
        return Knowledge::ENCODE_TYPE_SJIS;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `str`

```
#include <cassert>
#include <string>

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `string`

```
#include <cassert>
#include <string>

```

[↑ Back to docs](knowledge_cpp_docs.md)


## T

### `the`

```
namespace {
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `type`

```
namespace {
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};
```

[↑ Back to docs](knowledge_cpp_docs.md)


## U

### `UTF`

```
/** the string of each encoding type */
const char *ENCODE_TYPE_STR[jma::Knowledge::ENCODE_TYPE_NUM] = {"EUC-JP", "SHIFT-JIS", "UTF-8"};

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `UserDictFileType`

```

    userDictNames_.push_back(UserDictFileType(fileName, type));
}
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `unknown`

```

    // unknown character encoding type
    return Knowledge::ENCODE_TYPE_NUM;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](knowledge_cpp_docs.md)

### `utf`

```
        return Knowledge::ENCODE_TYPE_SJIS;
    } else if (lower == "utf-8" || lower == "utf8") {
        return Knowledge::ENCODE_TYPE_UTF8;
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `utf8`

```
        return Knowledge::ENCODE_TYPE_SJIS;
    } else if (lower == "utf-8" || lower == "utf8") {
        return Knowledge::ENCODE_TYPE_UTF8;
```

[↑ Back to docs](knowledge_cpp_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `void`

```

void Knowledge::setSystemDict(const char *dirPath) {
    assert(dirPath);
```

[↑ Back to docs](knowledge_cpp_docs.md)


## W

### `when`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)

### `with`

```
 * \param s the original string
 * \return the converted string with lower alphabets. For example, "euc-jp" is returned when "EUC-JP" is input.
 */
```

[↑ Back to docs](knowledge_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
