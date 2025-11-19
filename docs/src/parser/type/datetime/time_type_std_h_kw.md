# Keywords Index: time_type_std.h

**Source:** `src/parser/type/datetime/time_type_std.h`
**Total Keywords:** 72

---


## A

### `Add`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)


## B

### `bool`

```

    inline bool operator==(const TimeTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_std_h_docs.md)


## C

### `ConvertFromString`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `char`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `const`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)

### `constexpr`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)


## D

### `DateTimeTypeStd`

```
struct TimeTypeStd {
    friend struct DateTimeTypeStd;

```

[↑ Back to docs](time_type_std_h_docs.md)

### `data`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `date_ptr`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `default`

```

    TimeTypeStd() = default;

```

[↑ Back to docs](time_type_std_h_docs.md)


## E

### `explicit`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)


## F

### `FromString`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `format`

```

// Time format: HH:MM:SS
struct TimeTypeStd {
```

[↑ Back to docs](time_type_std_h_docs.md)

### `friend`

```
struct TimeTypeStd {
    friend struct DateTimeTypeStd;

```

[↑ Back to docs](time_type_std_h_docs.md)


## G

### `GetTimePart`

```

    static int64_t GetTimePart(TimeTypeStd input, TimeUnit unit);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `GetValue`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_std_h_docs.md)


## H

### `HMS2Time`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `hour`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)


## I

### `IntervalType`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `IsTimeValid`

```

    static bool IsTimeValid(int32_t hour, int32_t minute, int32_t second);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `include`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_std_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](time_type_std_h_docs.md)

### `inline`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `input`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `int32_t`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)

### `int64_t`

```

    static int64_t GetTimePart(TimeTypeStd input, TimeUnit unit);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `interval`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_std_h_docs.md)

### `interval_type`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_std_h_docs.md)


## L

### `length`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_std_h_docs.md)


## M

### `means`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_std_h_docs.md)

### `midnight`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_std_h_docs.md)

### `milliseconds`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `minute`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](time_type_std_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](time_type_std_h_docs.md)

### `number`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_std_h_docs.md)


## O

### `once`

```
#pragma once

```

[↑ Back to docs](time_type_std_h_docs.md)

### `operator`

```

    operator int32_t() const { return value; }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `other`

```

    inline bool operator==(const TimeTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `output`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `overflow_days`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output, int32_t &overflow_days);

```

[↑ Back to docs](time_type_std_h_docs.md)


## P

### `parser_assert`

```
#include "interval_type.h"
#include "parser_assert.h"
#include <string>
```

[↑ Back to docs](time_type_std_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](time_type_std_h_docs.md)

### `private`

```

private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeTypeStd &time);
```

[↑ Back to docs](time_type_std_h_docs.md)

### `public`

```

public:
    // value means the number of seconds since midnight in the range 0 to 86399
```

[↑ Back to docs](time_type_std_h_docs.md)


## R

### `range`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_std_h_docs.md)

### `return`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_std_h_docs.md)


## S

### `Subtract`

```

    static bool Subtract(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `second`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeTypeStd &time);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `seconds`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `since`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_std_h_docs.md)

### `size`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `size_t`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `static`

```

    static bool Add(TimeTypeStd input, IntervalType interval, TimeTypeStd &output);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `std`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `string`

```
#include "parser_assert.h"
#include <string>

```

[↑ Back to docs](time_type_std_h_docs.md)

### `string_view`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `struct`

```
// Time format: HH:MM:SS
struct TimeTypeStd {
    friend struct DateTimeTypeStd;
```

[↑ Back to docs](time_type_std_h_docs.md)


## T

### `Time`

```

// Time format: HH:MM:SS
struct TimeTypeStd {
```

[↑ Back to docs](time_type_std_h_docs.md)

### `Time2HMS`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `TimeTypeStd`

```
// Time format: HH:MM:SS
struct TimeTypeStd {
    friend struct DateTimeTypeStd;
```

[↑ Back to docs](time_type_std_h_docs.md)

### `TimeUnit`

```

    static int64_t GetTimePart(TimeTypeStd input, TimeUnit unit);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](time_type_std_h_docs.md)

### `the`

```

    inline bool operator==(const TimeTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `this`

```

    inline bool operator==(const TimeTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `time`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)

### `time_ptr`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_std_h_docs.md)

### `time_str`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)

### `time_value`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)


## U

### `unit`

```

    static int64_t GetTimePart(TimeTypeStd input, TimeUnit unit);

```

[↑ Back to docs](time_type_std_h_docs.md)


## V

### `value`

```

    explicit constexpr TimeTypeStd(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_std_h_docs.md)

### `void`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_std_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
