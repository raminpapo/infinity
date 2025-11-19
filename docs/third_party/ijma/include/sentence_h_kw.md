# Keywords Index: sentence.h

**Source:** `third_party/ijma/include/sentence.h`
**Total Keywords:** 117

---


## A

### `Add`

```
    /**
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this param...
```

[↑ Back to docs](sentence_h_docs.md)

### `After`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)

### `Analyzer`

```
 *
 * Analyzer* analyzer = ...;
 * analyzer->runWithSentence(s);
```

[↑ Back to docs](sentence_h_docs.md)

### `analysis`

```
/**
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](sentence_h_docs.md)

### `analyzer`

```
 *
 * Analyzer* analyzer = ...;
 * analyzer->runWithSentence(s);
```

[↑ Back to docs](sentence_h_docs.md)

### `and`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `are`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `attention`

```
     * \param pString value of the raw string
     * \attention the previous analysis results will be removed.
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_h_docs.md)

### `available`

```
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code of part-of-speech ta...
```

[↑ Back to docs](sentence_h_docs.md)


## B

### `base`

```
    /**
     * the base form string value.
     * As an example in Japanese, "来る" is the base form of lexicon "来".
```

[↑ Back to docs](sentence_h_docs.md)

### `below`

```
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `best`

```
 *
 * // get n-best results
 * for(int i=0; i<s.getListSize(); ++i)
```

[↑ Back to docs](sentence_h_docs.md)


## C

### `Constructor`

```
    /**
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
```

[↑ Back to docs](sentence_h_docs.md)

### `call`

```
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `candidate`

```
    /**
     * Get the number of candidates of morphological analysis result.
     * \return the number of candidates
```

[↑ Back to docs](sentence_h_docs.md)

### `candidates`

```
    /**
     * Get the number of candidates of morphological analysis result.
     * \return the number of candidates
```

[↑ Back to docs](sentence_h_docs.md)

### `candidates_`

```
     * \param morphemeList the candidate result. After this function call, this parameter content would be cleared as its original content is swapped
...
```

[↑ Back to docs](sentence_h_docs.md)

### `char`

```
 *      {
 *          const char* pLexicon = s.getLexicon(i, j);
 *          const char* strPOS = s.getStrPOS(i, j);
```

[↑ Back to docs](sentence_h_docs.md)

### `class`

```
/** \file sentence.h
 * Definition of class Sentence.
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `cleared`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)

### `code`

```

    /** the index code of part-of-speech tag */
    int posCode_;
```

[↑ Back to docs](sentence_h_docs.md)

### `const`

```
     */
    Morpheme(const std::string &lexicon,
             int posCode,
```

[↑ Back to docs](sentence_h_docs.md)

### `content`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)


## D

### `Default`

```
    /**
     * Default Constructor
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `Definition`

```
/** \file sentence.h
 * Definition of class Sentence.
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `define`

```
#ifndef JMA_SENTENCE_H
#define JMA_SENTENCE_H

```

[↑ Back to docs](sentence_h_docs.md)

### `double`

```
 *      }
 *      double score = s.getScore(i);
 *      ...
```

[↑ Back to docs](sentence_h_docs.md)


## E

### `empty`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `endcode`

```
 * ...
 * \endcode
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `endif`

```

#endif // JMA_SENTENCE_H

```

[↑ Back to docs](sentence_h_docs.md)

### `example`

```
     * the base form string value.
     * As an example in Japanese, "来る" is the base form of lexicon "来".
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `exists`

```
     * \param nIdx morpheme index
     * \return reading form string, if no reading form exists, empty string "" is returned
     */
```

[↑ Back to docs](sentence_h_docs.md)


## F

### `For`

```
     */
    std::string baseForm_;

```

[↑ Back to docs](sentence_h_docs.md)

### `file`

```
/** \file sentence.h
 * Definition of class Sentence.
```

[↑ Back to docs](sentence_h_docs.md)

### `for`

```
    /**
     * the base form string value.
     * As an example in Japanese, "来る" is the base form of lexicon "来".
```

[↑ Back to docs](sentence_h_docs.md)

### `form`

```
    /**
     * the base form string value.
     * As an example in Japanese, "来る" is the base form of lexicon "来".
```

[↑ Back to docs](sentence_h_docs.md)

### `function`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)


## G

### `Get`

```
    /**
     * Get the raw sentence string.
     * \return value of the raw string
```

[↑ Back to docs](sentence_h_docs.md)

### `get`

```
 *
 * // get n-best results
 * for(int i=0; i<s.getListSize(); ++i)
```

[↑ Back to docs](sentence_h_docs.md)


## H

### `has`

```
    /**
     * Get the index of the candidate result, which has the highest score.
     * \return candidate result index, -1 is returned if there is n...
```

[↑ Back to docs](sentence_h_docs.md)

### `highest`

```
    /**
     * Get the index of the candidate result, which has the highest score.
     * \return candidate result index, -1 is returned if there is n...
```

[↑ Back to docs](sentence_h_docs.md)


## I

### `ifndef`

```

#ifndef JMA_SENTENCE_H
#define JMA_SENTENCE_H
```

[↑ Back to docs](sentence_h_docs.md)

### `include`

```

#include <map>
#include <string>
```

[↑ Back to docs](sentence_h_docs.md)

### `index`

```

    /** the index code of part-of-speech tag */
    int posCode_;
```

[↑ Back to docs](sentence_h_docs.md)

### `initial`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `initialized`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `int`

```
    /** the index code of part-of-speech tag */
    int posCode_;

```

[↑ Back to docs](sentence_h_docs.md)

### `into`

```
     * \param morphemeList the candidate result. After this function call, this parameter content would be cleared as its original content is swapped
...
```

[↑ Back to docs](sentence_h_docs.md)

### `its`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)


## J

### `JMA_SENTENCE_H`

```

#ifndef JMA_SENTENCE_H
#define JMA_SENTENCE_H
```

[↑ Back to docs](sentence_h_docs.md)

### `Japanese`

```
     * the base form string value.
     * As an example in Japanese, "来る" is the base form of lexicon "来".
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](sentence_h_docs.md)

### `jma`

```

namespace jma {

```

[↑ Back to docs](sentence_h_docs.md)


## L

### `lexicon`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `lexicon_`

```
    /** the lexicon string value */
    std::string lexicon_;

```

[↑ Back to docs](sentence_h_docs.md)

### `like`

```
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `list`

```

/** A list of morphemes. */
typedef std::vector<Morpheme> MorphemeList;
```

[↑ Back to docs](sentence_h_docs.md)


## M

### `Morpheme`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `MorphemeList`

```
/** A list of morphemes. */
typedef std::vector<Morpheme> MorphemeList;

```

[↑ Back to docs](sentence_h_docs.md)

### `map`

```

#include <map>
#include <string>
```

[↑ Back to docs](sentence_h_docs.md)

### `meaning`

```
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code of part-of-speech ta...
```

[↑ Back to docs](sentence_h_docs.md)

### `morpheme`

```

/** A list of morphemes. */
typedef std::vector<Morpheme> MorphemeList;
```

[↑ Back to docs](sentence_h_docs.md)

### `morphemes`

```

/** A list of morphemes. */
typedef std::vector<Morpheme> MorphemeList;
```

[↑ Back to docs](sentence_h_docs.md)

### `morphological`

```
/**
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](sentence_h_docs.md)


## N

### `namespace`

```

namespace jma {

```

[↑ Back to docs](sentence_h_docs.md)

### `non`

```
     * \param nIdx morpheme index
     * \return POS index code, -1 for non POS available
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `normalized`

```
    /**
     * the normalized form string value.
     * As an example in Japanese, "渡辺" is the normalized form of lexicon "渡邊", "エキスポ" is the normaliz...
```

[↑ Back to docs](sentence_h_docs.md)

### `number`

```
    /**
     * Get the number of candidates of morphological analysis result.
     * \return the number of candidates
```

[↑ Back to docs](sentence_h_docs.md)


## O

### `one`

```
 *
 * // get one-best result
 * int i = s.getOneBestIndex();
```

[↑ Back to docs](sentence_h_docs.md)

### `original`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)


## P

### `POS`

```

    /** the POS string value */
    std::string posStr_;
```

[↑ Back to docs](sentence_h_docs.md)

### `pair`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `param`

```
     * Constructor.
     * \param lexicon the lexicon string value
     * \param posCode the index code of part-of-speech tag
```

[↑ Back to docs](sentence_h_docs.md)

### `parameter`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)

### `part`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `previous`

```
     * \param pString value of the raw string
     * \attention the previous analysis results will be removed.
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `private`

```

private:
    /** the raw sentence string */
```

[↑ Back to docs](sentence_h_docs.md)

### `public`

```
class Sentence {
public:
    /**
```

[↑ Back to docs](sentence_h_docs.md)


## R

### `raw`

```
    /**
     * Set the raw sentence string.
     * \param pString value of the raw string
```

[↑ Back to docs](sentence_h_docs.md)

### `raw_`

```
    /** the raw sentence string */
    std::string raw_;

```

[↑ Back to docs](sentence_h_docs.md)

### `reading`

```
    /**
     * the reading form string value.
     * As an example in Japanese, "くる" is the reading form of lexicon "来る".
```

[↑ Back to docs](sentence_h_docs.md)

### `removed`

```
     * \param pString value of the raw string
     * \attention the previous analysis results will be removed.
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `result`

```
/**
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](sentence_h_docs.md)

### `results`

```
/**
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](sentence_h_docs.md)

### `return`

```
     * Get the raw sentence string.
     * \return value of the raw string
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `returned`

```
     * Get the base form string of morpheme \e nIdx in candidate result \e nPos.
     * For example in Japanese, "来る" is returned as the base form of ...
```

[↑ Back to docs](sentence_h_docs.md)


## S

### `Sentence`

```
/** \file sentence.h
 * Definition of class Sentence.
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `Set`

```
    /**
     * Set the raw sentence string.
     * \param pString value of the raw string
```

[↑ Back to docs](sentence_h_docs.md)

### `saves`

```
/**
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](sentence_h_docs.md)

### `score`

```
 *      }
 *      double score = s.getScore(i);
 *      ...
```

[↑ Back to docs](sentence_h_docs.md)

### `scores`

```

    /** the scores list of candidates */
    std::vector<double> scores_;
```

[↑ Back to docs](sentence_h_docs.md)

### `scores_`

```
    /** the scores list of candidates */
    std::vector<double> scores_;
};
```

[↑ Back to docs](sentence_h_docs.md)

### `sentence`

```
/** \file sentence.h
 * Definition of class Sentence.
```

[↑ Back to docs](sentence_h_docs.md)

### `speech`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `std`

```
    /** the lexicon string value */
    std::string lexicon_;

```

[↑ Back to docs](sentence_h_docs.md)

### `string`

```
#include <map>
#include <string>
#include <vector>
```

[↑ Back to docs](sentence_h_docs.md)

### `struct`

```
 */
struct Morpheme {
    /** the lexicon string value */
```

[↑ Back to docs](sentence_h_docs.md)

### `swapped`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)


## T

### `The`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `Typically`

```
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](sentence_h_docs.md)

### `tag`

```
/**
 * Morpheme is a pair of lexicon string and its part-of-speech tag.
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `that`

```
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code of part-of-speech ta...
```

[↑ Back to docs](sentence_h_docs.md)

### `the`

```
struct Morpheme {
    /** the lexicon string value */
    std::string lexicon_;
```

[↑ Back to docs](sentence_h_docs.md)

### `there`

```
     * Get the index of the candidate result, which has the highest score.
     * \return candidate result index, -1 is returned if there is no candid...
```

[↑ Back to docs](sentence_h_docs.md)

### `this`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)

### `typedef`

```
/** A list of morphemes. */
typedef std::vector<Morpheme> MorphemeList;

```

[↑ Back to docs](sentence_h_docs.md)


## U

### `usage`

```
 * Sentence saves the results of Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](sentence_h_docs.md)


## V

### `value`

```
struct Morpheme {
    /** the lexicon string value */
    std::string lexicon_;
```

[↑ Back to docs](sentence_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](sentence_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](sentence_h_docs.md)

### `void`

```
     */
    void setString(const char *pString);

```

[↑ Back to docs](sentence_h_docs.md)


## W

### `which`

```
    /**
     * Get the index of the candidate result, which has the highest score.
     * \return candidate result index, -1 is returned if there is n...
```

[↑ Back to docs](sentence_h_docs.md)

### `will`

```
     * \param pString value of the raw string
     * \attention the previous analysis results will be removed.
     */
```

[↑ Back to docs](sentence_h_docs.md)

### `with`

```
     * Constructor.
     * The string value of lexicon, POS, base form, and reading form are initialized with empty string,
     * and the index code ...
```

[↑ Back to docs](sentence_h_docs.md)

### `would`

```
     * Add a candidate result of morphological analysis.
     * \param morphemeList the candidate result. After this function call, this parameter con...
```

[↑ Back to docs](sentence_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
