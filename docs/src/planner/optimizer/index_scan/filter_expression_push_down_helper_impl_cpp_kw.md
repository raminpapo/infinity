# Keywords Index: filter_expression_push_down_helper_impl.cpp

**Source:** `src/planner/optimizer/index_scan/filter_expression_push_down_helper_impl.cpp`
**Total Keywords:** 253

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `arguments`

```
    } else if (cast_expr->type() == ExpressionType::kCast) {
        auto &source_expr = cast_expr->arguments()[0];
        auto source_type = source_...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `auto`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `BaseExpression`

```
std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&ri...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `BigIntT`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `back`

```
                // can only be used in minmax filter
                if (right_val.back() == std::numeric_limits<char>::lowest()) {
                  ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `base_expression`

```
import :filter_expression_push_down_helper;
import :base_expression;
import :expression_type;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `bigint`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `binding`

```
        auto *column_expression = static_cast<const ColumnExpression *>(cast_expr.get());
        ColumnID column_id = column_expression->binding().co...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `bool`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `but`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `CalcValueResult`

```

Value FilterExpressionPushDownHelper::CalcValueResult(const std::shared_ptr<BaseExpression> &expression) {
    if (expression->type() == ExpressionTy...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ColumnExpression`

```
    if (cast_expr->type() == ExpressionType::kColumn) {
        auto *column_expression = static_cast<const ColumnExpression *>(cast_expr.get());
    ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ColumnID`

```

std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&r...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ColumnVector`

```
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std::make_shared...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ConvertToOrderedKeyValue`

```
    using T = ConvertToOrderedType<TIME>;
    T right_val = ConvertToOrderedKeyValue(right_val_time);
    switch (compare_type) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ConvertToOrderedType`

```
    // used when try to convert "<" into "<=", or ">" into ">="
    using T = ConvertToOrderedType<TIME>;
    T right_val = ConvertToOrderedKeyValue(r...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `CreateState`

```
    } else {
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `can`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `case`

```
    switch (compare_type) {
        case FilterCompareType::kLessEqual: {
            if (right_val_bigint < std::numeric_limits<FromT>::lowest()) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `cast`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `cast_expr`

```
std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&ri...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ceil`

```
        case FilterCompareType::kGreaterEqual: {
            right_val_double = std::ceil(right_val_double);
            if (right_val_double > max_va...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `char`

```

template <typename Varchar>
    requires IsAnyOf<Varchar, std::string>
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `check`

```
                case LogicalType::kFloat: {
                    // TODO: cast double to float? check if this is correct
                    right_val ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `column`

```
import :value_expression;
import :column_expression;
import :column_vector;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `column_expression`

```
import :value_expression;
import :column_expression;
import :column_vector;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `column_id`

```
        auto *column_expression = static_cast<const ColumnExpression *>(cast_expr.get());
        ColumnID column_id = column_expression->binding().co...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `column_idx`

```
        auto *column_expression = static_cast<const ColumnExpression *>(cast_expr.get());
        ColumnID column_id = column_expression->binding().co...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `column_vector`

```
import :column_expression;
import :column_vector;
import :function_expression;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `compare`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `compare_type`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `comparison`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `const`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `constexpr`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `construct_at`

```
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right_val_time, right_val);
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `constructed`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `convert`

```
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when try to convert "<" into "<=", or ">" into ">="
    switc...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `correct`

```
                case LogicalType::kFloat: {
                    // TODO: cast double to float? check if this is correct
                    right_val ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## D

### `DataType`

```
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std::make_shared...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `DateT`

```
template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `DateTimeT`

```
template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `DoubleT`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    conste...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("IntegralContinueUnwind(): compare type error.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `does`

```
    if (expression->type() == ExpressionType::kValue) {
        // does not need ExpressionEvaluator
        auto *value_expression = static_cast<cons...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `double`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    conste...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## E

### `Execute`

```
        ExpressionEvaluator expr_evaluator; // does not need input_data_block_
        expr_evaluator.Execute(expression, expression_state, result_vec...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
    if (expression->type() == ExpressionType::kValue) {
        // does not need ExpressionEvaluator
        auto *value_expression = static_cast<cons...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ExpressionState`

```
    } else {
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ExpressionType`

```
    // now compare_type is one of {kLessEqual, kGreaterEqual, kEqual}
    if (cast_expr->type() == ExpressionType::kColumn) {
        auto *column_exp...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `else`

```
                return false;
            } else if (right_val_bigint >= std::numeric_limits<FromT>::max()) {
                compare_type = FilterCom...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `empty`

```
        case FilterCompareType::kLess: {
            if (right_val.empty()) {
                compare_type = FilterCompareType::kAlwaysFalse;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `error`

```
        default: {
            UnrecoverableError("IntegralContinueUnwind(): compare type error.");
            compare_type = FilterCompareType::kInv...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `expr_evaluator`

```
        result_vector->Initialize();
        ExpressionEvaluator expr_evaluator; // does not need input_data_block_
        expr_evaluator.Execute(exp...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `expression`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `expression_evaluator`

```
import :expression_state;
import :expression_evaluator;
import :value_expression;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `expression_state`

```
import :expression_type;
import :expression_state;
import :expression_evaluator;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `expression_type`

```
import :base_expression;
import :expression_type;
import :expression_state;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## F

### `FilterCompareType`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FilterExpressionPushDownHelper`

```
std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&ri...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FindNextT`

```
template <typename T>
inline void FindNextT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FindPrev`

```
template <typename T>
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FindPrevT`

```
template <typename T>
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            auto right_val_float = right_val.GetValue<FloatT>();
            RewriteCompareT(right_val_float, comp...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `FromT`

```

template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `false`

```
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `filter`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `filter_expression_push_down_helper`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `float`

```
}
template <std::floating_point T>
inline void FindPrevT(T &right_val) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `floating_point`

```
}
template <std::floating_point T>
inline void FindPrevT(T &right_val) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `floats`

```
        }
        // case 2. cast "ints" or "floats" to DoubleT
        if (target_logical_type == LogicalType::kDouble) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `floor`

```
        case FilterCompareType::kLessEqual: {
            right_val_double = std::floor(right_val_double);
            if (right_val_double < lowest_v...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("FindPrev(): type error: {}.", right_val.type().ToString()));
        }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("FindPrev(): type error: {}.", right_val.type().ToString()));
        }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `function_expression`

```
import :column_vector;
import :function_expression;
import :infinity_exception;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## G

### `GetValue`

```
        case LogicalType::kTinyInt: {
            auto right_val_tinyint = right_val.GetValue<TinyIntT>();
            RewriteCompareT(right_val_tinyi...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `GetValueByIndex`

```
        expr_evaluator.Execute(expression, expression_state, result_vector);
        return result_vector->GetValueByIndex(0);
    }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `GetVarchar`

```
        case LogicalType::kVarchar: {
            std::string right_val_varchar = right_val.GetVarchar();
            RewriteCompareT(right_val_varcha...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `get`

```
    if (cast_expr->type() == ExpressionType::kColumn) {
        auto *column_expression = static_cast<const ColumnExpression *>(cast_expr.get());
    ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Initialize`

```
        auto result_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(expression->Type()));
        result_vector->Initialize();
    ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            auto right_val_integer = right_val.GetValue<IntegerT>();
            RewriteCompareT(right_val_integ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `IntegralContinueUnwind`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `IsAnyOf`

```
template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `import`

```

import :filter_expression_push_down_helper;
import :base_expression;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `infinity_exception`

```
import :function_expression;
import :infinity_exception;
import :value;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `inline`

```
template <typename T>
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `input_data_block_`

```
        result_vector->Initialize();
        ExpressionEvaluator expr_evaluator; // does not need input_data_block_
        expr_evaluator.Execute(exp...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `int_val`

```
            if (right_val_double >= lowest_val and right_val_double <= max_val) {
                FromT int_val = static_cast<FromT>(right_val_double)...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `integral`

```
}
template <std::integral T>
inline void FindPrevT(T &right_val) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `into`

```
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when try to convert "<" into "<=", or ">" into ">="
    switc...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ints`

```
        }
        // case 1. cast "smaller ints" to BigIntT
        if (target_logical_type == LogicalType::kBigInt) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `keep`

```
        }
        // case 0. keep the original type?
        if (source_logical_type == target_logical_type) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `LogicalType`

```
    switch (right_val.type().type()) {
        case LogicalType::kTinyInt: {
            auto right_val_tinyint = right_val.GetValue<TinyIntT>();
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `lowest`

```
inline void FindPrevT(T &right_val) {
    right_val = std::nextafter(right_val, std::numeric_limits<T>::lowest());
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `lowest_val`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## M

### `MakeBigInt`

```
            RewriteCompareT(right_val_bigint, compare_type);
            right_val = Value::MakeBigInt(right_val_bigint);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeDate`

```
            RewriteCompareT(right_val_date, compare_type);
            right_val = Value::MakeDate(right_val_date);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeDateTime`

```
            RewriteCompareT(right_val_datetime, compare_type);
            right_val = Value::MakeDateTime(right_val_datetime);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeDouble`

```
            RewriteCompareT(right_val_double, compare_type);
            right_val = Value::MakeDouble(right_val_double);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeFloat`

```
            RewriteCompareT(right_val_float, compare_type);
            right_val = Value::MakeFloat(right_val_float);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeInt`

```
            RewriteCompareT(right_val_integer, compare_type);
            right_val = Value::MakeInt(right_val_integer);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeNull`

```
    if (compare_type == FilterCompareType::kAlwaysFalse or compare_type == FilterCompareType::kAlwaysTrue) {
        return {0, Value::MakeNull(), com...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeSmallInt`

```
            RewriteCompareT(right_val_smallint, compare_type);
            right_val = Value::MakeSmallInt(right_val_smallint);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeTime`

```
            RewriteCompareT(right_val_time, compare_type);
            right_val = Value::MakeTime(right_val_time);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeTimestamp`

```
            RewriteCompareT(right_val_timestamp, compare_type);
            right_val = Value::MakeTimestamp(right_val_timestamp);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeTinyInt`

```
            RewriteCompareT(right_val_tinyint, compare_type);
            right_val = Value::MakeTinyInt(right_val_tinyint);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `MakeVarchar`

```
            RewriteCompareT(right_val_varchar, compare_type);
            right_val = Value::MakeVarchar(right_val_varchar);
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `make_shared`

```
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std::make_shared...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `make_tuple`

```
        ColumnID column_id = column_expression->binding().column_idx;
        return std::make_tuple(column_id, std::move(right_val), compare_type);
 ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `max`

```
inline void FindNextT(T &right_val) {
    right_val = std::nextafter(right_val, std::numeric_limits<T>::max());
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `max_val`

```
    constexpr auto lowest_val = static_cast<DoubleT>(std::numeric_limits<FromT>::lowest());
    constexpr auto max_val = static_cast<DoubleT>(std::num...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `minmax`

```
            } else {
                // can only be used in minmax filter
                if (right_val.back() == std::numeric_limits<char>::lowest())...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `mismatch`

```
        if (target_logical_type != right_val.type().type()) {
            UnrecoverableError(fmt::format("UnwindCast(): type mismatch: {} vs {}.", tar...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `module`

```

module infinity_core:filter_expression_push_down_helper.impl;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `move`

```
        ColumnID column_id = column_expression->binding().column_idx;
        return std::make_tuple(column_id, std::move(right_val), compare_type);
 ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## N

### `Name`

```
                    // possible case: cast varchar column to bigint and compare with bigint value
                    // UnrecoverableError(fmt::forma...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `need`

```
    if (expression->type() == ExpressionType::kValue) {
        // does not need ExpressionEvaluator
        auto *value_expression = static_cast<cons...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `nextafter`

```
inline void FindPrevT(T &right_val) {
    right_val = std::nextafter(right_val, std::numeric_limits<T>::lowest());
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `nothing`

```
        case FilterCompareType::kAlwaysTrue: {
            // do nothing
            break;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `now`

```
    }
    // now compare_type is one of {kLessEqual, kGreaterEqual, kEqual}
    if (cast_expr->type() == ExpressionType::kColumn) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `numeric_limits`

```
inline void FindPrevT(T &right_val) {
    right_val = std::nextafter(right_val, std::numeric_limits<T>::lowest());
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `one`

```
    }
    // now compare_type is one of {kLessEqual, kGreaterEqual, kEqual}
    if (cast_expr->type() == ExpressionType::kColumn) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `only`

```
            } else {
                // can only be used in minmax filter
                if (right_val.back() == std::numeric_limits<char>::lowest())...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `original`

```
    }
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `out`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `pop_back`

```
                if (right_val.back() == std::numeric_limits<char>::lowest()) {
                    right_val.pop_back();
                } else {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `possible`

```
                default: {
                    // possible case: cast varchar column to bigint and compare with bigint value
                    // Un...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `prev`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    conste...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## R

### `RewriteCompare`

```
    requires std::integral<T> or std::floating_point<T>
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `RewriteCompareT`

```
    requires std::integral<T> or std::floating_point<T>
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `range`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `recover`

```
        default: {
            UnrecoverableError("IntegralContinueUnwind(): compare type error.");
            compare_type = FilterCompareType::kInv...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `requires`

```
template <typename T>
    requires std::integral<T> or std::floating_point<T>
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `result_vector`

```
        auto expression_state = ExpressionState::CreateState(expression);
        auto result_vector = std::make_shared<ColumnVector>(std::make_shared...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `return`

```
                compare_type = FilterCompareType::kAlwaysFalse;
                return false;
            } else if (right_val_bigint >= std::numeric_...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val`

```
template <typename T>
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_bigint`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_date`

```
        case LogicalType::kDate: {
            auto right_val_date = right_val.GetValue<DateT>();
            RewriteCompareT(right_val_date, compare_...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_datetime`

```
        case LogicalType::kDateTime: {
            auto right_val_datetime = right_val.GetValue<DateTimeT>();
            RewriteCompareT(right_val_da...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_double`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    conste...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_float`

```
        case LogicalType::kFloat: {
            auto right_val_float = right_val.GetValue<FloatT>();
            RewriteCompareT(right_val_float, comp...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_integer`

```
        case LogicalType::kInteger: {
            auto right_val_integer = right_val.GetValue<IntegerT>();
            RewriteCompareT(right_val_integ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_smallint`

```
        case LogicalType::kSmallInt: {
            auto right_val_smallint = right_val.GetValue<SmallIntT>();
            RewriteCompareT(right_val_sm...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_time`

```
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompareType &compare_type) {
 ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_timestamp`

```
        case LogicalType::kTimestamp: {
            auto right_val_timestamp = right_val.GetValue<TimestampT>();
            RewriteCompareT(right_val...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_tinyint`

```
        case LogicalType::kTinyInt: {
            auto right_val_tinyint = right_val.GetValue<TinyIntT>();
            RewriteCompareT(right_val_tinyi...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `right_val_varchar`

```
        case LogicalType::kVarchar: {
            std::string right_val_varchar = right_val.GetVarchar();
            RewriteCompareT(right_val_varcha...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `SimplifyCompareTypeAndValue`

```

inline void SimplifyCompareTypeAndValue(Value &right_val, FilterCompareType &compare_type) {
    switch (compare_type) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            auto right_val_smallint = right_val.GetValue<SmallIntT>();
            RewriteCompareT(right_val_sm...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `safely`

```
    // recover original TIME type
    // constructed TIME value may be out of range ,but can be safely used in comparison
    std::construct_at(&right...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `secondary_index_data`

```
import :value;
import :secondary_index_data;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `shared_ptr`

```
std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&ri...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `smaller`

```
        }
        // case 1. cast "smaller ints" to BigIntT
        if (target_logical_type == LogicalType::kBigInt) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `source_expr`

```
    } else if (cast_expr->type() == ExpressionType::kCast) {
        auto &source_expr = cast_expr->arguments()[0];
        auto source_type = source_...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `source_logical_type`

```
        auto source_type = source_expr->Type();
        auto source_logical_type = source_type.type();
        auto target_type = cast_expr->Type();
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `source_type`

```
        auto &source_expr = cast_expr->arguments()[0];
        auto source_type = source_expr->Type();
        auto source_logical_type = source_type....
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `static_assert`

```
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `static_cast`

```
inline bool IntegralContinueUnwind(DoubleT right_val_double, FilterCompareType &compare_type, FromT &prev) {
    constexpr auto lowest_val = static_ca...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `string`

```
template <typename Varchar>
    requires IsAnyOf<Varchar, std::string>
inline void RewriteCompareT(Varchar &right_val, FilterCompareType &compare_type...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `switch`

```
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_type) {
        case FilterCompare...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## T

### `TIME`

```

template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `TODO`

```
                case LogicalType::kFloat: {
                    // TODO: cast double to float? check if this is correct
                    right_val ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `TimeT`

```
template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `TimestampT`

```
template <typename TIME>
    requires IsAnyOf<TIME, DateT, TimeT, DateTimeT, TimestampT>
inline void RewriteCompareT(TIME &right_val_time, FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            auto right_val_tinyint = right_val.GetValue<TinyIntT>();
            RewriteCompareT(right_val_tinyi...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("FindPrev(): type error: {}.", right_val.type().ToString()));
        }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Type`

```
template <std::integral FromT>
inline bool IntegralContinueUnwind(BigIntT right_val_bigint, FilterCompareType &compare_type) {
    switch (compare_typ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `target_logical_type`

```
        auto target_type = cast_expr->Type();
        auto target_logical_type = target_type.type();
        if (target_logical_type != right_val.type...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `target_type`

```
        auto source_logical_type = source_type.type();
        auto target_type = cast_expr->Type();
        auto target_logical_type = target_type.ty...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `template`

```

template <typename T>
inline void FindPrevT(T &right_val) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `true`

```
            } else {
                return true;
            }
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `try`

```
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when try to convert "<" into "<=", or ">" into ">="
    switc...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `tuple`

```

std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&r...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `type`

```
import :base_expression;
import :expression_type;
import :expression_state;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `typename`

```

template <typename T>
inline void FindPrevT(T &right_val) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("IntegralContinueUnwind(): compare type error.");
            compare_type = FilterCompareType::kInv...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `UnwindCast`

```
std::tuple<ColumnID, Value, FilterCompareType>
FilterExpressionPushDownHelper::UnwindCast(const std::shared_ptr<BaseExpression> &cast_expr, Value &&ri...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `unsupported`

```
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
}
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `used`

```
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when try to convert "<" into "<=", or ">" into ">="
    switc...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `using`

```
    // used when try to convert "<" into "<=", or ">" into ">="
    using T = ConvertToOrderedType<TIME>;
    T right_val = ConvertToOrderedKeyValue(r...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## V

### `Value`

```
    using T = ConvertToOrderedType<TIME>;
    T right_val = ConvertToOrderedKeyValue(right_val_time);
    switch (compare_type) {
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `ValueExpression`

```
        // does not need ExpressionEvaluator
        auto *value_expression = static_cast<const ValueExpression *>(expression.get());
        return v...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Varchar`

```

template <typename Varchar>
    requires IsAnyOf<Varchar, std::string>
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `value`

```
import :expression_evaluator;
import :value_expression;
import :column_expression;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `value_expression`

```
import :expression_evaluator;
import :value_expression;
import :column_expression;
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `varchar`

```
        case LogicalType::kVarchar: {
            std::string right_val_varchar = right_val.GetVarchar();
            RewriteCompareT(right_val_varcha...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `void`

```
template <typename T>
inline void FindPrevT(T &right_val) {
    static_assert(false, "unsupported type.");
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `when`

```
inline void RewriteCompareT(T &right_val, FilterCompareType &compare_type) {
    // used when try to convert "<" into "<=", or ">" into ">="
    switc...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_helper_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
