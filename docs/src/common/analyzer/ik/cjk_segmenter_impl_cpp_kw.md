# Keywords Index: cjk_segmenter_impl.cpp

**Source:** `src/common/analyzer/ik/cjk_segmenter_impl.cpp`
**Total Keywords:** 61

---


## A

### `AddLexeme`

```
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->GetBegin() + 1, Lexeme::TYPE_CNWORD);
    ...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `Analyze`

```

void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `AnalyzeContext`

```

void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `analyze_context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `auto`

```
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## B

### `begin`

```
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## C

### `CHAR_USELESS`

```
void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
        if (!tmp_hits_.e...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `CJKSegmenter`

```
namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `CJK_SEGMENTER`

```
namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `CharacterUtil`

```
void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
        if (!tmp_hits_.e...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `character_util`

```
import :lexeme;
import :character_util;
import :ik_dict;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `cjk_segmenter`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `clear`

```
    } else {
        tmp_hits_.clear();
    }
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `const`

```
namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `context`

```
import :segmenter;
import :analyze_context;
import :lexeme;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## D

### `Dictionary`

```

CJKSegmenter::CJKSegmenter(Dictionary *dict) : dict_(dict) {}

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `delete`

```
                    if (!context->AddLexeme(new_lexeme))
                        delete new_lexeme;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `dict`

```
import :character_util;
import :ik_dict;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `dict_`

```

CJKSegmenter::CJKSegmenter(Dictionary *dict) : dict_(dict) {}

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## E

### `else`

```
                        it = tmp_hits_.erase(it);
                    } else {
                        ++it;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `empty`

```
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin()...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `end`

```
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `erase`

```
                    if (!hit->IsPrefix()) {
                        it = tmp_hits_.erase(it);
                    } else {
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## F

### `for`

```
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## G

### `GetBegin`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `GetBufferOffset`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `GetCurrentCharType`

```
void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
        if (!tmp_hits_.e...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `GetCursor`

```
                Hit *hit = (*it).get();
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `GetSegmentBuff`

```
                Hit *hit = (*it).get();
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `get`

```
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
                hit = dict_->MatchWith...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## H

### `Hit`

```
            for (auto it = tmp_hits_.begin(); it != tmp_hits_.end();) {
                Hit *hit = (*it).get();
                hit = dict_->MatchWith...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `hit`

```
import :cjk_segmenter;
import :hit;
import :segmenter;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## I

### `IsBufferConsumed`

```

    if (context->IsBufferConsumed()) {
        tmp_hits_.clear();
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `IsMatch`

```

                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `IsPrefix`

```

                    if (!hit->IsPrefix()) {
                        it = tmp_hits_.erase(it);
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `IsUnmatch`

```

                } else if (hit->IsUnmatch()) {
                    it = tmp_hits_.erase(it);
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `ik_dict`

```
import :character_util;
import :ik_dict;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `impl`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `import`

```

import :cjk_segmenter;
import :hit;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## L

### `Lexeme`

```
                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->Get...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :character_util;
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## M

### `MatchInMainDict`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInMainDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_char_hit...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `MatchWithHit`

```
                Hit *hit = (*it).get();
                hit = dict_->MatchWithHit(context->GetSegmentBuff(), context->GetCursor(), hit);

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `module`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `move`

```
            if (single_char_hit->IsPrefix()) {
                tmp_hits_.push_back(std::move(single_char_hit));
            }
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `new`

```
                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->Get...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `new_lexeme`

```
                if (hit->IsMatch()) {
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->Get...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## P

### `push_back`

```
            if (single_char_hit->IsPrefix()) {
                tmp_hits_.push_back(std::move(single_char_hit));
            }
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## R

### `Reset`

```

void CJKSegmenter::Reset() { tmp_hits_.clear(); }

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## S

### `SEGMENTER_NAME`

```
namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `segmenter`

```
module infinity_core:cjk_segmenter.impl;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `single_char_hit`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInMainDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_char_hit...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## T

### `TYPE_CNWORD`

```
                    Lexeme *new_lexeme =
                        new Lexeme(context->GetBufferOffset(), hit->GetBegin(), context->GetCursor() - hit->G...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)

### `tmp_hits_`

```
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
        if (!tmp_hits_.empty()) {
            for (auto it = tmp_hits_.begin()...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## U

### `unique_ptr`

```

        std::unique_ptr<Hit> single_char_hit(dict_->MatchInMainDict(context->GetSegmentBuff(), context->GetCursor(), 1));
        if (single_char_hit...
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## V

### `void`

```

void CJKSegmenter::Analyze(AnalyzeContext *context) {
    if (CharacterUtil::CHAR_USELESS != context->GetCurrentCharType()) {
```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


## W

### `wstring`

```
namespace infinity {
const std::wstring CJKSegmenter::SEGMENTER_NAME = L"CJK_SEGMENTER";

```

[↑ Back to docs](cjk_segmenter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
