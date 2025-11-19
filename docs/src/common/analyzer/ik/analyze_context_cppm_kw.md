# Keywords Index: analyze_context.cppm

**Source:** `src/common/analyzer/ik/analyze_context.cppm`
**Total Keywords:** 74

---


## A

### `AddLexeme`

```

    bool AddLexeme(Lexeme *lexeme);

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `AddLexemePath`

```

    void AddLexemePath(LexemePath *path);

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `AnalyzeContext`

```

export class AnalyzeContext {
public:
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `analyze_context`

```

export module infinity_core:analyze_context;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `available_`

```

    int available_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## B

### `BUFF_EXHAUST_CRITICAL`

```

    static constexpr int BUFF_EXHAUST_CRITICAL = 100;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `BUFF_SIZE`

```
public:
    static constexpr int BUFF_SIZE = 4096;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `bool`

```

    bool ik_smart_{true};

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `buff_offset_`

```

    int buff_offset_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## C

### `Compound`

```

    void Compound(Lexeme *result);
};
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `char_types_`

```

    std::vector<int> char_types_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `character_util`

```
import :quick_sort_set;
import :character_util;
import :lexeme;
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `class`

```

export class AnalyzeContext {
public:
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `const`

```
public:
    static constexpr int BUFF_SIZE = 4096;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `constexpr`

```
public:
    static constexpr int BUFF_SIZE = 4096;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `cursor_`

```

    int cursor_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## D

### `Dictionary`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `dict`

```
import :lexeme_path;
import :ik_dict;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `dict_`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## E

### `export`

```

export module infinity_core:analyze_context;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## F

### `FillBuffer`

```

    int FillBuffer(std::wstring &text);

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## G

### `GetBufferOffset`

```

    int GetBufferOffset() const { return buff_offset_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetCurrentChar`

```

    wchar_t GetCurrentChar() const { return segment_buff_[cursor_]; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetCurrentCharType`

```

    int GetCurrentCharType() const { return char_types_[cursor_]; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetCursor`

```

    int GetCursor() const { return cursor_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetLastUselessCharNum`

```

    int GetLastUselessCharNum() const { return last_useless_char_num_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetNextLexeme`

```

    Lexeme *GetNextLexeme();

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetOrgLexemes`

```

    QuickSortSet *GetOrgLexemes() { return org_lexemes_.get(); }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `GetSegmentBuff`

```

    std::vector<wchar_t> GetSegmentBuff() const { return segment_buff_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `get`

```

    QuickSortSet *GetOrgLexemes() { return org_lexemes_.get(); }

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## I

### `InitCursor`

```

    void InitCursor();

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `IsBufferConsumed`

```

    bool IsBufferConsumed() const { return cursor_ == available_ - 1; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `ik_dict`

```
import :lexeme_path;
import :ik_dict;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `ik_smart_`

```

    bool ik_smart_{true};

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `import`

```

import :quick_sort_set;
import :character_util;
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `index`

```

    void OutputSingleCJK(int index);

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:analyze_context;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:analyze_context;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `int`

```
public:
    static constexpr int BUFF_SIZE = 4096;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `is_smart`

```

    AnalyzeContext(Dictionary *dict, bool is_smart = true);

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## L

### `Lexeme`

```

    std::unordered_map<int, std::unique_ptr<LexemePath>> path_map_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `LexemePath`

```

    std::unordered_map<int, std::unique_ptr<LexemePath>> path_map_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `last_useless_char_num_`

```

    int last_useless_char_num_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `lexeme`

```
import :character_util;
import :lexeme;
import :lexeme_path;
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `lexeme_path`

```
import :lexeme;
import :lexeme_path;
import :ik_dict;
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `list`

```

    std::list<Lexeme *> results_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## M

### `MarkBufferOffset`

```

    void MarkBufferOffset() { buff_offset_ += cursor_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `MoveCursor`

```

    bool MoveCursor();

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `nullptr`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## O

### `OutputSingleCJK`

```

    void OutputSingleCJK(int index);

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `OutputToResult`

```

    void OutputToResult();

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `org_lexemes_`

```

    std::unique_ptr<QuickSortSet> org_lexemes_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## P

### `path`

```
import :lexeme;
import :lexeme_path;
import :ik_dict;
```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `path_map_`

```

    std::unordered_map<int, std::unique_ptr<LexemePath>> path_map_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `public`

```
export class AnalyzeContext {
public:
    static constexpr int BUFF_SIZE = 4096;
```

[↑ Back to docs](analyze_context_cppm_docs.md)


## Q

### `QuickSortSet`

```

    std::unique_ptr<QuickSortSet> org_lexemes_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `quick_sort_set`

```

import :quick_sort_set;
import :character_util;
```

[↑ Back to docs](analyze_context_cppm_docs.md)


## R

### `Reset`

```

    void Reset();

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `result`

```

    std::list<Lexeme *> results_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `results_`

```

    std::list<Lexeme *> results_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `return`

```

    int GetCursor() const { return cursor_; }

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## S

### `segment_buff_`

```

    std::vector<wchar_t> segment_buff_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `static`

```
public:
    static constexpr int BUFF_SIZE = 4096;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## T

### `text`

```

export module infinity_core:analyze_context;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `true`

```

    bool ik_smart_{true};

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## U

### `unique_ptr`

```

    std::unique_ptr<QuickSortSet> org_lexemes_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `unordered_map`

```

    std::unordered_map<int, std::unique_ptr<LexemePath>> path_map_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## V

### `vector`

```

    std::vector<wchar_t> segment_buff_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `void`

```

    void InitCursor();

```

[↑ Back to docs](analyze_context_cppm_docs.md)


## W

### `wchar_t`

```

    std::vector<wchar_t> segment_buff_;

```

[↑ Back to docs](analyze_context_cppm_docs.md)

### `wstring`

```

    int FillBuffer(std::wstring &text);

```

[↑ Back to docs](analyze_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
