# Keywords Index: filter_expression_push_down.cppm

**Source:** `src/planner/optimizer/index_scan/filter_expression_push_down.cppm`
**Total Keywords:** 122

---


## A

### `AND`

```
// 2. filter_fulltext
// 3. AND, OR
export struct IndexFilterEvaluator {
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `BaseExpression`

```
export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
    std::shared_ptr<BaseExpression> leftove...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `BaseTableRef`

```
    static IndexScanFilterExpressionPushDownResult
    PushDownToIndexScan(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr, const ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `Bitmask`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `BuildFilterFulltextExpression`

```

    static void BuildFilterFulltextExpression(QueryContext *query_context,
                                              const BaseTableRef *base_tab...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `base_table_ref`

```
import :base_expression;
import :base_table_ref;
import :index_base;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `base_table_ref_ptr`

```
    static IndexScanFilterExpressionPushDownResult
    PushDownToIndexScan(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr, const ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `class`

```

class NewTxn;
class QueryContext;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `const`

```

    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## D

### `default`

```
    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## E

### `Evaluate`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `enum`

```
export struct IndexFilterEvaluator {
    enum class Type {
        kAllTrue,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `equivalent`

```
class QueryContext;
// TODO: equivalent expression rewrite optimization

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `explicit`

```
    Type type_;
    explicit IndexFilterEvaluator(const Type type) : type_(type) {}
};
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `export`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `expression`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `expressions`

```
                                              const BaseTableRef *base_table_ref_ptr,
                                              const std::vector<...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## F

### `FastRoughFilterEvaluator`

```

    static std::unique_ptr<FastRoughFilterEvaluator> PushDownToFastRoughFilter(std::shared_ptr<BaseExpression> &expression);
};
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `FilterExpressionPushDown`

```

export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `fast_rough_filter`

```
import :index_base;
import :fast_rough_filter;
import :roaring_bitmap;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `filter_expression_push_down`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `filter_fulltext`

```
// 1. secondary index
// 2. filter_fulltext
// 3. AND, OR
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `IndexFilterEvaluator`

```
// 3. AND, OR
export struct IndexFilterEvaluator {
    enum class Type {
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `IndexScanFilterExpressionPushDownResult`

```

export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `import`

```

import :base_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `index`

```
import :base_table_ref;
import :index_base;
import :fast_rough_filter;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `index_base`

```
import :base_table_ref;
import :index_base;
import :fast_rough_filter;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `index_filter_`

```
export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
    std::shared_ptr<BaseExpression> leftove...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `index_filter_evaluator_`

```

    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_;
};
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `infinity`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `leftover_filter_`

```
    std::shared_ptr<BaseExpression> index_filter_;
    std::shared_ptr<BaseExpression> leftover_filter_;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## M

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `module`

```

export module infinity_core:filter_expression_push_down;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## N

### `NewTxn`

```

class NewTxn;
class QueryContext;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `nodiscard`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `now`

```

// TODO: now do not support "not" expression in index scan

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `optimization`

```
class QueryContext;
// TODO: equivalent expression rewrite optimization

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## P

### `PushDownToFastRoughFilter`

```

    static std::unique_ptr<FastRoughFilterEvaluator> PushDownToFastRoughFilter(std::shared_ptr<BaseExpression> &expression);
};
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `PushDownToIndexScan`

```
    static IndexScanFilterExpressionPushDownResult
    PushDownToIndexScan(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr, const ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `protected`

```

protected:
    Type type_;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `public`

```
export class FilterExpressionPushDown {
public:
    static IndexScanFilterExpressionPushDownResult
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## Q

### `QueryContext`

```
class NewTxn;
class QueryContext;
// TODO: equivalent expression rewrite optimization
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `query_context`

```
    static IndexScanFilterExpressionPushDownResult
    PushDownToIndexScan(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr, const ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `return`

```

    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `rewrite`

```
class QueryContext;
// TODO: equivalent expression rewrite optimization

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `roaring_bitmap`

```
import :fast_rough_filter;
import :roaring_bitmap;

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `SegmentID`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `SegmentOffset`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `scan`

```

// TODO: now do not support "not" expression in index scan

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `secondary`

```

// 1. secondary index
// 2. filter_fulltext
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `segment_id`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `segment_row_count`

```
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `shared_ptr`

```
export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
    std::shared_ptr<BaseExpression> leftove...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `static`

```
public:
    static IndexScanFilterExpressionPushDownResult
    PushDownToIndexScan(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `std`

```
export struct IndexScanFilterExpressionPushDownResult {
    std::shared_ptr<BaseExpression> index_filter_;
    std::shared_ptr<BaseExpression> leftove...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `struct`

```
// 3. AND, OR
export struct IndexFilterEvaluator {
    enum class Type {
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `support`

```

// TODO: now do not support "not" expression in index scan

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## T

### `TODO`

```
class QueryContext;
// TODO: equivalent expression rewrite optimization

```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `Type`

```
export struct IndexFilterEvaluator {
    enum class Type {
        kAllTrue,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `type`

```

    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `type_`

```

    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_;
};
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `vector`

```
                                              const BaseTableRef *base_table_ref_ptr,
                                              const std::vector<...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `virtual`

```
    Type type() const { return type_; }
    virtual ~IndexFilterEvaluator() = default;
    [[nodiscard]] virtual Bitmask Evaluate(SegmentID segment_id...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `void`

```

    static void BuildFilterFulltextExpression(QueryContext *query_context,
                                              const BaseTableRef *base_tab...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
