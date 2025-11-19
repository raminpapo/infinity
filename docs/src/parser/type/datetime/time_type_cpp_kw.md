# Keywords Index: time_type.cpp

**Source:** `src/parser/type/datetime/time_type.cpp`
**Total Keywords:** 157

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Add`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `auto`

```
bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
       ...
```

[↑ Back to docs](time_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `bool`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `break`

```
        }
        break;
    }
```

[↑ Back to docs](time_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Can`

```
        case TimeUnit::kYear: {
            ParserError("Can't extract year from time");
        }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `ConvertFromString`

```
void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
        ParserError("Invalid t...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `calc_overflow_days`

```
bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output, int32_t &overflow_days) {
    auto calc_overflow_days = [&](int32_t interv...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `calc_time_add`

```
bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
       ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `case`

```
    switch (interval.unit) {
        case kYear:
        case kMonth:
```

[↑ Back to docs](time_type_cpp_docs.md)

### `char`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `const`

```
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `constexpr`

```
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `continue`

```
            ++pos;
            continue;
        }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_cpp_docs.md)


## D

### `DAY_MILLI`

```
// constexpr static int32_t HOUR_MILLI = 60 * MINUTE_MILLI;
// constexpr static int32_t DAY_MILLI = 24 * HOUR_MILLI;

```

[↑ Back to docs](time_type_cpp_docs.md)

### `DAY_SECOND`

```
constexpr static int32_t HOUR_SECOND = 60 * MINUTE_SECOND;
constexpr static int32_t DAY_SECOND = 24 * HOUR_SECOND;

```

[↑ Back to docs](time_type_cpp_docs.md)

### `day`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output, int32_t &overflow_days) {
    auto calc_overflow_days = [&](int32_t inter...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `default`

```
        }
        default: {
            ParserError("Invalid time unit");
```

[↑ Back to docs](time_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `deprecated`

```

// deprecated milliseconds
// constexpr static int32_t SECOND_MILLI = 1000;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](time_type_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](time_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `extract`

```
        case TimeUnit::kYear: {
            ParserError("Can't extract year from time");
        }
```

[↑ Back to docs](time_type_cpp_docs.md)


## F

### `FromString`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](time_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `fmt`

```
    if (!Time2HMS(value, hour, minute, second)) {
        ParserError(fmt::format("Invalid second value: {}", value));
    }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `format`

```
    if (!ConvertFromString(time_ptr, length, *this)) {
        ParserError("Invalid time format (need to be HH:MM:SS).");
    }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `from`

```
        case TimeUnit::kYear: {
            ParserError("Can't extract year from time");
        }
```

[↑ Back to docs](time_type_cpp_docs.md)


## G

### `Get`

```

int64_t TimeType::GetTimePart(TimeType input, TimeUnit unit) {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `GetTimePart`

```

int64_t TimeType::GetTimePart(TimeType input, TimeUnit unit) {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)


## H

### `HMS2Time`

```
    }
    return HMS2Time(hour, minute, second, time);
}
```

[↑ Back to docs](time_type_cpp_docs.md)

### `HOUR_MILLI`

```
// constexpr static int32_t MINUTE_MILLI = 60 * SECOND_MILLI;
// constexpr static int32_t HOUR_MILLI = 60 * MINUTE_MILLI;
// constexpr static int32_t ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `HOUR_SECOND`

```
constexpr static int32_t MINUTE_SECOND = 60;
constexpr static int32_t HOUR_SECOND = 60 * MINUTE_SECOND;
constexpr static int32_t DAY_SECOND = 24 * HOU...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `hour`

```
std::string TimeType::ToString() const {
    int32_t hour{}, minute{}, second{};
    if (!Time2HMS(value, hour, minute, second)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `IntervalType`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Invalid`

```
    if (!ConvertFromString(time_ptr, length, *this)) {
        ParserError("Invalid time format (need to be HH:MM:SS).");
    }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `IsTimeValid`

```
bool TimeType::HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeType &time) {
    if (!IsTimeValid(hour, minute, second)) {
        return f...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](time_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](time_type_cpp_docs.md)

### `include`

```

#include "time_type.h"

```

[↑ Back to docs](time_type_cpp_docs.md)

### `infinity`

```

namespace infinity {
// min time: 00:00:00.000
```

[↑ Back to docs](time_type_cpp_docs.md)

### `input`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `int32_t`

```
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `int64_t`

```

int64_t TimeType::GetTimePart(TimeType input, TimeUnit unit) {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `interval`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `interval_product_seconds`

```
bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
       ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `isdigit`

```
    // Get hour
    while (pos < length && std::isdigit(time_ptr[pos])) {
        if (std::isspace(time_ptr[pos])) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `isspace`

```
    // skip spaces
    while (pos < length && std::isspace(time_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](time_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `length`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](time_type_cpp_docs.md)


## M

### `MAX_TIME_HOUR`

```
// max time: 23:59:59.999
constexpr static int32_t MAX_TIME_HOUR = 23;
constexpr static int32_t MAX_TIME_MINUTE = 59;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MAX_TIME_MILLISECOND`

```
constexpr static int32_t MAX_TIME_SECOND = 59;
// constexpr static int32_t MAX_TIME_MILLISECOND = 999;

```

[↑ Back to docs](time_type_cpp_docs.md)

### `MAX_TIME_MINUTE`

```
constexpr static int32_t MAX_TIME_HOUR = 23;
constexpr static int32_t MAX_TIME_MINUTE = 59;
constexpr static int32_t MAX_TIME_SECOND = 59;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MAX_TIME_SECOND`

```
constexpr static int32_t MAX_TIME_MINUTE = 59;
constexpr static int32_t MAX_TIME_SECOND = 59;
// constexpr static int32_t MAX_TIME_MILLISECOND = 999;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MINUTE_MILLI`

```
// constexpr static int32_t SECOND_MILLI = 1000;
// constexpr static int32_t MINUTE_MILLI = 60 * SECOND_MILLI;
// constexpr static int32_t HOUR_MILLI ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MINUTE_SECOND`

```
constexpr static int32_t SECOND_SECOND = 1;
constexpr static int32_t MINUTE_SECOND = 60;
constexpr static int32_t HOUR_SECOND = 60 * MINUTE_SECOND;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MIN_TIME_HOUR`

```
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MIN_TIME_MILLISECOND`

```
constexpr static int32_t MIN_TIME_SECOND = 0;
// constexpr static int32_t MIN_TIME_MILLISECOND = 0;

```

[↑ Back to docs](time_type_cpp_docs.md)

### `MIN_TIME_MINUTE`

```
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
constexpr static int32_t MIN_TIME_SECOND = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `MIN_TIME_SECOND`

```
constexpr static int32_t MIN_TIME_MINUTE = 0;
constexpr static int32_t MIN_TIME_SECOND = 0;
// constexpr static int32_t MIN_TIME_MILLISECOND = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `max`

```

// max time: 23:59:59.999
constexpr static int32_t MAX_TIME_HOUR = 23;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `milliseconds`

```

// deprecated milliseconds
// constexpr static int32_t SECOND_MILLI = 1000;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `min`

```
namespace infinity {
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `minute`

```
std::string TimeType::ToString() const {
    int32_t hour{}, minute{}, second{};
    if (!Time2HMS(value, hour, minute, second)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `month`

```
        case TimeUnit::kMonth: {
            ParserError("Can't extract month from time");
        }
```

[↑ Back to docs](time_type_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
// min time: 00:00:00.000
```

[↑ Back to docs](time_type_cpp_docs.md)

### `need`

```
    if (!ConvertFromString(time_ptr, length, *this)) {
        ParserError("Invalid time format (need to be HH:MM:SS).");
    }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `now`

```
        overflow_days = (tot - res) / DAY_SECOND;
        // now tot == overflow_days * DAY_SECOND + res
        output.value = res;
```

[↑ Back to docs](time_type_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `output`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output) {
    auto calc_time_add = [&](int32_t interval_product_seconds) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `overflow_days`

```

bool TimeType::Add(TimeType input, IntervalType interval, TimeType &output, int32_t &overflow_days) {
    auto calc_overflow_days = [&](int32_t inter...
```

[↑ Back to docs](time_type_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](time_type_cpp_docs.md)

### `ParserAssert`

```
    auto result = Time2HMS(input.value, hour, minute, second);
    ParserAssert(result, "Invalid time value");
    switch (unit) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `ParserError`

```
    if (!ConvertFromString(time_ptr, length, *this)) {
        ParserError("Invalid time format (need to be HH:MM:SS).");
    }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `pos`

```
    // trim the string
    size_t pos{0};
    // skip spaces
```

[↑ Back to docs](time_type_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `result`

```
    int32_t hour{}, minute{}, second{};
    auto result = Time2HMS(input.value, hour, minute, second);
    ParserAssert(result, "Invalid time value");
```

[↑ Back to docs](time_type_cpp_docs.md)

### `return`

```
    }
    return fmt::format("{:02d}:{:02d}:{:02d}", hour, minute, second);
}
```

[↑ Back to docs](time_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_cpp_docs.md)


## S

### `SECOND_MILLI`

```
// deprecated milliseconds
// constexpr static int32_t SECOND_MILLI = 1000;
// constexpr static int32_t MINUTE_MILLI = 60 * SECOND_MILLI;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `SECOND_SECOND`

```
// seconds
constexpr static int32_t SECOND_SECOND = 1;
constexpr static int32_t MINUTE_SECOND = 60;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `Subtract`

```

bool TimeType::Subtract(TimeType input, IntervalType interval, TimeType &output) {
    interval.value = -interval.value;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `second`

```

// seconds
constexpr static int32_t SECOND_SECOND = 1;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `seconds`

```

// seconds
constexpr static int32_t SECOND_SECOND = 1;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `size_t`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `skip`

```
    size_t pos{0};
    // skip spaces
    while (pos < length && std::isspace(time_ptr[pos])) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `spaces`

```
    size_t pos{0};
    // skip spaces
    while (pos < length && std::isspace(time_ptr[pos])) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `static`

```
// min time: 00:00:00.000
constexpr static int32_t MIN_TIME_HOUR = 0;
constexpr static int32_t MIN_TIME_MINUTE = 0;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `std`

```

std::string TimeType::ToString() const {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `string`

```

std::string TimeType::ToString() const {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `switch`

```
    };
    switch (interval.unit) {
        case kYear:
```

[↑ Back to docs](time_type_cpp_docs.md)


## T

### `Time2HMS`

```
    int32_t hour{}, minute{}, second{};
    if (!Time2HMS(value, hour, minute, second)) {
        ParserError(fmt::format("Invalid second value: {}", ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `TimeType`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `TimeUnit`

```

int64_t TimeType::GetTimePart(TimeType input, TimeUnit unit) {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `ToString`

```

std::string TimeType::ToString() const {
    int32_t hour{}, minute{}, second{};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](time_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `time`

```

#include "time_type.h"

```

[↑ Back to docs](time_type_cpp_docs.md)

### `time_ptr`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)

### `time_type`

```

#include "time_type.h"

```

[↑ Back to docs](time_type_cpp_docs.md)

### `tot`

```
    auto calc_time_add = [&](int32_t interval_product_seconds) {
        auto tot = input.value + interval.value * interval_product_seconds;
        o...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `trim`

```
    int32_t hour{}, minute{}, second{};
    // trim the string
    size_t pos{0};
```

[↑ Back to docs](time_type_cpp_docs.md)

### `true`

```
            output = input;
            return true;
        }
```

[↑ Back to docs](time_type_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `unit`

```
    };
    switch (interval.unit) {
        case kYear:
```

[↑ Back to docs](time_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_cpp_docs.md)

### `value`

```
    int32_t hour{}, minute{}, second{};
    if (!Time2HMS(value, hour, minute, second)) {
        ParserError(fmt::format("Invalid second value: {}", ...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `void`

```

void TimeType::FromString(const char *time_ptr, size_t length) {
    if (!ConvertFromString(time_ptr, length, *this)) {
```

[↑ Back to docs](time_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `while`

```
    // skip spaces
    while (pos < length && std::isspace(time_ptr[pos])) {
        ++pos;
```

[↑ Back to docs](time_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_cpp_docs.md)

### `year`

```
        case TimeUnit::kYear: {
            ParserError("Can't extract year from time");
        }
```

[↑ Back to docs](time_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
