# Keywords Index: letter_segmenter.cppm

**Source:** `src/common/analyzer/ik/letter_segmenter.cppm`
**Total Keywords:** 42

---


## A

### `Analyze`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `AnalyzeContext`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `analyze_context`

```
import :segmenter;
import :analyze_context;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `arabic_end_`

```

    int arabic_end_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `arabic_start_`

```

    int arabic_start_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## B

### `bool`

```

    bool ProcessMixLetter(AnalyzeContext *context);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## C

### `class`

```

export class LetterSegmenter : public Segmenter {
public:
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `const`

```
public:
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `context`

```
import :segmenter;
import :analyze_context;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## E

### `end_`

```

    int end_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `english_end_`

```

    int english_end_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `english_start_`

```

    int english_start_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `export`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## I

### `IsLetterConnector`

```

    bool IsLetterConnector(wchar_t input);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `IsNumConnector`

```

    bool IsNumConnector(wchar_t input);
};
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `import`

```

import :segmenter;
import :analyze_context;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `infinity`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `input`

```

    bool IsLetterConnector(wchar_t input);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `int`

```

    int start_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## L

### `LetterSegmenter`

```

export class LetterSegmenter : public Segmenter {
public:
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `Letter_Connector`

```
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
    static std::vector<wchar_t> Num_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `letter_segmenter`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## M

### `module`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## N

### `Num_Connector`

```
    static std::vector<wchar_t> Letter_Connector;
    static std::vector<wchar_t> Num_Connector;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## O

### `override`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## P

### `ProcessArabicLetter`

```

    bool ProcessArabicLetter(AnalyzeContext *context);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `ProcessEnglishLetter`

```

    bool ProcessEnglishLetter(AnalyzeContext *context);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `ProcessMixLetter`

```

    bool ProcessMixLetter(AnalyzeContext *context);

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `public`

```

export class LetterSegmenter : public Segmenter {
public:
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## R

### `Reset`

```

    void Reset() override;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## S

### `SEGMENTER_NAME`

```
public:
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `Segmenter`

```

export class LetterSegmenter : public Segmenter {
public:
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `segmenter`

```
export module infinity_core:letter_segmenter;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `start_`

```

    int start_;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `static`

```
public:
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## V

### `vector`

```
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
    static std::vector<wchar_t> Num_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `void`

```

    void Analyze(AnalyzeContext *context) override;

```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


## W

### `wchar_t`

```
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
    static std::vector<wchar_t> Num_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)

### `wstring`

```
public:
    static const std::wstring SEGMENTER_NAME;
    static std::vector<wchar_t> Letter_Connector;
```

[↑ Back to docs](letter_segmenter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
