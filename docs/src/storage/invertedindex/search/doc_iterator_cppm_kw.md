# Keywords Index: doc_iterator.cppm

**Source:** `src/storage/invertedindex/search/doc_iterator.cppm`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `achieve`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `after`

```
    // Note that this routine decode skip_list and doc_list, and doesn't decode tf_list.
    // Caller may invoke BlockMaxBM25Score() and BM25Score() ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `auto`

```
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `BM25`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `BM25Score`

```
    // Note that this routine decode skip_list and doc_list, and doesn't decode tf_list.
    // Caller may invoke BlockMaxBM25Score() and BM25Score() ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `BM25ScoreUpperBound`

```

    inline float BM25ScoreUpperBound() const { return bm25_score_upper_bound_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `BlockMaxBM25Score`

```
    // Note that this routine decode skip_list and doc_list, and doesn't decode tf_list.
    // Caller may invoke BlockMaxBM25Score() and BM25Score() ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `batch`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `batch_or`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `between`

```
export enum class EarlyTermAlgo {
    kAuto,    // choose between kNaive, kBatch, kBMW
    kNaive,   // naive or
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `bm25_score_upper_bound_`

```

    inline float BM25ScoreUpperBound() const { return bm25_score_upper_bound_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `bmw`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `bool`

```
    // Caller may invoke BlockMaxBM25Score() and BM25Score() after this routine.
    inline bool Next() {
        RowID target_doc_id = (doc_id_ == IN...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Caller`

```
    // Note that this routine decode skip_list and doc_list, and doesn't decode tf_list.
    // Caller may invoke BlockMaxBM25Score() and BM25Score() ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `certain`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `children`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `choose`

```
export enum class EarlyTermAlgo {
    kAuto,    // choose between kNaive, kBatch, kBMW
    kNaive,   // naive or
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `class`

```

export enum class EarlyTermAlgo {
    kAuto,    // choose between kNaive, kBatch, kBMW
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `compare`

```
    kBMW,     // use bmw if it is "or iterator" on the top level and has only term children
    kCompare, // compare bmw, batch, naive
};
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `const`

```
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `current`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## D

### `DocID`

```

    RowID DocID() const { return doc_id_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `DocIterator`

```

export enum class DocIteratorType : u8 {
    kTermDocIterator,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `DocIteratorEstimateIterateCost`

```

export struct DocIteratorEstimateIterateCost {
    u32 priority_ = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `DocIteratorType`

```

export enum class DocIteratorType : u8 {
    kTermDocIterator,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `debugging`

```

    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const =...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `decode`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `default`

```
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `doc_id`

```

    RowID DocID() const { return doc_id_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `doc_id_`

```

    RowID DocID() const { return doc_id_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `doc_iterator`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `doc_list`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `doesn`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## E

### `EarlyTermAlgo`

```

export enum class EarlyTermAlgo {
    kAuto,    // choose between kNaive, kBatch, kBMW
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `ensures`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `enum`

```

export enum class EarlyTermAlgo {
    kAuto,    // choose between kNaive, kBatch, kBMW
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `estimate_cost_`

```
    u32 priority_ = 0;
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterat...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `estimate_iterate_cost_`

```

    inline DocIteratorEstimateIterateCost GetEstimateIterateCost() const { return estimate_iterate_cost_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `float`

```

    inline float BM25ScoreUpperBound() const { return bm25_score_upper_bound_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `friend`

```
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## G

### `GetEstimateIterateCost`

```

    inline DocIteratorEstimateIterateCost GetEstimateIterateCost() const { return estimate_iterate_cost_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `GetType`

```

    virtual DocIteratorType GetType() const = 0;
    virtual std::string Name() const = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `given`

```

    // Update doc_id_ to one no less than given doc_id.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## H

### `has`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `has_blockmax`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    inline bool Next() {
        RowID target_doc_id = (doc_id_ == INVALID_ROWID) ? 0 : (doc_id_ + 1);
        return Next(target_doc_id);
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `import`

```

import :index_defines;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `index_defines`

```

import :index_defines;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `inline`

```

    inline DocIteratorEstimateIterateCost GetEstimateIterateCost() const { return estimate_iterate_cost_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `invoke`

```
    // Note that this routine decode skip_list and doc_list, and doesn't decode tf_list.
    // Caller may invoke BlockMaxBM25Score() and BM25Score() ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `is_final`

```
    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const = ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `iterator`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `its`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `larger`

```

    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `level`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## M

### `MatchCount`

```
    // for minimum_should_match parameter
    virtual u32 MatchCount() const = 0;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `max`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `methods`

```

    /* virtual methods */

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `minimum_should_match`

```

    // for minimum_should_match parameter
    virtual u32 MatchCount() const = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:doc_iterator;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## N

### `Name`

```
    virtual DocIteratorType GetType() const = 0;
    virtual std::string Name() const = 0;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Next`

```
    // Caller may invoke BlockMaxBM25Score() and BM25Score() after this routine.
    inline bool Next() {
        RowID target_doc_id = (doc_id_ == IN...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Note`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `naive`

```
    kAuto,    // choose between kNaive, kBatch, kBMW
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and te...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `node`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `nodes`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `number`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `numeric_limits`

```
    float threshold_ = 0.0f;
    float bm25_score_upper_bound_ = std::numeric_limits<float>::max();
    DocIteratorEstimateIterateCost estimate_iterat...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `one`

```

    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `only`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `operator`

```
    u32 estimate_cost_ = 0;
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `ostream`

```
    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const = ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## P

### `PrintTree`

```
    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const = ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `parameter`

```

    // for minimum_should_match parameter
    virtual u32 MatchCount() const = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `prefix`

```
    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const = ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `previous`

```

    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `print`

```

    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const =...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `priority_`

```
export struct DocIteratorEstimateIterateCost {
    u32 priority_ = 0;
    u32 estimate_cost_ = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `protected`

```

protected:
    RowID doc_id_{INVALID_ROWID};
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `public`

```
export class DocIterator {
public:
    DocIterator() {}
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## Q

### `query`

```

    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const =...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## R

### `RowID`

```

    RowID DocID() const { return doc_id_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `return`

```
        estimate_cost_ += (rhs.estimate_cost_ >> 3 * (priority_ - rhs.priority_));
        return *this;
    }
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `rhs`

```
    friend auto operator<=>(const DocIteratorEstimateIterateCost &, const DocIteratorEstimateIterateCost &) = default;
    auto &operator+=(DocIterato...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `routine`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## S

### `Score`

```
    kFilterIterator,
    kScoreThresholdIterator,
    kKeywordIterator,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `score`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `skip_list`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `std`

```
        if (priority_ < rhs.priority_) {
            std::swap(*this, rhs);
        }
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `string`

```
    virtual DocIteratorType GetType() const = 0;
    virtual std::string Name() const = 0;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `struct`

```

export struct DocIteratorEstimateIterateCost {
    u32 priority_ = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `sum_of_df`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `swap`

```
        if (priority_ < rhs.priority_) {
            std::swap(*this, rhs);
        }
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## T

### `Threshold`

```
    kFilterIterator,
    kScoreThresholdIterator,
    kKeywordIterator,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `target_doc_id`

```
    inline bool Next() {
        RowID target_doc_id = (doc_id_ == INVALID_ROWID) ? 0 : (doc_id_ + 1);
        return Next(target_doc_id);
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `term`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `tf_list`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `than`

```

    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `that`

```
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
    // Note that this routine decode skip_list and doc_lis...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `threshold`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `threshold_`

```

    inline float Threshold() const { return threshold_; }

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `top`

```
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    kBMW,     // use bmw if it ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `total_doc_num`

```
    kNaive,   // naive or
    kBatch,   // use batch_or if (sum_of_df > total_doc_num / 4) and term nodes under or node achieve a certain number
    k...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `tree`

```

    // print the query tree, for debugging
    virtual void PrintTree(std::ostream &os, const std::string &prefix = "", bool is_final = true) const =...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `true`

```
    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
   ...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `Update`

```

    // Update doc_id_ to one larger than previous one.
    // If has_blockmax is true, it ensures its BM25 score be larger than current threshold.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    virtual void UpdateScoreThreshold(float threshold) = 0;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `u32`

```
export struct DocIteratorEstimateIterateCost {
    u32 priority_ = 0;
    u32 estimate_cost_ = 0;
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `virtual`

```

    virtual ~DocIterator();

```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `void`

```

    virtual void UpdateScoreThreshold(float threshold) = 0;

```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
