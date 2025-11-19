# Keywords Index: base_profiler.h

**Source:** `benchmark/common/base_profiler.h`
**Total Keywords:** 56

---


## B

### `BaseProfiler`

```

class BaseProfiler {
public:
```

[↑ Back to docs](base_profiler_h_docs.md)

### `Begin`

```
    // Start the profiler
    void Begin();

```

[↑ Back to docs](base_profiler_h_docs.md)

### `begin`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `begin_ts_`

```

    std::chrono::time_point<std::chrono::high_resolution_clock> begin_ts_{};
    std::chrono::time_point<std::chrono::high_resolution_clock> end_ts_{...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `bool`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](base_profiler_h_docs.md)


## C

### `Created`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](base_profiler_h_docs.md)

### `chrono`

```

#include <chrono>
#include <string>
```

[↑ Back to docs](base_profiler_h_docs.md)

### `class`

```

class BaseProfiler {
public:
```

[↑ Back to docs](base_profiler_h_docs.md)

### `const`

```

    [[nodiscard]] std::string ElapsedToString() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `count`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() con...
```

[↑ Back to docs](base_profiler_h_docs.md)


## D

### `default`

```
public:
    BaseProfiler() = default;

```

[↑ Back to docs](base_profiler_h_docs.md)


## E

### `Elapsed`

```

    [[nodiscard]] std::string ElapsedToString() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `ElapsedInternal`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() con...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `ElapsedToMs`

```

    [[nodiscard]] int ElapsedToMs() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `ElapsedToString`

```

    [[nodiscard]] std::string ElapsedToString() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `End`

```

    // End the profiler
    void End();
```

[↑ Back to docs](base_profiler_h_docs.md)

### `elapsed`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `end_ts_`

```
    std::chrono::time_point<std::chrono::high_resolution_clock> begin_ts_{};
    std::chrono::time_point<std::chrono::high_resolution_clock> end_ts_{}...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `ended`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `explicit`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](base_profiler_h_docs.md)


## F

### `false`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](base_profiler_h_docs.md)

### `finished_`

```

    bool finished_ = false;
    std::string name_{};
```

[↑ Back to docs](base_profiler_h_docs.md)

### `from`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)


## H

### `high_resolution_clock`

```
private:
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
        return std::chrono::high_resoluti...
```

[↑ Back to docs](base_profiler_h_docs.md)


## I

### `include`

```

#include <chrono>
#include <string>
```

[↑ Back to docs](base_profiler_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](base_profiler_h_docs.md)

### `inline`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() con...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `int`

```

    [[nodiscard]] int ElapsedToMs() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `int64_t`

```
    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() con...
```

[↑ Back to docs](base_profiler_h_docs.md)


## J

### `JinHai`

```
//
// Created by JinHai on 2022/9/5.
//
```

[↑ Back to docs](base_profiler_h_docs.md)


## M

### `move`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](base_profiler_h_docs.md)


## N

### `Now`

```
private:
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
        return std::chrono::high_resoluti...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](base_profiler_h_docs.md)

### `name_`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](base_profiler_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_profiler_h_docs.md)

### `nanoseconds`

```

    [[nodiscard]] std::chrono::nanoseconds ElapsedInternal() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ElapsedToString() const;

```

[↑ Back to docs](base_profiler_h_docs.md)

### `now`

```
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
        return std::chrono::high_resolution_clock:...
```

[↑ Back to docs](base_profiler_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](base_profiler_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](base_profiler_h_docs.md)

### `private`

```

private:
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
```

[↑ Back to docs](base_profiler_h_docs.md)

### `profiler`

```

    // Start the profiler
    void Begin();
```

[↑ Back to docs](base_profiler_h_docs.md)

### `public`

```
class BaseProfiler {
public:
    BaseProfiler() = default;
```

[↑ Back to docs](base_profiler_h_docs.md)


## R

### `Return`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `return`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)


## S

### `Start`

```

    // Start the profiler
    void Begin();
```

[↑ Back to docs](base_profiler_h_docs.md)

### `set_name`

```
    [[nodiscard]] const std::string &name() const { return name_; }
    void set_name(const std::string &name) { name_ = name; }

```

[↑ Back to docs](base_profiler_h_docs.md)

### `static`

```
private:
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
        return std::chrono::high_resoluti...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `std`

```

    explicit BaseProfiler(std::string name) : name_(std::move(name)) {}

```

[↑ Back to docs](base_profiler_h_docs.md)

### `string`

```
#include <chrono>
#include <string>

```

[↑ Back to docs](base_profiler_h_docs.md)


## T

### `the`

```

    // Start the profiler
    void Begin();
```

[↑ Back to docs](base_profiler_h_docs.md)

### `time`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `time_point`

```
private:
    [[nodiscard]] static inline std::chrono::time_point<std::chrono::high_resolution_clock> Now() {
        return std::chrono::high_resoluti...
```

[↑ Back to docs](base_profiler_h_docs.md)

### `total`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)


## V

### `void`

```
    // Start the profiler
    void Begin();

```

[↑ Back to docs](base_profiler_h_docs.md)


## W

### `will`

```

    // Return the elapsed time from begin, if the profiler is ended, it will return total elapsed time.
    [[nodiscard]] inline int64_t Elapsed() co...
```

[↑ Back to docs](base_profiler_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
