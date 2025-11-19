# Keywords Index: ik_analyzer.cppm

**Source:** `src/common/analyzer/ik/ik_analyzer.cppm`
**Total Keywords:** 59

---


## A

### `AnalyzeContext`

```

    std::unique_ptr<AnalyzeContext> context_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `AnalyzeImpl`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `Analyzer`

```

export class IKAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `analyze_context`

```

import :analyze_context;
import :lexeme;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `analyzer`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `arbitrator`

```
import :lexeme;
import :arbitrator;
import :segmenter;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `arbitrator_`

```

    std::unique_ptr<IKArbitrator> arbitrator_;
};
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## B

### `bool`

```

    void SetFineGrained(bool fine_grained);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## C

### `class`

```

export class IKAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `const`

```
public:
    IKAnalyzer(const std::string &path);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `context_`

```

    std::unique_ptr<AnalyzeContext> context_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## D

### `Dictionary`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `data`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `dict_`

```
private:
    std::string dict_path_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `dict_path_`

```
private:
    std::string dict_path_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## E

### `export`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## F

### `fine_grained`

```

    void SetFineGrained(bool fine_grained);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `func`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## G

### `GetLastUselessCharNum`

```

    int GetLastUselessCharNum();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## H

### `HookType`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## I

### `IKAnalyzer`

```

export class IKAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `IKArbitrator`

```

    std::unique_ptr<IKArbitrator> arbitrator_;
};
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `Init`

```
private:
    void Init();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `ik_analyzer`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `ik_dict`

```
import :term;
import :ik_dict;
import :status;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `ik_smart_`

```

    bool ik_smart_{true};

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `import`

```

import :analyze_context;
import :lexeme;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `infinity`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `input`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `int`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## L

### `Load`

```

    Status Load();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `LoadSegmenters`

```

    void LoadSegmenters();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `lexeme`

```
import :analyze_context;
import :lexeme;
import :arbitrator;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## M

### `module`

```
export module infinity_core:ik_analyzer;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `nullptr`

```

    Dictionary *dict_{nullptr};

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## O

### `other`

```

    IKAnalyzer(const IKAnalyzer &other);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `override`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `own_dict_`

```

    bool own_dict_{};

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## P

### `path`

```
public:
    IKAnalyzer(const std::string &path);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `private`

```

private:
    void Init();
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `protected`

```

protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `public`

```

export class IKAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## R

### `Reset`

```

    void Reset();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## S

### `Segmenter`

```

    void LoadSegmenters();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `SetFineGrained`

```

    void SetFineGrained(bool fine_grained);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `segmenter`

```
import :arbitrator;
import :segmenter;
import :analyzer;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `segmenters_`

```

    std::vector<std::unique_ptr<Segmenter>> segmenters_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `status`

```
import :ik_dict;
import :status;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `string`

```
public:
    IKAnalyzer(const std::string &path);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## T

### `Term`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `term`

```
import :analyzer;
import :term;
import :ik_dict;
```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `true`

```

    bool ik_smart_{true};

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## U

### `unique_ptr`

```

    std::unique_ptr<AnalyzeContext> context_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


## V

### `vector`

```

    std::vector<std::unique_ptr<Segmenter>> segmenters_;

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)

### `void`

```

    void SetFineGrained(bool fine_grained);

```

[↑ Back to docs](ik_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
