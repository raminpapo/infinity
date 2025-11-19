# Keywords Index: query_profiler.h

**Source:** `benchmark/common/query_profiler.h`
**Total Keywords:** 42

---


## B

### `BaseProfiler`

```
private:
    std::vector<BaseProfiler> profilers_;
};
```

[↑ Back to docs](query_profiler_h_docs.md)

### `base_profiler`

```

#include "base_profiler.h"
#include <magic_enum/magic_enum.hpp>
```

[↑ Back to docs](query_profiler_h_docs.md)


## C

### `Created`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](query_profiler_h_docs.md)

### `class`

```

enum class QueryPhase : int8_t {
    kParser = 0,
```

[↑ Back to docs](query_profiler_h_docs.md)

### `const`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `current_phase_`

```
    OptimizerProfiler optimizer_;
    QueryPhase current_phase_{QueryPhase::kInvalid};
};
```

[↑ Back to docs](query_profiler_h_docs.md)


## E

### `enum`

```
#include "base_profiler.h"
#include <magic_enum/magic_enum.hpp>
#include <vector>
```

[↑ Back to docs](query_profiler_h_docs.md)

### `enum_integer`

```
private:
    std::vector<BaseProfiler> profilers_{magic_enum::enum_integer(QueryPhase::kInvalid)};
    OptimizerProfiler optimizer_;
```

[↑ Back to docs](query_profiler_h_docs.md)


## H

### `hpp`

```
#include "base_profiler.h"
#include <magic_enum/magic_enum.hpp>
#include <vector>
```

[↑ Back to docs](query_profiler_h_docs.md)


## I

### `include`

```

#include "base_profiler.h"
#include <magic_enum/magic_enum.hpp>
```

[↑ Back to docs](query_profiler_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_h_docs.md)

### `int8_t`

```

enum class QueryPhase : int8_t {
    kParser = 0,
```

[↑ Back to docs](query_profiler_h_docs.md)

### `intent`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](query_profiler_h_docs.md)


## J

### `JinHai`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](query_profiler_h_docs.md)


## M

### `magic_enum`

```
#include "base_profiler.h"
#include <magic_enum/magic_enum.hpp>
#include <vector>
```

[↑ Back to docs](query_profiler_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](query_profiler_h_docs.md)


## O

### `OptimizerProfiler`

```

class OptimizerProfiler {
public:
```

[↑ Back to docs](query_profiler_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](query_profiler_h_docs.md)

### `optimizer`

```

    OptimizerProfiler &optimizer() { return optimizer_; }

```

[↑ Back to docs](query_profiler_h_docs.md)

### `optimizer_`

```

    OptimizerProfiler &optimizer() { return optimizer_; }

```

[↑ Back to docs](query_profiler_h_docs.md)


## P

### `phase`

```
public:
    void StartPhase(QueryPhase phase);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](query_profiler_h_docs.md)

### `private`

```

private:
    std::vector<BaseProfiler> profilers_;
```

[↑ Back to docs](query_profiler_h_docs.md)

### `profilers_`

```
private:
    std::vector<BaseProfiler> profilers_;
};
```

[↑ Back to docs](query_profiler_h_docs.md)

### `public`

```
class OptimizerProfiler {
public:
    void StartRule(const std::string &rule_name);
```

[↑ Back to docs](query_profiler_h_docs.md)


## Q

### `QueryPhase`

```

enum class QueryPhase : int8_t {
    kParser = 0,
```

[↑ Back to docs](query_profiler_h_docs.md)

### `QueryPhaseToString`

```

    static std::string QueryPhaseToString(QueryPhase phase);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `QueryProfiler`

```

class QueryProfiler {
public:
```

[↑ Back to docs](query_profiler_h_docs.md)


## R

### `return`

```

    OptimizerProfiler &optimizer() { return optimizer_; }

```

[↑ Back to docs](query_profiler_h_docs.md)

### `rule_name`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)


## S

### `StartPhase`

```
public:
    void StartPhase(QueryPhase phase);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `StartRule`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `StopPhase`

```

    void StopPhase(QueryPhase phase);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `StopRule`

```

    void StopRule();

```

[↑ Back to docs](query_profiler_h_docs.md)

### `size_t`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](query_profiler_h_docs.md)

### `static`

```

    static std::string QueryPhaseToString(QueryPhase phase);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `std`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)

### `string`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString(size_t intent = 0) const;

```

[↑ Back to docs](query_profiler_h_docs.md)


## V

### `vector`

```
#include <magic_enum/magic_enum.hpp>
#include <vector>

```

[↑ Back to docs](query_profiler_h_docs.md)

### `void`

```
public:
    void StartRule(const std::string &rule_name);

```

[↑ Back to docs](query_profiler_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
