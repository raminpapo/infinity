# Keywords Index: date_type_ut.cpp

**Source:** `src/unit_test/parser/type/datetime/date_type_ut.cpp`
**Total Keywords:** 51

---


## A

### `Add`

```

TEST_F(DateTypeTest, TestAddSubstract) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `ade`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("20-1233/45"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("-123...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## B

### `BaseTest`

```
using namespace infinity;
class DateTypeTest : public BaseTest {};

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## C

### `class`

```
using namespace infinity;
class DateTypeTest : public BaseTest {};

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## D

### `DateT`

```
using namespace infinity;
class DateTypeTest : public BaseTest {};

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `DateTOld`

```
    using namespace infinity;
    EXPECT_EQ(sizeof(DateTOld), sizeof(DateT));
}
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `DateTypeTest`

```
using namespace infinity;
class DateTypeTest : public BaseTest {};

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date`

```

module infinity_core:ut.date_type;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date_shift`

```
    DateT date;
    DateT date_shift;
    EXPECT_NO_THROW(date.FromString("-1/5/4"));
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date_std`

```
    using namespace infinity;
    DateT date_std;
    EXPECT_NO_THROW(date_std.FromString("2020-01-30"));
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date_std_input`

```
    using namespace infinity;
    DateT date_std_input;
    DateT date_std_output;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date_std_output`

```
    DateT date_std_input;
    DateT date_std_output;
    IntervalT interval;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `date_type`

```

module infinity_core:ut.date_type;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    using namespace infinity;
    EXPECT_EQ(sizeof(DateTOld), sizeof(DateT));
}
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `EXPECT_NO_THROW`

```
    DateT date_std;
    EXPECT_NO_THROW(date_std.FromString("2020-01-30"));
    EXPECT_NO_THROW(date_std.FromString("4535-02-11"));
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("2018/2/29"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("20-1...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    interval.unit = kMonth;
    EXPECT_TRUE(DateT::Add(date_std_input, interval, date_std_output));
    EXPECT_EQ(date_std_output.ToString(), "2020-02...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## F

### `FromString`

```

TEST_F(DateTypeTest, TestFromString) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## G

### `GetDatePart`

```
    EXPECT_EQ(date.ToString(), "-001-05-04");
    EXPECT_EQ(DateT::GetDatePart(date, kYear), -1);
    EXPECT_EQ(DateT::GetDatePart(date, kMonth), 5);
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## I

### `IntervalT`

```
    DateT date_std_output;
    IntervalT interval;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.date_type;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.date_type;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import parser_assert;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `interval`

```
    DateT date_std_output;
    IntervalT interval;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## L

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class DateTypeTest : public BaseTest {};
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## P

### `ParserException`

```

    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("2018/2/29"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("20-1...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `parser_assert`

```
import internal_types;
import parser_assert;

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class DateTypeTest : public BaseTest {};

```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## Q

### `qwlssmabz`

```
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("1234@56.789"), ParserException);
    EXPECT_THROW_WITHOUT_STACKTRACE(date_std.FromString("qwl...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## S

### `Subtract`

```
    interval.unit = kMonth;
    EXPECT_TRUE(DateT::Subtract(date_std_input, interval, date_std_output));
    EXPECT_EQ(date_std_output.ToString(), "20...
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `sizeof`

```
    using namespace infinity;
    EXPECT_EQ(sizeof(DateTOld), sizeof(DateT));
}
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DateTypeTest, TestSameSize) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `TestAddSubstract`

```

TEST_F(DateTypeTest, TestAddSubstract) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `TestFromString`

```

TEST_F(DateTypeTest, TestFromString) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `TestNegativeYears`

```

TEST_F(DateTypeTest, TestNegativeYears) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `TestSameSize`

```

TEST_F(DateTypeTest, TestSameSize) {
    using namespace infinity;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `ToString`

```
    EXPECT_NO_THROW(date_std_input.FromString("2020-01-30"));
    EXPECT_EQ(date_std_input.ToString(), "2020-01-30");

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## U

### `unit`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](date_type_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class DateTypeTest : public BaseTest {};
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


## V

### `value`

```

    interval.value = 1;
    interval.unit = kMonth;
```

[↑ Back to docs](date_type_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
