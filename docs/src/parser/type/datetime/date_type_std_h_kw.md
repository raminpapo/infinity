# Keywords Index: date_type_std.h

**Source:** `src/parser/type/datetime/date_type_std.h`
**Total Keywords:** 76

---


## A

### `Add`

```
    // Operation
    static bool Add(DateTypeStd input, IntervalType interval, DateTypeStd &output);

```

[↑ Back to docs](date_type_std_h_docs.md)


## B

### `bool`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length);

```

[↑ Back to docs](date_type_std_h_docs.md)


## C

### `ConvertFromString`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `char`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `chrono`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_std_h_docs.md)

### `const`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)

### `constexpr`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)


## D

### `Date2YMD`

```

    // static bool Date2YMD(int32_t days, int32_t &year, int32_t &month, int32_t &day);
    static bool Date2YMD(int32_t days, std::chrono::year_mont...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `DateTimeType`

```
struct DateTypeStd {
    friend struct DateTimeType;

```

[↑ Back to docs](date_type_std_h_docs.md)

### `DateTypeStd`

```

struct DateTypeStd {
    friend struct DateTimeType;
```

[↑ Back to docs](date_type_std_h_docs.md)

### `data`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `date`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)

### `date_ptr`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `date_str`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `date_value`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)

### `day`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `days`

```

    // static bool Date2YMD(int32_t days, int32_t &year, int32_t &month, int32_t &day);
    static bool Date2YMD(int32_t days, std::chrono::year_mont...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `default`

```

    DateTypeStd() = default;

```

[↑ Back to docs](date_type_std_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](date_type_std_h_docs.md)


## E

### `end_length`

```

    void FromString(const char *date, size_t length, size_t &end_length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](date_type_std_h_docs.md)

### `explicit`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)


## F

### `FromString`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `friend`

```
struct DateTypeStd {
    friend struct DateTimeType;

```

[↑ Back to docs](date_type_std_h_docs.md)


## G

### `GetDatePart`

```

    static int64_t GetDatePart(DateTypeStd input, TimeUnit unit);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `GetEpochTime`

```

    int64_t GetEpochTime() const;

```

[↑ Back to docs](date_type_std_h_docs.md)

### `GetValue`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_std_h_docs.md)


## I

### `IntervalType`

```
    // Operation
    static bool Add(DateTypeStd input, IntervalType interval, DateTypeStd &output);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `IsDateValid`

```

    static bool IsDateValid(int32_t year, int32_t month, int32_t day);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `IsLeapYear`

```

    inline static bool IsLeapYear(int32_t year) { return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_std_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_std_h_docs.md)

### `include`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_std_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](date_type_std_h_docs.md)

### `inline`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `input`

```
    // Operation
    static bool Add(DateTypeStd input, IntervalType interval, DateTypeStd &output);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `int32_t`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)

### `int64_t`

```

    int64_t GetEpochTime() const;

```

[↑ Back to docs](date_type_std_h_docs.md)

### `interval`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_std_h_docs.md)

### `interval_type`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_std_h_docs.md)


## L

### `length`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_std_h_docs.md)


## M

### `month`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](date_type_std_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](date_type_std_h_docs.md)


## O

### `Operation`

```
public:
    // Operation
    static bool Add(DateTypeStd input, IntervalType interval, DateTypeStd &output);
```

[↑ Back to docs](date_type_std_h_docs.md)

### `OuterDate2YMD`

```

    static bool OuterDate2YMD(int32_t days, std::chrono::year_month_day &ymd);
};
```

[↑ Back to docs](date_type_std_h_docs.md)

### `once`

```
#pragma once

```

[↑ Back to docs](date_type_std_h_docs.md)

### `operator`

```

    operator int32_t() const { return value; }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `other`

```
public:
    inline bool operator==(const DateTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `output`

```
    // Operation
    static bool Add(DateTypeStd input, IntervalType interval, DateTypeStd &output);

```

[↑ Back to docs](date_type_std_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_std_h_docs.md)

### `pragma`

```
#pragma once

```

[↑ Back to docs](date_type_std_h_docs.md)

### `private`

```

private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length);
```

[↑ Back to docs](date_type_std_h_docs.md)

### `public`

```

public:
    inline bool operator==(const DateTypeStd &other) const { return this->value == other.value; }
```

[↑ Back to docs](date_type_std_h_docs.md)


## R

### `return`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_std_h_docs.md)


## S

### `Subtract`

```

    static bool Subtract(DateTypeStd input, IntervalType interval, DateTypeStd &output);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `size`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `size_t`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `static`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_std_h_docs.md)

### `string`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `string_view`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)

### `struct`

```

struct DateTypeStd {
    friend struct DateTimeType;
```

[↑ Back to docs](date_type_std_h_docs.md)


## T

### `TimeUnit`

```

    static int64_t GetDatePart(DateTypeStd input, TimeUnit unit);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](date_type_std_h_docs.md)

### `this`

```
public:
    inline bool operator==(const DateTypeStd &other) const { return this->value == other.value; }

```

[↑ Back to docs](date_type_std_h_docs.md)


## U

### `unit`

```

    static int64_t GetDatePart(DateTypeStd input, TimeUnit unit);

```

[↑ Back to docs](date_type_std_h_docs.md)

### `unsigned`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)


## V

### `value`

```

    explicit constexpr DateTypeStd(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_std_h_docs.md)

### `void`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_std_h_docs.md)


## Y

### `YMD2Date`

```
    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t m...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `YMD2YMD`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `year`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `year_month_day`

```

    inline static std::chrono::year_month_day YMD2YMD(int32_t year, unsigned month, unsigned day);
    // static bool YMD2Date(int32_t year, int32_t ...
```

[↑ Back to docs](date_type_std_h_docs.md)

### `ymd`

```
    // static bool YMD2Date(int32_t year, int32_t month, int32_t day, DateTypeStd &date);
    static bool YMD2Date(const std::chrono::year_month_day &...
```

[↑ Back to docs](date_type_std_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
