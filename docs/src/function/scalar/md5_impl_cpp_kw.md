# Keywords Index: md5_impl.cpp

**Source:** `src/function/scalar/md5_impl.cpp`
**Total Keywords:** 72

---


## A

### `AddFunction`

```
                                &ScalarFunction::UnaryFunctionVarlenToVarlen<VarcharT, VarcharT, Md5Function>);
    function_set_ptr->AddFunction(md5_...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    std::span<const char> digest_span = std::span<const char>(reinterpret_cast<const char *>(digest), MD5_DIGEST_LENGTH);
    result_ptr->AppendVarcha...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## C

### `ColumnVector`

```
template <>
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char diges...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterMd5Function(NewCatalog *catalog_ptr) {
    std::string func_name = "md5";
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `char`

```
template <>
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char diges...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `const`

```
    unsigned char digest[MD5_DIGEST_LENGTH];
    const char *input = nullptr;
    size_t input_len = 0;
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction md5_function(func_name,
                                {DataType(LogicalType::kVarchar)},
                                {DataTyp...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `digest`

```
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char digest[MD5_DIGEST...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `digest_span`

```
    MD5(reinterpret_cast<const unsigned char *>(input), input_len, digest);
    std::span<const char> digest_span = std::span<const char>(reinterpret_...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterMd5Function(NewCatalog *catalog_ptr) {
    std::string func_name = "md5";

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](md5_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## I

### `impl`

```

module infinity_core:md5.impl;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `import`

```

import :md5;
import :new_catalog;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `include`

```

#include <openssl/md5.h>

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:md5.impl;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:md5.impl;

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `input`

```
    unsigned char digest[MD5_DIGEST_LENGTH];
    const char *input = nullptr;
    size_t input_len = 0;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `input_len`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction md5_function(func_name,
                                {DataType(LogicalType::kVarchar)},
                                {DataTyp...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `left_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `left_v`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## M

### `MD5`

```
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char digest[MD5_DIGEST...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `MD5_DIGEST_LENGTH`

```
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char digest[MD5_DIGEST...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `Md5Function`

```

struct Md5Function {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `md5`

```

#include <openssl/md5.h>

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `md5_function`

```

    ScalarFunction md5_function(func_name,
                                {DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](md5_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterMd5Function(NewCatalog *catalog_ptr) {
    std::string func_name = "md5";
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `new_catalog`

```
import :md5;
import :new_catalog;
import :status;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `nullptr`

```
    unsigned char digest[MD5_DIGEST_LENGTH];
    const char *input = nullptr;
    size_t input_len = 0;
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## O

### `openssl`

```

#include <openssl/md5.h>

```

[↑ Back to docs](md5_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `RegisterMd5Function`

```

void RegisterMd5Function(NewCatalog *catalog_ptr) {
    std::string func_name = "md5";
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `reinterpret_cast`

```
    input_len = left_v.size();
    MD5(reinterpret_cast<const unsigned char *>(input), input_len, digest);
    std::span<const char> digest_span = std...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `size`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `size_t`

```
    const char *input = nullptr;
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `span`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `std`

```
    size_t input_len = 0;
    std::span<const char> left_v = left_ptr->GetVarcharInner(left);
    input = left_v.data();
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `string`

```
void RegisterMd5Function(NewCatalog *catalog_ptr) {
    std::string func_name = "md5";

```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `struct`

```

struct Md5Function {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## T

### `template`

```
struct Md5Function {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, T...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `typename`

```
struct Md5Function {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, T...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## U

### `UnaryFunctionVarlenToVarlen`

```
                                {DataType(LogicalType::kVarchar)},
                                &ScalarFunction::UnaryFunctionVarlenToVarlen<Varcha...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `unsigned`

```
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char digest[MD5_DIGEST...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void Md5Function::Run(VarcharT &left, VarcharT &result, ColumnVector *left_ptr, ColumnVector *result_ptr) {
    unsigned char diges...
```

[↑ Back to docs](md5_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA &left, TB &result, TC left_ptr, TD result_ptr) {
     ...
```

[↑ Back to docs](md5_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
