# Keywords Index: analyzer.h

**Source:** `third_party/ijma/include/analyzer.h`
**Total Keywords:** 242

---


## A

### `ABC123`

```
         * \e convertCharacters(),
         * output example: "ABC123".
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `APIS`

```
         *
         * If a zero value is configured, part-of-speech tags are not printed in above APIS,
         * output example: "通常  は  ".
```

[↑ Back to docs](analyzer_h_docs.md)

### `APIs`

```
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags are printed in below API...
```

[↑ Back to docs](analyzer_h_docs.md)

### `Analyzer`

```
/** \file analyzer.h
 * Definition of class Analyzer.
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `above`

```
         *
         * If a zero value is configured, part-of-speech tags are not printed in above APIS,
         * output example: "通常  は  ".
```

[↑ Back to docs](analyzer_h_docs.md)

### `alphabet`

```

        /** Configure whether to print part-of-speech tags in alphabet format.
         * If a non-zero value is configured, part-of-speech tags are ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `alphabets`

```

        /** Configure whether to convert digits and alphabets to their half width equivalents.
         * If a non-zero value is configured, digits a...
```

[↑ Back to docs](analyzer_h_docs.md)

### `also`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](analyzer_h_docs.md)

### `analysis`

```
/**
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](analyzer_h_docs.md)

### `analyze`

```
/** \file analyzer.h
 * Definition of class Analyzer.
```

[↑ Back to docs](analyzer_h_docs.md)

### `analyzer`

```
/** \file analyzer.h
 * Definition of class Analyzer.
```

[↑ Back to docs](analyzer_h_docs.md)

### `and`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `appended`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `are`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `asterisk`

```
         * If a non-zero value is configured, part-of-speech tags are in Japanese format of full category,
         * which might includes asterisk sy...
```

[↑ Back to docs](analyzer_h_docs.md)

### `attention`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_h_docs.md)


## B

### `based`

```
    /**
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also...
```

[↑ Back to docs](analyzer_h_docs.md)

### `below`

```
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `best`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `between`

```
    /**
     * Set the delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream(), which delimiter is "/" de...
```

[↑ Back to docs](analyzer_h_docs.md)


## C

### `Configure`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `c_str`

```
 *      sentVec.clear(); // remove previous sentences
 *      analyzer->splitSentence(line.c_str(), sentVec);
 *      for(size_t i=0; i<sentVec.size()...
```

[↑ Back to docs](analyzer_h_docs.md)

### `case`

```

        /** Configure whether to convert alphabets to their lower case equivalents.
         * If a non-zero value is configured, alphabets are conve...
```

[↑ Back to docs](analyzer_h_docs.md)

### `category`

```

        /** Configure whether to print part-of-speech tags in Japanese format of full category.
         * If a non-zero value is configured, part-of...
```

[↑ Back to docs](analyzer_h_docs.md)

### `char`

```
 * // analyze a paragraph
 * const char* result = analyzer->runWithString("...");
 * ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `characters`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `cin`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `class`

```
/** \file analyzer.h
 * Definition of class Analyzer.
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `clear`

```
 * {
 *      sentVec.clear(); // remove previous sentences
 *      analyzer->splitSentence(line.c_str(), sentVec);
```

[↑ Back to docs](analyzer_h_docs.md)

### `code`

```
 *
 * \code
 * // create instances
```

[↑ Back to docs](analyzer_h_docs.md)

### `combine`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `combined`

```
        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wor...
```

[↑ Back to docs](analyzer_h_docs.md)

### `components`

```
         *
         * If a zero value is configured, compound words are decomposed into their components in above APIS,
         * output example: "長野...
```

[↑ Back to docs](analyzer_h_docs.md)

### `compound`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `compounds`

```
        /** Configure whether to decompose user defined compound into a sequence of nouns.
         * If a non-zero value is configured, user defined ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `configured`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `const`

```
 * // analyze a paragraph
 * const char* result = analyzer->runWithString("...");
 * ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `containing`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](analyzer_h_docs.md)

### `conversion`

```
     * \param str string to convert from
     * \return the conversion result
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `convert`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `converted`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `could`

```
     * \return 0 for fail, 1 for success
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful retur...
```

[↑ Back to docs](analyzer_h_docs.md)

### `count`

```

        OPTION_TYPE_NUM ///< the count of option types
    };
```

[↑ Back to docs](analyzer_h_docs.md)

### `create`

```
 * \code
 * // create instances
 * JMA_Factory* factory = JMA_Factory::instance();
```

[↑ Back to docs](analyzer_h_docs.md)


## D

### `Default`

```
         *
         * Default value: 1
         */
```

[↑ Back to docs](analyzer_h_docs.md)

### `Definition`

```
/** \file analyzer.h
 * Definition of class Analyzer.
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `decompose`

```
         *
         * If a zero value is configured, compound words are decomposed into their components in above APIS,
         * output example: "長野...
```

[↑ Back to docs](analyzer_h_docs.md)

### `decomposed`

```
         *
         * If a zero value is configured, compound words are decomposed into their components in above APIS,
         * output example: "長野...
```

[↑ Back to docs](analyzer_h_docs.md)

### `decomposition`

```
         *
         * The decomposition pattern is defined in user dictionary, such as "本田総一郎  2,3".
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `def`

```

#ifndef JMA_ANALYZER_H
#define JMA_ANALYZER_H
```

[↑ Back to docs](analyzer_h_docs.md)

### `defaultly`

```
    /**
     * Set the delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream(), which delimiter is "/" de...
```

[↑ Back to docs](analyzer_h_docs.md)

### `define`

```
#ifndef JMA_ANALYZER_H
#define JMA_ANALYZER_H

```

[↑ Back to docs](analyzer_h_docs.md)

### `defined`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)

### `delete`

```
 *
 * delete knowledge;
 * delete analyzer;
```

[↑ Back to docs](analyzer_h_docs.md)

### `delimiter`

```
    /**
     * Set the delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream(), which delimiter is "/" de...
```

[↑ Back to docs](analyzer_h_docs.md)

### `dictionaries`

```
 *
 * // load dictionaries (optional)
 * knowledge->setSystemDict("...");
```

[↑ Back to docs](analyzer_h_docs.md)

### `dictionary`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)

### `different`

```
         * If the value of option \e OPTION_TYPE_POS_TAGGING is zero,
         * the n-best results are different on \e Morpheme::lexicon_,
         *...
```

[↑ Back to docs](analyzer_h_docs.md)

### `digits`

```

        /** Configure whether to convert digits and alphabets to their half width equivalents.
         * If a non-zero value is configured, digits a...
```

[↑ Back to docs](analyzer_h_docs.md)

### `does`

```
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this file does ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `double`

```
     */
    void setOption(OptionType nOption, double nValue);

```

[↑ Back to docs](analyzer_h_docs.md)


## E

### `ENCODE_TYPE_`

```
 * knowledge->setSystemDict("...");
 * knowledge->addUserDict("...", Knowledge::ENCODE_TYPE_***);
 * knowledge->loadDict();
```

[↑ Back to docs](analyzer_h_docs.md)

### `Execute`

```
    /**
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also...
```

[↑ Back to docs](analyzer_h_docs.md)

### `each`

```
 *      {
 *          analyzer->runWithSentence(sentVec[i]); // analyze each sentence
 *          ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `effect`

```
         *
         * If a zero value is configured, part-of-speech tags are in effective category format,
         * which excludes asterisk symbol,
```

[↑ Back to docs](analyzer_h_docs.md)

### `effective`

```
         *
         * If a zero value is configured, part-of-speech tags are in effective category format,
         * which excludes asterisk symbol,
```

[↑ Back to docs](analyzer_h_docs.md)

### `either`

```
         * the n-best results are different on \e Morpheme::lexicon_,
         * otherwise, they are different on either \e Morpheme::lexicon_ or \e M...
```

[↑ Back to docs](analyzer_h_docs.md)

### `elements`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `endcode`

```
 * delete analyzer;
 * \endcode
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `endif`

```

#endif // JMA_ANALYZER_H

```

[↑ Back to docs](analyzer_h_docs.md)

### `enum`

```
     */
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
```

[↑ Back to docs](analyzer_h_docs.md)

### `equivalents`

```

        /** Configure whether to convert Japanese Katakana characters to their Hiragana equivalents.
         * If a non-zero value is configured, Ka...
```

[↑ Back to docs](analyzer_h_docs.md)

### `etc`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `example`

```
         * \e runWithString(), \e runWithStream(),
         * output example: "通常/名詞,一般  は/助詞,係助詞  ".
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `excludes`

```
         * If a zero value is configured, part-of-speech tags are in effective category format,
         * which excludes asterisk symbol,
         * ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `executes`

```
/**
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](analyzer_h_docs.md)

### `exist`

```
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this file does ...
```

[↑ Back to docs](analyzer_h_docs.md)


## F

### `factory`

```
 * // create instances
 * JMA_Factory* factory = JMA_Factory::instance();
 * Analyzer* analyzer = factory->createAnalyzer();
```

[↑ Back to docs](analyzer_h_docs.md)

### `fail`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `file`

```
/** \file analyzer.h
 * Definition of class Analyzer.
```

[↑ Back to docs](analyzer_h_docs.md)

### `for`

```
 *      analyzer->splitSentence(line.c_str(), sentVec);
 *      for(size_t i=0; i<sentVec.size(); ++i)
 *      {
```

[↑ Back to docs](analyzer_h_docs.md)

### `format`

```

        /** Configure whether to print part-of-speech tags in alphabet format.
         * If a non-zero value is configured, part-of-speech tags are ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `from`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `full`

```

        /** Configure whether to print part-of-speech tags in Japanese format of full category.
         * If a non-zero value is configured, part-of...
```

[↑ Back to docs](analyzer_h_docs.md)


## G

### `Get`

```
    /**
     * Get the option value.
     * \param nOption the option type
```

[↑ Back to docs](analyzer_h_docs.md)

### `get`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `getline`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `got`

```
     * \return 0 for fail, 1 for success
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful retur...
```

[↑ Back to docs](analyzer_h_docs.md)


## H

### `Hiragana`

```

        /** Configure whether to convert Japanese Katakana characters to their Hiragana equivalents.
         * If a non-zero value is configured, Ka...
```

[↑ Back to docs](analyzer_h_docs.md)

### `half`

```

        /** Configure whether to convert digits and alphabets to their half width equivalents.
         * If a non-zero value is configured, digits a...
```

[↑ Back to docs](analyzer_h_docs.md)


## I

### `ifndef`

```

#ifndef JMA_ANALYZER_H
#define JMA_ANALYZER_H
```

[↑ Back to docs](analyzer_h_docs.md)

### `ignored`

```
         *
         * If non-positive value is configured, it is ignored as invalid value.
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `include`

```

#include <string>
#include <vector>
```

[↑ Back to docs](analyzer_h_docs.md)

### `includes`

```
         * If a non-zero value is configured, part-of-speech tags are in Japanese format of full category,
         * which might includes asterisk sy...
```

[↑ Back to docs](analyzer_h_docs.md)

### `input`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `instance`

```
 * \code
 * // create instances
 * JMA_Factory* factory = JMA_Factory::instance();
```

[↑ Back to docs](analyzer_h_docs.md)

### `instances`

```
 * \code
 * // create instances
 * JMA_Factory* factory = JMA_Factory::instance();
```

[↑ Back to docs](analyzer_h_docs.md)

### `int`

```
 *
 * // split paragraphs into sentences
 * string line;
```

[↑ Back to docs](analyzer_h_docs.md)

### `into`

```
 *
 * // split paragraphs into sentences
 * string line;
```

[↑ Back to docs](analyzer_h_docs.md)

### `invalid`

```
         *
         * If non-positive value is configured, it is ignored as invalid value.
         *
```

[↑ Back to docs](analyzer_h_docs.md)


## J

### `JMA`

```

#ifndef JMA_ANALYZER_H
#define JMA_ANALYZER_H
```

[↑ Back to docs](analyzer_h_docs.md)

### `JMA_ANALYZER_H`

```

#ifndef JMA_ANALYZER_H
#define JMA_ANALYZER_H
```

[↑ Back to docs](analyzer_h_docs.md)

### `JMA_Factory`

```
 * // create instances
 * JMA_Factory* factory = JMA_Factory::instance();
 * Analyzer* analyzer = factory->createAnalyzer();
```

[↑ Back to docs](analyzer_h_docs.md)

### `Japanese`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](analyzer_h_docs.md)

### `jma`

```
 */
namespace jma {

```

[↑ Back to docs](analyzer_h_docs.md)


## K

### `Katakana`

```

        /** Configure whether to convert Japanese Katakana characters to their Hiragana equivalents.
         * If a non-zero value is configured, Ka...
```

[↑ Back to docs](analyzer_h_docs.md)

### `Knowledge`

```

class Knowledge;
class Sentence;
```

[↑ Back to docs](analyzer_h_docs.md)

### `kept`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `knowledge`

```
 * Analyzer* analyzer = factory->createAnalyzer();
 * Knowledge* knowledge = factory->createKnowledge();
 *
```

[↑ Back to docs](analyzer_h_docs.md)


## L

### `less`

```
     * \param nValue the option value
     * \attention when \e nOption is \e OPTION_TYPE_NBEST, the invalid \e nValue less than 1 will take no effect...
```

[↑ Back to docs](analyzer_h_docs.md)

### `lexicon_`

```
         * If the value of option \e OPTION_TYPE_POS_TAGGING is zero,
         * the n-best results are different on \e Morpheme::lexicon_,
         *...
```

[↑ Back to docs](analyzer_h_docs.md)

### `library`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `like`

```
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `line`

```
 * // split paragraphs into sentences
 * string line;
 * vector<Sentence> sentVec;
```

[↑ Back to docs](analyzer_h_docs.md)

### `load`

```
 *
 * // load dictionaries (optional)
 * knowledge->setSystemDict("...");
```

[↑ Back to docs](analyzer_h_docs.md)

### `lower`

```

        /** Configure whether to convert alphabets to their lower case equivalents.
         * If a non-zero value is configured, alphabets are conve...
```

[↑ Back to docs](analyzer_h_docs.md)


## M

### `Morpheme`

```
         * If the value of option \e OPTION_TYPE_POS_TAGGING is zero,
         * the n-best results are different on \e Morpheme::lexicon_,
         *...
```

[↑ Back to docs](analyzer_h_docs.md)

### `Morphological`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `maximum`

```
        /** Configure the number of n-best results.
         * If a positive value is configured, the maximum number of n-best results are got in belo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `might`

```
         * If a non-zero value is configured, part-of-speech tags are in Japanese format of full category,
         * which might includes asterisk sy...
```

[↑ Back to docs](analyzer_h_docs.md)

### `morphological`

```
/**
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](analyzer_h_docs.md)


## N

### `name`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `namespace`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `non`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `not`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `nouns`

```

        /** Configure whether to decompose user defined compound into a sequence of nouns.
         * If a non-zero value is configured, user defined...
```

[↑ Back to docs](analyzer_h_docs.md)

### `number`

```

        /** Configure the number of n-best results.
         * If a positive value is configured, the maximum number of n-best results are got in bel...
```

[↑ Back to docs](analyzer_h_docs.md)


## O

### `OPTION_TYPE_COMPOUND_MORPHOLOGY`

```
         */
        OPTION_TYPE_COMPOUND_MORPHOLOGY,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_FULL_WIDTH`

```
         */
        OPTION_TYPE_CONVERT_TO_FULL_WIDTH,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_HALF_WIDTH`

```
         */
        OPTION_TYPE_CONVERT_TO_HALF_WIDTH,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_HIRAGANA`

```
         */
        OPTION_TYPE_CONVERT_TO_HIRAGANA,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_KATAKANA`

```
         */
        OPTION_TYPE_CONVERT_TO_KATAKANA,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_LOWER_CASE`

```
         */
        OPTION_TYPE_CONVERT_TO_LOWER_CASE,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_CONVERT_TO_UPPER_CASE`

```
         */
        OPTION_TYPE_CONVERT_TO_UPPER_CASE,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_DECOMPOSE_USER_NOUN`

```
         */
        OPTION_TYPE_DECOMPOSE_USER_NOUN,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_NBEST`

```
         */
        OPTION_TYPE_NBEST,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_NUM`

```

        OPTION_TYPE_NUM ///< the count of option types
    };
```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_POS_FORMAT_ALPHABET`

```
         */
        OPTION_TYPE_POS_FORMAT_ALPHABET,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_POS_FULL_CATEGORY`

```
         */
        OPTION_TYPE_POS_FULL_CATEGORY,

```

[↑ Back to docs](analyzer_h_docs.md)

### `OPTION_TYPE_POS_TAGGING`

```
         */
        OPTION_TYPE_POS_TAGGING,

```

[↑ Back to docs](analyzer_h_docs.md)

### `Option`

```
    /**
     * Option type for analysis.
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `OptionType`

```
     */
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
```

[↑ Back to docs](analyzer_h_docs.md)

### `of`

```
/** \file analyzer.h
 * Definition of class Analyzer.
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `one`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `option`

```
 *
 * // load dictionaries (optional)
 * knowledge->setSystemDict("...");
```

[↑ Back to docs](analyzer_h_docs.md)

### `optional`

```
 *
 * // load dictionaries (optional)
 * knowledge->setSystemDict("...");
```

[↑ Back to docs](analyzer_h_docs.md)

### `options_`

```
    /** option values */
    std::vector<double> options_;

```

[↑ Back to docs](analyzer_h_docs.md)

### `original`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `other`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `otherwise`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `output`

```
     * \param inFileName input file name
     * \param outFileName output file name
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](analyzer_h_docs.md)


## P

### `POS`

```
         */
        OPTION_TYPE_POS_TAGGING,

```

[↑ Back to docs](analyzer_h_docs.md)

### `pairs`

```
    /**
     * Set the delimiter between the pairs (word and POS tag) in the output result of \e runWithString() and \e runWithStream(), which delimit...
```

[↑ Back to docs](analyzer_h_docs.md)

### `paragraph`

```
 *
 * // analyze a paragraph
 * const char* result = analyzer->runWithString("...");
```

[↑ Back to docs](analyzer_h_docs.md)

### `paragraphs`

```
 *
 * // split paragraphs into sentences
 * string line;
```

[↑ Back to docs](analyzer_h_docs.md)

### `param`

```
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](analyzer_h_docs.md)

### `part`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `path`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)

### `pattern`

```
         *
         * The decomposition pattern is defined in user dictionary, such as "本田総一郎  2,3".
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `pointer`

```
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](analyzer_h_docs.md)

### `pos`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `positive`

```
        /** Configure the number of n-best results.
         * If a positive value is configured, the maximum number of n-best results are got in belo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `post`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `pre`

```
 * {
 *      sentVec.clear(); // remove previous sentences
 *      analyzer->splitSentence(line.c_str(), sentVec);
```

[↑ Back to docs](analyzer_h_docs.md)

### `previous`

```
 * {
 *      sentVec.clear(); // remove previous sentences
 *      analyzer->splitSentence(line.c_str(), sentVec);
```

[↑ Back to docs](analyzer_h_docs.md)

### `print`

```
     * \return 0 for fail, 1 for success
     * \post on successful return, the one-best result is printed to file \e outFileName.
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `printed`

```
     * \return 0 for fail, 1 for success
     * \post on successful return, the one-best result is printed to file \e outFileName.
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `private`

```

private:
    /** option values */
```

[↑ Back to docs](analyzer_h_docs.md)

### `protected`

```

protected:
    /** the delimiter between word and POS tag in the output result */
```

[↑ Back to docs](analyzer_h_docs.md)

### `public`

```
class Analyzer {
public:
    /**
```

[↑ Back to docs](analyzer_h_docs.md)


## R

### `raw`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](analyzer_h_docs.md)

### `remove`

```
 * {
 *      sentVec.clear(); // remove previous sentences
 *      analyzer->splitSentence(line.c_str(), sentVec);
```

[↑ Back to docs](analyzer_h_docs.md)

### `removed`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `result`

```
 * // analyze a paragraph
 * const char* result = analyzer->runWithString("...");
 * ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `results`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `return`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `rules`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)


## S

### `Sentence`

```
class Knowledge;
class Sentence;

```

[↑ Back to docs](analyzer_h_docs.md)

### `Set`

```
    /**
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
```

[↑ Back to docs](analyzer_h_docs.md)

### `Split`

```
    /**
     * Split a paragraph string into sentences.
     * \param paragraph paragraph string
```

[↑ Back to docs](analyzer_h_docs.md)

### `save`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](analyzer_h_docs.md)

### `sentence`

```
 *
 * // analyze a sentence
 * Sentence s;
```

[↑ Back to docs](analyzer_h_docs.md)

### `sentences`

```
 *
 * // split paragraphs into sentences
 * string line;
```

[↑ Back to docs](analyzer_h_docs.md)

### `sequence`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `set`

```
 * // load dictionaries (optional)
 * knowledge->setSystemDict("...");
 * knowledge->addUserDict("...", Knowledge::ENCODE_TYPE_***);
```

[↑ Back to docs](analyzer_h_docs.md)

### `single`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `size`

```
 *      analyzer->splitSentence(line.c_str(), sentVec);
 *      for(size_t i=0; i<sentVec.size(); ++i)
 *      {
```

[↑ Back to docs](analyzer_h_docs.md)

### `size_t`

```
 *      analyzer->splitSentence(line.c_str(), sentVec);
 *      for(size_t i=0; i<sentVec.size(); ++i)
 *      {
```

[↑ Back to docs](analyzer_h_docs.md)

### `space`

```
/**
 * namespace of library JMA (Japanese Morphological Analyzer)
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `speech`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `split`

```
 *
 * // split paragraphs into sentences
 * string line;
```

[↑ Back to docs](analyzer_h_docs.md)

### `splited`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)

### `standard`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `std`

```
     */
    virtual void splitSentence(const char *paragraph, std::vector<Sentence> &sentences) = 0;

```

[↑ Back to docs](analyzer_h_docs.md)

### `str`

```

#include <string>
#include <vector>
```

[↑ Back to docs](analyzer_h_docs.md)

### `string`

```

#include <string>
#include <vector>
```

[↑ Back to docs](analyzer_h_docs.md)

### `success`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](analyzer_h_docs.md)

### `successful`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `such`

```
         *
         * The decomposition pattern is defined in user dictionary, such as "本田総一郎  2,3".
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `symbol`

```
         * If a non-zero value is configured, part-of-speech tags are in Japanese format of full category,
         * which might includes asterisk sy...
```

[↑ Back to docs](analyzer_h_docs.md)

### `system`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)


## T

### `The`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `Typically`

```
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `tag`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `tags`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `take`

```
         * If the value of option \e OPTION_TYPE_POS_FORMAT_ALPHABET is non-zero,
         * this option would take no effect.
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `target`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `than`

```
     * \param nValue the option value
     * \attention when \e nOption is \e OPTION_TYPE_NBEST, the invalid \e nValue less than 1 will take no effect...
```

[↑ Back to docs](analyzer_h_docs.md)

### `that`

```
     * Set the delimiter between word and POS tag in the output result of \e runWithString() and \e runWithStream(), which delimiter is "/" defaultly
...
```

[↑ Back to docs](analyzer_h_docs.md)

### `the`

```
/**
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
```

[↑ Back to docs](analyzer_h_docs.md)

### `their`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `they`

```
         * the n-best results are different on \e Morpheme::lexicon_,
         * otherwise, they are different on either \e Morpheme::lexicon_ or \e M...
```

[↑ Back to docs](analyzer_h_docs.md)

### `this`

```
         * If the value of option \e OPTION_TYPE_POS_FORMAT_ALPHABET is non-zero,
         * this option would take no effect.
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `type`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)

### `types`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](analyzer_h_docs.md)


## U

### `under`

```
         *
         * The rules to combine into compound words are defined in the file "compound.def" under system dictionary path,
         * if this...
```

[↑ Back to docs](analyzer_h_docs.md)

### `upper`

```

        /** Configure whether to convert alphabets to their upper case equivalents.
         * If a non-zero value is configured, alphabets are conve...
```

[↑ Back to docs](analyzer_h_docs.md)

### `usage`

```
 * Analyzer executes the Japanese morphological analysis.
 * Typically, the usage is like below:
 *
```

[↑ Back to docs](analyzer_h_docs.md)

### `user`

```

        /** Configure whether to decompose user defined compound into a sequence of nouns.
         * If a non-zero value is configured, user defined...
```

[↑ Back to docs](analyzer_h_docs.md)


## V

### `valid`

```
         *
         * If non-positive value is configured, it is ignored as invalid value.
         *
```

[↑ Back to docs](analyzer_h_docs.md)

### `value`

```
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags are printed in below API...
```

[↑ Back to docs](analyzer_h_docs.md)

### `values`

```
private:
    /** option values */
    std::vector<double> options_;
```

[↑ Back to docs](analyzer_h_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](analyzer_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](analyzer_h_docs.md)

### `virtual`

```
     */
    virtual ~Analyzer();

```

[↑ Back to docs](analyzer_h_docs.md)

### `void`

```
     */
    virtual void splitSentence(const char *paragraph, std::vector<Sentence> &sentences) = 0;

```

[↑ Back to docs](analyzer_h_docs.md)


## W

### `when`

```
     * \param nValue the option value
     * \attention when \e nOption is \e OPTION_TYPE_NBEST, the invalid \e nValue less than 1 will take no effect...
```

[↑ Back to docs](analyzer_h_docs.md)

### `whether`

```
    enum OptionType {
        /** Configure whether to print part-of-speech tags.
         * If a non-zero value is configured, part-of-speech tags ar...
```

[↑ Back to docs](analyzer_h_docs.md)

### `which`

```
         * If a non-zero value is configured, part-of-speech tags are in Japanese format of full category,
         * which might includes asterisk sy...
```

[↑ Back to docs](analyzer_h_docs.md)

### `while`

```
 * vector<Sentence> sentVec;
 * while(getline(cin, line)) // get paragraph string from standard input
 * {
```

[↑ Back to docs](analyzer_h_docs.md)

### `width`

```

        /** Configure whether to convert digits and alphabets to their half width equivalents.
         * If a non-zero value is configured, digits a...
```

[↑ Back to docs](analyzer_h_docs.md)

### `will`

```
     * \param nValue the option value
     * \attention when \e nOption is \e OPTION_TYPE_NBEST, the invalid \e nValue less than 1 will take no effect...
```

[↑ Back to docs](analyzer_h_docs.md)

### `word`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `words`

```

        /** Configure whether to combine a sequence of words into single compound words.
         * If a non-zero value is configured, sequence of wo...
```

[↑ Back to docs](analyzer_h_docs.md)

### `would`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](analyzer_h_docs.md)


## Z

### `zero`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](analyzer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
