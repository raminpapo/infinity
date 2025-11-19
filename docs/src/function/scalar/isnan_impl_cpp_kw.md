# Keywords Index: isnan_impl.cpp

**Source:** `src/function/scalar/isnan_impl.cpp`
**Total Keywords:** 58

---


## A

### `AddFunction`

```
                                        &ScalarFunction::UnaryFunction<FloatT, BooleanT, IsnanFunction>);
    function_set_ptr->AddFunction(isnan_func...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## B

### `BFloat16T`

```
template <>
inline void IsnanFunction::Run(BFloat16T &left, BooleanT &result) {
    result = std::isnan(static_cast<float>(left));
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `BooleanT`

```
template <>
inline void IsnanFunction::Run(FloatT &left, BooleanT &result) {
    result = std::isnan(left);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## C

### `catalog_ptr`

```

void RegisterIsnanFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "isnan";
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction isnan_function_float(func_name,
                                        {DataType(LogicalType::kFloat)},
                          ...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void IsnanFunction::Run(DoubleT &left, BooleanT &result) {
    result = std::isnan(left);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## F

### `Float16T`

```
template <>
inline void IsnanFunction::Run(Float16T &left, BooleanT &result) {
    result = std::isnan(static_cast<float>(left));
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `FloatT`

```
template <>
inline void IsnanFunction::Run(FloatT &left, BooleanT &result) {
    result = std::isnan(left);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `float`

```
inline void IsnanFunction::Run(Float16T &left, BooleanT &result) {
    result = std::isnan(static_cast<float>(left));
}
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `func_name`

```
void RegisterIsnanFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "isnan";

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## I

### `IsnanFunction`

```

struct IsnanFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `impl`

```
module infinity_core:isnan.impl;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `import`

```

import :isnan;
import :new_catalog;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:isnan.impl;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:isnan.impl;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `isnan`

```
module infinity_core:isnan.impl;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `isnan_function_bfloat16`

```

    ScalarFunction isnan_function_bfloat16(func_name,
                                           {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `isnan_function_double`

```

    ScalarFunction isnan_function_double(func_name,
                                         {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `isnan_function_float`

```

    ScalarFunction isnan_function_float(func_name,
                                        {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `isnan_function_float16`

```

    ScalarFunction isnan_function_float16(func_name,
                                          {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction isnan_function_float(func_name,
                                        {DataType(LogicalType::kFloat)},
                          ...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `module`

```
module infinity_core:isnan.impl;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterIsnanFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "isnan";
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `new_catalog`

```
import :isnan;
import :new_catalog;
import :status;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `RegisterIsnanFunction`

```

void RegisterIsnanFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "isnan";
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `static_cast`

```
inline void IsnanFunction::Run(Float16T &left, BooleanT &result) {
    result = std::isnan(static_cast<float>(left));
}
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `string`

```
void RegisterIsnanFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "isnan";

```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `struct`

```

struct IsnanFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## T

### `template`

```
struct IsnanFunction {
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
```

[↑ Back to docs](isnan_impl_cpp_docs.md)

### `typename`

```
struct IsnanFunction {
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                                        {DataType(LogicalType::kBoolean)},
                                        &ScalarFunction::UnaryFunction<Floa...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


## V

### `void`

```
    template <typename TA, typename TB>
    static inline void Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](isnan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
