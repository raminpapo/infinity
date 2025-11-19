# Keywords Index: date_type_std.cpp

**Source:** `src/parser/type/datetime/date_type_std.cpp`
**Total Keywords:** 106

---


## A

### `Add`

```

bool DateTypeStd::Add(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `and`

```
    }
    ++pos; // skip - and /

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `auto`

```
    }
    auto sd = std::chrono::sys_days{ymd};
    date.value = sd.time_since_epoch().count();
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## B

### `bool`

```

bool DateTypeStd::ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length) {
    // trim the string
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `break`

```
        }
        break;
    }
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## C

### `Can`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ConvertFromString`

```
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expe...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `case`

```
    switch (interval.unit) {
        case kYear: {
            ymd += std::chrono::years{interval.value};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `char`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `chrono`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `const`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `constexpr`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `continue`

```
            ++pos;
            continue;
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `count`

```
    auto sd = std::chrono::sys_days{ymd};
    date.value = sd.time_since_epoch().count();
    return true;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## D

### `DAY_HOUR`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `DAY_MINUTE`

```
constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
constexpr static int32_t DAY_SECOND = DAY_MINUTE * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `DAY_SECOND`

```
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
constexpr static int32_t DAY_SECOND = DAY_MINUTE * 60;

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `Date2YMD`

```

bool DateTypeStd::Date2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    auto sd = std::chrono::sys_days{std::chrono::days{days}};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `DateTypeStd`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `date`

```
#include "date_type_std.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `date_ptr`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `date_type_std`

```
#include "date_type_std.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `day`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `days`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `default`

```
        }
        default: {
            ParserError("Invalid time unit");
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## E

### `end_length`

```
void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, ...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `end_length_unused`

```
void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, ...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `expecting`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expecting YYYY-MM-DD or YYYY/MM/DD...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `extract`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## F

### `FromString`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `false`

```
    int32_t year{0};
    bool negative_year{false};
    if (date_ptr[pos] == '-') {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `format`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expecting YYYY-MM-DD or YYYY/MM/DD...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `from`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## G

### `Get`

```

    // Get year
    int32_t year{0};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `GetDatePart`

```

int64_t DateTypeStd::GetDatePart(DateTypeStd input, TimeUnit unit) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `GetEpochTime`

```

int64_t DateTypeStd::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `GetValue`

```
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return GetValue() * TotalSecondsInDay;
}
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## H

### `hour`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## I

### `IntervalType`

```

bool DateTypeStd::Add(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `Invalid`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expecting YYYY-MM-DD or YYYY/MM/DD...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `IsDateValid`

```

bool DateTypeStd::IsDateValid(int32_t year, int32_t month, int32_t day) {
    DateTypeStd date;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `include`

```
#include "date_type_std.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `input`

```

bool DateTypeStd::Add(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `int`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `int32_t`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `int64_t`

```

int64_t DateTypeStd::GetDatePart(DateTypeStd input, TimeUnit unit) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `interval`

```

bool DateTypeStd::Add(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `isdigit`

```
    }
    while (pos < length && std::isdigit(date_ptr[pos])) {
        if (std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `isspace`

```
    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## L

### `last`

```
            if (!ymd.ok()) {
                ymd = ymd.year() / ymd.month() / std::chrono::last;
            }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `length`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## M

### `minute`

```
        case TimeUnit::kMinute: {
            ParserError("Can't extract minute from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `month`

```
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
    ss << ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `months`

```
        case kMonth: {
            ymd += std::chrono::months{interval.value};
            if (!ymd.ok()) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `negative_year`

```
    int32_t year{0};
    bool negative_year{false};
    if (date_ptr[pos] == '-') {
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## O

### `OuterDate2YMD`

```
}
bool DateTypeStd::OuterDate2YMD(int32_t days, std::chrono::year_month_day &ymd) { return Date2YMD(days, ymd); }

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `output`

```

bool DateTypeStd::Add(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ParserAssert`

```
    auto result = Date2YMD(input.value, ymd);
    ParserAssert(result, "Invalid date value");
    switch (unit) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ParserError`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expecting YYYY-MM-DD or YYYY/MM/DD...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `parser_assert`

```
#include "date_type_std.h"
#include "parser_assert.h"

```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `pos`

```
    // trim the string
    size_t pos{0};

```

[↑ Back to docs](date_type_std_cpp_docs.md)


## R

### `result`

```
    std::chrono::year_month_day ymd;
    auto result = Date2YMD(input.value, ymd);
    ParserAssert(result, "Invalid date value");
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `return`

```
    ss << ymd;
    return ss.str();
}
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## S

### `Subtract`

```

bool DateTypeStd::Subtract(DateTypeStd input, IntervalType interval, DateTypeStd &output) {
    interval.value = -interval.value;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `second`

```
        case TimeUnit::kSecond: {
            ParserError("Can't extract second from date");
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `size_t`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `skip`

```

    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `spaces`

```

    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `static`

```

constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `static_cast`

```
        case TimeUnit::kYear: {
            return static_cast<int>(ymd.year());
        }
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `std`

```
#include "date_type_std.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `str`

```

std::string DateTypeStd::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `string`

```

std::string DateTypeStd::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `stringstream`

```
std::string DateTypeStd::ToString() const {
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `switch`

```
    }
    switch (interval.unit) {
        case kYear: {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `sys_days`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `sysdays`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## T

### `TimeUnit`

```

int64_t DateTypeStd::GetDatePart(DateTypeStd input, TimeUnit unit) {
    std::chrono::year_month_day ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ToString`

```

std::string DateTypeStd::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `TotalSecondsInDay`

```
int64_t DateTypeStd::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return GetValue() * TotalSecondsInDay;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `the`

```
bool DateTypeStd::ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length) {
    // trim the string
    size_t po...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `this`

```
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expe...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `time`

```
    auto sd = std::chrono::sys_days{ymd};
    date.value = sd.time_since_epoch().count();
    return true;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `time_since_epoch`

```
    auto sd = std::chrono::sys_days{ymd};
    date.value = sd.time_since_epoch().count();
    return true;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `trim`

```
bool DateTypeStd::ConvertFromString(const char *date_ptr, size_t length, DateTypeStd &date, size_t &end_length) {
    // trim the string
    size_t po...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `true`

```
    if (date_ptr[pos] == '-') {
        negative_year = true;
        ++pos;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## U

### `unit`

```
    }
    switch (interval.unit) {
        case kYear: {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `unsigned`

```
    // Get month
    unsigned month{0};
    while (pos < length && std::isdigit(date_ptr[pos])) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## V

### `value`

```
    std::stringstream ss;
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `void`

```

void DateTypeStd::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## W

### `while`

```
    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


## Y

### `YMD2Date`

```

    return YMD2Date(YMD2YMD(year, month, day), date);
}
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `YMD2YMD`

```

    return YMD2Date(YMD2YMD(year, month, day), date);
}
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `YYYY`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (expecting YYYY-MM-DD or YYYY/MM/DD...
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `year`

```
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
    ss << ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `year_month_day`

```
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
    ss << ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `years`

```
        case kYear: {
            ymd += std::chrono::years{interval.value};
            if (!ymd.ok()) {
```

[↑ Back to docs](date_type_std_cpp_docs.md)

### `ymd`

```
    std::chrono::sys_days sysdays{std::chrono::days{value}};
    std::chrono::year_month_day ymd{sysdays};
    ss << ymd;
```

[↑ Back to docs](date_type_std_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
