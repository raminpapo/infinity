# Keywords Index: filter_expression_push_down_fastroughfilter_impl.cpp

**Source:** `src/planner/optimizer/index_scan/filter_expression_push_down_fastroughfilter_impl.cpp`
**Total Keywords:** 251

---


## A

### `AND`

```
                        if (!all_column_or_unknown) {
                            tree.info = f_name == "AND" ? Enum::kAndExpr : Enum::kOrExpr;
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `all`

```
                }
                // 1. all value
                // 2. and, or
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `all_column_or_unknown`

```
                        // 2. other: and / or
                        bool all_column_or_unknown = true;
                        for (const auto &chil...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `all_value`

```
                { // 1.
                    bool all_value = true;
                    for (const auto &child : tree.children) {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `also`

```
        // replace others as "true"
        // known expression 1: "[cast] x equal value_expr" for ProbabilisticDataFilter, also need to build a val <...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `arguments`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `array`

```
                }
                static constexpr std::array<std::string, 4> Case2FunctionNames{"<", ">", "<=", ">="};
                constexpr std:...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `auto`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `BaseExpression`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `BooleanT`

```
        auto value = FilterExpressionPushDownHelper::CalcValueResult(expression);
        if (value.type().type() == LogicalType::kBoolean && !value.G...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `BuildTree`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `begin`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `block`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `bloom_filter`

```
                                                                                                                  std::move(minmax_filter_ge));
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `bool`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `boolean`

```
        // keep old tree structure unchanged
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, tru...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `break`

```
                tree.info = Enum::kValueExpr;
                break;
            }
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `build`

```
        // keep old tree structure unchanged
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, tru...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `CalcValueResult`

```
    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnValue(const std::shared_ptr<BaseExpression> &expression) {
        auto value = Filt...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Case2CompareTypes`

```
                static constexpr std::array<std::string, 4> Case2FunctionNames{"<", ">", "<=", ">="};
                constexpr std::array<FilterCompa...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Case2FunctionNames`

```
                }
                static constexpr std::array<std::string, 4> Case2FunctionNames{"<", ">", "<=", ">="};
                constexpr std:...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Case2ReverseCompareTypes`

```
                                                                             FilterCompareType::kGreaterEqual};
                constexpr std::array<F...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ColumnExpression`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ColumnID`

```
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
    Value value_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `CommonCheckCast`

```
            case ExpressionType::kCast: {
                CommonCheckCast(this, tree, expression, depth);
                break;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `CompareFunctionNames`

```
                        }
                    } else if (std::find(CompareFunctionNames.begin(), CompareFunctionNames.end(), f_name) != CompareFunctio...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `can`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `cannot`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `case`

```
        switch (expression->type()) {
            case ExpressionType::kValue: {
                tree.info = Enum::kValueExpr;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `cast`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `child`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `child_expression`

```
                tree.children.reserve(expression->arguments().size());
                for (const auto &child_expression : expression->arguments()) {
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `child_filter`

```
                for (const auto &child : tree_node.children) {
                    auto child_filter = GetFastRoughFilterFromtreeNode(child);
        ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `children`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `class`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `col`

```
import :infinity_exception;
import :column_expression;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `col_expr`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `column`

```
import :infinity_exception;
import :column_expression;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `column_expression`

```
import :infinity_exception;
import :column_expression;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `column_id`

```
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
    Value value_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `column_id_`

```
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
    Value value_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `compare`

```
    Value value_;
    FilterCompareType compare_type_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `compare_type`

```
    Value value_;
    FilterCompareType compare_type_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `compare_type_`

```
    Value value_;
    FilterCompareType compare_type_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `const`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `constant`

```

        // constant value
        kValueExpr,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `constexpr`

```
                }
                static constexpr std::array<std::string, 4> Case2FunctionNames{"<", ">", "<=", ">="};
                constexpr std:...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## D

### `default`

```
    FastRoughFilterEvaluatorTrue() : FastRoughFilterEvaluator(FastRoughFilterEvaluatorTag::kAlwaysTrue) {}
    ~FastRoughFilterEvaluatorTrue() overrid...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `depth`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `distance`

```
                                                 function_expression->arguments()[1],
                                                 Case2CompareTyp...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## E

### `Enum`

```
struct ExpressionFastRoughFilterInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `EvaluateInner`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ExpressionFastRoughFilterInfo`

```

struct ExpressionFastRoughFilterInfo {
    enum class Enum {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ExpressionInfoTree`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ExpressionType`

```
        switch (expression->type()) {
            case ExpressionType::kValue: {
                tree.info = Enum::kValueExpr;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `else`

```
                        }
                    } else if (std::find(CompareFunctionNames.begin(), CompareFunctionNames.end(), f_name) != CompareFunctio...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `empty`

```
                }
                if (children.empty()) {
                    return ReturnAlwaysTrue();
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `end`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `enum`

```
struct ExpressionFastRoughFilterInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `equal`

```

// fast "equal" filter
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `error`

```
                            default: {
                                // error
                                UnrecoverableError("Wrong compare type...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `evaluate`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `evaluator`

```
        // keep old tree structure unchanged
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, tru...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `expr`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `expression`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `expression_type`

```
import :value;
import :expression_type;
import :function_expression;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluator`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorCombineAnd`

```

class FastRoughFilterEvaluatorCombineAnd final : public FastRoughFilterEvaluator {
    std::unique_ptr<FastRoughFilterEvaluator> left_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorCombineOr`

```

class FastRoughFilterEvaluatorCombineOr final : public FastRoughFilterEvaluator {
    std::unique_ptr<FastRoughFilterEvaluator> left_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorFalse`

```

class FastRoughFilterEvaluatorFalse final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorMinMaxFilter`

```
// fast "range" filter
class FastRoughFilterEvaluatorMinMaxFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorProbabilisticDataFilter`

```
// fast "equal" filter
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorTag`

```
public:
    FastRoughFilterEvaluatorTrue() : FastRoughFilterEvaluator(FastRoughFilterEvaluatorTag::kAlwaysTrue) {}
    ~FastRoughFilterEvaluatorTrue()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterEvaluatorTrue`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FastRoughFilterExpressionPushDownMethod`

```

class FastRoughFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionFastRoughFilterInfo>;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FilterCompareType`

```
    Value value_;
    FilterCompareType compare_type_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FilterExpressionPushDown`

```

class FastRoughFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionFastRoughFilterInfo>;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FilterExpressionPushDownHelper`

```
    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnValue(const std::shared_ptr<BaseExpression> &expression) {
        auto value = Filt...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `FunctionExpression`

```
                { // 2. 3. now not all value
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get())...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `f_name`

```
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get());
                    if (const auto &f_name ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `false`

```
    ~FastRoughFilterEvaluatorFalse() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return false; ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `fast`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :filter_expression_push_down;
import :fast_rough_filter;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `filter_expression_push_down`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `filter_expression_push_down_fastroughfilter`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `filter_expression_push_down_helper`

```
import :function_expression;
import :filter_expression_push_down_helper;
import :infinity_exception;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `final`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `find`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `function`

```
import :expression_type;
import :function_expression;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `function_expression`

```
import :expression_type;
import :function_expression;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## G

### `GetFastRoughFilter`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> GetFastRoughFilterFromtreeNode(const TreeT &tree_node) {
        switch (tree_node.info) ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `GetFastRoughFilterFromtreeNode`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> GetFastRoughFilterFromtreeNode(const TreeT &tree_node) {
        switch (tree_node.info) ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `GetValue`

```
        auto value = FilterExpressionPushDownHelper::CalcValueResult(expression);
        if (value.type().type() == LogicalType::kBoolean && !value.G...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `get`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `import`

```

import :filter_expression_push_down;
import :fast_rough_filter;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `index_filter_expression_info_tree`

```
import :fast_rough_filter;
import :index_filter_expression_info_tree;
import :value;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:filter_expression_push_down_fastroughfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `infinity_exception`

```
import :filter_expression_push_down_helper;
import :infinity_exception;
import :column_expression;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `info`

```
import :fast_rough_filter;
import :index_filter_expression_info_tree;
import :value;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `initial_compare_type`

```
                                            std::shared_ptr<BaseExpression> &val_expr,
                                            FilterCompareType i...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `inline`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnAlwaysTrue() { return std::make_unique<FastRoughFilterEvaluatorTrue>(); }

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `keep`

```
        }
        // keep old tree structure unchanged
        // build boolean evaluator tree
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `known`

```
        // mysterious expr
        kUnknownExpr,

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `LogicalFunctionNames`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `LogicalType`

```
        auto value = FilterExpressionPushDownHelper::CalcValueResult(expression);
        if (value.type().type() == LogicalType::kBoolean && !value.G...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `left`

```
class FastRoughFilterEvaluatorCombineAnd final : public FastRoughFilterEvaluator {
    std::unique_ptr<FastRoughFilterEvaluator> left_;
    std::uniqu...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `left_`

```
class FastRoughFilterEvaluatorCombineAnd final : public FastRoughFilterEvaluator {
    std::unique_ptr<FastRoughFilterEvaluator> left_;
    std::uniqu...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `logical`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## M

### `MayContain`

```
    bool EvaluateInner(TxnTimeStamp query_ts, const FastRoughFilter &filter) const override {
        return filter.MayContain(query_ts, column_id_, v...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `MayInRange`

```
    bool EvaluateInner(TxnTimeStamp query_ts, const FastRoughFilter &filter) const override {
        return filter.MayInRange(column_id_, value_, com...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `MinMaxFilter`

```
// fast "range" filter
class FastRoughFilterEvaluatorMinMaxFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `make_unique`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnAlwaysTrue() { return std::make_unique<FastRoughFilterEvaluatorTrue>(); }

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `maybe`

```
                if (auto it = std::find(Case2FunctionNames.begin(), Case2FunctionNames.end(), f_name); it != Case2FunctionNames.end()) {
             ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `minmax_filter`

```
                                    case LogicalType::kDouble: {
                                        auto minmax_filter_le =
                     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `minmax_filter_ge`

```
                                            std::make_unique<FastRoughFilterEvaluatorMinMaxFilter>(column_id, value, FilterCompareType::kLessEqual);
 ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `minmax_filter_le`

```
                                    case LogicalType::kDouble: {
                                        auto minmax_filter_le =
                     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `move`

```
    FastRoughFilterEvaluatorCombineAnd(std::unique_ptr<FastRoughFilterEvaluator> left, std::unique_ptr<FastRoughFilterEvaluator> right)
        : Fast...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `mysterious`

```
    enum class Enum {
        // mysterious expr
        kUnknownExpr,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `need`

```
        // replace others as "true"
        // known expression 1: "[cast] x equal value_expr" for ProbabilisticDataFilter, also need to build a val <...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `now`

```
        // mysterious expr
        kUnknownExpr,

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `number`

```
                }
                UnrecoverableError("Wrong number of children in AND expression!");
                return {};
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `old`

```
        }
        // keep old tree structure unchanged
        // build boolean evaluator tree
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `other`

```
                        // 1. all column / unknown children: unknown
                        // 2. other: and / or
                        bool all_co...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `others`

```
        // replace some known expression with FastRoughFilterEvaluator
        // replace others as "true"
        // known expression 1: "[cast] x eq...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `override`

```
    FastRoughFilterEvaluatorTrue() : FastRoughFilterEvaluator(FastRoughFilterEvaluatorTag::kAlwaysTrue) {}
    ~FastRoughFilterEvaluatorTrue() overrid...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## P

### `ProbabilisticDataFilter`

```
// fast "equal" filter
class FastRoughFilterEvaluatorProbabilisticDataFilter final : public FastRoughFilterEvaluator {
    ColumnID column_id_;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `PushDownToFastRoughFilter`

```

std::unique_ptr<FastRoughFilterEvaluator> FilterExpressionPushDown::PushDownToFastRoughFilter(std::shared_ptr<BaseExpression> &expression) {
    retu...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `public`

```

class FastRoughFilterEvaluatorTrue final : public FastRoughFilterEvaluator {
public:
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `push_back`

```
                for (const auto &child_expression : expression->arguments()) {
                    tree.children.push_back(BuildTree(child_expression,...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## Q

### `query_ts`

```
    ~FastRoughFilterEvaluatorCombineAnd() override = default;
    bool EvaluateInner(TxnTimeStamp query_ts, const FastRoughFilter &filter) const overr...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## R

### `ReturnAlwaysFalse`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnAlwaysFalse() { return std::make_unique<FastRoughFilterEvaluatorFalse>(); }

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ReturnAlwaysTrue`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnAlwaysTrue() { return std::make_unique<FastRoughFilterEvaluatorTrue>(); }

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `ReturnValue`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> ReturnValue(const std::shared_ptr<BaseExpression> &expression) {
        auto value = Fil...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `range`

```

// fast "range" filter
class FastRoughFilterEvaluatorMinMaxFilter final : public FastRoughFilterEvaluator {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `replace`

```
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // replace some known expression with FastRou...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `result`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `return`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `right`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `right_`

```
    std::unique_ptr<FastRoughFilterEvaluator> left_;
    std::unique_ptr<FastRoughFilterEvaluator> right_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## S

### `ScalarFunctionName`

```
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get());
                    if (const auto &f_name ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `SolveForExpr1`

```
                if (f_name == "=") {
                    auto SolveForExpr1 = [](std::shared_ptr<BaseExpression> &col_expr,
                          ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `SolveForExpr2`

```
                    // maybe known expression 2
                    auto SolveForExpr2 = [](std::shared_ptr<BaseExpression> &col_expr,
               ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `SupportMinMaxFilter`

```
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
                    !col_expr->special() && col_ex...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `segment`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `shared_ptr`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `size`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `skip`

```
        // build boolean evaluator tree
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `some`

```
        // evaluate result: false: can skip block or segment, true: cannot skip block or segment
        // replace some known expression with FastRou...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `special`

```
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
                    !col_expr->special() && col_ex...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `src_ptr`

```
        ExpressionInfoTree<ExpressionFastRoughFilterInfo> tree;
        tree.src_ptr = &expression;
        switch (expression->type()) {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `static`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `static_cast`

```
            case ExpressionType::kColumn: {
                if (const auto *col_expr = static_cast<const ColumnExpression *>(expression.get());
      ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `string`

```
                }
                static constexpr std::array<std::string, 4> Case2FunctionNames{"<", ">", "<=", ">="};
                constexpr std:...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `struct`

```

struct ExpressionFastRoughFilterInfo {
    enum class Enum {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `structure`

```
        }
        // keep old tree structure unchanged
        // build boolean evaluator tree
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `switch`

```
        tree.src_ptr = &expression;
        switch (expression->type()) {
            case ExpressionType::kValue: {
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## T

### `Tag`

```
public:
    FastRoughFilterEvaluatorTrue() : FastRoughFilterEvaluator(FastRoughFilterEvaluatorTag::kAlwaysTrue) {}
    ~FastRoughFilterEvaluatorTrue()...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `TreeT`

```
class FastRoughFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionFastRoughFilterInfo>;
    using Enum = ExpressionFastRo...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Type`

```
    Value value_;
    FilterCompareType compare_type_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `treated`

```

        // logical expr ("not" is treated as unknown)
        kAndExpr,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `tree`

```
import :fast_rough_filter;
import :index_filter_expression_info_tree;
import :value;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `tree_info`

```
        // known expression 3 : "and" or "or" expression
        ExpressionFastRoughFilterInfo tree_info;
        const auto tree = tree_info.BuildTre...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `tree_node`

```

    static inline std::unique_ptr<FastRoughFilterEvaluator> GetFastRoughFilterFromtreeNode(const TreeT &tree_node) {
        switch (tree_node.info) ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `true`

```
    ~FastRoughFilterEvaluatorTrue() override = default;
    bool EvaluateInner(TxnTimeStamp, const FastRoughFilter &) const override { return true; }
...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `type`

```
import :value;
import :expression_type;
import :function_expression;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `UnrecoverableError`

```
                                // error
                                UnrecoverableError("Wrong compare type!");
                                re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `UnwindCast`

```
                        auto [column_id, value, compare_type] =
                            FilterExpressionPushDownHelper::UnwindCast(col_expr, std::...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `u32`

```

    ExpressionInfoTree<ExpressionFastRoughFilterInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
     ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `unchanged`

```
        }
        // keep old tree structure unchanged
        // build boolean evaluator tree
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `unique_ptr`

```
class FastRoughFilterEvaluatorCombineAnd final : public FastRoughFilterEvaluator {
    std::unique_ptr<FastRoughFilterEvaluator> left_;
    std::uniqu...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `unknown`

```

        // logical expr ("not" is treated as unknown)
        kAndExpr,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `using`

```
class FastRoughFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionFastRoughFilterInfo>;
    using Enum = ExpressionFastRo...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## V

### `Value`

```
    ColumnID column_id_;
    Value value_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `val`

```
import :index_filter_expression_info_tree;
import :value;
import :expression_type;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `val_expr`

```
                    auto SolveForExpr1 = [](std::shared_ptr<BaseExpression> &col_expr,
                                            std::shared_ptr<Bas...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `val_right`

```
                                            std::shared_ptr<BaseExpression> &val_expr) -> std::unique_ptr<FastRoughFilterEvaluator> {
                ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `value`

```
import :index_filter_expression_info_tree;
import :value;
import :expression_type;
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `value_`

```
    ColumnID column_id_;
    Value value_;

```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `value_expr`

```
        // replace others as "true"
        // known expression 1: "[cast] x equal value_expr" for ProbabilisticDataFilter, also need to build a val <...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `varchar`

```
                            }
                            case FilterCompareType::kInvalid: // special cast expression, e.g., cast varchar column to i...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `vector`

```
            case Enum::kAndExpr: {
                std::vector<std::unique_ptr<FastRoughFilterEvaluator>> children;
                for (const auto &c...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `Wrong`

```
                                // error
                                UnrecoverableError("Wrong compare type!");
                                re...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_fastroughfilter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
