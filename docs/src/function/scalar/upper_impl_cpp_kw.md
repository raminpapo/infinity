# Keywords Index: upper_impl.cpp

**Source:** `src/function/scalar/upper_impl.cpp`
**Total Keywords:** 66

---


## A

### `AddFunction`

```
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, UpperFunction>);
    function_set_ptr->AddFunction(...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    ToUpper(upper_str);
    result_ptr->AppendVarcharInner(upper_str, result);
}
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterUpperFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "upper";
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `char`

```
template <>
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `column_vector`

```
import :upper;
import :column_vector;
import :new_catalog;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `const`

```
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction upper_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](upper_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterUpperFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "upper";

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](upper_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:upper.impl;

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `import`

```

import :upper;
import :column_vector;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:upper.impl;

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:upper.impl;

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `input`

```
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    const char *input = left_v.data();
    size_t input_len = left_v.size();
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `input_len`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string upper_str(input, input_len);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction upper_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `left_v`

```
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `module`

```
module infinity_core:upper.impl;

```

[↑ Back to docs](upper_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterUpperFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "upper";
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `new_catalog`

```
import :column_vector;
import :new_catalog;
import :status;
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `RegisterUpperFunction`

```

void RegisterUpperFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "upper";
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :utility;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `size`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string upper_str(input, input_len);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `size_t`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string upper_str(input, input_len);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `span`

```
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `std`

```
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `string`

```
    size_t input_len = left_v.size();
    std::string upper_str(input, input_len);
    ToUpper(upper_str);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `struct`

```

struct UpperFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## T

### `ToUpper`

```
    std::string upper_str(input, input_len);
    ToUpper(upper_str);
    result_ptr->AppendVarcharInner(upper_str, result);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `template`

```
struct UpperFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `typename`

```
struct UpperFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](upper_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                  {DataType(LogicalType::kVarchar)},
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<Va...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `UpperFunction`

```

struct UpperFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `upper`

```
module infinity_core:upper.impl;

```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `upper_function`

```

    ScalarFunction upper_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `upper_str`

```
    size_t input_len = left_v.size();
    std::string upper_str(input, input_len);
    ToUpper(upper_str);
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `utility`

```
import :scalar_function_set;
import :utility;

```

[↑ Back to docs](upper_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void UpperFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](upper_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](upper_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
