# Keywords Index: date_type_old_ut.cpp

**Source:** `src/unit_test/parser/type/datetime/date_type_old_ut.cpp`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `Add`

```
        oneday_interval.unit = TimeUnit::kDay;
        EXPECT_TRUE(date.Add(date, oneday_interval, date_output));
        date = date_output;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class DateTypeOldTest : public BaseTest {};

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `c_str`

```
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
        EXPECT_STREQ(date.ToString().c_str(), ymd_s.c_str());

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `ceil`

```
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `chrono`

```
    using namespace std;
    using namespace std::chrono;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class DateTypeOldTest : public BaseTest {};

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## D

### `DateTOld`

```

    DateTOld date1;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `DateTypeOldTest`

```
using namespace infinity;
class DateTypeOldTest : public BaseTest {};

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `date`

```

module infinity_core:ut.date_type_old;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `date1`

```

    DateTOld date1;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `date_output`

```

        DateTOld date_output;
        IntervalT oneday_interval(1);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `date_type_old`

```

module infinity_core:ut.date_type_old;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `day`

```
    tmdate.tm_mon = 1 - 1;
    tmdate.tm_mday = 31;
    time_t time_c = mktime(&tmdate);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `days`

```
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(date1.ToString(), "1970-01-01");

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
        EXPECT_STREQ(date.ToString().c_str(), ymd_s.c_str());

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(date1.FromString("0-0-0"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date1.FromString("0/0/0"), Parse...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        oneday_interval.unit = TimeUnit::kDay;
        EXPECT_TRUE(date.Add(date, oneday_interval, date_output));
        date = date_output;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## F

### `FromString`

```

    date1.FromString("2000-01-01");
    EXPECT_EQ(date1.ToString(), "2000-01-01");
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `format`

```
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
        EXPECT_STREQ(date.ToString().c_s...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `from_time_t`

```
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `IntervalT`

```
        DateTOld date_output;
        IntervalT oneday_interval(1);
        oneday_interval.unit = TimeUnit::kDay;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `i32`

```

    for (i32 i = 0; i < 30000; i++) {
        year_month_day ymd = year_month_day(sysdays);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.date_type_old;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.date_type_old;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import parser_assert;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `mktime`

```
    tmdate.tm_mday = 31;
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `month`

```
    for (i32 i = 0; i < 30000; i++) {
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class DateTypeOldTest : public BaseTest {};
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `oneday_interval`

```
        DateTOld date_output;
        IntervalT oneday_interval(1);
        oneday_interval.unit = TimeUnit::kDay;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## P

### `ParserException`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(date1.FromString("0-0-0"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date1.FromString("0/0/0"), Parse...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `parser_assert`

```
import internal_types;
import parser_assert;

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class DateTypeOldTest : public BaseTest {};

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `Subtract`

```
        oneday_interval.unit = TimeUnit::kDay;
        EXPECT_TRUE(date.Subtract(date, oneday_interval, date_output));
        date = date_output;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    using namespace std;
    using namespace std::chrono;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `string`

```
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
        EXPECT_STREQ(date.ToString().c_s...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `sys_days`

```
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `sysdays`

```
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `system_clock`

```
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DateTypeOldTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `TestEqStdChronoBackward`

```

TEST_F(DateTypeOldTest, TestEqStdChronoBackward) {
    using namespace infinity;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `TestEqStdChronoForward`

```

TEST_F(DateTypeOldTest, TestEqStdChronoForward) {
    using namespace infinity;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `TimeUnit`

```
        IntervalT oneday_interval(1);
        oneday_interval.unit = TimeUnit::kDay;
        EXPECT_TRUE(date.Add(date, oneday_interval, date_output))...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `ToString`

```

    EXPECT_EQ(date1.ToString(), "1970-01-01");

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `test1`

```

TEST_F(DateTypeOldTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `time_c`

```
    tmdate.tm_mday = 31;
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `time_point`

```
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
    sys_days sysdays = ceil<days>(tp);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `time_t`

```
    tmdate.tm_mday = 31;
    time_t time_c = mktime(&tmdate);
    system_clock::time_point tp = system_clock::from_time_t(time_c);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `tm_mday`

```
    tmdate.tm_mon = 1 - 1;
    tmdate.tm_mday = 31;
    time_t time_c = mktime(&tmdate);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `tm_mon`

```
    tmdate.tm_year = 2020 - 1900;
    tmdate.tm_mon = 1 - 1;
    tmdate.tm_mday = 31;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `tm_year`

```
    tm tmdate = {};
    tmdate.tm_year = 2020 - 1900;
    tmdate.tm_mon = 1 - 1;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `tmdate`

```

    tm tmdate = {};
    tmdate.tm_year = 2020 - 1900;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `unit`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class DateTypeOldTest : public BaseTest {};
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `year`

```
    tm tmdate = {};
    tmdate.tm_year = 2020 - 1900;
    tmdate.tm_mon = 1 - 1;
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `year_month_day`

```
    for (i32 i = 0; i < 30000; i++) {
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `ymd`

```
    for (i32 i = 0; i < 30000; i++) {
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `ymd_s`

```
        year_month_day ymd = year_month_day(sysdays);
        std::string ymd_s = format("{:%Y-%m-%d}", ymd);
        EXPECT_STREQ(date.ToString().c_s...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](date_type_old_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
