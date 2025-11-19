# Keywords Index: datetime_type.cpp

**Source:** `src/parser/type/datetime/datetime_type.cpp`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Add`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `bool`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `case`

```
    switch (interval.unit) {
        case kYear:
        case kMonth:
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `char`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `chrono`

```

bool DateTimeType::OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    int32_t year, month, day;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `const`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `constexpr`

```
int64_t DateTimeType::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return date.GetValue() * TotalSecondsInDay + ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## D

### `Date2YMD`

```
                                   int32_t &second) {
    return TimeType::Time2HMS(seconds, hour, minute, second) and DateType::Date2YMD(days, year, ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `DateTime2YMDHMS`

```

bool DateTimeType::DateTime2YMDHMS(int32_t days,
                                   int32_t seconds,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `DateTimeType`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `DateType`

```
        case kDay: {
            DateType::Add(input.date, interval, input.date);
            output = input;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `date`

```

#include "datetime_type.h"

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `date_length`

```
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    size_t date_length;
    date.FromString(datetime_ptr, length, date_length);
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `datetime`

```

#include "datetime_type.h"

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `datetime_ptr`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `datetime_type`

```

#include "datetime_type.h"

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `day`

```
        case kSecond: {
            int32_t overflow_days{};
            TimeType::Add(input.time, interval, input.time, overflow_days);
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `days`

```
        case kSecond: {
            int32_t overflow_days{};
            TimeType::Add(input.time, interval, input.time, overflow_days);
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `default`

```
        }
        default: {
            ParserError("Invalid time unit");
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `else`

```
        time.FromString(datetime_ptr + date_length, length - date_length);
    } else {
        time = {};
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## F

### `FromString`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `format`

```
void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    size_t date_le...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## G

### `GetDatePart`

```
        case TimeUnit::kDay: {
            return DateType::GetDatePart(input.date, unit);
        }
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `GetDateTimePart`

```

int64_t DateTimeType::GetDateTimePart(DateTimeType input, TimeUnit unit) {
    switch (unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `GetEpochTime`

```

int64_t DateTimeType::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `GetTimePart`

```
        case TimeUnit::kSecond: {
            return TimeType::GetTimePart(input.time, unit);
        }
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `GetValue`

```
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return date.GetValue() * TotalSecondsInDay + time.GetValue();
}
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## H

### `HMS2Time`

```
bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
 ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `hour`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `IntervalType`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Invalid`

```
        }
        case kInvalidUnit: {
            ParserError("Invalid interval unit.");
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `IsDateTimeValid`

```

bool DateTimeType::IsDateTimeValid(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second) {
    return TimeType::IsT...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `IsDateValid`

```
bool DateTimeType::IsDateTimeValid(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second) {
    return TimeType::IsTi...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `IsTimeValid`

```
bool DateTimeType::IsDateTimeValid(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second) {
    return TimeType::IsTi...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `include`

```

#include "datetime_type.h"

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `input`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `int32_t`

```
        case kSecond: {
            int32_t overflow_days{};
            TimeType::Add(input.time, interval, input.time, overflow_days);
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `int64_t`

```

int64_t DateTimeType::GetDateTimePart(DateTimeType input, TimeUnit unit) {
    switch (unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `interval`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `length`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](datetime_type_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `minute`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `month`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## N

### `NOTICE`

```
void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    size_t date_le...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## O

### `OuterDateTime2YMD`

```

bool DateTimeType::OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    int32_t year, month, day;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `output`

```

bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `overflow_days`

```
        case kSecond: {
            int32_t overflow_days{};
            TimeType::Add(input.time, interval, input.time, overflow_days);
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## P

### `ParserError`

```
        case kInvalidUnit: {
            ParserError("Invalid interval unit.");
        }
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `result`

```
    int32_t year, month, day;
    bool result = DateType::Date2YMD(days, year, month, day);
    if (result) {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `return`

```
            output = input;
            return true;
        }
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `Subtract`

```

bool DateTimeType::Subtract(DateTimeType input, IntervalType interval, DateTimeType &output) {
    interval.value = -interval.value;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `second`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `seconds`

```
bool DateTimeType::DateTime2YMDHMS(int32_t days,
                                   int32_t seconds,
                                   int32_t &year,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `size_t`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `skip`

```
    date.FromString(datetime_ptr, length, date_length);
    // skip space
    while (date_length < length && datetime_ptr[date_length] == ' ') {
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `std`

```

bool DateTimeType::OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    int32_t year, month, day;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `switch`

```
bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
        case kYear:
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## T

### `Time2HMS`

```
                                   int32_t &second) {
    return TimeType::Time2HMS(seconds, hour, minute, second) and DateType::Date2YMD(days, year, ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `TimeType`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `TimeUnit`

```
                IntervalType days(overflow_days);
                days.unit = TimeUnit::kDay;
                DateType::Add(input.date, days, input.da...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `TotalSecondsInDay`

```
int64_t DateTimeType::GetEpochTime() const {
    constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
    return date.GetValue() * TotalSecondsInDay + ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `time`

```

#include "datetime_type.h"

```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `true`

```
            output = input;
            return true;
        }
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `unit`

```
bool DateTimeType::Add(DateTimeType input, IntervalType interval, DateTimeType &output) {
    switch (interval.unit) {
        case kYear:
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `value`

```
bool DateTimeType::Subtract(DateTimeType input, IntervalType interval, DateTimeType &output) {
    interval.value = -interval.value;
    return Add(in...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `void`

```

void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `while`

```
    // skip space
    while (date_length < length && datetime_ptr[date_length] == ' ') {
        ++date_length;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)


## Y

### `YMD2Date`

```
bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
 ...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `YMDHMS2DateTime`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `YYYY`

```
void DateTimeType::FromString(const char *datetime_ptr, size_t length) {
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    size_t date_le...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `year`

```

bool DateTimeType::YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetime) {
...
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `year_month_day`

```

bool DateTimeType::OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    int32_t year, month, day;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `ymd`

```

bool DateTimeType::OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd) {
    int32_t year, month, day;
```

[↑ Back to docs](datetime_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
