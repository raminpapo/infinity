# Keywords Index: analyze_context_impl.cpp

**Source:** `src/common/analyzer/ik/analyze_context_impl.cpp`
**Total Keywords:** 97

---


## A

### `AddLexeme`

```

bool AnalyzeContext::AddLexeme(Lexeme *lexeme) { return org_lexemes_->AddLexeme(lexeme); }

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `AddLexemePath`

```

void AnalyzeContext::AddLexemePath(LexemePath *path) {
    if (path != nullptr) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `AnalyzeContext`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `Append`

```
            if (Lexeme::TYPE_CNUM == next_lexeme->GetLexemeType()) {
                append_ok = result->Append(*next_lexeme, Lexeme::TYPE_CNUM);
    ...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `analyze_context`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `append_ok`

```
            Lexeme *next_lexeme = results_.front();
            bool append_ok = false;
            if (Lexeme::TYPE_CNUM == next_lexeme->GetLexemeTyp...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `assign`

```
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `available_`

```
    last_useless_char_num_ = 0;
    available_ = 0;
}
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## B

### `begin`

```
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `bool`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `break`

```
                std::wstring(segment_buff_.begin() + result->GetBegin(), segment_buff_.begin() + result->GetBegin() + result->GetLength()));
         ...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `buff_offset_`

```
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## C

### `CHAR_CHINESE`

```
void AnalyzeContext::OutputSingleCJK(int index) {
    if (CharacterUtil::CHAR_CHINESE == char_types_[index]) {
        Lexeme *single_char_lexeme = ne...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `CHAR_OTHER_CJK`

```
        results_.push_back(single_char_lexeme);
    } else if (CharacterUtil::CHAR_OTHER_CJK == char_types_[index]) {
        Lexeme *single_char_lexe...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `CHAR_USELESS`

```
    for (; index <= cursor_;) {
        if (CharacterUtil::CHAR_USELESS == char_types_[index]) {
            index++;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `CharacterUtil`

```
    cursor_ = 0;
    segment_buff_[cursor_] = CharacterUtil::Regularize(segment_buff_[cursor_], true);
    char_types_[cursor_] = CharacterUtil::Ident...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `Compound`

```
        results_.pop_front();
        Compound(result);
        if (!dict_->IsStopWord(segment_buff_, result->GetBegin(), result->GetLength())) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `char_types_`

```
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
    last_useless_char_num_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `character_util`

```
import :quick_sort_set;
import :character_util;
import :lexeme;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `clear`

```
    }
    path_map_.clear();
}
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `continue`

```
            last_useless_char_num_++;
            continue;
        }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `cursor_`

```
    buff_offset_ = 0;
    cursor_ = 0;
    last_useless_char_num_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## D

### `Dictionary`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `delete`

```
        } else {
            delete result;
            result = nullptr;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `dict`

```
import :lexeme_path;
import :ik_dict;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `dict_`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## E

### `else`

```
        return true;
    } else {
        return false;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `empty`

```
    Lexeme *result = nullptr;
    while (!results_.empty()) {
        result = results_.front();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `end`

```
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## F

### `FillBuffer`

```

int AnalyzeContext::FillBuffer(std::wstring &text) {
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `false`

```
    } else {
        return false;
    }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `for`

```
    int index = 0;
    for (; index <= cursor_;) {
        if (CharacterUtil::CHAR_USELESS == char_types_[index]) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `front`

```
    while (!results_.empty()) {
        result = results_.front();
        results_.pop_front();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## G

### `GetBegin`

```
                results_.push_back(l);
                index = l->GetBegin() + l->GetLength();
                l = path->PollFirst();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `GetLength`

```
                results_.push_back(l);
                index = l->GetBegin() + l->GetLength();
                l = path->PollFirst();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `GetLexemeType`

```
    if (!results_.empty()) {
        if (Lexeme::TYPE_ARABIC == result->GetLexemeType()) {
            Lexeme *next_lexeme = results_.front();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `GetNextLexeme`

```

Lexeme *AnalyzeContext::GetNextLexeme() {
    Lexeme *result = nullptr;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `GetPathBegin`

```
    if (path != nullptr) {
        path_map_[path->GetPathBegin()] = std::unique_ptr<LexemePath>(path);
    }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `get`

```
        last_useless_char_num_ = 0;
        LexemePath *path = path_map_[index].get();
        if (path != nullptr) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## I

### `IdentifyCharType`

```
    segment_buff_[cursor_] = CharacterUtil::Regularize(segment_buff_[cursor_], true);
    char_types_[cursor_] = CharacterUtil::IdentifyCharType(segme...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `InitCursor`

```

void AnalyzeContext::InitCursor() {
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `IsStopWord`

```
        Compound(result);
        if (!dict_->IsStopWord(segment_buff_, result->GetBegin(), result->GetLength())) {
            result->SetLexemeText(
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `ik_dict`

```
import :lexeme_path;
import :ik_dict;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `ik_smart`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `ik_smart_`

```
namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
    buff_offset_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `impl`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `import`

```

import :analyze_context;
import :quick_sort_set;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `index`

```
void AnalyzeContext::OutputToResult() {
    int index = 0;
    for (; index <= cursor_;) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `int`

```

int AnalyzeContext::FillBuffer(std::wstring &text) {
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## L

### `Lexeme`

```

bool AnalyzeContext::AddLexeme(Lexeme *lexeme) { return org_lexemes_->AddLexeme(lexeme); }

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `LexemePath`

```

void AnalyzeContext::AddLexemePath(LexemePath *path) {
    if (path != nullptr) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `last_useless_char_num_`

```
    cursor_ = 0;
    last_useless_char_num_ = 0;
    available_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `lexeme`

```
import :character_util;
import :lexeme;
import :lexeme_path;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `lexeme_path`

```
import :lexeme;
import :lexeme_path;
import :ik_dict;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## M

### `MoveCursor`

```

bool AnalyzeContext::MoveCursor() {
    if (cursor_ < available_ - 1) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `make_unique`

```
void AnalyzeContext::Reset() {
    org_lexemes_ = std::make_unique<QuickSortSet>();
    available_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `module`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
AnalyzeContext::AnalyzeContext(Dictionary *dict, bool ik_smart) : dict_(dict), ik_smart_(ik_smart) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `new`

```
    if (CharacterUtil::CHAR_CHINESE == char_types_[index]) {
        Lexeme *single_char_lexeme = new Lexeme(buff_offset_, index, 1, Lexeme::TYPE_CNCH...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `next_lexeme`

```
        if (Lexeme::TYPE_ARABIC == result->GetLexemeType()) {
            Lexeme *next_lexeme = results_.front();
            bool append_ok = false;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `nullptr`

```
void AnalyzeContext::AddLexemePath(LexemePath *path) {
    if (path != nullptr) {
        path_map_[path->GetPathBegin()] = std::unique_ptr<LexemePath...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## O

### `OutputSingleCJK`

```
                    for (; index < l->GetBegin(); index++) {
                        OutputSingleCJK(index);
                    }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `OutputToResult`

```

void AnalyzeContext::OutputToResult() {
    int index = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `org_lexemes_`

```

bool AnalyzeContext::AddLexeme(Lexeme *lexeme) { return org_lexemes_->AddLexeme(lexeme); }

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## P

### `PollFirst`

```
        if (path != nullptr) {
            Lexeme *l = path->PollFirst();
            while (l != nullptr) {
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `path`

```
import :lexeme;
import :lexeme_path;
import :ik_dict;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `path_map_`

```
    if (path != nullptr) {
        path_map_[path->GetPathBegin()] = std::unique_ptr<LexemePath>(path);
    }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `pop_front`

```
        result = results_.front();
        results_.pop_front();
        Compound(result);
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `push_back`

```
            while (l != nullptr) {
                results_.push_back(l);
                index = l->GetBegin() + l->GetLength();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## Q

### `QuickSortSet`

```
void AnalyzeContext::Reset() {
    org_lexemes_ = std::make_unique<QuickSortSet>();
    available_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `quick_sort_set`

```
import :analyze_context;
import :quick_sort_set;
import :character_util;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## R

### `Regularize`

```
    cursor_ = 0;
    segment_buff_[cursor_] = CharacterUtil::Regularize(segment_buff_[cursor_], true);
    char_types_[cursor_] = CharacterUtil::Ident...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `Reset`

```

void AnalyzeContext::Reset() {
    org_lexemes_ = std::make_unique<QuickSortSet>();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `read_count`

```
    cursor_ = 0;
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `resize`

```
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
    last_useless_char_num_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `result`

```
            while (l != nullptr) {
                results_.push_back(l);
                index = l->GetBegin() + l->GetLength();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `results_`

```
            while (l != nullptr) {
                results_.push_back(l);
                index = l->GetBegin() + l->GetLength();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `return`

```
    cursor_ = 0;
    return read_count;
}
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## S

### `SetLexemeText`

```
        if (!dict_->IsStopWord(segment_buff_, result->GetBegin(), result->GetLength())) {
            result->SetLexemeText(
                std::wstr...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `segment_buff_`

```
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
    char_types_.resize(segment_buff_.size());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `single_char_lexeme`

```
    if (CharacterUtil::CHAR_CHINESE == char_types_[index]) {
        Lexeme *single_char_lexeme = new Lexeme(buff_offset_, index, 1, Lexeme::TYPE_CNCH...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `size`

```
    cursor_ = 0;
    int read_count = text.size();
    segment_buff_.assign(text.begin(), text.end());
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## T

### `TYPE_ARABIC`

```
    if (!results_.empty()) {
        if (Lexeme::TYPE_ARABIC == result->GetLexemeType()) {
            Lexeme *next_lexeme = results_.front();
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `TYPE_CNCHAR`

```
    if (CharacterUtil::CHAR_CHINESE == char_types_[index]) {
        Lexeme *single_char_lexeme = new Lexeme(buff_offset_, index, 1, Lexeme::TYPE_CNCH...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `TYPE_CNUM`

```
            bool append_ok = false;
            if (Lexeme::TYPE_CNUM == next_lexeme->GetLexemeType()) {
                append_ok = result->Append(*n...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `TYPE_COUNT`

```
                append_ok = result->Append(*next_lexeme, Lexeme::TYPE_CNUM);
            } else if (Lexeme::TYPE_COUNT == next_lexeme->GetLexemeType()...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `TYPE_CQUAN`

```
            } else if (Lexeme::TYPE_COUNT == next_lexeme->GetLexemeType()) {
                append_ok = result->Append(*next_lexeme, Lexeme::TYPE_CQU...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `TYPE_OTHER_CJK`

```
    } else if (CharacterUtil::CHAR_OTHER_CJK == char_types_[index]) {
        Lexeme *single_char_lexeme = new Lexeme(buff_offset_, index, 1, Lexeme::...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `text`

```
module infinity_core:analyze_context.impl;

```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `true`

```
    cursor_ = 0;
    segment_buff_[cursor_] = CharacterUtil::Regularize(segment_buff_[cursor_], true);
    char_types_[cursor_] = CharacterUtil::Ident...
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## U

### `unique_ptr`

```
    if (path != nullptr) {
        path_map_[path->GetPathBegin()] = std::unique_ptr<LexemePath>(path);
    }
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## V

### `void`

```

void AnalyzeContext::InitCursor() {
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


## W

### `while`

```
            Lexeme *l = path->PollFirst();
            while (l != nullptr) {
                results_.push_back(l);
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)

### `wstring`

```

int AnalyzeContext::FillBuffer(std::wstring &text) {
    cursor_ = 0;
```

[↑ Back to docs](analyze_context_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
