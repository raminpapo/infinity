# Keywords Index: cn_quantifier_segmenter.cppm

**Source:** `src/common/analyzer/ik/cn_quantifier_segmenter.cppm`
**Total Keywords:** 47

---


## A

### `Analyze`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `AnalyzeContext`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `analyze_context`

```
import :segmenter;
import :analyze_context;
import :ik_dict;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## B

### `bool`

```

    bool NeedCountScan(AnalyzeContext *context);

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## C

### `CNQuantifierSegmenter`

```

export class CNQuantifierSegmenter : public Segmenter {
public:
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `ChnNum`

```

    static const std::wstring ChnNum;
    static std::unordered_set<wchar_t> ChnNumberChars;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `ChnNumberChars`

```
    static const std::wstring ChnNum;
    static std::unordered_set<wchar_t> ChnNumberChars;
    static void InitChnNumber();
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `class`

```

export class CNQuantifierSegmenter : public Segmenter {
public:
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `cn_quantifier_segmenter`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `const`

```
public:
    static const std::wstring SEGMENTER_NAME;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `context`

```
import :segmenter;
import :analyze_context;
import :ik_dict;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `count_hits_`

```

    std::list<std::unique_ptr<Hit>> count_hits_;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## D

### `Dictionary`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `dict`

```
import :analyze_context;
import :ik_dict;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `dict_`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## E

### `export`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## H

### `Hit`

```

    std::list<std::unique_ptr<Hit>> count_hits_;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `hit`

```

import :hit;
import :segmenter;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## I

### `InitChnNumber`

```
    static std::unordered_set<wchar_t> ChnNumberChars;
    static void InitChnNumber();

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `ik_dict`

```
import :analyze_context;
import :ik_dict;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `import`

```

import :hit;
import :segmenter;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `infinity`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `int`

```

    int nstart_;
    int nend_;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## L

### `list`

```

    std::list<std::unique_ptr<Hit>> count_hits_;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## M

### `module`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## N

### `NeedCountScan`

```

    bool NeedCountScan(AnalyzeContext *context);

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `nend_`

```
    int nstart_;
    int nend_;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `nstart_`

```

    int nstart_;
    int nend_;
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `nullptr`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## O

### `OutputNumLexeme`

```

    void OutputNumLexeme(AnalyzeContext *context);
};
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `override`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## P

### `ProcessCNumber`

```

    void ProcessCNumber(AnalyzeContext *context);

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `ProcessCount`

```

    void ProcessCount(AnalyzeContext *context);

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `public`

```

export class CNQuantifierSegmenter : public Segmenter {
public:
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## R

### `Reset`

```

    void Reset() override;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## S

### `SEGMENTER_NAME`

```
public:
    static const std::wstring SEGMENTER_NAME;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `Segmenter`

```

export class CNQuantifierSegmenter : public Segmenter {
public:
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `segmenter`

```
export module infinity_core:cn_quantifier_segmenter;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `static`

```
public:
    static const std::wstring SEGMENTER_NAME;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## U

### `unique_ptr`

```

    std::list<std::unique_ptr<Hit>> count_hits_;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `unordered_set`

```
    static const std::wstring ChnNum;
    static std::unordered_set<wchar_t> ChnNumberChars;
    static void InitChnNumber();
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## V

### `void`

```
    static std::unordered_set<wchar_t> ChnNumberChars;
    static void InitChnNumber();

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


## W

### `wchar_t`

```
    static const std::wstring ChnNum;
    static std::unordered_set<wchar_t> ChnNumberChars;
    static void InitChnNumber();
```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)

### `wstring`

```
public:
    static const std::wstring SEGMENTER_NAME;

```

[↑ Back to docs](cn_quantifier_segmenter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
