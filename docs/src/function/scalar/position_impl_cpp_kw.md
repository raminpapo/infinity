# Keywords Index: position_impl.cpp

**Source:** `src/function/scalar/position_impl.cpp`
**Total Keywords:** 70

---


## A

### `AddFunction`

```
                                     &ScalarFunction::BinaryFunctionVarlenToVarlen<VarcharT, VarcharT, IntegerT, PositionFunction>);
    function_set_...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](position_impl_cpp_docs.md)


## B

### `BinaryFunctionVarlenToVarlen`

```
                                     {DataType(LogicalType::kInteger)},
                                     &ScalarFunction::BinaryFunctionVarlenToVa...
```

[↑ Back to docs](position_impl_cpp_docs.md)


## C

### `ColumnVector`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterPositionFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "char_position";
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `char`

```
inline void
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `char_position`

```
void RegisterPositionFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "char_position";

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `const`

```
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
    st...
```

[↑ Back to docs](position_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction varchar_pos_int32(func_name,
                                     {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar)...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](position_impl_cpp_docs.md)


## E

### `else`

```
        result = 0;
    } else {
        result = pos + 1;
```

[↑ Back to docs](position_impl_cpp_docs.md)


## F

### `find`

```
    std::string second_str(second_v.data(), second_v.size());
    std::string::size_type pos = first_str.find(second_str);
    if (pos == std::string:...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `first`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `first_ptr`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `first_str`

```
    std::span<const char> second_v = second_ptr->GetVarcharInner(second);
    std::string first_str(first_v.data(), first_v.size());
    std::string s...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `first_v`

```
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
    st...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `func_name`

```
void RegisterPositionFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "char_position";

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](position_impl_cpp_docs.md)


## G

### `GetVarcharInner`

```
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
    st...
```

[↑ Back to docs](position_impl_cpp_docs.md)


## I

### `IntegerT`

```
inline void
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `impl`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
        Status stat...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `import`

```

import :position;
import :new_catalog;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](position_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction varchar_pos_int32(func_name,
                                     {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar)...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](position_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `module`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterPositionFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "char_position";
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
        Status stat...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
        Status stat...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `new_catalog`

```
import :position;
import :new_catalog;
import :status;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `npos`

```
    std::string::size_type pos = first_str.find(second_str);
    if (pos == std::string::npos) {
        result = 0;
```

[↑ Back to docs](position_impl_cpp_docs.md)


## P

### `PositionFunction`

```

struct PositionFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `pos`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `position`

```
module infinity_core:position.impl;

```

[↑ Back to docs](position_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `RegisterPositionFunction`

```

void RegisterPositionFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "char_position";
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
        Status stat...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `second`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `second_ptr`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `second_str`

```
    std::string first_str(first_v.data(), first_v.size());
    std::string second_str(second_v.data(), second_v.size());
    std::string::size_type po...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `second_v`

```
    std::span<const char> first_v = first_ptr->GetVarcharInner(first);
    std::span<const char> second_v = second_ptr->GetVarcharInner(second);
    s...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](position_impl_cpp_docs.md)

### `size`

```
    std::span<const char> second_v = second_ptr->GetVarcharInner(second);
    std::string first_str(first_v.data(), first_v.size());
    std::string s...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `size_type`

```
    std::string second_str(second_v.data(), second_v.size());
    std::string::size_type pos = first_str.find(second_str);
    if (pos == std::string:...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `span`

```
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
    st...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `std`

```
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector *) {
    st...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `string`

```
    std::span<const char> second_v = second_ptr->GetVarcharInner(second);
    std::string first_str(first_v.data(), first_v.size());
    std::string s...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `struct`

```

struct PositionFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](position_impl_cpp_docs.md)


## T

### `template`

```
struct PositionFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVec...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `typename`

```
struct PositionFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVec...
```

[↑ Back to docs](position_impl_cpp_docs.md)


## V

### `VarcharT`

```
inline void
PositionFunction::Run(VarcharT &first, VarcharT &second, IntegerT &result, ColumnVector *first_ptr, ColumnVector *second_ptr, ColumnVector...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `varchar_pos_int32`

```

    ScalarFunction varchar_pos_int32(func_name,
                                     {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar...
```

[↑ Back to docs](position_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &first, TB &second, TC &result, ColumnVector *first_ptr, ColumnVect...
```

[↑ Back to docs](position_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
