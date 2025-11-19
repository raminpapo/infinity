# Keywords Index: query_profiler.cpp

**Source:** `benchmark/common/query_profiler.cpp`
**Total Keywords:** 90

---


## A

### `assert`

```
            std::cerr << "Invalid query phase in query profiler" << std::endl;
            assert(false);
        }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `auto`

```
    std::string space(intent, ' ');
    for (auto &profiler : profilers_) {
        ss << space << profiler.name() << ": " << profiler.ElapsedToString...
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## B

### `BaseProfiler`

```
    for (size_t idx = 0; idx < profilers_count; ++idx) {
        const BaseProfiler &profiler = profilers_[idx];
        cost_sum += static_cast<doubl...
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `Begin`

```
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
}
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `back`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `before`

```
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_phase_) + ") is finished" << std::e...
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## C

### `Can`

```
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_phase_) + ") is finished" << std::e...
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `Created`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `case`

```
    switch (phase) {
        case QueryPhase::kParser:
            return "Parser";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `cerr`

```
        default: {
            std::cerr << "Invalid query phase in query profiler" << std::endl;
            assert(false);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `const`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `constexpr`

```
    std::stringstream ss;
    constexpr size_t profilers_count = magic_enum::enum_integer(QueryPhase::kInvalid);

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `cost_sum`

```

    double cost_sum = 0;
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `cstdio`

```

#include <cstdio>
#include <iomanip>
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `current`

```

    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `current_phase_`

```
    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
        current_phase_ = phase;
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## D

### `default`

```
            return "Execution";
        default: {
            std::cerr << "Invalid query phase in query profiler" << std::endl;
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `double`

```

    double cost_sum = 0;
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## E

### `Elapsed`

```
    for (auto &profiler : profilers_) {
        ss << space << profiler.name() << ": " << profiler.ElapsedToString() << std::endl;
    }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `ElapsedToString`

```
    for (auto &profiler : profilers_) {
        ss << space << profiler.name() << ": " << profiler.ElapsedToString() << std::endl;
    }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `End`

```

void OptimizerProfiler::StopRule() { profilers_.back().End(); }

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `Execution`

```
            return "TaskBuild";
        case QueryPhase::kExecution:
            return "Execution";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `else`

```
        current_phase_ = phase;
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_pha...
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `emplace_back`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `endl`

```
    for (auto &profiler : profilers_) {
        ss << space << profiler.name() << ": " << profiler.ElapsedToString() << std::endl;
    }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `enum_integer`

```
void QueryProfiler::StartPhase(QueryPhase phase) {
    size_t phase_idx = magic_enum::enum_integer(phase);

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `enum_value`

```
           << std::endl;
        if (magic_enum::enum_value<QueryPhase>(idx) == QueryPhase::kOptimizer) {
            ss << optimizer_.ToString(4) << ...
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## F

### `false`

```
            std::cerr << "Invalid query phase in query profiler" << std::endl;
            assert(false);
        }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `finished`

```
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_phase_) + ") is finished" << std::e...
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `fixed`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `floatfield`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `for`

```
    std::string space(intent, ' ');
    for (auto &profiler : profilers_) {
        ss << space << profiler.name() << ": " << profiler.ElapsedToString...
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## I

### `Invalid`

```
        default: {
            std::cerr << "Invalid query phase in query profiler" << std::endl;
            assert(false);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `idx`

```
void QueryProfiler::StartPhase(QueryPhase phase) {
    size_t phase_idx = magic_enum::enum_integer(phase);

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `include`

```

#include "query_profiler.h"

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `intent`

```

std::string OptimizerProfiler::ToString(size_t intent) const {
    std::stringstream ss;
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `iomanip`

```
#include <cstdio>
#include <iomanip>
#include <iostream>
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `ios_base`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `iostream`

```
#include <iomanip>
#include <iostream>
#include <sstream>
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `isn`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        std::cerr << "Query phase isn't started, yet" << std::endl;
        assert(false);
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## J

### `JinHai`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## L

### `LogicalPlan`

```
            return "Parser";
        case QueryPhase::kLogicalPlan:
            return "LogicalPlan";
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## M

### `magic_enum`

```
void QueryProfiler::StartPhase(QueryPhase phase) {
    size_t phase_idx = magic_enum::enum_integer(phase);

```

[↑ Back to docs](query_profiler_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `new`

```
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_phase_) + ") is finished" << std::e...
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## O

### `Optimizer`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `OptimizerProfiler`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `optimizer_`

```
        if (magic_enum::enum_value<QueryPhase>(idx) == QueryPhase::kOptimizer) {
            ss << optimizer_.ToString(4) << std::endl;
        }
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## P

### `Parser`

```
    switch (phase) {
        case QueryPhase::kParser:
            return "Parser";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `PhysicalPlan`

```
            return "Optimizer";
        case QueryPhase::kPhysicalPlan:
            return "PhysicalPlan";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `PipelineBuild`

```
            return "PhysicalPlan";
        case QueryPhase::kPipelineBuild:
            return "PipelineBuild";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `phase`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `phase_idx`

```
void QueryProfiler::StartPhase(QueryPhase phase) {
    size_t phase_idx = magic_enum::enum_integer(phase);

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `precision`

```
    ss.setf(std::ios_base::showpoint);
    ss.precision(2);
    for (size_t idx = 0; idx < profilers_count; ++idx) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `profiler`

```

#include "query_profiler.h"

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `profilers_`

```
void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
    profilers_.back().Begin();
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `profilers_count`

```
    std::stringstream ss;
    constexpr size_t profilers_count = magic_enum::enum_integer(QueryPhase::kInvalid);

```

[↑ Back to docs](query_profiler_cpp_docs.md)


## Q

### `Query`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `QueryPhase`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `QueryPhaseToString`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `QueryProfiler`

```

std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `query`

```

#include "query_profiler.h"

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `query_profiler`

```

#include "query_profiler.h"

```

[↑ Back to docs](query_profiler_cpp_docs.md)


## R

### `return`

```

    return ss.str();
}
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `rule_name`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## S

### `StartPhase`

```

void QueryProfiler::StartPhase(QueryPhase phase) {
    size_t phase_idx = magic_enum::enum_integer(phase);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `StartRule`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `StopPhase`

```

void QueryProfiler::StopPhase(QueryPhase phase) {
    // Validate current query phase.
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `StopRule`

```

void OptimizerProfiler::StopRule() { profilers_.back().End(); }

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `set_name`

```

    profilers_[phase_idx].set_name(QueryPhaseToString(phase));
    profilers_[phase_idx].Begin();
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `setf`

```

    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `showpoint`

```
    ss.setf(std::ios_base::fixed, std::ios_base::floatfield);
    ss.setf(std::ios_base::showpoint);
    ss.precision(2);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `size_t`

```

std::string OptimizerProfiler::ToString(size_t intent) const {
    std::stringstream ss;
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `sstream`

```
#include <iostream>
#include <sstream>

```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `start`

```
    } else {
        std::cerr << "Can't start new query phase before current phase(" + QueryPhaseToString(current_phase_) + ") is finished" << std::e...
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `started`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        std::cerr << "Query phase isn't started, yet" << std::endl;
        assert(false);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `static_cast`

```
        const BaseProfiler &profiler = profilers_[idx];
        cost_sum += static_cast<double>(profiler.Elapsed());
    }
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `std`

```

#include <cstdio>
#include <iomanip>
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `str`

```
#include <iomanip>
#include <iostream>
#include <sstream>
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `string`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `stringstream`

```
std::string OptimizerProfiler::ToString(size_t intent) const {
    std::stringstream ss;
    std::string space(intent, ' ');
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `switch`

```
std::string QueryProfiler::QueryPhaseToString(QueryPhase phase) {
    switch (phase) {
        case QueryPhase::kParser:
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## T

### `TaskBuild`

```
            return "PipelineBuild";
        case QueryPhase::kTaskBuild:
            return "TaskBuild";
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `ToString`

```

std::string OptimizerProfiler::ToString(size_t intent) const {
    std::stringstream ss;
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## V

### `Validate`

```

    // Validate current query phase.
    if (current_phase_ == QueryPhase::kInvalid) {
```

[↑ Back to docs](query_profiler_cpp_docs.md)

### `void`

```

void OptimizerProfiler::StartRule(const std::string &rule_name) {
    profilers_.emplace_back(rule_name);
```

[↑ Back to docs](query_profiler_cpp_docs.md)


## Y

### `yet`

```
    if (current_phase_ == QueryPhase::kInvalid) {
        std::cerr << "Query phase isn't started, yet" << std::endl;
        assert(false);
```

[↑ Back to docs](query_profiler_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
