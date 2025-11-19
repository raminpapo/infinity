# Keywords Index: datetime_type.h

**Source:** `src/parser/type/datetime/datetime_type.h`
**Total Keywords:** 139

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `Add`

```

    static bool Add(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `bool`

```

    inline bool operator==(const DateTimeType &other) const { return this->date == other.date && this->time == other.time; }

```

[↑ Back to docs](datetime_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `char`

```
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `chrono`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](datetime_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `const`

```
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t time_value) : date(date_value), time(time_val...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `constexpr`

```
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t time_value) : date(date_value), time(time_val...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_h_docs.md)


## D

### `DateTime2YMDHMS`

```
    static bool
    DateTime2YMDHMS(int32_t days, int32_t seconds, int32_t &year, int32_t &month, int32_t &day, int32_t &hour, int32_t &minute, int32_...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `DateTimeType`

```

struct DateTimeType {
    DateTimeType() = default;
```

[↑ Back to docs](datetime_type_h_docs.md)

### `DateType`

```
        }
        date = DateType(static_cast<int32_t>((epoch_time - seconds) / TotalSecondsInDay));
        time = TimeType(static_cast<int32_t>(seco...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `data`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `date`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](datetime_type_h_docs.md)

### `date_type`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](datetime_type_h_docs.md)

### `date_value`

```
    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t tim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `datetime`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `datetime_ptr`

```
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `datetime_str`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `day`

```
    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t tim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `days`

```
    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t tim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `default`

```
struct DateTimeType {
    DateTimeType() = default;

```

[↑ Back to docs](datetime_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](datetime_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](datetime_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](datetime_type_h_docs.md)

### `epoch_time`

```

    // epoch_time: seconds since 1970-01-01 00:00:00
    explicit constexpr DateTimeType(int64_t epoch_time) {
```

[↑ Back to docs](datetime_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `explicit`

```
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t time_value) : date(date_value), time(time_val...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)


## F

### `FromString`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `format`

```

    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);
```

[↑ Back to docs](datetime_type_h_docs.md)


## G

### `GetDateTimePart`

```

    static int64_t GetDateTimePart(DateTimeType input, TimeUnit unit);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `GetEpochTime`

```

    int64_t GetEpochTime() const;

```

[↑ Back to docs](datetime_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)


## H

### `hour`

```
private:
    static bool YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `IntervalType`

```

    static bool Add(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `IsDateTimeValid`

```

    static bool IsDateTimeValid(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](datetime_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](datetime_type_h_docs.md)

### `include`

```

#include "date_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](datetime_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](datetime_type_h_docs.md)

### `inline`

```

    inline void Reset() {
        date = {};
```

[↑ Back to docs](datetime_type_h_docs.md)

### `input`

```

    static bool Add(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `int32_t`

```
    // date_value: days since 1970-01-01
    explicit constexpr DateTimeType(int32_t date_value, int32_t time_value) : date(date_value), time(time_val...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `int64_t`

```
    // epoch_time: seconds since 1970-01-01 00:00:00
    explicit constexpr DateTimeType(int64_t epoch_time) {
        constexpr int64_t TotalSecondsI...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `interval`

```

    static bool Add(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `length`

```
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](datetime_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `minute`

```
private:
    static bool YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `month`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)


## N

### `NOTICE`

```

    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);
```

[↑ Back to docs](datetime_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](datetime_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string ToString() const { return date.ToString() + " " + time.ToString(); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)


## O

### `OuterDateTime2YMD`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](datetime_type_h_docs.md)

### `operator`

```

    inline bool operator==(const DateTimeType &other) const { return this->date == other.date && this->time == other.time; }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `other`

```

    inline bool operator==(const DateTimeType &other) const { return this->date == other.date && this->time == other.time; }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `output`

```

    static bool Add(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](datetime_type_h_docs.md)

### `parser_assert`

```
#include "date_type.h"
#include "parser_assert.h"
#include "time_type.h"
```

[↑ Back to docs](datetime_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](datetime_type_h_docs.md)

### `private`

```

private:
    static bool YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &dateti...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `public`

```

public:
    DateType date{};
```

[↑ Back to docs](datetime_type_h_docs.md)


## R

### `Reset`

```

    inline void Reset() {
        date = {};
```

[↑ Back to docs](datetime_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `return`

```

    [[nodiscard]] inline std::string ToString() const { return date.ToString() + " " + time.ToString(); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](datetime_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `Subtract`

```

    static bool Subtract(DateTimeType input, IntervalType interval, DateTimeType &output);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `second`

```

    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
```

[↑ Back to docs](datetime_type_h_docs.md)

### `seconds`

```

    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
```

[↑ Back to docs](datetime_type_h_docs.md)

### `since`

```

    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
```

[↑ Back to docs](datetime_type_h_docs.md)

### `size`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `size_t`

```
    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `static`

```
        }
        date = DateType(static_cast<int32_t>((epoch_time - seconds) / TotalSecondsInDay));
        time = TimeType(static_cast<int32_t>(seco...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `static_cast`

```
        }
        date = DateType(static_cast<int32_t>((epoch_time - seconds) / TotalSecondsInDay));
        time = TimeType(static_cast<int32_t>(seco...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](datetime_type_h_docs.md)

### `string`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `string_view`

```

    inline void FromString(const std::string_view &datetime_str) { FromString(datetime_str.data(), datetime_str.size()); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `struct`

```

struct DateTimeType {
    DateTimeType() = default;
```

[↑ Back to docs](datetime_type_h_docs.md)


## T

### `TimeType`

```

struct DateTimeType {
    DateTimeType() = default;
```

[↑ Back to docs](datetime_type_h_docs.md)

### `TimeUnit`

```

    static int64_t GetDateTimePart(DateTimeType input, TimeUnit unit);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const { return date.ToString() + " " + time.ToString(); }

```

[↑ Back to docs](datetime_type_h_docs.md)

### `TotalSecondsInDay`

```
    explicit constexpr DateTimeType(int64_t epoch_time) {
        constexpr int64_t TotalSecondsInDay = 24 * 60 * 60;
        int64_t seconds = epoch_...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `time`

```
#include "parser_assert.h"
#include "time_type.h"

```

[↑ Back to docs](datetime_type_h_docs.md)

### `time_type`

```
#include "parser_assert.h"
#include "time_type.h"

```

[↑ Back to docs](datetime_type_h_docs.md)

### `time_value`

```

    // time_value: seconds since 00:00:00
    // date_value: days since 1970-01-01
```

[↑ Back to docs](datetime_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `unit`

```

    static int64_t GetDateTimePart(DateTimeType input, TimeUnit unit);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](datetime_type_h_docs.md)

### `void`

```

    inline void Reset() {
        date = {};
```

[↑ Back to docs](datetime_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](datetime_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](datetime_type_h_docs.md)


## Y

### `YMDHMS2DateTime`

```
private:
    static bool YMDHMS2DateTime(int32_t year, int32_t month, int32_t day, int32_t hour, int32_t minute, int32_t second, DateTimeType &datetim...
```

[↑ Back to docs](datetime_type_h_docs.md)

### `YYYY`

```

    // NOTICE: datetime is in format "YYYY-MM-DD HH:MM:SS"
    void FromString(const char *datetime_ptr, size_t length);
```

[↑ Back to docs](datetime_type_h_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](datetime_type_h_docs.md)

### `year`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `year_month_day`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `ymd`

```

    static bool OuterDateTime2YMD(int32_t days, std::chrono::year_month_day &ymd);

```

[↑ Back to docs](datetime_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](datetime_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
