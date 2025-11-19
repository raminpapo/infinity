# Keywords Index: jma_knowledge.cpp

**Source:** `third_party/ijma/src/jma_knowledge.cpp`
**Total Keywords:** 361

---


## A

### `Analyzer`

```
    if (!loadSentenceSeparatorConfig(sentSepFileName.c_str(), configIconv)) {
        cerr << "warning: as fails to load " << sentSepFileName << ", An...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `after`

```

    // text user file is unnecessary after binary format is compiled
    userDictionary_->release(textUserDicName.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `allowed`

```
                if (!isAllNumber) {
                    cerr << "invalid format, only digit is allowed in decomposition pattern: " << pattern << endl;...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `already`

```

    // if already created, just overwrite it
    if (binUserDic_.empty() && !userDictionary_->create(binUserDic_)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `altogether`

```
#if JMA_DEBUG_PRINT
    cout << entryCount << " entries in user dictionaries altogether." << endl;
#endif
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `and`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `append`

```
    ostringstream osst;
    // append source files of user dictionary
    unsigned int entryCount = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `archive`

```

/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `are`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <fstream> // ifstream, ofstream
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `assign`

```
                bool isValidCharCount = true;
                tokenizer.assign(word.c_str());
                for (unsigned int i = 0; i < compVec.siz...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `attention`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `author`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## B

### `BASE_FORM_OFFSET_DEFAULT`

```
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `base`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `been`

```
    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destinat...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `begin`

```
    cout << "Sentence separators loaded from " << fileName << ": ";
    for (set<string>::const_iterator it = sentSeps_.begin(); it != sentSeps_.end()...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `below`

```
    // if the source encoding type is not predefined in "dicrc", it would be "EUC-JP" defaultly.
    // below is to set the destination encoding type
...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `between`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `bin`

```

/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `binary`

```

/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `bool`

```
 */
bool isNumber(const char *str) {
    const char *p = str;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `both`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `break`

```
                        isAllNumber = false;
                        break;
                    }
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## C

### `CASE_MAP_DEF_FILE`

```
/** Map file name to convert between lower and upper case characters */
const char *CASE_MAP_DEF_FILE = "map-case.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `CSV`

```
/**
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `CTypeTokenizer`

```
    // tokenize word into each characters
    CTypeTokenizer tokenizer(getCType());

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `CharTable`

```

const CharTable &JMA_Knowledge::getKanaTable() const { return kanaTable_; }

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Check`

```
/**
 * Check whether the string represents a decimal number.
 * \param str the string to check
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Convert`

```
/**
 * Convert string to the value of type \e Target.
 * \param str source string
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Converting`

```
#if JMA_DEBUG_PRINT
    cout << "Converting user dictionary " << fileName << " (" << srcEnc << " => " << destEnc << ") ..." << endl;
#endif
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `c_str`

```
    if (!systemDictPath_.empty())
        dictionary_->close(systemDictPath_.c_str());

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cannot`

```
    if (!isLoadConfig) {
        cerr << "cannot load configuration file: " << configFile << endl;
        cerr << "default configuration value is use...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `carriage`

```
            while (getline(ist, line)) {
                // remove carriage return character
                line = line.substr(0, line.find('\r'));
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `case`

```

/** Map file name to convert between lower and upper case characters */
const char *CASE_MAP_DEF_FILE = "map-case.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <fstream> // ifstream, ofstream
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cerr`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `char`

```
/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `character`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `characters`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `charset`

```

    value = getMapValue(configMap, "config-charset");
    if (value)
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `check`

```
 * Check whether the string represents a decimal number.
 * \param str the string to check
 * \return true for number, false for not number
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `class`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `clear`

```
unsigned int tokenizeCSV(const string &str, vector<string> &compVec) {
    compVec.clear();

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `close`

```
    if (!systemDictPath_.empty())
        dictionary_->close(systemDictPath_.c_str());

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `combination`

```

/** POS combination rule file name */
const char *POS_COMBINE_DEF_FILE = "compound.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `combine`

```
    string posCombineName = createFilePath(systemDictPath_.c_str(), POS_COMBINE_DEF_FILE);
    // load POS combine rules
    if (!posTable_.loadCombin...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `compile`

```

/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `compiled`

```

    // text user file is unnecessary after binary format is compiled
    userDictionary_->release(textUserDicName.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `compiling`

```
    // compile system dictionary files into binary type
    cout << "compiling into binary format" << endl;
    int compileResult = mecab_dict_index(c...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `components`

```
/**
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `compound`

```
/** POS combination rule file name */
const char *POS_COMBINE_DEF_FILE = "compound.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `compressing`

```
    dest = createFilePath(binDirPath, DICT_ARCHIVE_FILE);
    cout << "compressing into archive file " << dest << endl;
    if (JMA_Dictionary::compil...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `config`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `configuration`

```
                else
                    cerr << "format error in configuration file: " << configFile << ", ingoring line: " << line << endl;
        ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `configure`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `const`

```
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `const_cast`

```
    compileParam.push_back((char *)"-d");
    compileParam.push_back(const_cast<char *>(systemDictPath_.c_str()));
    compileParam.push_back((char *)...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `const_iterator`

```
    cout << "Sentence separators loaded from " << fileName << ": ";
    for (set<string>::const_iterator it = sentSeps_.begin(); it != sentSeps_.end()...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `construct`

```

    // construct parameter to compile user dictionary
    vector<char *> compileParam;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `contents`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `continue`

```
                if (line.empty() || line[0] == ';' || line[0] == '#')
                    continue;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `conversion`

```
    if (!configIconv.open(srcEnc, destEnc)) {
        cerr << "error to open encoding conversion from " << srcEnc << " to " << destEnc << endl;
      ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `convert`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `converted`

```
#if JMA_DEBUG_PRINT
    cout << "user defined nouns are converted as:" << endl;
    cout << osst.str() << endl;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `converting`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `convertion`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `convertor`

```
Target convertFromStr(const string &str) {
    stringstream convertor;
    Target result;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `copy`

```
    }
    if (!userDictionary_->copyStrToDict(osst.str(), textUserDicName.c_str())) {
        cerr << "fail to copy text user dictionary from stream t...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `correctly`

```
    if (!loadSentenceSeparatorConfig(sentSepFileName.c_str(), configIconv)) {
        cerr << "warning: as fails to load " << sentSepFileName << ", An...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cost`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `could`

```

    // the source encoding type could be predefined by the "dictionary-charset" entry in "dicrc" file under source directory path,
    // if the sour...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `count`

```
unsigned int JMA_Knowledge::convertTxtToCSV(const UserDictFileType &userDicFile, std::ostream &ost) {
    unsigned int count = 0;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cout`

```
#if JMA_DEBUG_PRINT
    cout << "tokenize CSV from string (" << str << ") to ";
    for (unsigned int i = 0; i < compVec.size(); ++i) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `cpp`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `create`

```

    // create text user dictionary
    string textUserDicName;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `created`

```

    // if already created, just overwrite it
    if (binUserDic_.empty() && !userDictionary_->create(binUserDic_)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `creation`

```

        // append the name of user dictionary binary file to the parameter of tagger creation
        taggerParam += " -u ";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ctype_`

```
JMA_Knowledge::JMA_Knowledge()
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## D

### `DEFAULT_CONFIG_ENCODE_TYPE`

```
/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_EU...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DICT_ARCHIVE_FILE`

```
/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DICT_BINARY_FILES`

```
/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DICT_CONFIG_FILE`

```
/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DICT_DEF_FILES`

```
/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DecompMap`

```

const JMA_Knowledge::DecompMap &JMA_Knowledge::getDecompMap() const { return decompMap_; }

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Default`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `DictUnit`

```
    string configFile = createFilePath(systemDictPath_.c_str(), DICT_CONFIG_FILE);
    const DictUnit *dict = dictionary_->getDict(configFile.c_str())...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Dictionary`

```

/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `decimal`

```
/**
 * Check whether the string represents a decimal number.
 * \param str the string to check
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `decomposed`

```
#if JMA_DEBUG_PRINT
                cout << "word " << word << " is decomposed into: ";
                for (unsigned int i = 0; i < decompList.size()...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `decomposition`

```
                if (!isAllNumber) {
                    cerr << "invalid format, only digit is allowed in decomposition pattern: " << pattern << endl;...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `decompostion`

```

    // remove existing decompostion map
    decompMap_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `def`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `default`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `defaultly`

```
    // the source encoding type could be predefined by the "dictionary-charset" entry in "dicrc" file under source directory path,
    // if the sourc...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `defined`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `definition`

```

/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `delete`

```

    delete ctype_;
}
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `delimit`

```

    const char *delimit = ",";
    string::size_type i, j;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dest`

```
    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destinat...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `destination`

```
    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destinat...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `destroy`

```

    // destroy the temporary instance
    delete tagger;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dic`

```
#include "file_utils.h"
#include "jma_dictionary.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dicrc`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dict`

```
#include "file_utils.h"
#include "jma_dictionary.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dictioanry`

```

    // create tagger by loading dictioanry files
    return MeCab::createTagger(taggerParam.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dictionaries`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dictionary`

```
#include "file_utils.h"
#include "jma_dictionary.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `dictionary_`

```
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_(Knowledge::ENCODE_TYPE_NUM),
 ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `digit`

```
                if (!isAllNumber) {
                    cerr << "invalid format, only digit is allowed in decomposition pattern: " << pattern << endl;...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `directory`

```
    cout << "path of source system dictionary: " << txtDirPath << endl;
    cout << "path of binary system directory: " << binDirPath << endl;
    cou...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ditionary`

```
    if (compileResult != 0) {
        cerr << "fail to compile user ditionary" << endl;
        return false;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## E

### `ENCODE_TYPE_EUCJP`

```
/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_EU...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ENCODE_TYPE_NUM`

```
JMA_Knowledge::JMA_Knowledge()
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `EUC`

```
/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_EU...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `EncodeType`

```
/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_EU...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `each`

```
/**
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `else`

```
            i = j + 1;
        } else {
            compVec.push_back(str.substr(i));
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `empty`

```

    // in case of empty string
    if (p == str)
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `encode`

```

/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_E...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `encoding`

```

    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `end`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `endif`

```
    cout << endl;
#endif

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `endl`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ensure`

```
    if (hasUserDict()) {
        // ensure binary user dictionary exists
        if (binUserDic_.empty())
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `entries`

```
#if JMA_DEBUG_PRINT
    cout << entryCount << " entries in user dictionaries altogether." << endl;
#endif
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `entry`

```
    // append source files of user dictionary
    unsigned int entryCount = 0;
    for (size_t i = 0; i < userDictNum; ++i)
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `eof`

```

    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", u...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `equal`

```
                    if (compVec.size() != decompList.size()) {
                        cerr << "invalid format, the pronunciation pattern size is not ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `error`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `exist`

```

    // remove existing decompostion map
    decompMap_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `existing`

```

    // remove existing decompostion map
    decompMap_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `exists`

```
    if (hasUserDict()) {
        // ensure binary user dictionary exists
        if (binUserDic_.empty())
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## F

### `fail`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `failed`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `fails`

```
    if (!kanaTable_.loadConfig(kanaFileName.c_str(), configIconv)) {
        cerr << "warning: as fails to load " << kanaFileName << ", no mapping is ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `false`

```
 * \param str the string to check
 * \return true for number, false for not number
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `feature`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `field`

```
    else {
        cerr << "the field binary-charset is not found in configuration file: " << src << endl;
        return false;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `file`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `file_utils`

```
#include "jma_knowledge.h"
#include "file_utils.h"
#include "jma_dictionary.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `files`

```

/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `fill`

```
    dest = createFilePath(binDirPath, DICT_CONFIG_FILE);
    // fill "binary-charset" in dicrc
    if (!fillBinaryEncodeType(src.c_str(), dest.c_str()...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `find`

```
    while (i < str.size()) {
        j = str.find_first_of(delimit, i);
        if (j != string::npos) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `find_first_of`

```
    while (i < str.size()) {
        j = str.find_first_of(delimit, i);
        if (j != string::npos) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `first`

```
    while (i < str.size()) {
        j = str.find_first_of(delimit, i);
        if (j != string::npos) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `for`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `form`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `format`

```
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenize...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `found`

```
    if (copyFile(src.c_str(), dest.c_str()) == false) {
        cout << POS_COMBINE_DEF_FILE << " is not found in " << txtDirPath << ", no rule is def...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `from`

```
    if (!(convertor << str) || !(convertor >> result) || !(convertor >> ws).eof()) {
        cerr << "error in converting value from " << str << ", us...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `fstream`

```
#include <cassert>
#include <fstream> // ifstream, ofstream
#include <iostream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `full`

```

/** Map file name to convert between half and full width characters */
const char *WIDTH_MAP_DEF_FILE = "map-width.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## G

### `get`

```
/**
 * Convert string to the value of type \e Target.
 * \param str source string
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `getline`

```
            istringstream iss;
            while (getline(ist, line)) {
                // remove carriage return character
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `good`

```
        istringstream ist(string(dict->text_, dict->length_));
        if (ist.good()) {
            isLoadConfig = true;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## H

### `Hiragana`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `half`

```

/** Map file name to convert between half and full width characters */
const char *WIDTH_MAP_DEF_FILE = "map-width.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `have`

```
    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destinat...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `here`

```
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destination encoding here
    compileParam.push_back((char...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## I

### `Iconv`

```

#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Implementation`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `iconv`

```

#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `iconv_utils`

```

#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ifstream`

```
#include <cassert>
#include <fstream> // ifstream, ofstream
#include <iostream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ignoring`

```
    if (!in) {
        cerr << "fail to open user dictionary " << fileName << ", ignoring this file." << endl;
        return count;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `include`

```

#include "jma_knowledge.h"
#include "file_utils.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `index`

```

/** POS index definition file name */
const char *POS_ID_DEF_FILE = "pos-id.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ingoring`

```
                else
                    cerr << "format error in configuration file: " << configFile << ", ingoring line: " << line << endl;
        ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `inline`

```

inline string *getMapValue(map<string, string> &map, const string &key) {
    std::map<string, string>::iterator itr = map.find(key);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `insert`

```

        stopWords_.insert(line);
    }
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `instance`

```
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_(Knowledge::ENCODE_TYPE_NUM),
 ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `instead`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `int`

```
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `into`

```

    // compile user dictionary files into binary type
    int compileResult = mecab_dict_index(compileParam.size(), &compileParam[0]);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `invalid`

```
                if (!isAllNumber) {
                    cerr << "invalid format, only digit is allowed in decomposition pattern: " << pattern << endl;...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `iostream`

```
#include <fstream> // ifstream, ofstream
#include <iostream>
#include <sstream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `iss`

```
            string line, left, middle, right;
            istringstream iss;
            while (getline(ist, line)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ist`

```

    // remove existing decompostion map
    decompMap_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `istringstream`

```
    if (dict) {
        istringstream ist(string(dict->text_, dict->length_));
        if (ist.good()) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `iterator`

```
inline string *getMapValue(map<string, string> &map, const string &key) {
    std::map<string, string>::iterator itr = map.find(key);
    if (itr == m...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `itr`

```
inline string *getMapValue(map<string, string> &map, const string &key) {
    std::map<string, string>::iterator itr = map.find(key);
    if (itr == m...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## J

### `JMA_CType`

```
        delete ctype_;
        ctype_ = JMA_CType::instance(encodeType_);
    }
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `JMA_DEBUG_PRINT`

```

#if JMA_DEBUG_PRINT
    cout << "tokenize CSV from string (" << str << ") to ";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `JMA_Dictionary`

```
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_(Knowledge::ENCODE_TYPE_NUM),
 ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `JMA_Knowledge`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `JMA_UserDictionary`

```
    : isOutputFullPOS_(false), baseFormOffset_(0), readFormOffset_(0), normFormOffset_(0), ctype_(0), configEncodeType_(Knowledge::ENCODE_TYPE_NUM),
 ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Jiang`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Jun`

```
 *
 * \author Jun Jiang
 * \version 0.1
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `jma`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `jma_dictionary`

```
#include "file_utils.h"
#include "jma_dictionary.h"
#include "sentence.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `jma_knowledge`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `just`

```

    // if already created, just overwrite it
    if (binUserDic_.empty() && !userDictionary_->create(binUserDic_)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## K

### `KANA_MAP_DEF_FILE`

```
/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Katakana`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Knowledge`

```
/** \file jma_knowledge.cpp
 * Implementation of class JMA_Knowledge.
 *
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `kana`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `key`

```

inline string *getMapValue(map<string, string> &map, const string &key) {
    std::map<string, string>::iterator itr = map.find(key);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## L

### `left`

```
/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `length_`

```
    if (dict) {
        istringstream ist(string(dict->text_, dict->length_));
        if (ist.good()) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `lexicon_`

```
                        if (const char *p = tokenizer.next())
                            morp.lexicon_ += p;
                        else {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `likely`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `line`

```

inline string *getMapValue(map<string, string> &map, const string &key) {
    std::map<string, string>::iterator itr = map.find(key);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `load`

```

    // create tagger by loading dictioanry files
    return MeCab::createTagger(taggerParam.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `loaded`

```
#if JMA_DEBUG_PRINT
    cout << "Sentence separators loaded from " << fileName << ": ";
    for (set<string>::const_iterator it = sentSeps_.begin(); i...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `loading`

```

    // create tagger by loading dictioanry files
    return MeCab::createTagger(taggerParam.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `loads`

```
#if JMA_DEBUG_PRINT
    cout << "JMA_Knowledge::loadDictConfig() loads:" << endl;
    cout << "configFile: " << configFile << endl;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `lower`

```

/** Map file name to convert between lower and upper case characters */
const char *CASE_MAP_DEF_FILE = "map-case.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## M

### `Map`

```

/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `MeCab`

```

#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Morpheme`

```
            if (isNumber(compVec[0].c_str())) {
                MorphemeList decompList;
                bool isAllNumber = true;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `MorphemeList`

```
            if (isNumber(compVec[0].c_str())) {
                MorphemeList decompList;
                bool isAllNumber = true;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `map`

```
/** Map file name to convert between Hiragana and Katakana characters */
const char *KANA_MAP_DEF_FILE = "map-kana.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `mapping`

```
    if (!kanaTable_.loadConfig(kanaFileName.c_str(), configIconv)) {
        cerr << "warning: as fails to load " << kanaFileName << ", no mapping is ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `matrix`

```
/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `mecab`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
#include "param.h"       // MeCab::Param
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `mecab_dict_index`

```
#if JMA_DEBUG_PRINT
    cout << "parameter of mecab_dict_index() to compile user dictionary: ";
    for (size_t i = 0; i < compileParam.size(); ++i) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `memory`

```
    if (!userDictionary_->copyStrToDict(osst.str(), textUserDicName.c_str())) {
        cerr << "fail to copy text user dictionary from stream to memo...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `middle`

```
            isLoadConfig = true;
            string line, left, middle, right;
            istringstream iss;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `more`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `morp`

```

                    Morpheme morp;
                    int charCount = convertFromStr<int>(compVec[i]);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `must`

```
    const int posSize = tokenizeCSV(userNounPOS, t);
    assert(posSize > 0 && "the user noun POS size must be positive");

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## N

### `NORM_FORM_OFFSET_DEFAULT`

```
/** Default value of norm form feature offset */
const int NORM_FORM_OFFSET_DEFAULT = 9;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `name`

```

using namespace std;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `names`

```

using namespace std;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `namespace`

```

using namespace std;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `next`

```
                    for (int j = 0; j < charCount; ++j) {
                        if (const char *p = tokenizer.next())
                            mo...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `norm`

```

/** Default value of norm form feature offset */
const int NORM_FORM_OFFSET_DEFAULT = 9;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `not`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `noun`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `nouns`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `npos`

```
        j = str.find_first_of(delimit, i);
        if (j != string::npos) {
            compVec.push_back(str.substr(i, j - i));
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `number`

```
 * \param compVec the vector to store each tokenized components, the original contents are removed, such as "1", "2", "3"
 * \return the number of com...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `numbers`

```
                if (!isValidCharCount || tokenizer.next()) {
                    cerr << "unmatched character numbers in line: " << line << endl;
    ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## O

### `offset`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ofstream`

```
#include <cassert>
#include <fstream> // ifstream, ofstream
#include <iostream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `only`

```
                if (!isAllNumber) {
                    cerr << "invalid format, only digit is allowed in decomposition pattern: " << pattern << endl;...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `open`

```
    // file "sys.bin"
    if (!dictionary_->open(systemDictPath_.c_str())) {
        cerr << "fail to open system dictionary: " << systemDictPath_ << ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `original`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `osst`

```

    ostringstream osst;
    // append source files of user dictionary
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ost`

```
#include <fstream> // ifstream, ofstream
#include <iostream>
#include <sstream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ostream`

```
#include <fstream> // ifstream, ofstream
#include <iostream>
#include <sstream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ostringstream`

```

    ostringstream osst;
    // append source files of user dictionary
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `ostrs`

```
    istringstream iss;
    ostringstream ostrs;
    while (getline(in, line)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `output`

```
        iss.str(line);
        ostrs.str(""); // reset output string stream to empty

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `overwrite`

```

    // if already created, just overwrite it
    if (binUserDic_.empty() && !userDictionary_->create(binUserDic_)) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## P

### `POS`

```
/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `POSTable`

```

const POSTable &JMA_Knowledge::getPOSTable() const { return posTable_; }

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `POS_COMBINE_DEF_FILE`

```
/** POS combination rule file name */
const char *POS_COMBINE_DEF_FILE = "compound.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `POS_FORMAT_FULL_CATEGORY`

```

    const char *userNounPOS = posTable_.getPOS(userNounIndex, POSTable::POS_FORMAT_FULL_CATEGORY);
    if (!userNounPOS) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `POS_ID_DEF_FILE`

```
/** POS index definition file name */
const char *POS_ID_DEF_FILE = "pos-id.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Param`

```
#include "mecab.h"       // MeCab::Tagger
#include "param.h"       // MeCab::Param

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `param`

```
#include "mecab.h"       // MeCab::Tagger
#include "param.h"       // MeCab::Param

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `parameter`

```

    // construct parameter to compile user dictionary
    vector<char *> compileParam;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `path`

```
    cout << "JMA_Knowledge::loadDict()" << endl;
    cout << "system dictionary path: " << systemDictPath_ << endl << endl;
#endif
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `paths`

```

    // check if the directory paths exist
    if (isDirExist(txtDirPath) == false) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `pattern`

```

    string line, word, pattern;
    istringstream iss;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `pos`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `positive`

```
    const int posSize = tokenizeCSV(userNounPOS, t);
    assert(posSize > 0 && "the user noun POS size must be positive");

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `predefined`

```

    // the source encoding type could be predefined by the "dictionary-charset" entry in "dicrc" file under source directory path,
    // if the sour...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `pronunciation`

```
                    if (compVec.size() != decompList.size()) {
                        cerr << "invalid format, the pronunciation pattern size is not ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `push_back`

```
        if (j != string::npos) {
            compVec.push_back(str.substr(i, j - i));
            i = j + 1;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## R

### `READ_FORM_OFFSET_DEFAULT`

```
/** Default value of read form feature offset */
const int READ_FORM_OFFSET_DEFAULT = 7;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `reach`

```

                // should reach the word end
                if (!isValidCharCount || tokenizer.next()) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `read`

```

/** Default value of read form feature offset */
const int READ_FORM_OFFSET_DEFAULT = 7;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `recognized`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `release`

```
    if (!binUserDic_.empty())
        userDictionary_->release(binUserDic_.c_str());

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `remove`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `removed`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `represents`

```
/**
 * Check whether the string represents a decimal number.
 * \param str the string to check
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `reset`

```
    value = getMapValue(configMap, "binary-charset");
    EncodeType type = Knowledge::ENCODE_TYPE_NUM; // reset
    if (value)
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `result`

```
    stringstream convertor;
    Target result;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `return`

```
 * \param str source string
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target woul...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `returned`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `rewrite`

```
/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `right`

```
/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `rule`

```

/** POS combination rule file name */
const char *POS_COMBINE_DEF_FILE = "compound.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `rules`

```
    string posCombineName = createFilePath(systemDictPath_.c_str(), POS_COMBINE_DEF_FILE);
    // load POS combine rules
    if (!posTable_.loadCombin...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## S

### `SENTENCE_SEPARATOR_DEF_FILE`

```
/** Sentence separator definition file name */
const char *SENTENCE_SEPARATOR_DEF_FILE = "sent-sep.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Sentence`

```

/** Sentence separator definition file name */
const char *SENTENCE_SEPARATOR_DEF_FILE = "sent-sep.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `System`

```

/** System dictionary archive */
const char *DICT_ARCHIVE_FILE = "sys.bin";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `second`

```
        return 0;
    return &itr->second;
}
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sent`

```
#include "jma_dictionary.h"
#include "sentence.h"
#include "tokenizer.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sentence`

```
#include "jma_dictionary.h"
#include "sentence.h"
#include "tokenizer.h"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sep`

```

/** Sentence separator definition file name */
const char *SENTENCE_SEPARATOR_DEF_FILE = "sent-sep.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `separator`

```

/** Sentence separator definition file name */
const char *SENTENCE_SEPARATOR_DEF_FILE = "sent-sep.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `separators`

```

    // remove existing separators
    sentSeps_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `set`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `should`

```

                // should reach the word end
                if (!isValidCharCount || tokenizer.next()) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `size`

```
    const char *delimit = ",";
    string::size_type i, j;
    i = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `size_t`

```
    const char *delimit = ",";
    string::size_type i, j;
    i = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `size_type`

```
    const char *delimit = ",";
    string::size_type i, j;
    i = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sizeof`

```
    // definition files
    size_t configNum = sizeof(DICT_DEF_FILES) / sizeof(DICT_DEF_FILES[0]);
    for (size_t i = 0; i < configNum; ++i) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `smaller`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `source`

```

/** Dictionary configure file, used in both source and binary dictionaries */
const char *DICT_CONFIG_FILE = "dicrc";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `specific`

```
    if (!posTable_.loadCombineRule(posCombineName.c_str())) {
        cerr << "warning: as " << posCombineName << " not exists, no rules is defined to...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `src`

```

    const char *srcEnc = Knowledge::encodeStr(configEncodeType_);
    const char *destEnc = Knowledge::encodeStr(getEncodeType());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `srcFiles`

```
    // source files to compile into archive
    vector<string> srcFiles;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sstream`

```
#include <iostream>
#include <sstream>

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `std`

```

using namespace std;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `stop`

```

    // remove existing stop words
    stopWords_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `store`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `str`

```
#include <cassert>
#include <fstream> // ifstream, ofstream
#include <iostream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `stream`

```
#include <cassert>
#include <fstream> // ifstream, ofstream
#include <iostream>
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `string`

```
/**
 * Convert string to the value of type \e Target.
 * \param str source string
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `stringstream`

```
Target convertFromStr(const string &str) {
    stringstream convertor;
    Target result;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `substr`

```
        if (j != string::npos) {
            compVec.push_back(str.substr(i, j - i));
            i = j + 1;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `such`

```
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenize...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `sys`

```
/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `system`

```
JMA_Knowledge::~JMA_Knowledge() {
    if (!systemDictPath_.empty())
        dictionary_->close(systemDictPath_.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## T

### `Tagger`

```
#include "iconv_utils.h" // MeCab::Iconv
#include "mecab.h"       // MeCab::Tagger
#include "param.h"       // MeCab::Param
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Target`

```
/**
 * Convert string to the value of type \e Target.
 * \param str source string
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `Tokenize`

```
/**
 * Tokenize CSV string to each components.
 * \param str the string in CSV format, such as "1,2,3"
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `table`

```
    string posFileName = createFilePath(systemDictPath_.c_str(), POS_ID_DEF_FILE);
    // load POS table
    if (!posTable_.loadConfig(posFileName.c_s...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tagger`

```
MeCab::Tagger *JMA_Knowledge::createTagger() const {
    // construct parameter to create tagger
    string taggerParam("-d ");
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tags`

```
    if (!posTable_.loadCombineRule(posCombineName.c_str())) {
        cerr << "warning: as " << posCombineName << " not exists, no rules is defined to...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `target`

```
 * \param str source string
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target woul...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `template`

```
 */
template <class Target>
Target convertFromStr(const string &str) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `temporary`

```

    // load into temporary instance to check the result
    MeCab::Tagger *tagger = createTagger();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `text`

```

    // create text user dictionary
    string textUserDicName;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `text_`

```
    if (dict) {
        istringstream ist(string(dict->text_, dict->length_));
        if (ist.good()) {
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `the`

```

/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `they`

```
    // the encoding type of text user dictionary,
    // as they have been converted to destination encoding in convertTxtToCSV(),
    // use destinat...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `this`

```
    if (!in) {
        cerr << "fail to open user dictionary " << fileName << ", ignoring this file." << endl;
        return count;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tokenize`

```
#include "sentence.h"
#include "tokenizer.h"

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tokenized`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tokenizer`

```
#include "sentence.h"
#include "tokenizer.h"

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `tokens`

```
    if (!posTable_.loadCombineRule(posCombineName.c_str())) {
        cerr << "warning: as " << posCombineName << " not exists, no rules is defined to...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `true`

```
 * \param str the string to check
 * \return true for number, false for not number
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `type`

```

/** default character encode type of dictionary config files */
jma::Knowledge::EncodeType DEFAULT_CONFIG_ENCODE_TYPE = jma::Knowledge::ENCODE_TYPE_E...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## U

### `USER`

```
/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `USER_NOUN_COST`

```
/** the cost value of user defined noun, the smaller the value, the more likely user defined nouns are recognized */
const int USER_NOUN_COST = 0;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `USER_NOUN_POS_DEFAULT`

```
/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `UserDictFileType`

```

unsigned int JMA_Knowledge::convertTxtToCSV(const UserDictFileType &userDicFile, std::ostream &ost) {
    unsigned int count = 0;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `under`

```

    // the source encoding type could be predefined by the "dictionary-charset" entry in "dicrc" file under source directory path,
    // if the sour...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `unk`

```
/** Dictionary binary files */
const char *DICT_BINARY_FILES[] = {"unk.dic", "char.bin", "sys.dic", "matrix.bin"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `unknown`

```
        configEncodeType_ = DEFAULT_CONFIG_ENCODE_TYPE;
        cerr << "unknown dictionary config charset, use default charset " << DEFAULT_CONFIG_EN...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `unmatched`

```
                if (!isValidCharCount || tokenizer.next()) {
                    cerr << "unmatched character numbers in line: " << line << endl;
    ...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `unnecessary`

```

    // text user file is unnecessary after binary format is compiled
    userDictionary_->release(textUserDicName.c_str());
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `unsigned`

```
 */
unsigned int tokenizeCSV(const string &str, vector<string> &compVec) {
    compVec.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `upper`

```

/** Map file name to convert between lower and upper case characters */
const char *CASE_MAP_DEF_FILE = "map-case.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `use`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `used`

```

/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `user`

```

/** default pos of user defined noun if not set in "dicrc" */
const char *USER_NOUN_POS_DEFAULT = "N-USER";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `using`

```

using namespace std;

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## V

### `value`

```
namespace {
/** Default value of base form feature offset */
const int BASE_FORM_OFFSET_DEFAULT = 6;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `vector`

```
 * \param str the string in CSV format, such as "1,2,3"
 * \param compVec the vector to store each tokenized components, the original contents are rem...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `version`

```
 * \author Jun Jiang
 * \version 0.1
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `void`

```

void JMA_Knowledge::loadDictConfig() {
    map<string, string> configMap;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


## W

### `WIDTH_MAP_DEF_FILE`

```
/** Map file name to convert between half and full width characters */
const char *WIDTH_MAP_DEF_FILE = "map-width.def";

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `warning`

```
    if (!posTable_.loadCombineRule(posCombineName.c_str())) {
        cerr << "warning: as " << posCombineName << " not exists, no rules is defined to...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `whether`

```
/**
 * Check whether the string represents a decimal number.
 * \param str the string to check
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `while`

```
    i = 0;
    while (i < str.size()) {
        j = str.find_first_of(delimit, i);
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `whole`

```

            // combine compVec into whole read form
            string wholeRead;
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `width`

```

/** Map file name to convert between half and full width characters */
const char *WIDTH_MAP_DEF_FILE = "map-width.def";
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `with`

```
    if (!posTable_.loadCombineRule(posCombineName.c_str())) {
        cerr << "warning: as " << posCombineName << " not exists, no rules is defined to...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `word`

```

    // remove existing stop words
    stopWords_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `words`

```

    // remove existing stop words
    stopWords_.clear();
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `work`

```
    if (!loadSentenceSeparatorConfig(sentSepFileName.c_str(), configIconv)) {
        cerr << "warning: as fails to load " << sentSepFileName << ", An...
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `would`

```
 * \return target value of type \e Target
 * \attention if the convertion failed, the default value of type \e Target would be returned instead.
 */
```

[↑ Back to docs](jma_knowledge_cpp_docs.md)

### `write`

```
/** Dictionary definition files used to compile dictionary */
const char *DICT_DEF_FILES[] = {"rewrite.def", "left-id.def", "right-id.def"};

```

[↑ Back to docs](jma_knowledge_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
