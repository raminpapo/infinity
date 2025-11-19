# Keywords Index: cn_quantifier_segmenter_impl.cpp

**Source:** `src/common/analyzer/ik/cn_quantifier_segmenter_impl.cpp`
**Total Keywords:** 86

---


## A

### `AddLexeme`

```
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->GetBegin() + 1, Lexeme::TYPE_COUNT);
     ...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `Analyze`

```

void CNQuantifierSegmenter::Analyze(AnalyzeContext *context) {
    ProcessCNumber(context);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `AnalyzeContext`

```

void CNQuantifierSegmenter::Analyze(AnalyzeContext *context) {
    ProcessCNumber(context);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `analyze_context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `auto`

```
        if (!count_hits_.empty()) {
            for (auto it = count_hits_.begin(); it != count_hits_.end();) {
                Hit *hit = (*it).get()...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## B

### `begin`

```
        if (!count_hits_.empty()) {
            for (auto it = count_hits_.begin(); it != count_hits_.end();) {
                Hit *hit = (*it).get()...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `bool`

```

bool CNQuantifierSegmenter::NeedCountScan(AnalyzeContext *context) {
    if ((nstart_ != -1 && nend_ != -1) || !count_hits_.empty()) {
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## C

### `CHAR_CHINESE`

```
    if (nstart_ == -1 && nend_ == -1) {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCu...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `CNQuantifierSegmenter`

```

const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `CharacterUtil`

```
    if (nstart_ == -1 && nend_ == -1) {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCu...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `ChnNum`

```
const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆柒...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `ChnNumberChars`

```
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆柒捌玖拾百千万亿拾佰仟萬億兆卅廿";
std::unordered_set<wchar_t> CNQuantifierSegmenter::ChnNumber...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `character_util`

```
import :lexeme;
import :character_util;
import :ik_dict;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `clear`

```
    nend_ = -1;
    count_hits_.clear();
}
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `cn_quantifier_segmenter`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `const`

```

const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `count_hits_`

```
    nend_ = -1;
    count_hits_.clear();
}
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## D

### `Dictionary`

```

CNQuantifierSegmenter::CNQuantifierSegmenter(Dictionary *dict) : dict_(dict) {
    nstart_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `delete`

```
                    if (!context->AddLexeme(new_lexeme))
                        delete new_lexeme;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `dict`

```
import :character_util;
import :ik_dict;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `dict_`

```

CNQuantifierSegmenter::CNQuantifierSegmenter(Dictionary *dict) : dict_(dict) {
    nstart_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## E

### `else`

```
        }
    } else {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCurrentChar()) != C...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `empty`

```
    if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType()) {
        if (!count_hits_.empty()) {
            for (auto it = count_hits_.beg...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `end`

```
    nstart_ = -1;
    nend_ = -1;
    InitChnNumber();
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `erase`

```
                    if (!hit->IsPrefix()) {
                        it = count_hits_.erase(it);
                    } else {
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## F

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `find`

```
    if (nstart_ == -1 && nend_ == -1) {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCu...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `for`

```
void CNQuantifierSegmenter::InitChnNumber() {
    for (wchar_t nChar : ChnNum) {
        ChnNumberChars.insert(nChar);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## G

### `GetBegin`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetBufferOffset`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetCurrentChar`

```
    if (nstart_ == -1 && nend_ == -1) {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCu...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetCurrentCharType`

```
    if (nstart_ == -1 && nend_ == -1) {
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCu...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetCursor`

```
        if (CharacterUtil::CHAR_CHINESE == context->GetCurrentCharType() && ChnNumberChars.find(context->GetCurrentChar()) != ChnNumberChars.end()) {
...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetLength`

```
            if ((Lexeme::TYPE_CNUM == l->GetLexemeType() || Lexeme::TYPE_ARABIC == l->GetLexemeType()) &&
                (l->GetBegin() + l->GetLengt...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetLexemeType`

```
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
            if ((Lexeme::TYPE_CNUM == l->GetLexemeType() || Lexeme::TYPE_ARABIC == l->Ge...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetOrgLexemes`

```
    } else {
        if (!context->GetOrgLexemes()->IsEmpty()) {
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `GetSegmentBuff`

```
                Hit *hit = (*it).get();
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);
             ...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `get`

```
            for (auto it = count_hits_.begin(); it != count_hits_.end();) {
                Hit *hit = (*it).get();
                hit = dict_->Match...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## H

### `Hit`

```
            for (auto it = count_hits_.begin(); it != count_hits_.end();) {
                Hit *hit = (*it).get();
                hit = dict_->Match...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `hit`

```
import :cn_quantifier_segmenter;
import :hit;
import :segmenter;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## I

### `InitChnNumber`

```

void CNQuantifierSegmenter::InitChnNumber() {
    for (wchar_t nChar : ChnNum) {
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `IsBufferConsumed`

```

    if (context->IsBufferConsumed() && (nstart_ != -1 && nend_ != -1)) {
        OutputNumLexeme(context);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `IsEmpty`

```
    } else {
        if (!context->GetOrgLexemes()->IsEmpty()) {
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `IsMatch`

```
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);
                if (hit->IsMatch()) {
               ...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `IsPrefix`

```

                    if (!hit->IsPrefix()) {
                        it = count_hits_.erase(it);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `IsUnmatch`

```

                } else if (hit->IsUnmatch()) {
                    it = count_hits_.erase(it);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `ik_dict`

```
import :character_util;
import :ik_dict;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `impl`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `import`

```

import :cn_quantifier_segmenter;
import :hit;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `insert`

```
    for (wchar_t nChar : ChnNum) {
        ChnNumberChars.insert(nChar);
    }
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## L

### `Lexeme`

```
        } else {
            OutputNumLexeme(context);
            nstart_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :character_util;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## M

### `MatchInQuantifierDict`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInQuantifierDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_ch...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `MatchWithHit`

```
                Hit *hit = (*it).get();
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);
             ...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `module`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `move`

```
            if (single_char_hit->IsPrefix()) {
                count_hits_.push_back(std::move(single_char_hit));
            }
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## N

### `NeedCountScan`

```
void CNQuantifierSegmenter::ProcessCount(AnalyzeContext *context) {
    if (!NeedCountScan(context)) {
        return;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `nend_`

```
    nstart_ = -1;
    nend_ = -1;
    InitChnNumber();
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `new`

```
                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->Get...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `new_lexeme`

```
                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->Get...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `nstart_`

```
CNQuantifierSegmenter::CNQuantifierSegmenter(Dictionary *dict) : dict_(dict) {
    nstart_ = -1;
    nend_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## O

### `OutputNumLexeme`

```
        } else {
            OutputNumLexeme(context);
            nstart_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## P

### `PeekLast`

```
        if (!context->GetOrgLexemes()->IsEmpty()) {
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
            if ((Lexeme::TYPE_CNUM =...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `ProcessCNumber`

```
void CNQuantifierSegmenter::Analyze(AnalyzeContext *context) {
    ProcessCNumber(context);
    ProcessCount(context);
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `ProcessCount`

```
    ProcessCNumber(context);
    ProcessCount(context);
}
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `push_back`

```
            if (single_char_hit->IsPrefix()) {
                count_hits_.push_back(std::move(single_char_hit));
            }
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## Q

### `QUAN_SEGMENTER`

```

const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## R

### `Reset`

```

void CNQuantifierSegmenter::Reset() {
    nstart_ = -1;
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `return`

```
    if (!NeedCountScan(context)) {
        return;
    }
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## S

### `SEGMENTER_NAME`

```

const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `segmenter`

```
module infinity_core:cn_quantifier_segmenter.impl;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `single_char_hit`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInQuantifierDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_ch...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## T

### `TYPE_ARABIC`

```
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
            if ((Lexeme::TYPE_CNUM == l->GetLexemeType() || Lexeme::TYPE_ARABIC == l->Ge...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `TYPE_CNUM`

```
            Lexeme *l = context->GetOrgLexemes()->PeekLast();
            if ((Lexeme::TYPE_CNUM == l->GetLexemeType() || Lexeme::TYPE_ARABIC == l->Ge...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `TYPE_COUNT`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `true`

```
    if ((nstart_ != -1 && nend_ != -1) || !count_hits_.empty()) {
        return true;
    } else {
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## U

### `unique_ptr`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInQuantifierDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_ch...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `unordered_set`

```
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆柒捌玖拾百千万亿拾佰仟萬億兆卅廿";
std::unordered_set<wchar_t> CNQuantifierSegmenter::ChnNumber...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## V

### `void`

```

void CNQuantifierSegmenter::InitChnNumber() {
    for (wchar_t nChar : ChnNum) {
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


## W

### `wchar_t`

```
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆柒捌玖拾百千万亿拾佰仟萬億兆卅廿";
std::unordered_set<wchar_t> CNQuantifierSegmenter::ChnNumber...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)

### `wstring`

```

const std::wstring CNQuantifierSegmenter::SEGMENTER_NAME = L"QUAN_SEGMENTER";
const std::wstring CNQuantifierSegmenter::ChnNum = L"一二两三四五六七八九十零壹贰叁肆伍陆...
```

[↑ Back to docs](cn_quantifier_segmenter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
