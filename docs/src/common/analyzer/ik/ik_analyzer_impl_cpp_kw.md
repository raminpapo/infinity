# Keywords Index: ik_analyzer_impl.cpp

**Source:** `src/common/analyzer/ik/ik_analyzer_impl.cpp`
**Total Keywords:** 89

---


## A

### `Analyze`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `AnalyzeContext`

```
void IKAnalyzer::Init() {
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `analyze_context`

```
import :letter_segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `arbitrator`

```
import :lexeme;
import :arbitrator;
import :term;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `arbitrator_`

```
    LoadSegmenters();
    arbitrator_ = std::make_unique<IKArbitrator>();
}
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `auto`

```
    dict_ = new Dictionary(dict_path_);
    if (auto load_status = dict_->Load(); !load_status.ok()) {
        return load_status;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## B

### `bool`

```

void IKAnalyzer::SetFineGrained(bool fine_grained) {
    ik_smart_ = !fine_grained;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## C

### `CJKSegmenter`

```
    segmenters_.push_back(std::make_unique<CNQuantifierSegmenter>(dict_));
    segmenters_.push_back(std::make_unique<CJKSegmenter>(dict_));
}
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `CNQuantifierSegmenter`

```
    segmenters_.push_back(std::make_unique<LetterSegmenter>());
    segmenters_.push_back(std::make_unique<CNQuantifierSegmenter>(dict_));
    segment...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `CharacterUtil`

```
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF16(input.text_);
    context_->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `c_str`

```
        std::string token = CharacterUtil::UTF16ToUTF8(text);
        func(data, token.c_str(), token.size(), offset++, 0, false, 0);
        delete l...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `character_util`

```
import :status;
import :character_util;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `cjk_segmenter`

```
import :segmenter;
import :cjk_segmenter;
import :cn_quantifier_segmenter;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `cn_quantifier_segmenter`

```
import :cjk_segmenter;
import :cn_quantifier_segmenter;
import :letter_segmenter;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `const`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `context_`

```
void IKAnalyzer::Init() {
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## D

### `Dictionary`

```
Status IKAnalyzer::Load() {
    dict_ = new Dictionary(dict_path_);
    if (auto load_status = dict_->Load(); !load_status.ok()) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `data`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `delete`

```
    if (own_dict_) {
        delete dict_;
    }
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `dict_`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `dict_path_`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## F

### `FillBuffer`

```
    context_->Reset();
    context_->FillBuffer(line);
    context_->InitCursor();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `false`

```

IKAnalyzer::IKAnalyzer(const IKAnalyzer &other) : own_dict_(false), ik_smart_(other.ik_smart_), dict_(other.dict_) { Init(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `fine_grained`

```

void IKAnalyzer::SetFineGrained(bool fine_grained) {
    ik_smart_ = !fine_grained;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `for`

```
    context_->Reset();
    for (auto &segmenter : segmenters_) {
        segmenter->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `func`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## G

### `GetLastUselessCharNum`

```

int IKAnalyzer::GetLastUselessCharNum() { return context_->GetLastUselessCharNum(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `GetLexemeText`

```
    while ((lexeme = context_->GetNextLexeme()) != nullptr) {
        std::wstring text = lexeme->GetLexemeText();
        std::string token = Charact...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `GetNextLexeme`

```
    Lexeme *lexeme = nullptr;
    while ((lexeme = context_->GetNextLexeme()) != nullptr) {
        std::wstring text = lexeme->GetLexemeText();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `get`

```
    ik_smart_ = !fine_grained;
    if (context_.get()) {
        context_->ik_smart_ = ik_smart_;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## H

### `HookType`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## I

### `IKAnalyzer`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `IKArbitrator`

```
    LoadSegmenters();
    arbitrator_ = std::make_unique<IKArbitrator>();
}
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `Init`

```

IKAnalyzer::IKAnalyzer(const IKAnalyzer &other) : own_dict_(false), ik_smart_(other.ik_smart_), dict_(other.dict_) { Init(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `InitCursor`

```
    context_->FillBuffer(line);
    context_->InitCursor();
    do {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `ik_analyzer`

```
module infinity_core:ik_analyzer.impl;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `ik_smart_`

```

IKAnalyzer::IKAnalyzer(const IKAnalyzer &other) : own_dict_(false), ik_smart_(other.ik_smart_), dict_(other.dict_) { Init(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `impl`

```
module infinity_core:ik_analyzer.impl;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `import`

```

import :ik_analyzer;
import :segmenter;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:ik_analyzer.impl;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:ik_analyzer.impl;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `input`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `int`

```

int IKAnalyzer::GetLastUselessCharNum() { return context_->GetLastUselessCharNum(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## L

### `LetterSegmenter`

```
    segmenters_.reserve(4);
    segmenters_.push_back(std::make_unique<LetterSegmenter>());
    segmenters_.push_back(std::make_unique<CNQuantifierSeg...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `Lexeme`

```
    context_->MarkBufferOffset();
    Lexeme *lexeme = nullptr;
    while ((lexeme = context_->GetNextLexeme()) != nullptr) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `Load`

```
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
    arbitrator_ = std::make_unique<IKArbitrator>();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `LoadSegmenters`

```
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
    arbitrator_ = std::make_unique<IKArbitrator>();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `letter_segmenter`

```
import :cn_quantifier_segmenter;
import :letter_segmenter;
import :analyze_context;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :arbitrator;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `line`

```
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF16(input.text_);
    context_->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `load_status`

```
    dict_ = new Dictionary(dict_path_);
    if (auto load_status = dict_->Load(); !load_status.ok()) {
        return load_status;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## M

### `MarkBufferOffset`

```
    context_->OutputToResult();
    context_->MarkBufferOffset();
    Lexeme *lexeme = nullptr;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `MoveCursor`

```
        }
    } while (context_->MoveCursor());
    for (auto &segmenter : segmenters_) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `make_unique`

```
void IKAnalyzer::Init() {
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `module`

```
module infinity_core:ik_analyzer.impl;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `new`

```
Status IKAnalyzer::Load() {
    dict_ = new Dictionary(dict_path_);
    if (auto load_status = dict_->Load(); !load_status.ok()) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `nullptr`

```
    context_->MarkBufferOffset();
    Lexeme *lexeme = nullptr;
    while ((lexeme = context_->GetNextLexeme()) != nullptr) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## O

### `OutputToResult`

```
    arbitrator_->Process(context_.get(), ik_smart_);
    context_->OutputToResult();
    context_->MarkBufferOffset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `offset`

```
int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF1...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `other`

```

IKAnalyzer::IKAnalyzer(const IKAnalyzer &other) : own_dict_(false), ik_smart_(other.ik_smart_), dict_(other.dict_) { Init(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `own_dict_`

```

IKAnalyzer::IKAnalyzer(const IKAnalyzer &other) : own_dict_(false), ik_smart_(other.ik_smart_), dict_(other.dict_) { Init(); }

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## P

### `Process`

```
    }
    arbitrator_->Process(context_.get(), ik_smart_);
    context_->OutputToResult();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `path`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `push_back`

```
    segmenters_.reserve(4);
    segmenters_.push_back(std::make_unique<LetterSegmenter>());
    segmenters_.push_back(std::make_unique<CNQuantifierSeg...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## R

### `Reset`

```

void IKAnalyzer::Reset() {
    context_->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `reserve`

```
void IKAnalyzer::LoadSegmenters() {
    segmenters_.reserve(4);
    segmenters_.push_back(std::make_unique<LetterSegmenter>());
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `return`

```
    if (auto load_status = dict_->Load(); !load_status.ok()) {
        return load_status;
    }
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## S

### `SetFineGrained`

```

void IKAnalyzer::SetFineGrained(bool fine_grained) {
    ik_smart_ = !fine_grained;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `Status`

```

Status IKAnalyzer::Load() {
    dict_ = new Dictionary(dict_path_);
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `segmenter`

```
import :ik_analyzer;
import :segmenter;
import :cjk_segmenter;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `segmenters_`

```
void IKAnalyzer::LoadSegmenters() {
    segmenters_.reserve(4);
    segmenters_.push_back(std::make_unique<LetterSegmenter>());
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `size`

```
        std::string token = CharacterUtil::UTF16ToUTF8(text);
        func(data, token.c_str(), token.size(), offset++, 0, false, 0);
        delete l...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `status`

```
import :term;
import :status;
import :character_util;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `string`

```

IKAnalyzer::IKAnalyzer(const std::string &path) : dict_path_(path) {}

```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## T

### `Term`

```

int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `term`

```
import :arbitrator;
import :term;
import :status;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `text`

```
import :letter_segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `text_`

```
void IKAnalyzer::Init() {
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
    LoadSegmenters();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `token`

```
        std::wstring text = lexeme->GetLexemeText();
        std::string token = CharacterUtil::UTF16ToUTF8(text);
        func(data, token.c_str(), t...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `true`

```
    }
    own_dict_ = true;
    Init();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## U

### `UTF16ToUTF8`

```
        std::wstring text = lexeme->GetLexemeText();
        std::string token = CharacterUtil::UTF16ToUTF8(text);
        func(data, token.c_str(), t...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `UTF8ToUTF16`

```
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF16(input.text_);
    context_->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `unsigned`

```
int IKAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF1...
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## V

### `void`

```

void IKAnalyzer::Init() {
    context_ = std::make_unique<AnalyzeContext>(dict_, ik_smart_);
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


## W

### `while`

```
        }
    } while (context_->MoveCursor());
    for (auto &segmenter : segmenters_) {
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)

### `wstring`

```
    unsigned offset = 0;
    std::wstring line = CharacterUtil::UTF8ToUTF16(input.text_);
    context_->Reset();
```

[↑ Back to docs](ik_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
