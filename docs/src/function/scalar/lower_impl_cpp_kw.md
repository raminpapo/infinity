# Keywords Index: lower_impl.cpp

**Source:** `src/function/scalar/lower_impl.cpp`
**Total Keywords:** 66

---


## A

### `AddFunction`

```
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, LowerFunction>);
    function_set_ptr->AddFunction(...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    ToLower(lower_str);
    result_ptr->AppendVarcharInner(lower_str, result);
}
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterLowerFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "lower";
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `char`

```
template <>
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;
import :utility;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `const`

```
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction lower_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](lower_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterLowerFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "lower";

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](lower_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:lower.impl;

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `import`

```

import :lower;
import :new_catalog;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:lower.impl;

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:lower.impl;

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `input`

```
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    const char *input = left_v.data();
    size_t input_len = left_v.size();
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `input_len`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string lower_str(input, input_len);
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction lower_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `LowerFunction`

```

struct LowerFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `left_v`

```
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `lower`

```
module infinity_core:lower.impl;

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `lower_function`

```

    ScalarFunction lower_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `lower_str`

```
    size_t input_len = left_v.size();
    std::string lower_str(input, input_len);
    ToLower(lower_str);
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `module`

```
module infinity_core:lower.impl;

```

[↑ Back to docs](lower_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLowerFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "lower";
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `new_catalog`

```
import :lower;
import :new_catalog;
import :status;
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `RegisterLowerFunction`

```

void RegisterLowerFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "lower";
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `size`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string lower_str(input, input_len);
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `size_t`

```
    const char *input = left_v.data();
    size_t input_len = left_v.size();
    std::string lower_str(input, input_len);
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `span`

```
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `std`

```
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const char> left_v ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `string`

```
    size_t input_len = left_v.size();
    std::string lower_str(input, input_len);
    ToLower(lower_str);
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `struct`

```

struct LowerFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## T

### `ToLower`

```
    std::string lower_str(input, input_len);
    ToLower(lower_str);
    result_ptr->AppendVarcharInner(lower_str, result);
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `template`

```
struct LowerFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `typename`

```
struct LowerFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](lower_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                  {DataType(LogicalType::kVarchar)},
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<Va...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `utility`

```
import :column_vector;
import :utility;

```

[↑ Back to docs](lower_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void LowerFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    std::span<const c...
```

[↑ Back to docs](lower_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](lower_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
