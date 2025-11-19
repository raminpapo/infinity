# Keywords Index: float_serialize_ut.cpp

**Source:** `src/unit_test/parser/float_serialize_ut.cpp`
**Total Keywords:** 76

---


## A

### `assert`

```
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
        assert(recover == f1);
        EXPECT_EQ(f1, recover...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `auto`

```
    {
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1);
        EXPECT_EQ(ec, std::errc());
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## B

### `BaseTest`

```
using namespace infinity;
class FloatSerializeTest : public BaseTest {};

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `buf`

```
    //    // show std::to_chars outputs
    char buf[30];
    //    std::cout << "std::to_chars outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## C

### `char`

```
    //    std::cout << fmt::format("f2: {}\n", f2);
    //    // show std::to_chars outputs
    char buf[30];
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `chars_format`

```
    {
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1, std::chars_format::general, 8);
        EXPECT_EQ(ec, std::errc());
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class FloatSerializeTest : public BaseTest {};

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `const`

```
    using namespace infinity;
    constexpr f32 f1 = 0x1.fffffcp+9;
    constexpr f32 f2 = 0x1.fffffep+9;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `constexpr`

```
    using namespace infinity;
    constexpr f32 f1 = 0x1.fffffcp+9;
    constexpr f32 f2 = 0x1.fffffep+9;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `cout`

```
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
    //    std::cout << "f1: " << f1 << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## D

### `DataType`

```
        //        std::cout << "f1: " << buf << std::endl;
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
 ...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `dump`

```
    // output json
    //    std::cout << j.dump(4) << std::endl;
}
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1);
        EXPECT_EQ(ec, std::errc());
        *p = '\0';
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `EXPECT_NE`

```
        assert(recover != f2);
        EXPECT_NE(f2, recover);
    }
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
)";
    EXPECT_THROW_WITHOUT_STACKTRACE((void)nlohmann::json::parse(hex_float_json_invalid), nlohmann::json::parse_error);
    const char *hex_float_j...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `endl`

```
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
    //    std::cout << "f1: " << f1 << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `errc`

```
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1);
        EXPECT_EQ(ec, std::errc());
        *p = '\0';
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## F

### `FloatSerializeTest`

```
using namespace infinity;
class FloatSerializeTest : public BaseTest {};

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `f1_f64`

```
    constexpr f32 f2 = 0x1.fffffep+9;
    constexpr f64 f1_f64 = f1;
    constexpr f64 f2_f64 = f2;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `f2_f64`

```
    constexpr f64 f1_f64 = f1;
    constexpr f64 f2_f64 = f2;
    // show std::to_chars outputs
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `f32`

```
    using namespace infinity;
    constexpr f32 f1 = 0x1.fffffcp+9;
    constexpr f32 f2 = 0x1.fffffep+9;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `f64`

```
    EXPECT_EQ(std::numeric_limits<f32>::max_digits10, 9);
    //    std::cout << "f64 max_digits10: " << std::numeric_limits<f64>::max_digits10 << std...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `fffffcp`

```
    using namespace infinity;
    constexpr f32 f1 = 0x1.fffffcp+9;
    constexpr f32 f2 = 0x1.fffffep+9;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `fffffep`

```
    constexpr f32 f1 = 0x1.fffffcp+9;
    constexpr f32 f2 = 0x1.fffffep+9;
    //    // show << outputs
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `fixed`

```
    }
    // show std::to_chars fixed outputs
    //    std::cout << "std::to_chars fixed outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `float_serialize`

```

module infinity_core:ut.float_serialize;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `fmt`

```
    //    printf("f2: %g\n", f2);
    //    // show fmt::format outputs
    //    std::cout << "fmt::format outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `format`

```
    //    printf("f2: %g\n", f2);
    //    // show fmt::format outputs
    //    std::cout << "fmt::format outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## G

### `general`

```
    {
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1, std::chars_format::general, 8);
        EXPECT_EQ(ec, std::errc());
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `get`

```
    j["f2"] = f2;
    EXPECT_EQ(j["f1"].get<f32>(), f1);
    EXPECT_EQ(j["f2"].get<f32>(), f2);
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## H

### `hex`

```
    }
    // show std::to_chars hex outputs
    //    std::cout << "std::to_chars hex outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `hex_float_json_invalid`

```
    constexpr f32 f2 = 0x1.fffffep+9;
    const char *hex_float_json_invalid = R"(
{ "f1": 0x1.fffffcp+9, "f2": 0x1.fffffep+9 }
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `hex_float_json_valid_1`

```
    EXPECT_THROW_WITHOUT_STACKTRACE((void)nlohmann::json::parse(hex_float_json_invalid), nlohmann::json::parse_error);
    const char *hex_float_json_...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `hex_float_json_valid_2`

```
    EXPECT_EQ(j_1["f2"].get<f32>(), f2);
    const char *hex_float_json_valid_2 = R"(
{ "f1": 1.0239999e+3, "f2": 1.02399994e+3 }
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `hex_float_json_valid_3`

```
    EXPECT_EQ(j_2["f2"].get<f32>(), f2);
    const char *hex_float_json_valid_3 = R"(
{ "f1": 1, "f2": 1.0 }
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## I

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.float_serialize;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.float_serialize;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## J

### `j_1`

```
)";
    nlohmann::json j_1 = nlohmann::json::parse(hex_float_json_valid_1);
    std::cout << j_1.dump(4) << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `j_2`

```
)";
    nlohmann::json j_2 = nlohmann::json::parse(hex_float_json_valid_2);
    std::cout << j_2.dump(4) << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `j_3`

```
)";
    nlohmann::json j_3 = nlohmann::json::parse(hex_float_json_valid_3);
    std::cout << j_3.dump(4) << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `json`

```

TEST_F(FloatSerializeTest, test_json) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## M

### `max_digits10`

```
    }
    //    std::cout << "f32 max_digits10: " << std::numeric_limits<f32>::max_digits10 << std::endl;
    EXPECT_EQ(std::numeric_limits<f32>::max_...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class FloatSerializeTest : public BaseTest {};
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `nlohmann`

```
    }
    nlohmann::json j;
    j["f1"] = f1;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `numeric_limits`

```
    }
    //    std::cout << "f32 max_digits10: " << std::numeric_limits<f32>::max_digits10 << std::endl;
    EXPECT_EQ(std::numeric_limits<f32>::max_...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## O

### `output`

```
    constexpr f32 f2 = 0x1.fffffep+9;
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `outputs`

```
    constexpr f32 f2 = 0x1.fffffep+9;
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## P

### `parse`

```
)";
    EXPECT_THROW_WITHOUT_STACKTRACE((void)nlohmann::json::parse(hex_float_json_invalid), nlohmann::json::parse_error);
    const char *hex_float_j...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `parse_error`

```
)";
    EXPECT_THROW_WITHOUT_STACKTRACE((void)nlohmann::json::parse(hex_float_json_invalid), nlohmann::json::parse_error);
    const char *hex_float_j...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `precision`

```

TEST_F(FloatSerializeTest, test_precision) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `printf`

```
    //    std::cout << "f2: " << f2 << std::endl;
    //    // show printf outputs
    //    std::cout << "printf(%f) outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class FloatSerializeTest : public BaseTest {};

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## R

### `recover`

```
        //        std::cout << "f1: " << buf << std::endl;
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
 ...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## S

### `StringToValue`

```
        //        std::cout << "f1: " << buf << std::endl;
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
 ...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `scientific`

```
    }
    // show std::to_chars scientific outputs
    //    std::cout << "std::to_chars scientific outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `show`

```
    constexpr f32 f2 = 0x1.fffffep+9;
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `sizeof`

```
    {
        auto [p, ec] = std::to_chars(buf, buf + sizeof(buf), f1);
        EXPECT_EQ(ec, std::errc());
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `std`

```
    //    // show << outputs
    //    std::cout << "<< outputs" << std::endl;
    //    std::cout << "f1: " << f1 << std::endl;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `string`

```
        //        std::cout << "f1: " << buf << std::endl;
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
 ...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `string_view`

```
        //        std::cout << "f1: " << buf << std::endl;
        const f32 recover = DataType::StringToValue<f32>(std::string_view(buf, p - buf));
 ...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FloatSerializeTest, test_precision) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `test_json`

```

TEST_F(FloatSerializeTest, test_json) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `test_json_hex_float`

```

TEST_F(FloatSerializeTest, test_json_hex_float) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `test_precision`

```

TEST_F(FloatSerializeTest, test_precision) {
    using namespace infinity;
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `to_chars`

```
    //    std::cout << fmt::format("f2: {}\n", f2);
    //    // show std::to_chars outputs
    char buf[30];
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## U

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class FloatSerializeTest : public BaseTest {};
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


## V

### `void`

```
)";
    EXPECT_THROW_WITHOUT_STACKTRACE((void)nlohmann::json::parse(hex_float_json_invalid), nlohmann::json::parse_error);
    const char *hex_float_j...
```

[↑ Back to docs](float_serialize_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
