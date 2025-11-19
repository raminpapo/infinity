# Keywords Index: date_type.h

**Source:** `src/parser/type/datetime/date_type.h`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `Add`

```
    // Operation
    static bool Add(DateType input, IntervalType interval, DateType &output);

```

[↑ Back to docs](date_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_h_docs.md)

### `bool`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length);

```

[↑ Back to docs](date_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `ConvertFromString`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length);

```

[↑ Back to docs](date_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)

### `char`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)

### `const`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `constexpr`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_h_docs.md)


## D

### `Date2YMD`

```

    static bool Date2YMD(int32_t days, int32_t &year, int32_t &month, int32_t &day);

```

[↑ Back to docs](date_type_h_docs.md)

### `DateTimeType`

```
struct DateType {
    friend struct DateTimeType;

```

[↑ Back to docs](date_type_h_docs.md)

### `DateType`

```

struct DateType {
    friend struct DateTimeType;
```

[↑ Back to docs](date_type_h_docs.md)

### `data`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `date`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `date_ptr`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length);

```

[↑ Back to docs](date_type_h_docs.md)

### `date_str`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `date_value`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `day`

```

    static bool YMD2Date(int32_t year, int32_t month, int32_t day, DateType &date);

```

[↑ Back to docs](date_type_h_docs.md)

### `days`

```

    static bool Date2YMD(int32_t days, int32_t &year, int32_t &month, int32_t &day);

```

[↑ Back to docs](date_type_h_docs.md)

### `default`

```

    DateType() = default;

```

[↑ Back to docs](date_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](date_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `end_length`

```

    void FromString(const char *date, size_t length, size_t &end_length);

```

[↑ Back to docs](date_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](date_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)

### `explicit`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)


## F

### `FromString`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `friend`

```
struct DateType {
    friend struct DateTimeType;

```

[↑ Back to docs](date_type_h_docs.md)


## G

### `GetDatePart`

```

    static int64_t GetDatePart(DateType input, TimeUnit unit);

```

[↑ Back to docs](date_type_h_docs.md)

### `GetEpochTime`

```

    int64_t GetEpochTime() const;

```

[↑ Back to docs](date_type_h_docs.md)

### `GetValue`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)

### `IntervalType`

```
    // Operation
    static bool Add(DateType input, IntervalType interval, DateType &output);

```

[↑ Back to docs](date_type_h_docs.md)

### `IsDateValid`

```

    static bool IsDateValid(int32_t year, int32_t month, int32_t day);

```

[↑ Back to docs](date_type_h_docs.md)

### `IsLeapYear`

```

    inline static bool IsLeapYear(int32_t year) { return year % 4 == 0 && (year % 100 != 0 || year % 400 == 0); }

```

[↑ Back to docs](date_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_h_docs.md)

### `include`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](date_type_h_docs.md)

### `inline`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_h_docs.md)

### `input`

```
    // Operation
    static bool Add(DateType input, IntervalType interval, DateType &output);

```

[↑ Back to docs](date_type_h_docs.md)

### `int32_t`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `int64_t`

```

    int64_t GetEpochTime() const;

```

[↑ Back to docs](date_type_h_docs.md)

### `interval`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_h_docs.md)

### `interval_type`

```

#include "interval_type.h"

```

[↑ Back to docs](date_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `length`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](date_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)

### `month`

```

    static bool YMD2Date(int32_t year, int32_t month, int32_t day, DateType &date);

```

[↑ Back to docs](date_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](date_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](date_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)


## O

### `Operation`

```
public:
    // Operation
    static bool Add(DateType input, IntervalType interval, DateType &output);
```

[↑ Back to docs](date_type_h_docs.md)

### `OuterDate2YMD`

```

    static bool OuterDate2YMD(DateType input, int32_t &year, int32_t &month, int32_t &day);
};
```

[↑ Back to docs](date_type_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](date_type_h_docs.md)

### `operator`

```

    operator int32_t() const { return value; }

```

[↑ Back to docs](date_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)

### `other`

```
public:
    inline bool operator==(const DateType &other) const { return this->value == other.value; }

```

[↑ Back to docs](date_type_h_docs.md)

### `output`

```
    // Operation
    static bool Add(DateType input, IntervalType interval, DateType &output);

```

[↑ Back to docs](date_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](date_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](date_type_h_docs.md)

### `private`

```

private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length);
```

[↑ Back to docs](date_type_h_docs.md)

### `public`

```

public:
    inline bool operator==(const DateType &other) const { return this->value == other.value; }
```

[↑ Back to docs](date_type_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)

### `return`

```

    inline int32_t GetValue() const { return value; }

```

[↑ Back to docs](date_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `Subtract`

```

    static bool Subtract(DateType input, IntervalType interval, DateType &output);

```

[↑ Back to docs](date_type_h_docs.md)

### `size`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `size_t`

```

    void FromString(const char *date, size_t length);

```

[↑ Back to docs](date_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_h_docs.md)

### `static`

```
private:
    static bool ConvertFromString(const char *date_ptr, size_t length, DateType &date, size_t &end_length);

```

[↑ Back to docs](date_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](date_type_h_docs.md)

### `string`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `string_view`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)

### `struct`

```

struct DateType {
    friend struct DateTimeType;
```

[↑ Back to docs](date_type_h_docs.md)


## T

### `TimeUnit`

```

    static int64_t GetDatePart(DateType input, TimeUnit unit);

```

[↑ Back to docs](date_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](date_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `unit`

```

    static int64_t GetDatePart(DateType input, TimeUnit unit);

```

[↑ Back to docs](date_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_h_docs.md)

### `value`

```

    explicit constexpr DateType(int32_t date_value) : value(date_value) {};

```

[↑ Back to docs](date_type_h_docs.md)

### `void`

```

    inline void FromString(const std::string_view &date_str) { FromString(date_str.data(), date_str.size()); }

```

[↑ Back to docs](date_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_h_docs.md)


## Y

### `YMD2Date`

```

    static bool YMD2Date(int32_t year, int32_t month, int32_t day, DateType &date);

```

[↑ Back to docs](date_type_h_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_h_docs.md)

### `year`

```

    static bool YMD2Date(int32_t year, int32_t month, int32_t day, DateType &date);

```

[↑ Back to docs](date_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
