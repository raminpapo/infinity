# Keywords Index: char_length_impl.cpp

**Source:** `src/function/scalar/char_length_impl.cpp`
**Total Keywords:** 56

---


## A

### `AddFunction`

```
                                            &ScalarFunction::UnaryFunctionWithFailure<VarcharT, IntegerT, CharLengthFunction>);
        function_set_p...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `AddFunctionSet`

```
        function_set_ptr->AddFunction(char_length_function);
        NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
    }
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## B

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## C

### `CharLengthFunction`

```

struct CharLengthFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterCharLengthFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `char_length`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `char_length_function`

```
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);
        ScalarFunction char_length_funct...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## D

### `DataType`

```
        ScalarFunction char_length_function(func_name,
                                            {DataType(LogicalType::kVarchar)},
                ...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## F

### `false`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `func_name`

```
    {
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `function_set_ptr`

```
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## I

### `IntegerT`

```
                                            {DataType(LogicalType::kInteger)},
                                            &ScalarFunction::UnaryFunct...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `impl`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `implemented`

```
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `import`

```

import :char_length;
import :new_catalog;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## L

### `LogicalType`

```
        ScalarFunction char_length_function(func_name,
                                            {DataType(LogicalType::kVarchar)},
                ...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `length`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `length_`

```
inline bool CharLengthFunction::Run(VarcharT &left, int &result) {
    result = left.length_;
    return true;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## M

### `make_shared`

```
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `module`

```
module infinity_core:char_length.impl;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterCharLengthFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `NotSupport`

```
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `new_catalog`

```
import :char_length;
import :new_catalog;
import :status;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
        return false;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `RegisterCharLengthFunction`

```

void RegisterCharLengthFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return false;
    }
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `Status`

```
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `shared_ptr`

```
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
        Status status = Status::NotSupport("Not implemented...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `std`

```
    {
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `string`

```
    {
        std::string func_name = "char_length";
        std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `struct`

```

struct CharLengthFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## T

### `template`

```
struct CharLengthFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `true`

```
    result = left.length_;
    return true;
}
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `typename`

```
struct CharLengthFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA &left, TB &result) {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                                            {DataType(LogicalType::kInteger)},
                                            &ScalarFunction::UnaryFunct...
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline bool CharLengthFunction::Run(VarcharT &left, int &result) {
    result = left.length_;
```

[↑ Back to docs](char_length_impl_cpp_docs.md)

### `void`

```

void RegisterCharLengthFunction(NewCatalog *catalog_ptr) {
    {
```

[↑ Back to docs](char_length_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
