# Keywords Index: log_impl.cpp

**Source:** `src/function/scalar/log_impl.cpp`
**Total Keywords:** 65

---


## A

### `AddFunction`

```
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, DoubleT, LogFunction>);
    function_set_ptr->AddFunction(log_int8);

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](log_impl_cpp_docs.md)


## B

### `BFloat16T`

```
                                {DataType(LogicalType::kDouble)},
                                &ScalarFunction::UnaryFunctionWithFailure<BFloat16T,...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `BigIntT`

```
                             {DataType(LogicalType::kDouble)},
                             &ScalarFunction::UnaryFunctionWithFailure<BigIntT, DoubleT...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)


## C

### `catalog_ptr`

```

void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](log_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction log_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
                            DataType(LogicalType...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `DoubleT`

```
                            DataType(LogicalType::kDouble),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, DoubleT, L...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `double`

```
        }
        result = log(static_cast<double>(value));
        return true;
```

[↑ Back to docs](log_impl_cpp_docs.md)


## F

### `Float16T`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<Float16T, Do...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `FloatT`

```
                             {DataType(LogicalType::kDouble)},
                             &ScalarFunction::UnaryFunctionWithFailure<FloatT, DoubleT,...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `false`

```
        if (value < static_cast<SourceType>(0.0f)) {
            return false;
        }
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `func_name`

```
void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](log_impl_cpp_docs.md)


## I

### `IntegerT`

```
                             {DataType(LogicalType::kDouble)},
                             &ScalarFunction::UnaryFunctionWithFailure<IntegerT, Double...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `impl`

```
module infinity_core:log.impl;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `import`

```

import :log;
import :new_catalog;
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:log.impl;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:log.impl;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](log_impl_cpp_docs.md)


## L

### `LogFunction`

```

struct LogFunction {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction log_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
                            DataType(LogicalType...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log`

```
module infinity_core:log.impl;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_bfloat16`

```

    ScalarFunction log_bfloat16(func_name,
                                {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_double`

```

    ScalarFunction log_double(func_name,
                              {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_float`

```

    ScalarFunction log_float(func_name,
                             {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_float16`

```

    ScalarFunction log_float16(func_name,
                               {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_int16`

```

    ScalarFunction log_int16(func_name,
                             {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_int32`

```

    ScalarFunction log_int32(func_name,
                             {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_int64`

```

    ScalarFunction log_int64(func_name,
                             {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `log_int8`

```

    ScalarFunction log_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](log_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `module`

```
module infinity_core:log.impl;

```

[↑ Back to docs](log_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `new_catalog`

```
import :log;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](log_impl_cpp_docs.md)


## R

### `RegisterLogFunction`

```

void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `result`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `return`

```
        if (value < static_cast<SourceType>(0.0f)) {
            return false;
        }
```

[↑ Back to docs](log_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `SmallIntT`

```
                             {DataType(LogicalType::kDouble)},
                             &ScalarFunction::UnaryFunctionWithFailure<SmallIntT, Doubl...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `SourceType`

```
struct LogFunction {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `static_cast`

```
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_cast<SourceType>(0.0f)) {
            return false;
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `string`

```
void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";

```

[↑ Back to docs](log_impl_cpp_docs.md)

### `struct`

```

struct LogFunction {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](log_impl_cpp_docs.md)


## T

### `TargetType`

```
struct LogFunction {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `TinyIntT`

```
                            DataType(LogicalType::kDouble),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, DoubleT, L...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `template`

```
struct LogFunction {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `true`

```
        result = log(static_cast<double>(value));
        return true;
    }
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `typename`

```
struct LogFunction {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](log_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                            DataType(LogicalType::kDouble),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, DoubleT, L...
```

[↑ Back to docs](log_impl_cpp_docs.md)


## V

### `value`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value < static_...
```

[↑ Back to docs](log_impl_cpp_docs.md)

### `void`

```

void RegisterLogFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ln";
```

[↑ Back to docs](log_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
