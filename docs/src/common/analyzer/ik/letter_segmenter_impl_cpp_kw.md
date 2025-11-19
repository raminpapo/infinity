# Keywords Index: letter_segmenter_impl.cpp

**Source:** `src/common/analyzer/ik/letter_segmenter_impl.cpp`
**Total Keywords:** 66

---


## A

### `AddLexeme`

```
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            if (!context->Add...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `Analyze`

```

void LetterSegmenter::Analyze(AnalyzeContext *context) {
    ProcessEnglishLetter(context);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `AnalyzeContext`

```

void LetterSegmenter::Analyze(AnalyzeContext *context) {
    ProcessEnglishLetter(context);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `analyze_context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `arabic_end_`

```
    arabic_start_ = -1;
    arabic_end_ = -1;
}
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `arabic_start_`

```
    english_end_ = -1;
    arabic_start_ = -1;
    arabic_end_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `auto`

```
bool LetterSegmenter::IsLetterConnector(wchar_t input) {
    auto it = std::lower_bound(Letter_Connector.begin(), Letter_Connector.end(), input);
    ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## B

### `begin`

```
LetterSegmenter::LetterSegmenter() {
    std::sort(Letter_Connector.begin(), Letter_Connector.end());
    std::sort(Num_Connector.begin(), Num_Connect...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `bool`

```

bool LetterSegmenter::ProcessMixLetter(AnalyzeContext *context) {
    bool need_lock = false;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## C

### `CHAR_ARABIC`

```
    if (start_ == -1) {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentC...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `CHAR_ENGLISH`

```
    if (start_ == -1) {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentC...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `CHAR_USELESS`

```
            end_ = context->GetCursor();
        } else if (CharacterUtil::CHAR_USELESS == context->GetCurrentCharType() && IsLetterConnector(context-...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `CharacterUtil`

```
    if (start_ == -1) {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentC...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `character_util`

```
import :lexeme;
import :character_util;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `const`

```
namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## D

### `delete`

```
            if (!context->AddLexeme(new_lexeme))
                delete new_lexeme;
            start_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## E

### `else`

```
        }
    } else {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentCh...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `end`

```
LetterSegmenter::LetterSegmenter() {
    std::sort(Letter_Connector.begin(), Letter_Connector.end());
    std::sort(Num_Connector.begin(), Num_Connect...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `end_`

```
    start_ = -1;
    end_ = -1;
    english_start_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `english_end_`

```
    english_start_ = -1;
    english_end_ = -1;
    arabic_start_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `english_start_`

```
    end_ = -1;
    english_start_ = -1;
    english_end_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## F

### `false`

```
bool LetterSegmenter::ProcessMixLetter(AnalyzeContext *context) {
    bool need_lock = false;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## G

### `GetBufferOffset`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `GetCurrentChar`

```
    if (start_ == -1) {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentC...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `GetCurrentCharType`

```
    if (start_ == -1) {
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentC...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `GetCursor`

```
        if (CharacterUtil::CHAR_ARABIC == context->GetCurrentCharType() || CharacterUtil::CHAR_ENGLISH == context->GetCurrentCharType()) {
           ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## I

### `IsBufferConsumed`

```

    if (context->IsBufferConsumed() && (start_ != -1 && end_ != -1)) {
        Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, en...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `IsLetterConnector`

```
            end_ = context->GetCursor();
        } else if (CharacterUtil::CHAR_USELESS == context->GetCurrentCharType() && IsLetterConnector(context-...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `IsNumConnector`

```
            arabic_end_ = context->GetCursor();
        } else if (CharacterUtil::CHAR_USELESS == context->GetCurrentCharType() && IsNumConnector(cont...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `impl`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `import`

```

import :letter_segmenter;
import :segmenter;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `input`

```

bool LetterSegmenter::IsLetterConnector(wchar_t input) {
    auto it = std::lower_bound(Letter_Connector.begin(), Letter_Connector.end(), input);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## L

### `LETTER_SEGMENTER`

```
namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `LetterSegmenter`

```
namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `Letter_Connector`

```
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector = {L'#', L'&', L'+', ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `Lexeme`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `letter_segmenter`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :character_util;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `lower_bound`

```
bool LetterSegmenter::IsLetterConnector(wchar_t input) {
    auto it = std::lower_bound(Letter_Connector.begin(), Letter_Connector.end(), input);
    ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## M

### `module`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## N

### `Num_Connector`

```
std::vector<wchar_t> LetterSegmenter::Letter_Connector = {L'#', L'&', L'+', L'-', L'.', L'@', L'_'};
std::vector<wchar_t> LetterSegmenter::Num_Connect...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `need_lock`

```
bool LetterSegmenter::ProcessMixLetter(AnalyzeContext *context) {
    bool need_lock = false;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `new`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `new_lexeme`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## P

### `ProcessArabicLetter`

```
    ProcessEnglishLetter(context);
    ProcessArabicLetter(context);
    ProcessMixLetter(context);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `ProcessEnglishLetter`

```
void LetterSegmenter::Analyze(AnalyzeContext *context) {
    ProcessEnglishLetter(context);
    ProcessArabicLetter(context);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `ProcessMixLetter`

```
    ProcessArabicLetter(context);
    ProcessMixLetter(context);
}
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## R

### `Reset`

```

void LetterSegmenter::Reset() {
    start_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `return`

```
    }
    return need_lock;
}
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## S

### `SEGMENTER_NAME`

```
namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `segmenter`

```
module infinity_core:letter_segmenter.impl;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `sort`

```
LetterSegmenter::LetterSegmenter() {
    std::sort(Letter_Connector.begin(), Letter_Connector.end());
    std::sort(Num_Connector.begin(), Num_Connect...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `start_`

```
    std::sort(Num_Connector.begin(), Num_Connector.end());
    start_ = -1;
    end_ = -1;
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## T

### `TYPE_ARABIC`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), arabic_start_, arabic_end_ - arabic_start_ + 1, Lexeme::TYPE_...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `TYPE_ENGLISH`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), english_start_, english_end_ - english_start_ + 1, Lexeme::TY...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `TYPE_LETTER`

```
        } else {
            Lexeme *new_lexeme = new Lexeme(context->GetBufferOffset(), start_, end_ - start_ + 1, Lexeme::TYPE_LETTER);
            ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `true`

```
    } else {
        need_lock = true;
    }
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## V

### `vector`

```
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector = {L'#', L'&', L'+', ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `void`

```

void LetterSegmenter::Analyze(AnalyzeContext *context) {
    ProcessEnglishLetter(context);
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


## W

### `wchar_t`

```
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector = {L'#', L'&', L'+', ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)

### `wstring`

```
namespace infinity {
const std::wstring LetterSegmenter::SEGMENTER_NAME = L"LETTER_SEGMENTER";
std::vector<wchar_t> LetterSegmenter::Letter_Connector ...
```

[↑ Back to docs](letter_segmenter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
