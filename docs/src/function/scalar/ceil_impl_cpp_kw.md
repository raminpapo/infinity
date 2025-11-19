# Keywords Index: ceil_impl.cpp

**Source:** `src/function/scalar/ceil_impl.cpp`
**Total Keywords:** 69

---


## A

### `AddFunction`

```
                             &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, CeilFunctionInt>);
    function_set_ptr->AddFunction(Ceil_int8);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## B

### `BFloat16T`

```
                                 {DataType(LogicalType::kDouble)},
                                 &ScalarFunction::UnaryFunctionWithFailure<BFloat16...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `BigIntT`

```
                              {DataType(LogicalType::kBigInt)},
                              &ScalarFunction::UnaryFunction<BigIntT, BigIntT, CeilFun...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        result = ceil(stati...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## C

### `CeilFunctionFloat`

```

struct CeilFunctionFloat {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `CeilFunctionInt`

```

struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_bfloat16`

```

    ScalarFunction Ceil_bfloat16(func_name,
                                 {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_double`

```

    ScalarFunction Ceil_double(func_name,
                               {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_float`

```

    ScalarFunction Ceil_float(func_name,
                              {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_float16`

```

    ScalarFunction Ceil_float16(func_name,
                                {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_int16`

```

    ScalarFunction Ceil_int16(func_name,
                              {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_int32`

```

    ScalarFunction Ceil_int32(func_name,
                              {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_int64`

```

    ScalarFunction Ceil_int64(func_name,
                              {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Ceil_int8`

```

    ScalarFunction Ceil_int8(func_name,
                             {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterCeilFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ceil";
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `ceil`

```
module infinity_core:ceil.impl;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction Ceil_int8(func_name,
                             {DataType(LogicalType::kTinyInt)},
                             DataType(LogicalT...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `DoubleT`

```
                              {DataType(LogicalType::kDouble)},
                              &ScalarFunction::UnaryFunctionWithFailure<FloatT, Double...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `double`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = ceil(static_cast<double>(value));
        if (std::isnan(result) |...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## F

### `Float16T`

```
                                {DataType(LogicalType::kDouble)},
                                &ScalarFunction::UnaryFunctionWithFailure<Float16T, ...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `FloatT`

```
                              {DataType(LogicalType::kDouble)},
                              &ScalarFunction::UnaryFunctionWithFailure<FloatT, Double...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `false`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `func_name`

```
void RegisterCeilFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ceil";

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## I

### `IntegerT`

```
                              {DataType(LogicalType::kInteger)},
                              &ScalarFunction::UnaryFunction<IntegerT, IntegerT, Ceil...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `impl`

```
module infinity_core:ceil.impl;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `import`

```

import :ceil;
import :new_catalog;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:ceil.impl;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:ceil.impl;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `isinf`

```
        result = ceil(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `isnan`

```
        result = ceil(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction Ceil_int8(func_name,
                             {DataType(LogicalType::kTinyInt)},
                             DataType(LogicalT...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `module`

```
module infinity_core:ceil.impl;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterCeilFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ceil";
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `new_catalog`

```
import :ceil;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## R

### `RegisterCeilFunction`

```

void RegisterCeilFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ceil";
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `result`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `return`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `SmallIntT`

```
                              {DataType(LogicalType::kSmallInt)},
                              &ScalarFunction::UnaryFunction<SmallIntT, SmallIntT, C...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `SourceType`

```
struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `static_cast`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = ceil(static_cast<double>(value));
        if (std::isnan(result) |...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `string`

```
void RegisterCeilFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ceil";

```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `struct`

```

struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## T

### `TargetType`

```
struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `TinyIntT`

```
                             DataType(LogicalType::kTinyInt),
                             &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, CeilFunc...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `template`

```
struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `typename`

```
struct CeilFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                             DataType(LogicalType::kTinyInt),
                             &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, CeilFunc...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `UnaryFunctionWithFailure`

```
                              {DataType(LogicalType::kDouble)},
                              &ScalarFunction::UnaryFunctionWithFailure<FloatT, Double...
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


## V

### `value`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)

### `void`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](ceil_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
