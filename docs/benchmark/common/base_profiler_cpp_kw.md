# Keywords Index: base_profiler.cpp

**Source:** `benchmark/common/base_profiler.cpp`
**Total Keywords:** 40

---


## A

### `auto`

```
std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
    return now - begin_ts_;
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## B

### `BaseProfiler`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `Begin`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `base_profiler`

```

#include "base_profiler.h"

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `begin_ts_`

```
    finished_ = false;
    begin_ts_ = Now();
}
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## C

### `Created`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `chrono`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `const`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `count`

```
    std::stringstream ss;
    if (duration.count() <= 1000) {
        ss << duration.count() << "ns";
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## D

### `duration`

```
std::string BaseProfiler::ElapsedToString() const {
    auto duration = this->ElapsedInternal();
    std::stringstream ss;
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `duration_cast`

```
    } else if (duration.count() <= 1000 * 1000) {
        ss << std::chrono::duration_cast<std::chrono::microseconds>(duration).count() << "us";
    }...
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## E

### `ElapsedInternal`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `ElapsedToMs`

```

int BaseProfiler::ElapsedToMs() const {
    std::stringstream ss;
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `ElapsedToString`

```

std::string BaseProfiler::ElapsedToString() const {
    auto duration = this->ElapsedInternal();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `End`

```

void BaseProfiler::End() {
    if (finished_)
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `else`

```
        ss << duration.count() << "ns";
    } else if (duration.count() <= 1000 * 1000) {
        ss << std::chrono::duration_cast<std::chrono::micros...
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `end_ts_`

```
        return;
    end_ts_ = Now();
    finished_ = true;
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## F

### `false`

```
void BaseProfiler::Begin() {
    finished_ = false;
    begin_ts_ = Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `finished_`

```
void BaseProfiler::Begin() {
    finished_ = false;
    begin_ts_ = Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## I

### `include`

```

#include <sstream>

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `int`

```

int BaseProfiler::ElapsedToMs() const {
    std::stringstream ss;
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## J

### `JinHai`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## M

### `microseconds`

```
    } else if (duration.count() <= 1000 * 1000) {
        ss << std::chrono::duration_cast<std::chrono::microseconds>(duration).count() << "us";
    }...
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `milliseconds`

```
    } else if (duration.count() <= 1000 * 1000 * 1000) {
        ss << std::chrono::duration_cast<std::chrono::milliseconds>(duration).count() << "ms"...
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## N

### `Now`

```
    finished_ = false;
    begin_ts_ = Now();
}
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `nanoseconds`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `now`

```
std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
    return now - begin_ts_;
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## R

### `ret`

```
    if (finished_)
        return;
    end_ts_ = Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `return`

```
    if (finished_)
        return;
    end_ts_ = Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## S

### `seconds`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `sstream`

```

#include <sstream>

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `std`

```

std::chrono::nanoseconds BaseProfiler::ElapsedInternal() const {
    auto now = finished_ ? end_ts_ : Now();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `str`

```

#include <sstream>

```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `string`

```

std::string BaseProfiler::ElapsedToString() const {
    auto duration = this->ElapsedInternal();
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `stringstream`

```
    auto duration = this->ElapsedInternal();
    std::stringstream ss;
    if (duration.count() <= 1000) {
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## T

### `this`

```
std::string BaseProfiler::ElapsedToString() const {
    auto duration = this->ElapsedInternal();
    std::stringstream ss;
```

[↑ Back to docs](base_profiler_cpp_docs.md)

### `true`

```
    end_ts_ = Now();
    finished_ = true;
}
```

[↑ Back to docs](base_profiler_cpp_docs.md)


## V

### `void`

```

void BaseProfiler::Begin() {
    finished_ = false;
```

[↑ Back to docs](base_profiler_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
