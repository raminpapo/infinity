# Keywords Index: date_type.cpp

**Source:** `src/parser/type/datetime/date_type.cpp`
**Total Keywords:** 180

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Add`

```

bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `auto`

```
    int32_t year{}, month{}, day{};
    auto result = Date2YMD(input.value, year, month, day);
    ParserAssert(result, "Invalid date value");
```

[↑ Back to docs](date_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `bool`

```

bool DateType::ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length) {
    // trim the string
```

[↑ Back to docs](date_type_cpp_docs.md)

### `break`

```
        }
        break;
    }
```

[↑ Back to docs](date_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `CUMULATIVE_DAYS`

```

static const int32_t CUMULATIVE_DAYS[13] = {0, 31, 59, 90, 120, 151, 181, 212, 243, 273, 304, 334, 365};

```

[↑ Back to docs](date_type_cpp_docs.md)

### `CUMULATIVE_LEAP_DAYS`

```

static const int32_t CUMULATIVE_LEAP_DAYS[13] = {0, 31, 60, 91, 121, 152, 182, 213, 244, 274, 305, 335, 366};

```

[↑ Back to docs](date_type_cpp_docs.md)

### `CUMULATIVE_YEAR_DAYS`

```

static const int32_t CUMULATIVE_YEAR_DAYS[401] = {
    0,      365,    730,    1096,   1461,   1826,   2191,   2557,   2922,   3287,   3652,   4018, ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Can`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Close`

```

        // Close find the correct year_offset
        while (days < CUMULATIVE_YEAR_DAYS[year_offset]) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `ConvertFromString`

```
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (YYYY...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `case`

```
    switch (interval.unit) {
        case kYear: {
            int32_t year{0}, month{0}, day{0};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `char`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `const`

```
// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `constexpr`

```
// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `continue`

```
            ++pos;
            continue;
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `correct`

```

        // Close find the correct year_offset
        while (days < CUMULATIVE_YEAR_DAYS[year_offset]) {
```

[↑ Back to docs](date_type_cpp_docs.md)


## D

### `DAYS_PER_YEAR_LEAP`

```
constexpr static int32_t YEAR_LEAP = 400;
constexpr static int32_t DAYS_PER_YEAR_LEAP = 146097;
constexpr static int32_t DAY_HOUR = 24;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `DAY_HOUR`

```
constexpr static int32_t DAYS_PER_YEAR_LEAP = 146097;
constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `DAY_MINUTE`

```
constexpr static int32_t DAY_HOUR = 24;
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
constexpr static int32_t DAY_SECOND = DAY_MINUTE * 60;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `DAY_SECOND`

```
constexpr static int32_t DAY_MINUTE = DAY_HOUR * 60;
constexpr static int32_t DAY_SECOND = DAY_MINUTE * 60;

```

[↑ Back to docs](date_type_cpp_docs.md)

### `Date2YMD`

```
    int32_t year{0}, month{0}, day{0};
    if (!Date2YMD(value, year, month, day)) {
        ParserError(fmt::format("Invalid date: {}-{}-{}", year, m...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `DateType`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `date`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_cpp_docs.md)

### `date_ptr`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `date_type`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_cpp_docs.md)

### `day`

```
std::string DateType::ToString() const {
    int32_t year{0}, month{0}, day{0};
    if (!Date2YMD(value, year, month, day)) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `days`

```

        // days of 200 years = CUMULATIVE_YEAR_DAYS[200];
        result += CUMULATIVE_YEAR_DAYS[year_index];
```

[↑ Back to docs](date_type_cpp_docs.md)

### `default`

```
        }
        default: {
            ParserError("Invalid time unit");
```

[↑ Back to docs](date_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `diff_from_base`

```
        // e.g. 970 - 1970 = 1000
        int32_t diff_from_base = 1970 - year;

```

[↑ Back to docs](date_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_cpp_docs.md)


## E

### `EPOCH`

```
constexpr static int32_t MAX_DATE_DAY = 31;
constexpr static int32_t EPOCH_YEAR = 1970;

```

[↑ Back to docs](date_type_cpp_docs.md)

### `EPOCH_YEAR`

```
constexpr static int32_t MAX_DATE_DAY = 31;
constexpr static int32_t EPOCH_YEAR = 1970;

```

[↑ Back to docs](date_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `else`

```
        result += CUMULATIVE_LEAP_DAYS[month - 1];
    } else {
        result += CUMULATIVE_DAYS[month - 1];
```

[↑ Back to docs](date_type_cpp_docs.md)

### `end_length`

```
void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, end...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `end_length_unused`

```
void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
    if (!ConvertFromString(date_ptr, length, *this, end...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](date_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `extract`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)


## F

### `FromString`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `false`

```
    int32_t year{0};
    bool negative_year{false};
    if (date_ptr[pos] == '-') {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `find`

```

        // Close find the correct year_offset
        while (days < CUMULATIVE_YEAR_DAYS[year_offset]) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `fmt`

```
    if (!Date2YMD(value, year, month, day)) {
        ParserError(fmt::format("Invalid date: {}-{}-{}", year, month, day));
    }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `format`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (YYYY-MM-DD or YYYY/MM/DD).");
    ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `fractions`

```
        // 1000 / 400 = 2;
        int32_t fractions = diff_from_base / 400;

```

[↑ Back to docs](date_type_cpp_docs.md)

### `from`

```
        // e.g. 970 - 1970 = 1000
        int32_t diff_from_base = 1970 - year;

```

[↑ Back to docs](date_type_cpp_docs.md)


## G

### `Get`

```

    // Get year
    int32_t year{0};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `GetDatePart`

```

int64_t DateType::GetDatePart(DateType input, TimeUnit unit) {
    int32_t year{}, month{}, day{};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `GetEpochTime`

```

int64_t DateType::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `GetValue`

```
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return GetValue() * TotalSecondsInDay;
}
```

[↑ Back to docs](date_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)


## H

### `hour`

```
        case TimeUnit::kHour: {
            ParserError("Can't extract hour from date");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `IntervalType`

```

bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Invalid`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (YYYY-MM-DD or YYYY/MM/DD).");
    ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `IsDateValid`

```
    int32_t result = 0;
    if (!IsDateValid(year, month, day)) {
        return false;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `IsLeapYear`

```

    if (IsLeapYear(year)) {
        result += CUMULATIVE_LEAP_DAYS[month - 1];
```

[↑ Back to docs](date_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_cpp_docs.md)

### `include`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](date_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](date_type_cpp_docs.md)

### `input`

```

bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `int32_t`

```
// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `int64_t`

```

int64_t DateType::GetDatePart(DateType input, TimeUnit unit) {
    int32_t year{}, month{}, day{};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `interval`

```

bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `isdigit`

```
    }
    while (pos < length && std::isdigit(date_ptr[pos])) {
        if (std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `isspace`

```
    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](date_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)


## L

### `LEAP_DAYS`

```

static const int32_t LEAP_DAYS[13] = {0, 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

```

[↑ Back to docs](date_type_cpp_docs.md)

### `LEAP_MONTH_PER_DAY_OF_YEAR`

```

static const int32_t LEAP_MONTH_PER_DAY_OF_YEAR[366] = {
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `length`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](date_type_cpp_docs.md)

### `locate`

```
        year = EPOCH_YEAR;
        // Normalize the days to range [1970, 2370] and relocate the EPOCH year
        while (days < 0) {
```

[↑ Back to docs](date_type_cpp_docs.md)


## M

### `MAX_DATE_DAY`

```
constexpr static int32_t MAX_DATE_MONTH = 12;
constexpr static int32_t MAX_DATE_DAY = 31;
constexpr static int32_t EPOCH_YEAR = 1970;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MAX_DATE_MONTH`

```
constexpr static int32_t MAX_DATE_YEAR = 9999;
constexpr static int32_t MAX_DATE_MONTH = 12;
constexpr static int32_t MAX_DATE_DAY = 31;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MAX_DATE_YEAR`

```
// max date: 9999-12-31
constexpr static int32_t MAX_DATE_YEAR = 9999;
constexpr static int32_t MAX_DATE_MONTH = 12;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MIN_DATE_DAY`

```
constexpr static int32_t MIN_DATE_MONTH = 1;
constexpr static int32_t MIN_DATE_DAY = 1;
// max date: 9999-12-31
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MIN_DATE_MONTH`

```
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
constexpr static int32_t MIN_DATE_DAY = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MIN_DATE_YEAR`

```
// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `MONTH_PER_DAY_OF_YEAR`

```

static const int32_t MONTH_PER_DAY_OF_YEAR[365] = {
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `max`

```
constexpr static int32_t MIN_DATE_DAY = 1;
// max date: 9999-12-31
constexpr static int32_t MAX_DATE_YEAR = 9999;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `min`

```

// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `minute`

```
        case TimeUnit::kMinute: {
            ParserError("Can't extract minute from date");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `month`

```
std::string DateType::ToString() const {
    int32_t year{0}, month{0}, day{0};
    if (!Date2YMD(value, year, month, day)) {
```

[↑ Back to docs](date_type_cpp_docs.md)


## N

### `NORMAL_DAYS`

```

static const int32_t NORMAL_DAYS[13] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

```

[↑ Back to docs](date_type_cpp_docs.md)

### `Normalize`

```
        year = EPOCH_YEAR;
        // Normalize the days to range [1970, 2370] and relocate the EPOCH year
        while (days < 0) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](date_type_cpp_docs.md)

### `negative`

```
    }
    // TODO: format for negative year?
    return fmt::format("{:04d}-{:02d}-{:02d}", year, month, day);
```

[↑ Back to docs](date_type_cpp_docs.md)

### `negative_year`

```
    int32_t year{0};
    bool negative_year{false};
    if (date_ptr[pos] == '-') {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)


## O

### `OuterDate2YMD`

```
}
bool DateType::OuterDate2YMD(DateType input, int32_t &year, int32_t &month, int32_t &day) { return Date2YMD(input, year, month, day); }

```

[↑ Back to docs](date_type_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `output`

```

bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](date_type_cpp_docs.md)

### `ParserAssert`

```
    auto result = Date2YMD(input.value, year, month, day);
    ParserAssert(result, "Invalid date value");
    switch (unit) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `ParserError`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (YYYY-MM-DD or YYYY/MM/DD).");
    ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `parser_assert`

```
#include "date_type.h"
#include "parser_assert.h"

```

[↑ Back to docs](date_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `pos`

```
    // trim the string
    size_t pos{0};

```

[↑ Back to docs](date_type_cpp_docs.md)


## R

### `range`

```
        year = EPOCH_YEAR;
        // Normalize the days to range [1970, 2370] and relocate the EPOCH year
        while (days < 0) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `relocate`

```
        year = EPOCH_YEAR;
        // Normalize the days to range [1970, 2370] and relocate the EPOCH year
        while (days < 0) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `result`

```

    int32_t result = 0;
    if (!IsDateValid(year, month, day)) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `return`

```
    // TODO: format for negative year?
    return fmt::format("{:04d}-{:02d}-{:02d}", year, month, day);
}
```

[↑ Back to docs](date_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Subtract`

```

bool DateType::Subtract(DateType input, IntervalType interval, DateType &output) {
    interval.value = -interval.value;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `second`

```
        case TimeUnit::kSecond: {
            ParserError("Can't extract second from date");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `size_t`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `skip`

```

    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `spaces`

```

    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `static`

```
// min date: 0001-01-01
constexpr static int32_t MIN_DATE_YEAR = -1969;
constexpr static int32_t MIN_DATE_MONTH = 1;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_cpp_docs.md)

### `string`

```

std::string DateType::ToString() const {
    int32_t year{0}, month{0}, day{0};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `switch`

```
bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
        case kYear: {
```

[↑ Back to docs](date_type_cpp_docs.md)


## T

### `TODO`

```
    }
    // TODO: format for negative year?
    return fmt::format("{:04d}-{:02d}-{:02d}", year, month, day);
```

[↑ Back to docs](date_type_cpp_docs.md)

### `TimeUnit`

```

int64_t DateType::GetDatePart(DateType input, TimeUnit unit) {
    int32_t year{}, month{}, day{};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `ToString`

```

std::string DateType::ToString() const {
    int32_t year{0}, month{0}, day{0};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `TotalSecondsInDay`

```
int64_t DateType::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return GetValue() * TotalSecondsInDay;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `Try`

```

        // Try to locate the range of the year_offset
        year_offset = days / 365;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](date_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `time`

```
        default: {
            ParserError("Invalid time unit");
        }
```

[↑ Back to docs](date_type_cpp_docs.md)

### `trim`

```
bool DateType::ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length) {
    // trim the string
    size_t pos{0};
```

[↑ Back to docs](date_type_cpp_docs.md)

### `true`

```
    if (date_ptr[pos] == '-') {
        negative_year = true;
        ++pos;
```

[↑ Back to docs](date_type_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `unit`

```
bool DateType::Add(DateType input, IntervalType interval, DateType &output) {
    switch (interval.unit) {
        case kYear: {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_cpp_docs.md)

### `value`

```
    int32_t year{0}, month{0}, day{0};
    if (!Date2YMD(value, year, month, day)) {
        ParserError(fmt::format("Invalid date: {}-{}-{}", year, m...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `void`

```

void DateType::FromString(const char *date_ptr, size_t length) {
    size_t end_length_unused;
```

[↑ Back to docs](date_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `while`

```
    // skip spaces
    while (pos < length && std::isspace(date_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_cpp_docs.md)


## Y

### `YEAR_LEAP`

```

constexpr static int32_t YEAR_LEAP = 400;
constexpr static int32_t DAYS_PER_YEAR_LEAP = 146097;
```

[↑ Back to docs](date_type_cpp_docs.md)

### `YMD2Date`

```

    return YMD2Date(year, month, day, date);
}
```

[↑ Back to docs](date_type_cpp_docs.md)

### `YYYY`

```
    if (!ConvertFromString(date_ptr, length, *this, end_length_unused)) {
        ParserError("Invalid date format (YYYY-MM-DD or YYYY/MM/DD).");
    ...
```

[↑ Back to docs](date_type_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_cpp_docs.md)

### `year`

```
std::string DateType::ToString() const {
    int32_t year{0}, month{0}, day{0};
    if (!Date2YMD(value, year, month, day)) {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `year_index`

```
        // 400 - 1000 % 400 = 200;
        int32_t year_index = 400 - (diff_from_base % 400);

```

[↑ Back to docs](date_type_cpp_docs.md)

### `year_offset`

```
bool DateType::Date2YMD(int32_t days, int32_t &year, int32_t &month, int32_t &day) {
    int32_t year_offset;
    {
```

[↑ Back to docs](date_type_cpp_docs.md)

### `years`

```

        // days of 200 years = CUMULATIVE_YEAR_DAYS[200];
        result += CUMULATIVE_YEAR_DAYS[year_index];
```

[↑ Back to docs](date_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
