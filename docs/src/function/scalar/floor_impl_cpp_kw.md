# Keywords Index: floor_impl.cpp

**Source:** `src/function/scalar/floor_impl.cpp`
**Total Keywords:** 69

---


## A

### `AddFunction`

```
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, FloorFunctionInt>);
    function_set_ptr->AddFunction(floor_int8);

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## B

### `BFloat16T`

```
                                  {DataType(LogicalType::kDouble)},
                                  &ScalarFunction::UnaryFunctionWithFailure<BFloat...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `BigIntT`

```
                               {DataType(LogicalType::kBigInt)},
                               &ScalarFunction::UnaryFunction<BigIntT, BigIntT, Floor...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        result = floor(stat...
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## C

### `catalog_ptr`

```

void RegisterFloorFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "floor";
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](floor_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction floor_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `DoubleT`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `double`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = floor(static_cast<double>(value));
        if (std::isnan(result) ...
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## F

### `Float16T`

```
                                 {DataType(LogicalType::kDouble)},
                                 &ScalarFunction::UnaryFunctionWithFailure<Float16T...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `FloatT`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `FloorFunctionFloat`

```

struct FloorFunctionFloat {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `FloorFunctionInt`

```

struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `false`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor`

```
module infinity_core:floor.impl;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_bfloat16`

```

    ScalarFunction floor_bfloat16(func_name,
                                  {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_double`

```

    ScalarFunction floor_double(func_name,
                                {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_float`

```

    ScalarFunction floor_float(func_name,
                               {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_float16`

```

    ScalarFunction floor_float16(func_name,
                                 {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_int16`

```

    ScalarFunction floor_int16(func_name,
                               {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_int32`

```

    ScalarFunction floor_int32(func_name,
                               {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_int64`

```

    ScalarFunction floor_int64(func_name,
                               {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `floor_int8`

```

    ScalarFunction floor_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `func_name`

```
void RegisterFloorFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "floor";

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](floor_impl_cpp_docs.md)


## I

### `IntegerT`

```
                               {DataType(LogicalType::kInteger)},
                               &ScalarFunction::UnaryFunction<IntegerT, IntegerT, Fl...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `impl`

```
module infinity_core:floor.impl;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `import`

```

import :floor;
import :new_catalog;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:floor.impl;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:floor.impl;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `isinf`

```
        result = floor(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `isnan`

```
        result = floor(static_cast<double>(value));
        if (std::isnan(result) || std::isinf(result)) {
            return false;
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction floor_int8(func_name,
                              {DataType(LogicalType::kTinyInt)},
                              DataType(Logic...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](floor_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `module`

```
module infinity_core:floor.impl;

```

[↑ Back to docs](floor_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterFloorFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "floor";
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `new_catalog`

```
import :floor;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## R

### `RegisterFloorFunction`

```

void RegisterFloorFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "floor";
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `result`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `return`

```
        if (std::isnan(result) || std::isinf(result)) {
            return false;
        }
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `SmallIntT`

```
                               {DataType(LogicalType::kSmallInt)},
                               &ScalarFunction::UnaryFunction<SmallIntT, SmallIntT,...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `SourceType`

```
struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `static_cast`

```
    static inline bool Run(SourceType value, TargetType &result) {
        result = floor(static_cast<double>(value));
        if (std::isnan(result) ...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `string`

```
void RegisterFloorFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "floor";

```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `struct`

```

struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## T

### `TargetType`

```
struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `TinyIntT`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, FloorF...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `template`

```
struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `typename`

```
struct FloorFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                              DataType(LogicalType::kTinyInt),
                              &ScalarFunction::UnaryFunction<TinyIntT, TinyIntT, FloorF...
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `UnaryFunctionWithFailure`

```
                               {DataType(LogicalType::kDouble)},
                               &ScalarFunction::UnaryFunctionWithFailure<FloatT, Doub...
```

[↑ Back to docs](floor_impl_cpp_docs.md)


## V

### `value`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)

### `void`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value;
```

[↑ Back to docs](floor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
