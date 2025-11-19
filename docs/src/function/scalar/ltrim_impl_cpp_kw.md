# Keywords Index: ltrim_impl.cpp

**Source:** `src/function/scalar/ltrim_impl.cpp`
**Total Keywords:** 71

---


## A

### `AddFunction`

```
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, LtrimFunction>);
    function_set_ptr->AddFunction(...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    std::span<const char> res_span = std::span<const char>(&input[pos], input_len - pos);
    result_ptr->AppendVarcharInner(res_span, result);
}
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterLtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ltrim";
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `char`

```
template <>
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `const`

```
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction ltrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterLtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ltrim";

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:ltrim.impl;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `import`

```

import :ltrim;
import :new_catalog;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:ltrim.impl;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:ltrim.impl;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `input`

```
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `input_len`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `isspace`

```
    size_t pos = 0;
    while (pos < input_len && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos++;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction ltrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `LtrimFunction`

```

struct LtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `left_v`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `ltrim`

```
module infinity_core:ltrim.impl;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `ltrim_function`

```

    ScalarFunction ltrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `module`

```
module infinity_core:ltrim.impl;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ltrim";
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `new_catalog`

```
import :ltrim;
import :new_catalog;
import :status;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `nullptr`

```
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## P

### `pos`

```
    input_len = left_v.size();
    size_t pos = 0;
    while (pos < input_len && std::isspace(static_cast<unsigned char>(input[pos]))) {
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `RegisterLtrimFunction`

```

void RegisterLtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ltrim";
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `res_span`

```

    std::span<const char> res_span = std::span<const char>(&input[pos], input_len - pos);
    result_ptr->AppendVarcharInner(res_span, result);
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `size`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `size_t`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `span`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `static_cast`

```
    size_t pos = 0;
    while (pos < input_len && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos++;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `string`

```
void RegisterLtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ltrim";

```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `struct`

```

struct LtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## T

### `template`

```
struct LtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `typename`

```
struct LtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                  {DataType(LogicalType::kVarchar)},
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<Va...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `unsigned`

```
    size_t pos = 0;
    while (pos < input_len && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos++;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void LtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


## W

### `while`

```
    size_t pos = 0;
    while (pos < input_len && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos++;
```

[↑ Back to docs](ltrim_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
