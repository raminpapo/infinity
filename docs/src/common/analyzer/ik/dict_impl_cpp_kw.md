# Keywords Index: dict_impl.cpp

**Source:** `src/common/analyzer/ik/dict_impl.cpp`
**Total Keywords:** 167

---


## A

### `AddWords`

```

void Dictionary::AddWords(const std::vector<std::string> &words) {
    if (!words.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `attribute_regex`

```
    while (std::getline(ss, line)) {
        std::regex attribute_regex(R"#(<entry key="([^"]+)">([^<]+)</entry>)#");
        std::smatch match;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `auto`

```
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
            WalkFileTree(files, entry.path()...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## B

### `begin`

```
        if (!word.empty()) {
            dict->FillSegment(std::vector<wchar_t>(word.begin(), word.end()));
        }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `bool`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `buffer`

```
    if (input.is_open()) {
        std::stringstream buffer;
        buffer << input.rdbuf();
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## C

### `CharacterUtil`

```
        line = DictTrim(line);
        std::wstring word = CharacterUtil::UTF8ToUTF16(line);
        if (!word.empty() && word[0] == L'\uFEFF') {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `cerr`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `cfg`

```
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `char`

```
import :status;
import :character_util;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `char_array`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array) { return main_dict_->Match(char_array); }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `character_util`

```
import :status;
import :character_util;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `conf_dir_`

```
    fs::path ik_root = root / "ik";
    conf_dir_ = ik_root.string();
}
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `config_file`

```
    fs::path root(conf_dir_);
    fs::path config_file = root / FILE_NAME;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `const`

```

const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `content`

```
        buffer << input.rdbuf();
        std::string content = buffer.str();
        ParseProperties(content);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `critical`

```

Status Dictionary::LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name) {
    fs::path file(file_pat...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `current_index`

```

Hit *Dictionary::MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit) {
    DictSegment *ds = matched_hit->GetMa...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## D

### `Dict`

```

std::string DictTrim(const std::string &str) {
    if (str.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `DictSegment`

```

Status Dictionary::LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name) {
    fs::path file(file_pat...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `DictTrim`

```

std::string DictTrim(const std::string &str) {
    if (str.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Dictionary`

```

Dictionary::Dictionary(const std::string &dir) {
    fs::path root(dir);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `DisableSegment`

```
            if (!word.empty()) {
                main_dict_->DisableSegment(std::vector<wchar_t>(word.begin(), word.end()));
            }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `DisableWords`

```

void Dictionary::DisableWords(const std::vector<std::string> &words) {
    if (!words.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `dic`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `dict`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `dir`

```

Dictionary::Dictionary(const std::string &dir) {
    fs::path root(dir);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `directory_iterator`

```
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
            WalkFileTree(files, entry.path()...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## E

### `EXT_DICT`

```
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
const std::string EXT_STOP = "ext_stopwords";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `EXT_STOP`

```
const std::string EXT_DICT = "ext_dict";
const std::string EXT_STOP = "ext_stopwords";

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Ext`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Extra`

```
            std::string file = fs::path(conf_dir_) / fs::path(ext_dict_name).string();
            load_status = LoadDictFile(main_dict_.get(), file, ...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `else`

```
        files.push_back(path.string());
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `empty`

```
std::string DictTrim(const std::string &str) {
    if (str.empty()) {
        return str;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `end`

```

    std::size_t end = str.size() - 1;
    while (end > start && IsSpaceOrNewline(str[end])) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `endl`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `entry`

```
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
            WalkFileTree(files, entry.path()...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_dict`

```
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
const std::string EXT_STOP = "ext_stopwords";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_dict_cfg`

```
    std::vector<std::string> ext_dict_files;
    std::string ext_dict_cfg = GetProperty(EXT_DICT);
    if (!ext_dict_cfg.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_dict_files`

```
std::vector<std::string> Dictionary::GetExtDictionarys() {
    std::vector<std::string> ext_dict_files;
    std::string ext_dict_cfg = GetProperty(EXT...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_dict_name`

```
    if (!ext_dict_files.empty()) {
        for (const std::string &ext_dict_name : ext_dict_files) {
            std::string file = fs::path(conf_dir_...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_stopword_dict_cfg`

```
    std::vector<std::string> ext_stopword_dict_files;
    std::string ext_stopword_dict_cfg = GetProperty(EXT_STOP);
    if (!ext_stopword_dict_cfg.em...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_stopword_dict_file`

```
std::vector<std::string> Dictionary::GetExtStopWordDictionarys() {
    std::vector<std::string> ext_stopword_dict_files;
    std::string ext_stopword_...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_stopword_dict_files`

```
std::vector<std::string> Dictionary::GetExtStopWordDictionarys() {
    std::vector<std::string> ext_stopword_dict_files;
    std::string ext_stopword_...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ext_stopwords`

```
const std::string EXT_DICT = "ext_dict";
const std::string EXT_STOP = "ext_stopwords";

```

[↑ Back to docs](dict_impl_cpp_docs.md)


## F

### `FILE_NAME`

```
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `FillSegment`

```
        if (!word.empty()) {
            dict->FillSegment(std::vector<wchar_t>(word.begin(), word.end()));
        }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `false`

```
    std::string file = fs::path(conf_dir_) / fs::path(PATH_DIC_MAIN).string();
    Status load_status = LoadDictFile(main_dict_.get(), file, false, "M...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `file`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `file_path`

```

Status Dictionary::LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name) {
    fs::path file(file_pat...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `files`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `for`

```
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
            WalkFileTree(files, entry.path()...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `found`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)


## G

### `GetExtDictionarys`

```

std::vector<std::string> Dictionary::GetExtDictionarys() {
    std::vector<std::string> ext_dict_files;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `GetExtStopWordDictionarys`

```

std::vector<std::string> Dictionary::GetExtStopWordDictionarys() {
    std::vector<std::string> ext_stopword_dict_files;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `GetMatchedDictSegment`

```
Hit *Dictionary::MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit) {
    DictSegment *ds = matched_hit->GetMat...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `GetProperty`

```
    std::vector<std::string> ext_dict_files;
    std::string ext_dict_cfg = GetProperty(EXT_DICT);
    if (!ext_dict_cfg.empty()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `get`

```
    std::string line;
    while (std::getline(is, line)) {
        line = DictTrim(line);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(is, line)) {
        line = DictTrim(line);
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## H

### `Hit`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array) { return main_dict_->Match(char_array); }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `hit`

```
import :ik_dict_segment;
import :hit;
import :status;
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## I

### `IKAnalyzer`

```
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
    if (!input.is_open()) {
        return Status::InvalidAnalyzerFile(config_file);
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `IsMatch`

```
    std::unique_ptr<Hit> hit(stop_words_->Match(char_array, begin, length));
    return hit->IsMatch();
}
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `IsSpaceOrNewline`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `IsStopWord`

```

bool Dictionary::IsStopWord(const std::vector<wchar_t> &char_array, int begin, int length) {
    std::unique_ptr<Hit> hit(stop_words_->Match(char_arr...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ifstream`

```

    std::ifstream input(config_file);
    if (!input.is_open()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ik_dict`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ik_dict_segment`

```
import :ik_dict;
import :ik_dict_segment;
import :hit;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ik_root`

```
    fs::path root(dir);
    fs::path ik_root = root / "ik";
    conf_dir_ = ik_root.string();
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `impl`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `import`

```

import :ik_dict;
import :ik_dict_segment;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `input`

```

    std::ifstream input(config_file);
    if (!input.is_open()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `int`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array, int begin, int length) {
    return main_dict_->Match(char_array, begin, len...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `is_directory`

```
        files.push_back(path.string());
    } else if (fs::is_directory(path)) {
        for (const auto &entry : fs::directory_iterator(path)) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `is_open`

```
    std::ifstream input(config_file);
    if (!input.is_open()) {
        return Status::InvalidAnalyzerFile(config_file);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `is_regular_file`

```
    fs::path path(path_str);
    if (fs::is_regular_file(path)) {
        files.push_back(path.string());
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `isspace`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)


## K

### `key`

```
    while (std::getline(ss, line)) {
        std::regex attribute_regex(R"#(<entry key="([^"]+)">([^<]+)</entry>)#");
        std::smatch match;
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## L

### `Load`

```

Status Dictionary::Load() {
    Status load_status;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadDictFile`

```

Status Dictionary::LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name) {
    fs::path file(file_pat...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadExtDict`

```
    }
    load_status = LoadExtDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadMainDict`

```

    load_status = LoadMainDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadPrepDict`

```
    }
    load_status = LoadPrepDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadQuantifierDict`

```
    }
    load_status = LoadQuantifierDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadStopWordDict`

```
    }
    load_status = LoadStopWordDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadSuffixDict`

```
    }
    load_status = LoadSuffixDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `LoadSurnameDict`

```
    }
    load_status = LoadSurnameDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Loading`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `length`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array, int begin, int length) {
    return main_dict_->Match(char_array, begin, len...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `line`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `load_status`

```
Status Dictionary::Load() {
    Status load_status;
    fs::path root(conf_dir_);
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## M

### `Main`

```

    load_status = LoadMainDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Match`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array) { return main_dict_->Match(char_array); }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `MatchInMainDict`

```

Hit *Dictionary::MatchInMainDict(const std::vector<wchar_t> &char_array) { return main_dict_->Match(char_array); }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `MatchInQuantifierDict`

```

Hit *Dictionary::MatchInQuantifierDict(const std::vector<wchar_t> &char_array, int begin, int length) {
    return quantifier_dict_->Match(char_array...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `MatchWithHit`

```

Hit *Dictionary::MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit) {
    DictSegment *ds = matched_hit->GetMa...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `main`

```

const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `main_dict_`

```
            if (!word.empty()) {
                main_dict_->FillSegment(std::vector<wchar_t>(word.begin(), word.end()));
            }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `make_unique`

```
Status Dictionary::LoadMainDict() {
    main_dict_ = std::make_unique<DictSegment>(L'\0');
    std::string file = fs::path(conf_dir_) / fs::path(PATH_...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `match`

```

Hit *Dictionary::MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit) {
    DictSegment *ds = matched_hit->GetMa...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `matched_hit`

```

Hit *Dictionary::MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit) {
    DictSegment *ds = matched_hit->GetMa...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `module`

```
module infinity_core:ik_dict.impl;

```

[↑ Back to docs](dict_impl_cpp_docs.md)


## N

### `name`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `not`

```
    } else {
        std::cerr << "[Ext Loading] file not found: " << path << std::endl;
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## P

### `PATH_DIC_MAIN`

```

const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `PATH_DIC_PREP`

```
const std::string PATH_DIC_SUFFIX = "suffix.dic";
const std::string PATH_DIC_PREP = "preposition.dic";
const std::string PATH_DIC_STOP = "stopword.dic...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `PATH_DIC_QUANTIFIER`

```
const std::string PATH_DIC_SURNAME = "surname.dic";
const std::string PATH_DIC_QUANTIFIER = "quantifier.dic";
const std::string PATH_DIC_SUFFIX = "suf...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `PATH_DIC_STOP`

```
const std::string PATH_DIC_PREP = "preposition.dic";
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.x...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `PATH_DIC_SUFFIX`

```
const std::string PATH_DIC_QUANTIFIER = "quantifier.dic";
const std::string PATH_DIC_SUFFIX = "suffix.dic";
const std::string PATH_DIC_PREP = "preposi...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `PATH_DIC_SURNAME`

```
const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
const std::string PATH_DIC_QUANTIFIER = "quantifier....
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `ParseProperties`

```
        std::string content = buffer.str();
        ParseProperties(content);
    }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Preposition`

```
    std::string file = fs::path(conf_dir_) / fs::path(PATH_DIC_PREP).string();
    Status load_status = LoadDictFile(prep_dict_.get(), file, true, "Pr...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `path`

```
Dictionary::Dictionary(const std::string &dir) {
    fs::path root(dir);
    fs::path ik_root = root / "ik";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `path_str`

```

void Dictionary::WalkFileTree(std::vector<std::string> &files, const std::string &path_str) {
    fs::path path(path_str);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `prep_dict_`

```
Status Dictionary::LoadPrepDict() {
    prep_dict_ = std::make_unique<DictSegment>(L'\0');
    std::string file = fs::path(conf_dir_) / fs::path(PATH_...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `preposition`

```
const std::string PATH_DIC_SUFFIX = "suffix.dic";
const std::string PATH_DIC_PREP = "preposition.dic";
const std::string PATH_DIC_STOP = "stopword.dic...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `props_`

```
            std::string value = match[2].str();
            props_[key] = value;
        }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `push_back`

```
    if (fs::is_regular_file(path)) {
        files.push_back(path.string());
    } else if (fs::is_directory(path)) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## Q

### `Quantifier`

```
    }
    load_status = LoadQuantifierDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `quantifier`

```
const std::string PATH_DIC_SURNAME = "surname.dic";
const std::string PATH_DIC_QUANTIFIER = "quantifier.dic";
const std::string PATH_DIC_SUFFIX = "suf...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `quantifier_dict_`

```
Hit *Dictionary::MatchInQuantifierDict(const std::vector<wchar_t> &char_array, int begin, int length) {
    return quantifier_dict_->Match(char_array,...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## R

### `rdbuf`

```
        std::stringstream buffer;
        buffer << input.rdbuf();
        std::string content = buffer.str();
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `regex`

```
    while (std::getline(ss, line)) {
        std::regex attribute_regex(R"#(<entry key="([^"]+)">([^<]+)</entry>)#");
        std::smatch match;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `regex_search`

```
        std::smatch match;
        if (std::regex_search(line, match, attribute_regex)) {
            std::string key = match[1].str();
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `return`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `root`

```
Dictionary::Dictionary(const std::string &dir) {
    fs::path root(dir);
    fs::path ik_root = root / "ik";
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## S

### `Status`

```

Status Dictionary::Load() {
    Status load_status;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Stopwords`

```
    std::string file = fs::path(conf_dir_) / fs::path(PATH_DIC_STOP).string();
    load_status = LoadDictFile(stop_words_.get(), file, false, "Main St...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Suffix`

```
    }
    load_status = LoadSuffixDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `Surname`

```
    }
    load_status = LoadSurnameDict();
    if (!load_status.ok()) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `size`

```

    std::size_t start = 0;
    while (start < str.size() && IsSpaceOrNewline(str[start])) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `size_t`

```

    std::size_t start = 0;
    while (start < str.size() && IsSpaceOrNewline(str[start])) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `smatch`

```
        std::regex attribute_regex(R"#(<entry key="([^"]+)">([^<]+)</entry>)#");
        std::smatch match;
        if (std::regex_search(line, match,...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `start`

```

    std::size_t start = 0;
    while (start < str.size() && IsSpaceOrNewline(str[start])) {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `static_cast`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `status`

```
import :hit;
import :status;
import :character_util;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `stop_words_`

```
bool Dictionary::IsStopWord(const std::vector<wchar_t> &char_array, int begin, int length) {
    std::unique_ptr<Hit> hit(stop_words_->Match(char_arra...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `stopword`

```
const std::string PATH_DIC_PREP = "preposition.dic";
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.x...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `str`

```

const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `string`

```

const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `stringstream`

```
    if (input.is_open()) {
        std::stringstream buffer;
        buffer << input.rdbuf();
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `substr`

```
    }
    return str.substr(start, end - start + 1);
}
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `suffix`

```
const std::string PATH_DIC_QUANTIFIER = "quantifier.dic";
const std::string PATH_DIC_SUFFIX = "suffix.dic";
const std::string PATH_DIC_PREP = "preposi...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `suffix_dict_`

```
Status Dictionary::LoadSuffixDict() {
    suffix_dict_ = std::make_unique<DictSegment>(L'\0');
    std::string file = fs::path(conf_dir_) / fs::path(P...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `surname`

```
const std::string PATH_DIC_MAIN = "main.dic";
const std::string PATH_DIC_SURNAME = "surname.dic";
const std::string PATH_DIC_QUANTIFIER = "quantifier....
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `surname_dict_`

```
Status Dictionary::LoadSurnameDict() {
    surname_dict_ = std::make_unique<DictSegment>(L'\0');
    std::string file = fs::path(conf_dir_) / fs::path...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## T

### `true`

```
    std::string file = fs::path(conf_dir_) / fs::path(PATH_DIC_SURNAME).string();
    Status load_status = LoadDictFile(surname_dict_.get(), file, tru...
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## U

### `UTF8ToUTF16`

```
        line = DictTrim(line);
        std::wstring word = CharacterUtil::UTF8ToUTF16(line);
        if (!word.empty() && word[0] == L'\uFEFF') {
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `unique_ptr`

```
bool Dictionary::IsStopWord(const std::vector<wchar_t> &char_array, int begin, int length) {
    std::unique_ptr<Hit> hit(stop_words_->Match(char_arra...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `unsigned`

```

bool IsSpaceOrNewline(char c) { return std::isspace(static_cast<unsigned char>(c)) || c == '\n' || c == '\r'; }

```

[↑ Back to docs](dict_impl_cpp_docs.md)


## V

### `value`

```
            std::string key = match[1].str();
            std::string value = match[2].str();
            props_[key] = value;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `vector`

```

void Dictionary::WalkFileTree(std::vector<std::string> &files, const std::string &path_str) {
    fs::path path(path_str);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `void`

```

void Dictionary::WalkFileTree(std::vector<std::string> &files, const std::string &path_str) {
    fs::path path(path_str);
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## W

### `WalkFileTree`

```

void Dictionary::WalkFileTree(std::vector<std::string> &files, const std::string &path_str) {
    fs::path path(path_str);
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `wchar_t`

```
        if (!word.empty()) {
            dict->FillSegment(std::vector<wchar_t>(word.begin(), word.end()));
        }
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `while`

```
    std::size_t start = 0;
    while (start < str.size() && IsSpaceOrNewline(str[start])) {
        ++start;
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `word`

```
const std::string PATH_DIC_PREP = "preposition.dic";
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.x...
```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `words`

```
const std::string EXT_DICT = "ext_dict";
const std::string EXT_STOP = "ext_stopwords";

```

[↑ Back to docs](dict_impl_cpp_docs.md)

### `wstring`

```
        line = DictTrim(line);
        std::wstring word = CharacterUtil::UTF8ToUTF16(line);
        if (!word.empty() && word[0] == L'\uFEFF') {
```

[↑ Back to docs](dict_impl_cpp_docs.md)


## X

### `xml`

```
const std::string PATH_DIC_STOP = "stopword.dic";
const std::string FILE_NAME = "IKAnalyzer.cfg.xml";
const std::string EXT_DICT = "ext_dict";
```

[↑ Back to docs](dict_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
