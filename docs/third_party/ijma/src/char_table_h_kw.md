# Keywords Index: char_table.h

**Source:** `third_party/ijma/src/char_table.h`
**Total Keywords:** 90

---


## A

### `already`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `another`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `attention`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_h_docs.md)


## B

### `before`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `between`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `bool`

```
     */
    bool loadConfig(const char *fileName, MeCab::Iconv &iconv);

```

[↑ Back to docs](char_table_h_docs.md)


## C

### `CharMap`

```
    /** type of mapping between characters */
    typedef std::map<std::string, std::string> CharMap;

```

[↑ Back to docs](char_table_h_docs.md)

### `CharTable`

```
/** \file char_table.h
 * Definition of class CharTable.
 *
```

[↑ Back to docs](char_table_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](char_table_h_docs.md)

### `Convert`

```
    /**
     * Convert character to the right type, other character not in the left type is returned as 0.
     * \param str the character string
```

[↑ Back to docs](char_table_h_docs.md)

### `called`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `char`

```
/** \file char_table.h
 * Definition of class CharTable.
```

[↑ Back to docs](char_table_h_docs.md)

### `char_table`

```
/** \file char_table.h
 * Definition of class CharTable.
```

[↑ Back to docs](char_table_h_docs.md)

### `character`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `characters`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `class`

```
/** \file char_table.h
 * Definition of class CharTable.
 *
```

[↑ Back to docs](char_table_h_docs.md)

### `configuration`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `const`

```
     */
    bool loadConfig(const char *fileName, MeCab::Iconv &iconv);

```

[↑ Back to docs](char_table_h_docs.md)

### `contains`

```
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one type to a...
```

[↑ Back to docs](char_table_h_docs.md)

### `convert`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)


## D

### `Definition`

```
/** \file char_table.h
 * Definition of class CharTable.
 *
```

[↑ Back to docs](char_table_h_docs.md)

### `def`

```

#ifndef JMA_CHAR_TABLE_H
#define JMA_CHAR_TABLE_H
```

[↑ Back to docs](char_table_h_docs.md)

### `define`

```
#ifndef JMA_CHAR_TABLE_H
#define JMA_CHAR_TABLE_H

```

[↑ Back to docs](char_table_h_docs.md)


## E

### `EncodeType`

```

#include "knowledge.h" // Knowledge::EncodeType

```

[↑ Back to docs](char_table_h_docs.md)

### `encoding`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)

### `endif`

```

#endif // JMA_CHAR_TABLE_H

```

[↑ Back to docs](char_table_h_docs.md)

### `equivalent`

```
     * \param str the character string
     * \return if \e str is in the left type, its right type equivalent is returned, otherwise 0 is returned
  ...
```

[↑ Back to docs](char_table_h_docs.md)


## F

### `fail`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](char_table_h_docs.md)

### `false`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](char_table_h_docs.md)

### `file`

```
/** \file char_table.h
 * Definition of class CharTable.
```

[↑ Back to docs](char_table_h_docs.md)

### `for`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `format`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `from`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `function`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)


## I

### `Iconv`

```
namespace MeCab {
class Iconv;
} // namespace MeCab
```

[↑ Back to docs](char_table_h_docs.md)

### `iconv`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)

### `ifndef`

```

#ifndef JMA_CHAR_TABLE_H
#define JMA_CHAR_TABLE_H
```

[↑ Back to docs](char_table_h_docs.md)

### `include`

```

#include "knowledge.h" // Knowledge::EncodeType

```

[↑ Back to docs](char_table_h_docs.md)

### `input`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)

### `is`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `its`

```
     * \param str the character string
     * \return if \e str is in the left type, its right type equivalent is returned, otherwise 0 is returned
  ...
```

[↑ Back to docs](char_table_h_docs.md)


## J

### `JMA_CHAR_TABLE_H`

```

#ifndef JMA_CHAR_TABLE_H
#define JMA_CHAR_TABLE_H
```

[↑ Back to docs](char_table_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](char_table_h_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](char_table_h_docs.md)


## K

### `Knowledge`

```

#include "knowledge.h" // Knowledge::EncodeType

```

[↑ Back to docs](char_table_h_docs.md)

### `kana`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `knowledge`

```

#include "knowledge.h" // Knowledge::EncodeType

```

[↑ Back to docs](char_table_h_docs.md)


## L

### `LeftType`

```
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one type to a...
```

[↑ Back to docs](char_table_h_docs.md)

### `Load`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `left`

```
    /**
     * Convert character to the right type, other character not in the left type is returned as 0.
     * \param str the character string
```

[↑ Back to docs](char_table_h_docs.md)

### `loaded`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)


## M

### `MeCab`

```

namespace MeCab {
class Iconv;
```

[↑ Back to docs](char_table_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](char_table_h_docs.md)

### `mapping`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)


## N

### `name`

```

namespace MeCab {
class Iconv;
```

[↑ Back to docs](char_table_h_docs.md)

### `namespace`

```

namespace MeCab {
class Iconv;
```

[↑ Back to docs](char_table_h_docs.md)

### `not`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)


## O

### `one`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `other`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `otherwise`

```
     * \param str the character string
     * \return if \e str is in the left type, its right type equivalent is returned, otherwise 0 is returned
  ...
```

[↑ Back to docs](char_table_h_docs.md)


## P

### `param`

```
     * This file contains the mapping table between one type to another, which format is "LeftType RightType".
     * \param fileName the file name
  ...
```

[↑ Back to docs](char_table_h_docs.md)

### `previously`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `private`

```

private:
    /** type of mapping between characters */
```

[↑ Back to docs](char_table_h_docs.md)

### `public`

```
class CharTable {
public:
    /**
```

[↑ Back to docs](char_table_h_docs.md)


## R

### `RightType`

```
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one type to a...
```

[↑ Back to docs](char_table_h_docs.md)

### `removed`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `return`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](char_table_h_docs.md)

### `returned`

```
    /**
     * Convert character to the right type, other character not in the left type is returned as 0.
     * \param str the character string
```

[↑ Back to docs](char_table_h_docs.md)

### `right`

```
    /**
     * Convert character to the right type, other character not in the left type is returned as 0.
     * \param str the character string
```

[↑ Back to docs](char_table_h_docs.md)

### `run`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)


## S

### `std`

```
    /** type of mapping between characters */
    typedef std::map<std::string, std::string> CharMap;

```

[↑ Back to docs](char_table_h_docs.md)

### `stores`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `str`

```
#include <map>
#include <string>

```

[↑ Back to docs](char_table_h_docs.md)

### `string`

```
#include <map>
#include <string>

```

[↑ Back to docs](char_table_h_docs.md)

### `success`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](char_table_h_docs.md)

### `such`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)


## T

### `This`

```
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one type to a...
```

[↑ Back to docs](char_table_h_docs.md)

### `table`

```
/** \file char_table.h
 * Definition of class CharTable.
```

[↑ Back to docs](char_table_h_docs.md)

### `text`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `the`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `this`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)

### `time`

```
     * \param fileName the file name
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for s...
```

[↑ Back to docs](char_table_h_docs.md)

### `true`

```
     * \param iconv to convert the input file's encoding type to run time encoding type
     * \return true for success, false for fail
     * \attent...
```

[↑ Back to docs](char_table_h_docs.md)

### `type`

```
/**
 * CharTable stores the mapping table between characters from one type to another.
 */
```

[↑ Back to docs](char_table_h_docs.md)

### `typedef`

```
    /** type of mapping between characters */
    typedef std::map<std::string, std::string> CharMap;

```

[↑ Back to docs](char_table_h_docs.md)


## V

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](char_table_h_docs.md)


## W

### `which`

```
    /**
     * Load the configuration file, such as "map-kana.def", which is in text format.
     * This file contains the mapping table between one t...
```

[↑ Back to docs](char_table_h_docs.md)

### `would`

```
     * \return true for success, false for fail
     * \attention if this function is already called before, the table previously loaded would be remo...
```

[↑ Back to docs](char_table_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
