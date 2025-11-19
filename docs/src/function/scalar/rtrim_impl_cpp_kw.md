# Keywords Index: rtrim_impl.cpp

**Source:** `src/function/scalar/rtrim_impl.cpp`
**Total Keywords:** 72

---


## A

### `AddFunction`

```
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, RtrimFunction>);
    function_set_ptr->AddFunction(...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    std::span<const char> res_span = std::span<const char>(input, pos + 1);
    result_ptr->AppendVarcharInner(res_span, result);
}
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterRtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "rtrim";
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `char`

```
template <>
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `const`

```
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction rtrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterRtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "rtrim";

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:rtrim.impl;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `import`

```

import :rtrim;
import :new_catalog;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:rtrim.impl;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:rtrim.impl;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `input`

```
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `input_len`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `isspace`

```
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos--;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction rtrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
                                  {D...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `left_v`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `long`

```
    input_len = left_v.size();
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `module`

```
module infinity_core:rtrim.impl;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterRtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "rtrim";
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `new_catalog`

```
import :rtrim;
import :new_catalog;
import :status;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `nullptr`

```
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## P

### `pos`

```
    input_len = left_v.size();
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `RegisterRtrimFunction`

```

void RegisterRtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "rtrim";
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `RtrimFunction`

```

struct RtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `res_span`

```

    std::span<const char> res_span = std::span<const char>(input, pos + 1);
    result_ptr->AppendVarcharInner(res_span, result);
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `rtrim`

```
module infinity_core:rtrim.impl;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `rtrim_function`

```

    ScalarFunction rtrim_function(func_name,
                                  {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `size`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `size_t`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `span`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `static_cast`

```
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos--;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `string`

```
void RegisterRtrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "rtrim";

```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `struct`

```

struct RtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## T

### `template`

```
struct RtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `typename`

```
struct RtrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr,...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                  {DataType(LogicalType::kVarchar)},
                                  &ScalarFunction::UnaryFunctionVarlenToVarlen<Va...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `unsigned`

```
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos--;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void RtrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


## W

### `while`

```
    long pos = input_len - 1;
    while (pos > -1 && std::isspace(static_cast<unsigned char>(input[pos]))) {
        pos--;
```

[↑ Back to docs](rtrim_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
