# Keywords Index: regex_impl.cpp

**Source:** `src/function/scalar/regex_impl.cpp`
**Total Keywords:** 62

---


## A

### `AddFunction`

```
                                  &ScalarFunction::BinaryFunction<VarcharT, VarcharT, BooleanT, RegexFunction>);
    function_set_ptr->AddFunction(reg...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## B

### `BinaryFunction`

```
                                  DataType(LogicalType::kBoolean),
                                  &ScalarFunction::BinaryFunction<VarcharT, Varchar...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `BooleanT`

```
                                  DataType(LogicalType::kBoolean),
                                  &ScalarFunction::BinaryFunction<VarcharT, Varchar...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `bool`

```
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.Set...
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## C

### `catalog_ptr`

```

void RegisterRegexFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "regex";
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `char`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
        size_t origin_len;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `const`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
        size_t origin_len;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction regex_function(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar)},
   ...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](regex_impl_cpp_docs.md)


## F

### `func_name`

```
void RegisterRegexFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "regex";

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](regex_impl_cpp_docs.md)


## G

### `GetReaderValue`

```
        size_t pattern_len;
        GetReaderValue(left, origin_str, origin_len);
        GetReaderValue(right, pattern_str, pattern_len);
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:regex.impl;

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `import`

```

import :regex;
import :new_catalog;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:regex.impl;

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:regex.impl;

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## L

### `LogicalType`

```
    ScalarFunction regex_function(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar)},
   ...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `match`

```
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.Set...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `module`

```
module infinity_core:regex.impl;

```

[↑ Back to docs](regex_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterRegexFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "regex";
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `new_catalog`

```
import :regex;
import :new_catalog;
import :status;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## O

### `origin_len`

```
        const char *origin_str;
        size_t origin_len;
        const char *pattern_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `origin_str`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
        size_t origin_len;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `origin_str_`

```
        GetReaderValue(right, pattern_str, pattern_len);
        std::string origin_str_(origin_str, origin_len);
        std::string pattern_str_(pat...
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## P

### `PartialMatch`

```
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.Set...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `pattern_len`

```
        const char *pattern_str;
        size_t pattern_len;
        GetReaderValue(left, origin_str, origin_len);
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `pattern_str`

```
        size_t origin_len;
        const char *pattern_str;
        size_t pattern_len;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `pattern_str_`

```
        std::string origin_str_(origin_str, origin_len);
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::Pa...
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## R

### `RE2`

```
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.Set...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `RegexFunction`

```

struct RegexFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `RegisterRegexFunction`

```

void RegisterRegexFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "regex";
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `re2`

```
        std::string pattern_str_(pattern_str, pattern_len);
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.Set...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `regex`

```
module infinity_core:regex.impl;

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `regex_function`

```

    ScalarFunction regex_function(func_name,
                                  {DataType(LogicalType::kVarchar), DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `right`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `SetValue`

```
        bool match = re2::RE2::PartialMatch(origin_str_, pattern_str_);
        result.SetValue(match);
    }
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `size_t`

```
        const char *origin_str;
        size_t origin_len;
        const char *pattern_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `std`

```
        GetReaderValue(right, pattern_str, pattern_len);
        std::string origin_str_(origin_str, origin_len);
        std::string pattern_str_(pat...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `string`

```
        GetReaderValue(right, pattern_str, pattern_len);
        std::string origin_str_(origin_str, origin_len);
        std::string pattern_str_(pat...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `struct`

```

struct RegexFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## T

### `template`

```
struct RegexFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `typename`

```
struct RegexFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
```

[↑ Back to docs](regex_impl_cpp_docs.md)


## V

### `VarcharT`

```
                                  DataType(LogicalType::kBoolean),
                                  &ScalarFunction::BinaryFunction<VarcharT, Varchar...
```

[↑ Back to docs](regex_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA &left, TB &right, TC &result) {
        const char *origin_str;
```

[↑ Back to docs](regex_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
