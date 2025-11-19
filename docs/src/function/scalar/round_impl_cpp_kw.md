# Keywords Index: round_impl.cpp

**Source:** `src/function/scalar/round_impl.cpp`
**Total Keywords:** 69

---


## A

### `AddFunction`

```
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, RoundFunctionInt>);
    function_set_ptr->AddFunction(round_int8);

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](round_impl_cpp_docs.md)


## B

### `BFloat16T`

```
                                  {DataType(LogicalType::kDouble)},
                                  &ScalarFunction::UnaryFunctionWithFailure<BFloat...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `BigIntT`

```
                               {DataType(LogicalType::kBigInt)},
                               &ScalarFunction::UnaryFunction<BigIntT, BigIntT, Round...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        result = round(stat...
```

[↑ Back to docs](round_impl_cpp_docs.md)


## C

### `catalog_ptr`

```

void RegisterRoundFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "round";
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](round_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction round_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `DoubleT`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `double`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = round(static_cast<double>(value));
        if (std::isnan(result) ...
```

[↑ Back to docs](round_impl_cpp_docs.md)


## F

### `Float16T`

```
                                 {DataType(LogicalType::kDouble)},
                                 &ScalarFunction::UnaryFunctionWithFailure<Float16T...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `FloatT`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `false`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `func_name`

```
void RegisterRoundFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "round";

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](round_impl_cpp_docs.md)


## I

### `IntegerT`

```
                               {DataType(LogicalType::kInteger)},
                               &ScalarFunction::UnaryFunction<IntegerT, IntegerT, Ro...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `impl`

```
module infinity_core:round.impl;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `import`

```

import :round;
import :new_catalog;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:round.impl;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:round.impl;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `isinf`

```
        result = round(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `isnan`

```
        result = round(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](round_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction round_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](round_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `module`

```
module infinity_core:round.impl;

```

[↑ Back to docs](round_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterRoundFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "round";
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `new_catalog`

```
import :round;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](round_impl_cpp_docs.md)


## R

### `RegisterRoundFunction`

```

void RegisterRoundFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "round";
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `RoundFunctionFloat`

```

struct RoundFunctionFloat {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `RoundFunctionInt`

```

struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `result`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `return`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round`

```
module infinity_core:round.impl;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_bfloat16`

```

    ScalarFunction round_bfloat16(func_name,
                                  {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_double`

```

    ScalarFunction round_double(func_name,
                                {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_float`

```

    ScalarFunction round_float(func_name,
                               {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_float16`

```

    ScalarFunction round_float16(func_name,
                                 {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_int16`

```

    ScalarFunction round_int16(func_name,
                               {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_int32`

```

    ScalarFunction round_int32(func_name,
                               {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_int64`

```

    ScalarFunction round_int64(func_name,
                               {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `round_int8`

```

    ScalarFunction round_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](round_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `SmallIntT`

```
                               {DataType(LogicalType::kSmallInt)},
                               &ScalarFunction::UnaryFunction<SmallIntT, SmallIntT,...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `SourceType`

```
struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `static_cast`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = round(static_cast<double>(value));
        if (std::isnan(result) ...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `string`

```
void RegisterRoundFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "round";

```

[↑ Back to docs](round_impl_cpp_docs.md)

### `struct`

```

struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](round_impl_cpp_docs.md)


## T

### `TargetType`

```
struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `TinyIntT`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, RoundF...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `template`

```
struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `typename`

```
struct RoundFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](round_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, RoundF...
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `UnaryFunctionWithFailure`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](round_impl_cpp_docs.md)


## V

### `value`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)

### `void`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](round_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
