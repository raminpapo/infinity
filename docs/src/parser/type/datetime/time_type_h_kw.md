# Keywords Index: time_type.h

**Source:** `src/parser/type/datetime/time_type.h`
**Total Keywords:** 131

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `Add`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](time_type_h_docs.md)

### `bool`

```

    inline bool operator==(const TimeType &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `ConvertFromString`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)

### `char`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](time_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `const`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `constexpr`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_h_docs.md)


## D

### `DateTimeType`

```
struct TimeType {
    friend struct DateTimeType;

```

[↑ Back to docs](time_type_h_docs.md)

### `data`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `date_ptr`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)

### `default`

```

    TimeType() = default;

```

[↑ Back to docs](time_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](time_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](time_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](time_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `explicit`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)


## F

### `FromString`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `format`

```

// Time format: HH:MM:SS
struct TimeType {
```

[↑ Back to docs](time_type_h_docs.md)

### `friend`

```
struct TimeType {
    friend struct DateTimeType;

```

[↑ Back to docs](time_type_h_docs.md)


## G

### `GetTimePart`

```

    static int64_t GetTimePart(TimeType input, TimeUnit unit);

```

[↑ Back to docs](time_type_h_docs.md)

### `GetValue`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)


## H

### `HMS2Time`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)

### `hour`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)

### `IntervalType`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `IsTimeValid`

```

    static bool IsTimeValid(int32_t hour, int32_t minute, int32_t second);

```

[↑ Back to docs](time_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](time_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](time_type_h_docs.md)

### `include`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](time_type_h_docs.md)

### `inline`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_h_docs.md)

### `input`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `int32_t`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `int64_t`

```

    static int64_t GetTimePart(TimeType input, TimeUnit unit);

```

[↑ Back to docs](time_type_h_docs.md)

### `interval`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_h_docs.md)

### `interval_type`

```

#include "interval_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](time_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `length`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](time_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `means`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_h_docs.md)

### `midnight`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_h_docs.md)

### `milliseconds`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_h_docs.md)

### `minute`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](time_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](time_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `number`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](time_type_h_docs.md)

### `operator`

```

    operator int32_t() const { return value; }

```

[↑ Back to docs](time_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)

### `other`

```

    inline bool operator==(const TimeType &other) const { return this->value == other.value; }

```

[↑ Back to docs](time_type_h_docs.md)

### `output`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `overflow_days`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output, int32_t &overflow_days);

```

[↑ Back to docs](time_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](time_type_h_docs.md)

### `parser_assert`

```
#include "interval_type.h"
#include "parser_assert.h"

```

[↑ Back to docs](time_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](time_type_h_docs.md)

### `private`

```

private:
    static bool ConvertFromString(const char *date_ptr, size_t length, TimeType &time);
```

[↑ Back to docs](time_type_h_docs.md)

### `public`

```

public:
    // value means the number of seconds since midnight in the range 0 to 86399
```

[↑ Back to docs](time_type_h_docs.md)


## R

### `range`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)

### `return`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](time_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](time_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `Subtract`

```

    static bool Subtract(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `second`

```

    static bool HMS2Time(int32_t hour, int32_t minute, int32_t second, TimeType &time);

```

[↑ Back to docs](time_type_h_docs.md)

### `seconds`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_h_docs.md)

### `since`

```
public:
    // value means the number of seconds since midnight in the range 0 to 86399
    int32_t value{};
```

[↑ Back to docs](time_type_h_docs.md)

### `size`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `size_t`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](time_type_h_docs.md)

### `static`

```

    static bool Add(TimeType input, IntervalType interval, TimeType &output);

```

[↑ Back to docs](time_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](time_type_h_docs.md)

### `string`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `string_view`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `struct`

```
// Time format: HH:MM:SS
struct TimeType {
    friend struct DateTimeType;
```

[↑ Back to docs](time_type_h_docs.md)


## T

### `Time`

```

// Time format: HH:MM:SS
struct TimeType {
```

[↑ Back to docs](time_type_h_docs.md)

### `Time2HMS`

```

    static bool Time2HMS(int32_t milliseconds, int32_t &hour, int32_t &minute, int32_t &second);

```

[↑ Back to docs](time_type_h_docs.md)

### `TimeType`

```
// Time format: HH:MM:SS
struct TimeType {
    friend struct DateTimeType;
```

[↑ Back to docs](time_type_h_docs.md)

### `TimeUnit`

```

    static int64_t GetTimePart(TimeType input, TimeUnit unit);

```

[↑ Back to docs](time_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](time_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `time`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `time_ptr`

```

    void FromString(const char *time_ptr, size_t length);

```

[↑ Back to docs](time_type_h_docs.md)

### `time_str`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)

### `time_value`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `unit`

```

    static int64_t GetTimePart(TimeType input, TimeUnit unit);

```

[↑ Back to docs](time_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](time_type_h_docs.md)

### `value`

```

    explicit constexpr TimeType(int32_t time_value) : value(time_value) {};

```

[↑ Back to docs](time_type_h_docs.md)

### `void`

```

    inline void FromString(const std::string_view &time_str) { FromString(time_str.data(), time_str.size()); }

```

[↑ Back to docs](time_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](time_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](time_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](time_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](time_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](time_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
