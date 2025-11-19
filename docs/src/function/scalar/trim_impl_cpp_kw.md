# Keywords Index: trim_impl.cpp

**Source:** `src/function/scalar/trim_impl.cpp`
**Total Keywords:** 79

---


## A

### `AddFunction`

```
                                 &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, TrimFunction>);
    function_set_ptr->AddFunction(tr...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `AppendVarcharInner`

```
        std::span<const char> substr_span = std::span<const char>(input, 0);
        result_ptr->AppendVarcharInner(substr_span, result);
        retu...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `Construct`

```
    if (lpos == input_len) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(input, 0);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterTrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trim";
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `char`

```
template <>
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `const`

```
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
 ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction trim_function(func_name,
                                 {DataType(LogicalType::kVarchar)},
                                 {Data...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](trim_impl_cpp_docs.md)


## E

### `empty`

```
    if (lpos == input_len) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(input, 0);
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterTrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trim";

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](trim_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:trim.impl;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `import`

```

import :trim;
import :new_catalog;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:trim.impl;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:trim.impl;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `input`

```
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
 ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `input_len`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `isspace`

```
    size_t lpos = 0;
    while (lpos < input_len && std::isspace(static_cast<unsigned char>(input[lpos]))) {
        lpos++;
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction trim_function(func_name,
                                 {DataType(LogicalType::kVarchar)},
                                 {Data...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `left_v`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `long`

```

    long rpos = input_len - 1;
    while (rpos > -1 && std::isspace(static_cast<unsigned char>(input[rpos]))) {
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `lpos`

```
    input_len = left_v.size();
    size_t lpos = 0;
    while (lpos < input_len && std::isspace(static_cast<unsigned char>(input[lpos]))) {
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `module`

```
module infinity_core:trim.impl;

```

[↑ Back to docs](trim_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterTrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trim";
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `new_catalog`

```
import :trim;
import :new_catalog;
import :status;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `nullptr`

```
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input = nullptr;
 ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `RegisterTrimFunction`

```

void RegisterTrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trim";
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `res_span`

```

    std::span<const char> res_span = std::span<const char>(&input[lpos], rpos - lpos + 1);
    result_ptr->AppendVarcharInner(res_span, result);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `return`

```
        result_ptr->AppendVarcharInner(substr_span, result);
        return;
    }
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `rpos`

```

    long rpos = input_len - 1;
    while (rpos > -1 && std::isspace(static_cast<unsigned char>(input[rpos]))) {
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `size`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `size_t`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `span`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `static_cast`

```
    size_t lpos = 0;
    while (lpos < input_len && std::isspace(static_cast<unsigned char>(input[lpos]))) {
        lpos++;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `string`

```
void RegisterTrimFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trim";

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `struct`

```

struct TrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `substr_span`

```
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(input, 0);
        result_ptr->AppendVarch...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## T

### `TrimFunction`

```

struct TrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `template`

```
struct TrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `trim`

```
module infinity_core:trim.impl;

```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `trim_function`

```

    ScalarFunction trim_function(func_name,
                                 {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `typename`

```
struct TrimFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                 {DataType(LogicalType::kVarchar)},
                                 &ScalarFunction::UnaryFunctionVarlenToVarlen<Varc...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `unsigned`

```
    size_t lpos = 0;
    while (lpos < input_len && std::isspace(static_cast<unsigned char>(input[lpos]))) {
        lpos++;
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void TrimFunction::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    const char *input ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `value`

```
    if (lpos == input_len) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(input, 0);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `varchar`

```
    if (lpos == input_len) {
        // Construct empty varchar value;
        std::span<const char> substr_span = std::span<const char>(input, 0);
```

[↑ Back to docs](trim_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](trim_impl_cpp_docs.md)


## W

### `while`

```
    size_t lpos = 0;
    while (lpos < input_len && std::isspace(static_cast<unsigned char>(input[lpos]))) {
        lpos++;
```

[↑ Back to docs](trim_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
