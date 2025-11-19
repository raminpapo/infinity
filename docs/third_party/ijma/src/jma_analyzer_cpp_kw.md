# Keywords Index: jma_analyzer.cpp

**Source:** `third_party/ijma/src/jma_analyzer.cpp`
**Total Keywords:** 301

---


## A

### `Analyzer`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `actual`

```
            cerr << "expect less than length: " << limitSize << endl;
            cerr << "actual length: " << limitStrVec[i].length() << endl;
      ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `algorithm`

```

#include <algorithm> // find
#include <cassert>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `all`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `allocating`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `also`

```
 * \param list2 the MorphemeList 2
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `analysis`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to analyze each sentence and append the analysis result to buffer.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `analyze`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `analyzer`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `analyzer_`

```
     */
    SentenceToAnalyzerBuffer(jma::JMA_Analyzer &analyzer, string &buf) : analyzer_(analyzer), buffer_(buf) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `analyzes`

```
    /**
     * The process method analyzes sentence to buffer.
     * \param str the sentence string
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `and`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `append`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `appends`

```
    /**
     * The process method appends morpheme to list.
     * \param morp the morpheme to append
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `are`

```
 * \param list2 the MorphemeList 2
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `assert`

```
#include <algorithm> // find
#include <cassert>
#include <cstring> // strlen
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `assign`

```

    result.lexicon_.assign(node->surface, node->length);

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `avoid`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## B

### `BASE_NBEST_SCORE`

```
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Base`

```
namespace {
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Best`

```
namespace {
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `back`

```
     */
    void process(const jma::Morpheme &morp) { morphList_.push_back(morp); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `base`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `been`

```
    const int size = featureOffset + 1; // how many ',' to find
    int count = 0;                      // how many ',' have been found

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `before`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `begin`

```
    const char *stre = featureList + strlen(featureList);
    const char *begin = 0;
    const char *end = 0;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `best`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `bool`

```
            int index = 0;
            bool isPOS = analyzer_.isOutputPOS();
            const char *posDelim = analyzer_.getPOSDelimiter();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `break`

```
        if (end == stre)
            break;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `buf`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to analyze each sentence and append the analysis result to buffer.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `buffer`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to analyze each sentence and append the analysis result to buffer.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `buffer_`

```
     */
    SentenceToAnalyzerBuffer(jma::JMA_Analyzer &analyzer, string &buf) : analyzer_(analyzer), buffer_(buf) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## C

### `CTypeTokenizer`

```
    string result;
    CTypeTokenizer tokenizer(knowledge_->getCType());
    tokenizer.assign(str);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Constructor`

```
    /**
     * Constructor.
     * \param list the morpheme list
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `c_str`

```

    return strBuf_.c_str();
}
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `called`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `calling`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `candidate`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `candidates`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `case`

```

JMA_Analyzer::JMA_Analyzer() : knowledge_(0), tagger_(0), posTable_(0), kanaTable_(0), widthTable_(0), caseTable_(0) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `cassert`

```
#include <algorithm> // find
#include <cassert>
#include <cstring> // strlen
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `cerr`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `char`

```

#include "char_table.h"
#include "jma_analyzer.h"
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `char_table`

```

#include "char_table.h"
#include "jma_analyzer.h"
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `character`

```
    if (knowledge_->getCType() == NULL) {
        cerr << "error: fail to get character type, please insure that Knowledge::loadDict() returns 1 befor...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `characters`

```

    // the rest characters
    if (!limitStr.empty()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `check`

```

    // check option
    if (!isCombineCompound())
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `class`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `clear`

```

JMA_Analyzer::~JMA_Analyzer() { clear(); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `combination`

```
        cerr << "original string: " << str << endl;
        cerr << "combination result: " << combineStr << endl;
        return false;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `combine`

```

MeCab::Node *JMA_Analyzer::combineNode(MeCab::Node *startNode, Morpheme &result) const {
    assert(startNode && startNode->next && "it is invalid to...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `combined`

```
#endif
            result.baseForm_ = result.lexicon_ + morp.baseForm_; // combined base form = previous lexicon + last base form
            result.l...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `compare`

```
 * \param list2 the MorphemeList 2
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `concatenate`

```

        // concatenate buffer result to whole result
        if (totalNBestVec.empty()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `const`

```
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `const_iterator`

```
    bool isDecompose = isDecomposeUserNound();
    JMA_Knowledge::DecompMap::const_iterator iter;
    for (MeCab::Node *node = bosNode->next; node->ne...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `const_reverse_iterator`

```
            // check the current result with previous results
            for (vector<MorphemeList>::const_reverse_iterator rit = limitNBestVec.rbegin...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `contain`

```
        if (sentence.getListSize()) {
            assert(sentence.getListSize() == 1 && "one best analyze should contain only one result");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `continue`

```
                if (isFilter(*miter))
                    continue;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `continuously`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `could`

```
    if (!out) {
        cerr << "[Error] The output file " << outFileName << " could not be created!" << endl;
        return 0;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `count`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `cpp`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `create`

```

    tagger_ = knowledge_->createTagger();
    if (tagger_ == NULL) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `created`

```
    if (!out) {
        cerr << "[Error] The output file " << outFileName << " could not be created!" << endl;
        return 0;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `cstring`

```
#include <cassert>
#include <cstring> // strlen
#include <fstream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `current`

```
            bool isDupl = false;
            // check the current result with previous results
            for (vector<MorphemeList>::const_reverse_it...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## D

### `DecompMap`

```
    caseTable_ = &knowledge_->getCaseTable();
    decompMap_ = &knowledge_->getDecompMap();

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `decomp`

```
    caseTable_ = &knowledge_->getCaseTable();
    decompMap_ = &knowledge_->getDecompMap();

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `decompose`

```
        if (isDecompose && morp.posCode_ == knowledge_->getUserNounPOSIndex() && (iter = decompMap_->find(morp.lexicon_)) != decompMap_->end()) {
    ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `define`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `delete`

```

void JMA_Analyzer::clear() { delete tagger_; }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `delimit`

```

    const char delimit = ',';
    const char *str = featureList;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `denominator`

```
        totalScore += totalScoreVec[i];
    // normalize denominator
    if (totalScore == 0)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `differing`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `double`

```
    vector<MorphemeList> totalNBestVec;
    vector<double> totalScoreVec;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `duplicate`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `duplicated`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `dynamic_cast`

```

    knowledge_ = dynamic_cast<JMA_Knowledge *>(pKnowledge);
    assert(knowledge_);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## E

### `EOS`

```
MeCab::Node *JMA_Analyzer::combineNode(MeCab::Node *startNode, Morpheme &result) const {
    assert(startNode && startNode->next && "it is invalid to ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Error`

```
    if (!in) {
        cerr << "[Error] The input file " << inFileName << " not exists!" << endl;
        return 0;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `each`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to analyze each sentence and append the analysis result to buffer.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `elements`

```
    }
    // all the elements are the same
    return true;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `else`

```
        }
    } else {
        for (size_t i = 0; i < N; ++i) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `empty`

```
    getFeatureStr(node->feature, knowledge_->getBaseFormOffset(), result.baseForm_);
    if (result.baseForm_.empty())
        result.baseForm_ = resu...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `end`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `endif`

```
        cerr << result.lexicon_ << "/" << result.posStr_;
#endif

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `endl`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `equal`

```
        }
        assert(limitNBestVec.size() == limitScoreVec.size() && "the size of nbest and score limit results should be equal");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `error`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `etc`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `exists`

```

        // get result only if it exists
        if (sentence.getListSize()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `expect`

```
            cerr << "failed in JMA_Analyzer::validateSplitLimitResult()" << endl;
            cerr << "expect less than length: " << limitSize << endl...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## F

### `factor`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `fail`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `failed`

```
        if (limitStrVec[i].length() >= limitSize) {
            cerr << "failed in JMA_Analyzer::validateSplitLimitResult()" << endl;
            cerr...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `false`

```
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `feature`

```

void JMA_Analyzer::getFeatureStr(const char *featureList, int featureOffset, std::string &retVal) const {
    assert(featureList && featureOffset >= ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `file`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `find`

```

#include <algorithm> // find
#include <cassert>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `for`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `forever`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `form`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `found`

```
    const int size = featureOffset + 1; // how many ',' to find
    int count = 0;                      // how many ',' have been found

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `from`

```

        // start from next node
        for (int i = 1; i < ruleNode->level_; ++i) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `front`

```
            if (totalSize < limitSize) {
                totalNBestVec.insert(totalNBestVec.end(), limitSize - totalSize, totalNBestVec.front());
    ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `fstream`

```
#include <cstring> // strlen
#include <fstream>
#include <iostream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `function`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## G

### `get`

```

        // get result only if it exists
        if (sentence.getListSize()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `getline`

```
    string line;
    while (getline(in, line))
        out << runWithString(line.c_str()) << endl;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `gives`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## H

### `have`

```
    const int size = featureOffset + 1; // how many ',' to find
    int count = 0;                      // how many ',' have been found

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `how`

```

    const int size = featureOffset + 1; // how many ',' to find
    int count = 0;                      // how many ',' have been found
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## I

### `Implementation`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `ifstream`

```

    ifstream in(inFileName);
    if (!in) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `ignore`

```

    // ignore empty result
    if (!list.empty())
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `include`

```

#include <algorithm> // find
#include <cassert>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `index`

```

            int index = 0;
            bool isPOS = analyzer_.isOutputPOS();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `init`

```
        if (!tagger_->parseNBestInit(it->c_str())) {
            cerr << "error: fail to init nbest analyze on string: " << *it << endl;
            r...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `inline`

```
 */
inline bool isSameMorphemeList(const MorphemeList *list1, const MorphemeList *list2, bool printPOS) {
    // if one is zero pointer, return null
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `input`

```

/** The limit size for parse input. */
const unsigned int LIMIT_PARSE_LENGTH = 8192;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `insert`

```
            if (totalSize < limitSize) {
                totalNBestVec.insert(totalNBestVec.end(), limitSize - totalSize, totalNBestVec.front());
    ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `insure`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `int`

```
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `into`

```
        if (isDecompose && morp.posCode_ == knowledge_->getUserNounPOSIndex() && (iter = decompMap_->find(morp.lexicon_)) != decompMap_->end()) {
    ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `invalid`

```
MeCab::Node *JMA_Analyzer::combineNode(MeCab::Node *startNode, Morpheme &result) const {
    assert(startNode && startNode->next && "it is invalid to ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `iostream`

```
#include <fstream>
#include <iostream>
#include <sstream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `is`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `iter`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `iterating`

```
        long base = 0;
        // j to count steps to avoid iterating forever
        for (int j = 0; limitNBestVec.size() < static_cast<unsigned int>...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## J

### `JMA_Analyzer`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
 *
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `JMA_DEBUG_PRINT_COMBINE`

```

#define JMA_DEBUG_PRINT_COMBINE 0

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `JMA_Knowledge`

```

    knowledge_ = dynamic_cast<JMA_Knowledge *>(pKnowledge);
    assert(knowledge_);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `jma`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `jma_analyzer`

```
/** \file jma_analyzer.cpp
 * Implementation of class JMA_Analyzer.
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## K

### `Knowledge`

```

int JMA_Analyzer::setKnowledge(Knowledge *pKnowledge) {
    assert(pKnowledge);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `knowledge_`

```

JMA_Analyzer::JMA_Analyzer() : knowledge_(0), tagger_(0), posTable_(0), kanaTable_(0), widthTable_(0), caseTable_(0) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## L

### `LIMIT_PARSE_LENGTH`

```
/** The limit size for parse input. */
const unsigned int LIMIT_PARSE_LENGTH = 8192;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `last`

```
#endif
            result.baseForm_ = result.lexicon_ + morp.baseForm_; // combined base form = previous lexicon + last base form
            result.l...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `length`

```

    result.lexicon_.assign(node->surface, node->length);

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `less`

```
        combineStr += limitStrVec[i];
        // all the splitted string size should be less than limitSize
        if (limitStrVec[i].length() >= lim...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `level_`

```
        // start from next node
        for (int i = 1; i < ruleNode->level_; ++i) {
            node = node->next;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `lexicon`

```
            const Morpheme &m2 = (*list2)[i];
            if (m1.lexicon_ != m2.lexicon_ || m1.posCode_ != m2.posCode_ || m1.posStr_ != m2.posStr_) {
...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `lexicon_`

```
            const Morpheme &m2 = (*list2)[i];
            if (m1.lexicon_ != m2.lexicon_ || m1.posCode_ != m2.posCode_ || m1.posStr_ != m2.posStr_) {
...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `limit`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `limitation`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `line`

```
 */
inline bool isSameMorphemeList(const MorphemeList *list1, const MorphemeList *list2, bool printPOS) {
    // if one is zero pointer, return null
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `list`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `list1`

```
 * Whether the two MorphemeLists is the same
 * \param list1 the MorphemeList 1
 * \param list2 the MorphemeList 2
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `list2`

```
 * \param list1 the MorphemeList 1
 * \param list2 the MorphemeList 2
 * \param printPOS whether also compare POS result
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `long`

```
        vector<double> limitScoreVec;
        long base = 0;
        // j to count steps to avoid iterating forever
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## M

### `MeCab`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Morpheme`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `MorphemeList`

```
     */
    MorphemeToList(jma::MorphemeList &list) : morphList_(list) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `MorphemeLists`

```
/**
 * Whether the two MorphemeLists is the same
 * \param list1 the MorphemeList 1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `MorphemeProcessor`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `MorphemeToList`

```
 */
class MorphemeToList {
public:
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `many`

```

    const int size = featureOffset + 1; // how many ',' to find
    int count = 0;                      // how many ',' have been found
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `match`

```
        result.posStr_ = posTable_->getPOS(result.posCode_, getPOSFormat());
        startPOS = result.posCode_; // to match rules from this combined ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `maximum`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `method`

```
    /**
     * The process method appends morpheme to list.
     * \param morp the morpheme to append
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `miter`

```
            bool isPOS = analyzer_.isOutputPOS();
            const char *posDelim = analyzer_.getPOSDelimiter();
            const char *wordDelim = ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `morp`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `morph`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `morpheme`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## N

### `NBEST_LIMIT_SCALE_FACTOR`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `NBest`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `NULL`

```
    tagger_ = knowledge_->createTagger();
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::load...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Node`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `nbest`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `new`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `next`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `node`

```

Morpheme JMA_Analyzer::getMorpheme(const MeCab::Node *node) const {
    assert(node);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `normalize`

```
        totalScore += totalScoreVec[i];
    // normalize denominator
    if (totalScore == 0)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `not`

```
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `noun`

```
                Morpheme decomp(*miter);
                decomp.baseForm_ = decomp.normForm_ = decomp.lexicon_; // no variant for user noun
          ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `null`

```
inline bool isSameMorphemeList(const MorphemeList *list1, const MorphemeList *list2, bool printPOS) {
    // if one is zero pointer, return null
    i...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## O

### `OPTION_TYPE_COMPOUND_MORPHOLOGY`

```

bool JMA_Analyzer::isCombineCompound() const { return (getOption(OPTION_TYPE_COMPOUND_MORPHOLOGY) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_FULL_WIDTH`

```
        }
        if (getOption(OPTION_TYPE_CONVERT_TO_FULL_WIDTH) != 0) {
            if ((q = widthTable_->toRight(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_HALF_WIDTH`

```
        }
        if (getOption(OPTION_TYPE_CONVERT_TO_HALF_WIDTH) != 0) {
            if ((q = widthTable_->toLeft(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_HIRAGANA`

```
        const char *q;
        if (getOption(OPTION_TYPE_CONVERT_TO_HIRAGANA) != 0) {
            if ((q = kanaTable_->toLeft(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_KATAKANA`

```
        }
        if (getOption(OPTION_TYPE_CONVERT_TO_KATAKANA) != 0) {
            if ((q = kanaTable_->toRight(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_LOWER_CASE`

```
        }
        if (getOption(OPTION_TYPE_CONVERT_TO_LOWER_CASE) != 0) {
            if ((q = caseTable_->toLeft(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_CONVERT_TO_UPPER_CASE`

```
        }
        if (getOption(OPTION_TYPE_CONVERT_TO_UPPER_CASE) != 0) {
            if ((q = caseTable_->toRight(p)) != NULL)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_DECOMPOSE_USER_NOUN`

```

bool JMA_Analyzer::isDecomposeUserNound() const { return (getOption(OPTION_TYPE_DECOMPOSE_USER_NOUN) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_NBEST`

```

    int N = static_cast<int>(getOption(Analyzer::OPTION_TYPE_NBEST));
    assert(N > 0 && "the nbest option should be positive");
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_FORMAT_ALPHABET`

```

bool JMA_Analyzer::isPOSFormatAlphabet() const { return (getOption(OPTION_TYPE_POS_FORMAT_ALPHABET) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_FULL_CATEGORY`

```
        type = POSTable::POS_FORMAT_ALPHABET;
    } else if (getOption(Analyzer::OPTION_TYPE_POS_FULL_CATEGORY) != 0) {
        type = POSTable::POS_F...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `OPTION_TYPE_POS_TAGGING`

```

bool JMA_Analyzer::isOutputPOS() const { return (getOption(OPTION_TYPE_POS_TAGGING) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `ofstream`

```

    ofstream out(outFileName);
    if (!out) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `one`

```
        if (sentence.getListSize()) {
            assert(sentence.getListSize() == 1 && "one best analyze should contain only one result");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `ones`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `only`

```

        // get result only if it exists
        if (sentence.getListSize()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `option`

```
    int N = static_cast<int>(getOption(Analyzer::OPTION_TYPE_NBEST));
    assert(N > 0 && "the nbest option should be positive");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `original`

```
        cerr << "failed in JMA_Analyzer::validateSplitLimitResult()" << endl;
        cerr << "original string: " << str << endl;
        cerr << "com...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `out`

```

int JMA_Analyzer::runWithStream(const char *inFileName, const char *outFileName) {
    assert(knowledge_ && knowledge_->getCType() && tagger_);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `output`

```
    if (!out) {
        cerr << "[Error] The output file " << outFileName << " could not be created!" << endl;
        return 0;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## P

### `POS`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `POSFormat`

```

bool JMA_Analyzer::isPOSFormatAlphabet() const { return (getOption(OPTION_TYPE_POS_FORMAT_ALPHABET) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `POSTable`

```

POSTable::POSFormat JMA_Analyzer::getPOSFormat() const {
    POSTable::POSFormat type = POSTable::POS_FORMAT_DEFAULT;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `POS_FORMAT_ALPHABET`

```

bool JMA_Analyzer::isPOSFormatAlphabet() const { return (getOption(OPTION_TYPE_POS_FORMAT_ALPHABET) != 0); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `POS_FORMAT_DEFAULT`

```
POSTable::POSFormat JMA_Analyzer::getPOSFormat() const {
    POSTable::POSFormat type = POSTable::POS_FORMAT_DEFAULT;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `POS_FORMAT_FULL_CATEGORY`

```
    } else if (getOption(Analyzer::OPTION_TYPE_POS_FULL_CATEGORY) != 0) {
        type = POSTable::POS_FORMAT_FULL_CATEGORY;
    }
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `paragraph`

```

void JMA_Analyzer::splitSentence(const char *paragraph, std::vector<Sentence> &sentences) {
    assert(knowledge_ && knowledge_->getCType());
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `param`

```
     * Constructor.
     * \param list the morpheme list
     */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `parse`

```

/** The limit size for parse input. */
const unsigned int LIMIT_PARSE_LENGTH = 8192;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `please`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `pointer`

```
inline bool isSameMorphemeList(const MorphemeList *list1, const MorphemeList *list2, bool printPOS) {
    // if one is zero pointer, return null
    i...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `posid`

```

    result.posCode_ = (int)node->posid;
    result.posStr_ = posTable_->getPOS(result.posCode_, getPOSFormat());
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `positive`

```
    int N = static_cast<int>(getOption(Analyzer::OPTION_TYPE_NBEST));
    assert(N > 0 && "the nbest option should be positive");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `previous`

```
#endif
            result.baseForm_ = result.lexicon_ + morp.baseForm_; // combined base form = previous lexicon + last base form
            result.l...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `private`

```

private:
    /** the morpheme list */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `process`

```
    /**
     * The process method appends morpheme to list.
     * \param morp the morpheme to append
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `processor`

```
    strBuf_.clear();
    SentenceToAnalyzerBuffer processor(*this, strBuf_);
    iterateSentence(inStr, processor);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `public`

```
class MorphemeToList {
public:
    /**
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `push_back`

```
     */
    void process(const jma::Morpheme &morp) { morphList_.push_back(morp); }

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## R

### `RuleNode`

```
    while (node->next) {
        const RuleNode *ruleNode = posTable_->getCombineRule(startPOS, node->next);
        if (!ruleNode)
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `rbegin`

```
            // check the current result with previous results
            for (vector<MorphemeList>::const_reverse_iterator rit = limitNBestVec.rbegin...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `reaches`

```
        end = find(str, stre, delimit);
        ++count; // also when 'end' reaches 'stre'

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `reading`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `release`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `removed`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `rend`

```
            // check the current result with previous results
            for (vector<MorphemeList>::const_reverse_iterator rit = limitNBestVec.rbegin...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `requred`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `resources`

```

    // release the resources before allocating new ones
    clear();
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `rest`

```

    // the rest characters
    if (!limitStr.empty()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `result`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `results`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `return`

```
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `returns`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `rit`

```

#include <algorithm> // find
#include <cassert>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `rules`

```
        result.posStr_ = posTable_->getPOS(result.posCode_, getPOSFormat());
        startPOS = result.posCode_; // to match rules from this combined ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## S

### `Score`

```
namespace {
/** Base N-Best Score */
const int BASE_NBEST_SCORE = 200;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `Sentence`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `SentenceProcessor`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to append sentence to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `SentenceToAnalyzerBuffer`

```
 */
class SentenceToAnalyzerBuffer {
public:
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `SentenceToList`

```
 */
class SentenceToList {
public:
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `same`

```
/**
 * Whether the two MorphemeLists is the same
 * \param list1 the MorphemeList 1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `scale`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `score`

```

            long score = tagger_->nextScore();
            if (limitNBestVec.empty()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `second`

```
            // decompose into morpheme list
            const MorphemeList &morphList = iter->second;
            for (MorphemeList::const_iterator mi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `segementation`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `segmentation`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `sentence`

```
/**
 * In JMA_Analyzer::iterateSentence(), used as SentenceProcessor to append sentence to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `sentences`

```

void JMA_Analyzer::splitSentence(const char *paragraph, std::vector<Sentence> &sentences) {
    assert(knowledge_ && knowledge_->getCType());
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `separator`

```

    // in case the last character is not sentence separator
    if (!sentenceStr.empty()) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `set_lattice_level`

```
    }
    tagger_->set_lattice_level(1);
    if (knowledge_->getCType() == NULL) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `should`

```
        if (sentence.getListSize()) {
            assert(sentence.getListSize() == 1 && "one best analyze should contain only one result");

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `size`

```

/** The limit size for parse input. */
const unsigned int LIMIT_PARSE_LENGTH = 8192;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `size_t`

```
    // compare one by one
    size_t N = list1->size();
    if (printPOS) {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `split`

```

void JMA_Analyzer::splitSentence(const char *paragraph, std::vector<Sentence> &sentences) {
    assert(knowledge_ && knowledge_->getCType());
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `splitted`

```
        combineStr += limitStrVec[i];
        // all the splitted string size should be less than limitSize
        if (limitStrVec[i].length() >= lim...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `sstream`

```
#include <iostream>
#include <sstream>
#include <string>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `start`

```

MeCab::Node *JMA_Analyzer::combineNode(MeCab::Node *startNode, Morpheme &result) const {
    assert(startNode && startNode->next && "it is invalid to...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `static_cast`

```

    int N = static_cast<int>(getOption(Analyzer::OPTION_TYPE_NBEST));
    assert(N > 0 && "the nbest option should be positive");
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `steps`

```
        long base = 0;
        // j to count steps to avoid iterating forever
        for (int j = 0; limitNBestVec.size() < static_cast<unsigned int>...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `str`

```
#include <cassert>
#include <cstring> // strlen
#include <fstream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `stre`

```
#include <cstring> // strlen
#include <fstream>
#include <iostream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `string`

```
#include <cassert>
#include <cstring> // strlen
#include <fstream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `strlen`

```
#include <cassert>
#include <cstring> // strlen
#include <fstream>
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `surface`

```

    result.lexicon_.assign(node->surface, node->length);

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `swap`

```
            limitNBestVec.push_back(MorphemeList());
            limitNBestVec.back().swap(list);
            limitScoreVec.push_back(dScore);
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## T

### `Tagger`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `The`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `tagger`

```

JMA_Analyzer::JMA_Analyzer() : knowledge_(0), tagger_(0), posTable_(0), kanaTable_(0), widthTable_(0), caseTable_(0) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `tagger_`

```

JMA_Analyzer::JMA_Analyzer() : knowledge_(0), tagger_(0), posTable_(0), kanaTable_(0), widthTable_(0), caseTable_(0) {}

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `target_`

```

        result.posCode_ = ruleNode->target_;
        result.posStr_ = posTable_->getPOS(result.posCode_, getPOSFormat());
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `template`

```

template <class MorphemeProcessor>
void JMA_Analyzer::iterateNode(const MeCab::Node *bosNode, MorphemeProcessor &processor) const {
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `than`

```
        combineStr += limitStrVec[i];
        // all the splitted string size should be less than limitSize
        if (limitStrVec[i].length() >= lim...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `that`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `the`

```

/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `this`

```
    if (tagger_ == NULL) {
        cerr << "error: fail to create tagger, please insure that Knowledge::loadDict() returns 1 before this function is c...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `those`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `tokenizer`

```
#include "jma_analyzer.h"
#include "tokenizer.h"

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `total`

```
    // nbest result for whole input
    vector<MorphemeList> totalNBestVec;
    vector<double> totalScoreVec;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `true`

```
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `two`

```
/**
 * Whether the two MorphemeLists is the same
 * \param list1 the MorphemeList 1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `type`

```
POSTable::POSFormat JMA_Analyzer::getPOSFormat() const {
    POSTable::POSFormat type = POSTable::POS_FORMAT_DEFAULT;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## U

### `unique`

```
/** The scale factor for the limitation count of nbest.
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on se...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `unsigned`

```
/** The limit size for parse input. */
const unsigned int LIMIT_PARSE_LENGTH = 8192;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `until`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `used`

```
/**
 * In JMA_Analyzer::iterateNode(), used as MorphemeProcessor to append morpheme to list.
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `user`

```
                Morpheme decomp(*miter);
                decomp.baseForm_ = decomp.normForm_ = decomp.lexicon_; // no variant for user noun
          ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## V

### `variant`

```
                Morpheme decomp(*miter);
                decomp.baseForm_ = decomp.normForm_ = decomp.lexicon_; // no variant for user noun
          ...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `void`

```
 * so that those results duplicated on segmentation/POS would be removed, and \e MeCab::Tagger::nextNode() would be called continuously until it gives...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## W

### `Whether`

```
/**
 * Whether the two MorphemeLists is the same
 * \param list1 the MorphemeList 1
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `when`

```
        end = find(str, stre, delimit);
        ++count; // also when 'end' reaches 'stre'

```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `whether`

```
 * \param list2 the MorphemeList 2
 * \param printPOS whether also compare POS result
 * \return true for the same, false for not the same
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `while`

```
 * As the NBest candidates of \e JMA_Analyzer::runWithSentence() is requred to be unique on segmentation/POS,
 * while \e MeCab::Tagger::nextNode() gi...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `whole`

```

    // nbest result for whole input
    vector<MorphemeList> totalNBestVec;
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `with`

```
            bool isDupl = false;
            // check the current result with previous results
            for (vector<MorphemeList>::const_reverse_it...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)

### `would`

```
 * while \e MeCab::Tagger::nextNode() gives results differing in segementation, POS, base form, reading, etc,
 * so that those results duplicated on s...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


## Z

### `zero`

```
inline bool isSameMorphemeList(const MorphemeList *list1, const MorphemeList *list2, bool printPOS) {
    // if one is zero pointer, return null
    i...
```

[↑ Back to docs](jma_analyzer_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
