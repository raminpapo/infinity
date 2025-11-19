# Keywords Index: dict.cppm

**Source:** `src/common/analyzer/ik/dict.cppm`
**Total Keywords:** 74

---


## A

### `AddWords`

```

    void AddWords(const std::vector<std::string> &words);

```

[↑ Back to docs](dict_cppm_docs.md)


## B

### `begin`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array, int begin, int length);

```

[↑ Back to docs](dict_cppm_docs.md)

### `bool`

```

    Status LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name);

```

[↑ Back to docs](dict_cppm_docs.md)


## C

### `char_array`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array);

```

[↑ Back to docs](dict_cppm_docs.md)

### `class`

```
namespace infinity {
export class Dictionary {
public:
```

[↑ Back to docs](dict_cppm_docs.md)

### `conf_dir_`

```

    std::string conf_dir_;
    std::unordered_map<std::string, std::string> props_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `const`

```

    Dictionary(const std::string &dir);

```

[↑ Back to docs](dict_cppm_docs.md)

### `content`

```
private:
    void ParseProperties(const std::string &content);
};
```

[↑ Back to docs](dict_cppm_docs.md)

### `critical`

```

    Status LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name);

```

[↑ Back to docs](dict_cppm_docs.md)

### `current_index`

```

    Hit *MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit);

```

[↑ Back to docs](dict_cppm_docs.md)


## D

### `DictSegment`

```
public:
    std::unique_ptr<DictSegment> main_dict_;
    std::unique_ptr<DictSegment> quantifier_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `Dictionary`

```
namespace infinity {
export class Dictionary {
public:
```

[↑ Back to docs](dict_cppm_docs.md)

### `DisableWords`

```

    void DisableWords(const std::vector<std::string> &words);

```

[↑ Back to docs](dict_cppm_docs.md)

### `dict`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)

### `dir`

```

    std::string conf_dir_;
    std::unordered_map<std::string, std::string> props_;
```

[↑ Back to docs](dict_cppm_docs.md)


## E

### `end`

```
    std::string GetProperty(const std::string &key) {
        if (props_.find(key) != props_.end()) {
            return props_[key];
```

[↑ Back to docs](dict_cppm_docs.md)

### `export`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)


## F

### `file_path`

```

    Status LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name);

```

[↑ Back to docs](dict_cppm_docs.md)

### `files`

```

    void WalkFileTree(std::vector<std::string> &files, const std::string &path_str);

```

[↑ Back to docs](dict_cppm_docs.md)

### `find`

```
    std::string GetProperty(const std::string &key) {
        if (props_.find(key) != props_.end()) {
            return props_[key];
```

[↑ Back to docs](dict_cppm_docs.md)


## G

### `GetDictRoot`

```

    std::string GetDictRoot() { return conf_dir_; }

```

[↑ Back to docs](dict_cppm_docs.md)

### `GetExtDictionarys`

```

    std::vector<std::string> GetExtDictionarys();

```

[↑ Back to docs](dict_cppm_docs.md)

### `GetExtStopWordDictionarys`

```

    std::vector<std::string> GetExtStopWordDictionarys();

```

[↑ Back to docs](dict_cppm_docs.md)

### `GetProperty`

```

    std::string GetProperty(const std::string &key) {
        if (props_.find(key) != props_.end()) {
```

[↑ Back to docs](dict_cppm_docs.md)


## H

### `Hit`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array);

```

[↑ Back to docs](dict_cppm_docs.md)

### `hit`

```
import :ik_dict_segment;
import :hit;
import :status;
```

[↑ Back to docs](dict_cppm_docs.md)


## I

### `IsStopWord`

```

    bool IsStopWord(const std::vector<wchar_t> &char_array, int begin, int length);

```

[↑ Back to docs](dict_cppm_docs.md)

### `ik_dict`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)

### `ik_dict_segment`

```

import :ik_dict_segment;
import :hit;
```

[↑ Back to docs](dict_cppm_docs.md)

### `import`

```

import :ik_dict_segment;
import :hit;
```

[↑ Back to docs](dict_cppm_docs.md)

### `infinity`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)

### `int`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array, int begin, int length);

```

[↑ Back to docs](dict_cppm_docs.md)


## K

### `key`

```

    std::string GetProperty(const std::string &key) {
        if (props_.find(key) != props_.end()) {
```

[↑ Back to docs](dict_cppm_docs.md)


## L

### `Load`

```

    Status Load();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadDictFile`

```

    Status LoadDictFile(DictSegment *dict, const std::string &file_path, bool critical, const std::string &name);

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadExtDict`

```

    Status LoadExtDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadMainDict`

```

    Status LoadMainDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadPrepDict`

```

    Status LoadPrepDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadQuantifierDict`

```

    Status LoadQuantifierDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadStopWordDict`

```

    Status LoadStopWordDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadSuffixDict`

```

    Status LoadSuffixDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `LoadSurnameDict`

```

    Status LoadSurnameDict();

```

[↑ Back to docs](dict_cppm_docs.md)

### `length`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array, int begin, int length);

```

[↑ Back to docs](dict_cppm_docs.md)


## M

### `MatchInMainDict`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array);

```

[↑ Back to docs](dict_cppm_docs.md)

### `MatchInQuantifierDict`

```

    Hit *MatchInQuantifierDict(const std::vector<wchar_t> &char_array, int begin, int length);

```

[↑ Back to docs](dict_cppm_docs.md)

### `MatchWithHit`

```

    Hit *MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit);

```

[↑ Back to docs](dict_cppm_docs.md)

### `main_dict_`

```
public:
    std::unique_ptr<DictSegment> main_dict_;
    std::unique_ptr<DictSegment> quantifier_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `matched_hit`

```

    Hit *MatchWithHit(const std::vector<wchar_t> &char_array, int current_index, Hit *matched_hit);

```

[↑ Back to docs](dict_cppm_docs.md)

### `module`

```
export module infinity_core:ik_dict;

```

[↑ Back to docs](dict_cppm_docs.md)


## N

### `name`

```

namespace infinity {
export class Dictionary {
```

[↑ Back to docs](dict_cppm_docs.md)

### `namespace`

```

namespace infinity {
export class Dictionary {
```

[↑ Back to docs](dict_cppm_docs.md)


## P

### `ParseProperties`

```
private:
    void ParseProperties(const std::string &content);
};
```

[↑ Back to docs](dict_cppm_docs.md)

### `path_str`

```

    void WalkFileTree(std::vector<std::string> &files, const std::string &path_str);

```

[↑ Back to docs](dict_cppm_docs.md)

### `prep_dict_`

```
    std::unique_ptr<DictSegment> suffix_dict_;
    std::unique_ptr<DictSegment> prep_dict_;

```

[↑ Back to docs](dict_cppm_docs.md)

### `private`

```

private:
    void ParseProperties(const std::string &content);
```

[↑ Back to docs](dict_cppm_docs.md)

### `props_`

```
    std::string conf_dir_;
    std::unordered_map<std::string, std::string> props_;

```

[↑ Back to docs](dict_cppm_docs.md)

### `public`

```
export class Dictionary {
public:
    std::unique_ptr<DictSegment> main_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)


## Q

### `quantifier_dict_`

```
    std::unique_ptr<DictSegment> main_dict_;
    std::unique_ptr<DictSegment> quantifier_dict_;
    std::unique_ptr<DictSegment> stop_words_;
```

[↑ Back to docs](dict_cppm_docs.md)


## R

### `return`

```
        if (props_.find(key) != props_.end()) {
            return props_[key];
        }
```

[↑ Back to docs](dict_cppm_docs.md)


## S

### `Status`

```

    Status Load();

```

[↑ Back to docs](dict_cppm_docs.md)

### `status`

```
import :hit;
import :status;

```

[↑ Back to docs](dict_cppm_docs.md)

### `std`

```
public:
    std::unique_ptr<DictSegment> main_dict_;
    std::unique_ptr<DictSegment> quantifier_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `stop_words_`

```
    std::unique_ptr<DictSegment> quantifier_dict_;
    std::unique_ptr<DictSegment> stop_words_;
    std::unique_ptr<DictSegment> surname_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `string`

```

    std::string conf_dir_;
    std::unordered_map<std::string, std::string> props_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `suffix_dict_`

```
    std::unique_ptr<DictSegment> surname_dict_;
    std::unique_ptr<DictSegment> suffix_dict_;
    std::unique_ptr<DictSegment> prep_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `surname_dict_`

```
    std::unique_ptr<DictSegment> stop_words_;
    std::unique_ptr<DictSegment> surname_dict_;
    std::unique_ptr<DictSegment> suffix_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)


## U

### `unique_ptr`

```
public:
    std::unique_ptr<DictSegment> main_dict_;
    std::unique_ptr<DictSegment> quantifier_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)

### `unordered_map`

```
    std::string conf_dir_;
    std::unordered_map<std::string, std::string> props_;

```

[↑ Back to docs](dict_cppm_docs.md)


## V

### `vector`

```

    void WalkFileTree(std::vector<std::string> &files, const std::string &path_str);

```

[↑ Back to docs](dict_cppm_docs.md)

### `void`

```

    void WalkFileTree(std::vector<std::string> &files, const std::string &path_str);

```

[↑ Back to docs](dict_cppm_docs.md)


## W

### `WalkFileTree`

```

    void WalkFileTree(std::vector<std::string> &files, const std::string &path_str);

```

[↑ Back to docs](dict_cppm_docs.md)

### `wchar_t`

```

    Hit *MatchInMainDict(const std::vector<wchar_t> &char_array);

```

[↑ Back to docs](dict_cppm_docs.md)

### `words`

```
    std::unique_ptr<DictSegment> quantifier_dict_;
    std::unique_ptr<DictSegment> stop_words_;
    std::unique_ptr<DictSegment> surname_dict_;
```

[↑ Back to docs](dict_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
