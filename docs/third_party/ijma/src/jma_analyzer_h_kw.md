# Keywords Index: jma_analyzer.h

**Source:** `third_party/ijma/src/jma_analyzer.h`
**Total Keywords:** 241

---


## A

### `All`

```
     * the comparison result should be the same, otherwise some character is lost in the split process.
     * All the splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Analyzer`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `alphabet`

```
    /**
     * Check whether output POS in the format of alphabet.
     * \return true for alphabet format such like "NP-S", false for Japanese format...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `also`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `analysis`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `analyzer`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `and`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `appended`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `are`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `attention`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## B

### `based`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `before`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `begin`

```
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the node as ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `best`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `between`

```

    /** mapping table between Hiragana and Katakana characters */
    const CharTable *kanaTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `bool`

```
     */
    bool isOutputPOS() const;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `buffer`

```

    /** the string buffer used in \e runWithString() */
    std::string strBuf_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## C

### `CharTable`

```
class JMA_CType;
class CharTable;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Check`

```
    /**
     * Check whether output POS.
     * \return true for output POS, false for not to output POS.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Combine`

```
     */
    bool isCombineCompound() const;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Convert`

```
    /**
     * Convert from \e MeCab::Node to \e Morpheme.
     * \param node mecab node to convert from
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `called`

```
     * \param bosNode the node as the begin of sentence
     * \param processor the morpheme processor, in iteration, its method \e process(const Morp...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `case`

```

    /** mapping table between lower and upper case characters */
    const CharTable *caseTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `char`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `character`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `characters`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `checked`

```
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode are chec...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `class`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `clear`

```
     */
    void clear();

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `code`

```
    /**
     * Get POS index code from POS string in alphabet format
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `combination`

```
    /**
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `combine`

```
    /**
     * Check whether combine into compound words.
     * \return true to combine, false for not to combine.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `combines`

```
     * Validate the correctness of string splitting result with limit size.
     * It combines the splitted string, and compares it with the original ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `comma`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `compares`

```
     * Validate the correctness of string splitting result with limit size.
     * It combines the splitted string, and compares it with the original ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `comparison`

```
     * It combines the splitted string, and compares it with the original string,
     * the comparison result should be the same, otherwise some char...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `compound`

```
    /**
     * Check whether combine into compound words.
     * \return true to combine, false for not to combine.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `conditional`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `configured`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `const`

```
     */
    virtual const char *runWithString(const char *inStr);

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `containing`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `conversion`

```
     * \param str string to convert from
     * \return the conversion result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `convert`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `converted`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `correctness`

```
    /**
     * Validate the correctness of string splitting result with limit size.
     * It combines the splitted string, and compares it with the o...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `could`

```
     * \return 0 for fail, 1 for success
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful retur...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `coumpound`

```
    /**
     * Check whether decompose user coumpound into nouns.
     * \return true to decompose, false for not to decompose.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `created`

```

    /** the tagger from Mecab (created by JMA_Knowledge, owned by JMA_Analyzer) */
    MeCab::Tagger *tagger_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## D

### `DecompMap`

```
    /** decomposition map to decompose user defined noun */
    const JMA_Knowledge::DecompMap *decompMap_;
};
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Definition`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Destructor`

```
    /**
     * Destructor.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `decompose`

```
    /**
     * Check whether decompose user coumpound into nouns.
     * \return true to decompose, false for not to decompose.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `decomposition`

```

    /** decomposition map to decompose user defined noun */
    const JMA_Knowledge::DecompMap *decompMap_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `define`

```
#ifndef JMA_CRF_ANALYZER_H
#define JMA_CRF_ANALYZER_H

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `defined`

```

    /** decomposition map to decompose user defined noun */
    const JMA_Knowledge::DecompMap *decompMap_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `delimited`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## E

### `Execute`

```
    /**
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `each`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `elements`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `encoding`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `end`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `endif`

```

#endif // JMA_CRF_Analyzer_H

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `etc`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `excluding`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `executes`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## F

### `fail`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `failure`

```
     * \param limitSize the limit size
     * \return true for success, false for failure
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `false`

```
     * Check whether output POS.
     * \return true for output POS, false for not to output POS.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `feature`

```
    /**
     * Get feature string from list.
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `field`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `file`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `filter`

```
    /**
     * Check whether to filter out the morpheme.
     * \param morph the morpheme
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `filtered`

```
     * \return true to filter out, false to reserve
     * \note white-space morphemes are also filtered out.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `for`

```
    /**
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `format`

```
    /**
     * Check whether output POS in the format of alphabet.
     * \return true for alphabet format such like "NP-S", false for Japanese format...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `from`

```
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
     * \par...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `full`

```

    /** mapping table between half and full width characters */
    const CharTable *widthTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## G

### `Get`

```
    /**
     * Get feature string from list.
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `got`

```
     * \return 0 for fail, 1 for success
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful retur...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## H

### `Hiragana`

```

    /** mapping table between Hiragana and Katakana characters */
    const CharTable *kanaTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `half`

```

    /** mapping table between half and full width characters */
    const CharTable *widthTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `hold`

```
private:
    /** hold the JMA_Knowledge Object */
    JMA_Knowledge *knowledge_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## I

### `Iterate`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `ifndef`

```

#ifndef JMA_CRF_ANALYZER_H
#define JMA_CRF_ANALYZER_H
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `ignored`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `include`

```

#include "analyzer.h"
#include "jma_knowledge.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `including`

```
     * \param[out] result the morpheme as combination result
     * \return the including end node in the combination range
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `index`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `indexed`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `input`

```
     * Execute the morphological analysis based on a file.
     * \param inFileName input file name
     * \param outFileName output file name
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `instance`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `int`

```
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `into`

```
    /**
     * Split a paragraph string into sentences.
     * \param paragraph paragraph string
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `iteration`

```
     * \param bosNode the node as the begin of sentence
     * \param processor the morpheme processor, in iteration, its method \e process(const Morp...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `its`

```
    /**
     * Release the resources owned by \e JMA_Analyzer itself.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `itself`

```
    /**
     * Release the resources owned by \e JMA_Analyzer itself.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## J

### `JMA_Analyzer`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `JMA_CRF_ANALYZER_H`

```

#ifndef JMA_CRF_ANALYZER_H
#define JMA_CRF_ANALYZER_H
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `JMA_CRF_Analyzer_H`

```

#endif // JMA_CRF_Analyzer_H

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `JMA_CType`

```

class JMA_CType;
class CharTable;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `JMA_Knowledge`

```
private:
    /** hold the JMA_Knowledge Object */
    JMA_Knowledge *knowledge_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Japanese`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `jma`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `jma_analyzer`

```
/** \file jma_analyzer.h
 * Definition of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `jma_knowledge`

```
#include "analyzer.h"
#include "jma_knowledge.h"
#include "mecab.h" // MeCab::Node, Tagger
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## K

### `Katakana`

```

    /** mapping table between Hiragana and Katakana characters */
    const CharTable *kanaTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Knowledge`

```
    /**
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `kept`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `knowledge_`

```
    /** hold the JMA_Knowledge Object */
    JMA_Knowledge *knowledge_;

```

[↑ Back to docs](jma_analyzer_h_docs.md)


## L

### `last`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `least`

```
     * \param sentence the instance containing the raw sentence string and also to save the analysis result
     * \param nbest the n-best value, whic...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `less`

```
     * \param limitStrVec the string vector, each string is in limit size
     * \param limitSize the limit size, each splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `like`

```
     * Get feature string from list.
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the featur...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `limit`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `list`

```
    /**
     * Get feature string from list.
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `lost`

```
     * It combines the splitted string, and compares it with the original string,
     * the comparison result should be the same, otherwise some char...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `lower`

```

    /** mapping table between lower and upper case characters */
    const CharTable *caseTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## M

### `MeCab`

```
#include "jma_knowledge.h"
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Mecab`

```

    /** the tagger from Mecab (created by JMA_Knowledge, owned by JMA_Analyzer) */
    MeCab::Tagger *tagger_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Morpheme`

```
    /**
     * Convert from \e MeCab::Node to \e Morpheme.
     * \param node mecab node to convert from
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `MorphemeProcessor`

```
     */
    template <class MorphemeProcessor>
    void iterateNode(const MeCab::Node *bosNode, MorphemeProcessor &processor) const;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `map`

```

    /** mapping table between Hiragana and Katakana characters */
    const CharTable *kanaTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `mapping`

```

    /** mapping table between Hiragana and Katakana characters */
    const CharTable *kanaTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `mecab`

```
#include "jma_knowledge.h"
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `method`

```
     * \param bosNode the node as the begin of sentence
     * \param processor the morpheme processor, in iteration, its method \e process(const Morp...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `morp`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `morph`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `morpheme`

```
     * \param node mecab node to convert from
     * \return morpheme result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `morphemes`

```
     * \return true to filter out, false to reserve
     * \note white-space morphemes are also filtered out.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `morphological`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## N

### `Node`

```
#include "jma_knowledge.h"
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `name`

```

namespace jma {

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `namespace`

```

namespace jma {

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `nbest`

```
     * \param sentence the instance containing the raw sentence string and also to save the analysis result
     * \param nbest the n-best value, whic...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `next`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `node`

```
     * Convert from \e MeCab::Node to \e Morpheme.
     * \param node mecab node to convert from
     * \return morpheme result
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `nodes`

```
    /**
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `non`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `not`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `note`

```
     * \return true to filter out, false to reserve
     * \note white-space morphemes are also filtered out.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `noun`

```
    /**
     * Check whether decompose user coumpound into nouns.
     * \return true to decompose, false for not to decompose.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `nouns`

```
    /**
     * Check whether decompose user coumpound into nouns.
     * \return true to decompose, false for not to decompose.
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## O

### `OPTION_TYPE_CONVERT_TO_`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Object`

```
private:
    /** hold the JMA_Knowledge Object */
    JMA_Knowledge *knowledge_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `offset`

```
     * \param featureList the feature list, like "動詞,自立,*,*,一段,未然形,見る,ミ,ミ"
     * \param featureOffset the feature offset indexed from zero, each feat...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `one`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `original`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `other`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `otherwise`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `out`

```
     * \param inFileName input file name
     * \param outFileName output file name
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `output`

```
     * \param inFileName input file name
     * \param outFileName output file name
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `owned`

```
    /**
     * Release the resources owned by \e JMA_Analyzer itself.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## P

### `POS`

```
    /**
     * Check whether output POS.
     * \return true for output POS, false for not to output POS.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `POSFormat`

```
     */
    bool isPOSFormatAlphabet() const;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `POSTable`

```
     */
    POSTable::POSFormat getPOSFormat() const;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `paragraph`

```
    /**
     * Execute the morphological analysis based on a paragraph string.
     * \param inStr paragraph string
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `param`

```
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `pointer`

```
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `pos_table`

```
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
#include "sentence.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `post`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `pre`

```
     * \return 0 for fail, 1 for success
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful retur...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `printed`

```
     * \return 0 for fail, 1 for success
     * \post on successful return, the one-best result is printed to file \e outFileName.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `private`

```

private:
    /**
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `process`

```
     * \param bosNode the node as the begin of sentence
     * \param processor the morpheme processor, in iteration, its method \e process(const Morp...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `processor`

```
     * \param bosNode the node as the begin of sentence
     * \param processor the morpheme processor, in iteration, its method \e process(const Morp...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `public`

```
 */
class JMA_Analyzer : public Analyzer {
public:
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## R

### `Release`

```
    /**
     * Release the resources owned by \e JMA_Analyzer itself.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `random`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `range`

```
     * \param[out] result the morpheme as combination result
     * \return the including end node in the combination range
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `raw`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `removed`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `reserve`

```
     * \param morph the morpheme
     * \return true to filter out, false to reserve
     * \note white-space morphemes are also filtered out.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `resources`

```
    /**
     * Release the resources owned by \e JMA_Analyzer itself.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `result`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `results`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `return`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `rules`

```
    /**
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## S

### `Sentence`

```
     */
    virtual int runWithSentence(Sentence &sentence);

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `SentenceProcessor`

```
     */
    template <class SentenceProcessor>
    void iterateSentence(const char *paragraph, SentenceProcessor &processor);
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Set`

```
    /**
     * Set the \e Knowledge for analysis.
     * \param pKnowledge the pointer of \e Knowledge
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `Split`

```
    /**
     * Split a paragraph string into sentences.
     * \param paragraph paragraph string
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `same`

```
     * It combines the splitted string, and compares it with the original string,
     * the comparison result should be the same, otherwise some char...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `save`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `sentence`

```
#include "pos_table.h"
#include "sentence.h"

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `sentences`

```
    /**
     * Split a paragraph string into sentences.
     * \param paragraph paragraph string
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `should`

```
     * \param limitStrVec the string vector, each string is in limit size
     * \param limitSize the limit size, each splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `size`

```
    /**
     * Split string into each string with limit size.
     * \param str the string to split
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `some`

```
     * It combines the splitted string, and compares it with the original string,
     * the comparison result should be the same, otherwise some char...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `space`

```

namespace jma {

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `specific`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `split`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `splited`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `splitted`

```
     * \param limitStrVec the string vector, each string is in limit size
     * \param limitSize the limit size, each splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `splitting`

```
    /**
     * Validate the correctness of string splitting result with limit size.
     * It combines the splitted string, and compares it with the o...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `starting`

```
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode are chec...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `std`

```
     */
    virtual void splitSentence(const char *paragraph, std::vector<Sentence> &sentences);

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `store`

```
     * \param featureOffset the feature offset indexed from zero, each feature is delimited by comma ","
     * \param retVal to store the feature str...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `str`

```
    /**
     * Constructor.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `string`

```
     * Execute the morphological analysis based on a sentence.
     * \param sentence the instance containing the raw sentence string and also to save...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `success`

```
     * \param pKnowledge the pointer of \e Knowledge
     * \return 0 for fail, 1 for success
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `successful`

```
     * \pre the raw sentence string could be got by \e sentence.getString().
     * \post on successful return, the n-best results could be got by \e ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `such`

```
     * Check whether output POS in the format of alphabet.
     * \return true for alphabet format such like "NP-S", false for Japanese format such li...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## T

### `Tagger`

```
#include "jma_knowledge.h"
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `The`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `table`

```
#include "mecab.h" // MeCab::Node, Tagger
#include "pos_table.h"
#include "sentence.h"
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `tagger`

```

    /** the tagger from Mecab (created by JMA_Knowledge, owned by JMA_Analyzer) */
    MeCab::Tagger *tagger_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `tagger_`

```
    /** the tagger from Mecab (created by JMA_Knowledge, owned by JMA_Analyzer) */
    MeCab::Tagger *tagger_;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `target`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `template`

```
     */
    template <class MorphemeProcessor>
    void iterateNode(const MeCab::Node *bosNode, MorphemeProcessor &processor) const;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `than`

```
     * \param limitStrVec the string vector, each string is in limit size
     * \param limitSize the limit size, each splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `the`

```
/**
 * JMA_Analyzer executes the Japanese morphological analysis based on conditional random field.
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `their`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `this`

```
     * \param limitStrVec the string vector, each string is in limit size
     * \param limitSize the limit size, each splitted string size should be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `true`

```
     * Check whether output POS.
     * \return true for output POS, false for not to output POS.
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `type`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `types`

```
    /**
     * The characters, configured by OPTION_TYPE_CONVERT_TO_*, are converted to their target types, other characters are kept as original.
   ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## U

### `unsigned`

```
     */
    void splitLimitSize(const char *str, std::vector<std::string> &limitStrVec, unsigned int limitSize) const;

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `until`

```
    /**
     * Iterate MeCab nodes from the node next to \e bosNode, and until the node before and excluding the last node.
     * \param bosNode the ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `upper`

```

    /** mapping table between lower and upper case characters */
    const CharTable *caseTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `used`

```

    /** the string buffer used in \e runWithString() */
    std::string strBuf_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `user`

```
    /**
     * Check whether decompose user coumpound into nouns.
     * \return true to decompose, false for not to decompose.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `using`

```
    /**
     * Combine MeCab nodes to morpheme using combination rules based on POS.
     * \param[in] startNode the nodes starting from \e startNode ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## V

### `Validate`

```
    /**
     * Validate the correctness of string splitting result with limit size.
     * It combines the splitted string, and compares it with the o...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `value`

```
     * \param sentence the instance containing the raw sentence string and also to save the analysis result
     * \param nbest the n-best value, whic...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `vector`

```
     * \param paragraph paragraph string
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be ...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `virtual`

```
     */
    virtual int setKnowledge(Knowledge *pKnowledge);

```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `void`

```
     */
    virtual void splitSentence(const char *paragraph, std::vector<Sentence> &sentences);

```

[↑ Back to docs](jma_analyzer_h_docs.md)


## W

### `whether`

```
    /**
     * Check whether output POS.
     * \return true for output POS, false for not to output POS.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `which`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `white`

```
     * \post on successful return, the n-best results could be got by \e sentence.getListSize(), etc.
     * \attention white-space characters are ign...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `width`

```

    /** mapping table between half and full width characters */
    const CharTable *widthTable_;
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `with`

```
    /**
     * Split string into each string with limit size.
     * \param str the string to split
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `without`

```
     * \param str the original string
     * \param limitStrVec the splitted string vector, each string is in limit size without white-space character...
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `words`

```
    /**
     * Check whether combine into compound words.
     * \return true to combine, false for not to combine.
```

[↑ Back to docs](jma_analyzer_h_docs.md)

### `would`

```
     * \param sentences sentence vector
     * \attention the original elements in \e sentences would not be removed, and the splited sentences are ap...
```

[↑ Back to docs](jma_analyzer_h_docs.md)


## Z

### `zero`

```
     * \param inStr paragraph string
     * \return 0 for fail, otherwise a non-zero string pointer for the one-best result
     */
```

[↑ Back to docs](jma_analyzer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
