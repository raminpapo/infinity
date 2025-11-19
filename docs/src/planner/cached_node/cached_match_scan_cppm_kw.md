# Keywords Index: cached_match_scan.cppm

**Source:** `src/planner/cached_node/cached_match_scan.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `BaseExpression`

```

    const BaseExpression *query_expression() const { return query_expression_.get(); }

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `bool`

```

    bool Eq(const CachedNodeBase &other) const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedKnnScan`

```

export class CachedKnnScan final : public CachedMatchScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedMatchScanBase`

```

export class CachedMatchScanBase : public CachedScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedMatchSparseScan`

```

export class CachedMatchSparseScan final : public CachedMatchScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedMatchTensorScan`

```

export class CachedMatchTensorScan final : public CachedMatchScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedNodeBase`

```

    bool Eq(const CachedNodeBase &other) const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `CachedScanBase`

```

export class CachedMatchScanBase : public CachedScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `cached_match_scan`

```

export module infinity_core:cached_match_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `cached_scan_base`

```
import :logical_match_scan_base;
import :cached_scan_base;
import :logical_match_tensor_scan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `class`

```

class LogicalKnnScan;
class PhysicalKnnScan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `const`

```
public:
    CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `export`

```

export module infinity_core:cached_match_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `filter_expression_`

```
    std::shared_ptr<BaseExpression> query_expression_{};
    std::shared_ptr<BaseExpression> filter_expression_{};
};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `final`

```

export class CachedKnnScan final : public CachedMatchScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## G

### `get`

```

    const BaseExpression *query_expression() const { return query_expression_.get(); }

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `import`

```

import :logical_match_scan_base;
import :cached_scan_base;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `index_options_`

```
    u32 topn_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:cached_match_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:cached_match_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `LogicalKnnScan`

```

class LogicalKnnScan;
class PhysicalKnnScan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `LogicalMatchScanBase`

```
public:
    CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `LogicalMatchSparseScan`

```
class PhysicalKnnScan;
class LogicalMatchSparseScan;
class PhysicalMatchSparseScan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `LogicalMatchTensorScan`

```
public:
    CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_knn_scan`

```
public:
    CachedKnnScan(TxnTimeStamp query_ts, const LogicalKnnScan *logical_knn_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_match_scan`

```

import :logical_match_scan_base;
import :cached_scan_base;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_match_scan_base`

```

import :logical_match_scan_base;
import :cached_scan_base;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_match_tensor_scan`

```
import :cached_scan_base;
import :logical_match_tensor_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_sparse_scan`

```
public:
    CachedMatchSparseScan(TxnTimeStamp query_ts, const LogicalMatchSparseScan *logical_sparse_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `logical_tensor_scan`

```
public:
    CachedMatchTensorScan(TxnTimeStamp query_ts, const LogicalMatchTensorScan *logical_tensor_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## M

### `MatchTensorScanIndexOptions`

```
    u32 topn_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `module`

```

export module infinity_core:cached_match_scan;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `other`

```

    bool Eq(const CachedNodeBase &other) const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `override`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## P

### `PhysicalKnnScan`

```
class LogicalKnnScan;
class PhysicalKnnScan;
class LogicalMatchSparseScan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `PhysicalMatchSparseScan`

```
class LogicalMatchSparseScan;
class PhysicalMatchSparseScan;
class PhysicalMatchTensorScan;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `PhysicalMatchTensorScan`

```
class PhysicalMatchSparseScan;
class PhysicalMatchTensorScan;
class PhysicalMergeKnn;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `PhysicalMergeKnn`

```
class PhysicalMatchTensorScan;
class PhysicalMergeKnn;
class PhysicalMergeMatchSparse;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `PhysicalMergeMatchSparse`

```
class PhysicalMergeKnn;
class PhysicalMergeMatchSparse;
class PhysicalMergeMatchTensor;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `PhysicalMergeMatchTensor`

```
class PhysicalMergeMatchSparse;
class PhysicalMergeMatchTensor;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_knn_scan`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalKnnScan *physical_knn_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_merge_knn`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeKnn *physical_merge_knn);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_merge_match_sparse`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeMatchSparse *physical_merge_match_sparse);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_merge_match_tensor`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMergeMatchTensor *physical_merge_match_tensor);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_sparse_scan`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchSparseScan *physical_sparse_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `physical_tensor_scan`

```

    CachedMatchScanBase(TxnTimeStamp query_ts, const PhysicalMatchTensorScan *physical_tensor_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<BaseExpression> query_expression_{};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `public`

```

export class CachedMatchScanBase : public CachedScanBase {
public:
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## Q

### `query_expression`

```

    const BaseExpression *query_expression() const { return query_expression_.get(); }

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `query_expression_`

```

    const BaseExpression *query_expression() const { return query_expression_.get(); }

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `query_ts`

```
public:
    CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `return`

```

    const BaseExpression *query_expression() const { return query_expression_.get(); }

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `shared_ptr`

```
private:
    std::shared_ptr<BaseExpression> query_expression_{};
    std::shared_ptr<BaseExpression> filter_expression_{};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `std`

```
private:
    std::shared_ptr<BaseExpression> query_expression_{};
    std::shared_ptr<BaseExpression> filter_expression_{};
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## T

### `TxnTimeStamp`

```
public:
    CachedMatchScanBase(TxnTimeStamp query_ts, const LogicalMatchScanBase *logical_match_scan);

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `topn_`

```
private:
    u32 topn_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `u32`

```
private:
    u32 topn_;
    std::shared_ptr<MatchTensorScanIndexOptions> index_options_;
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `u64`

```

    u64 Hash() const override;

```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cached_match_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
