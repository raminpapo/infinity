# Keywords Index: multi_doc_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/multi_doc_iterator_impl.cpp`
**Total Keywords:** 93

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `auto`

```
    {
        auto [level, cost] = GetEstimateIterateCost();
        os << " (estimate_iterate_cost: " << level << ", " << cost << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
    }
    os << " (bm25_score_upper_bound: " << BM25ScoreUpperBound() << ")";
    os << " (threshold: " << Threshold() << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `back`

```
    }
    children_.back()->PrintTree(os, next_prefix, true);
}
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound`

```
    }
    os << " (bm25_score_upper_bound: " << BM25ScoreUpperBound() << ")";
    os << " (threshold: " << Threshold() << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `bool`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `children`

```
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: " << children_.size() << ")";
    os << '\n';
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `children_`

```
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: " << children_.size() << ")";
    os << '\n';
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `const`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `cost`

```
    {
        auto [level, cost] = GetEstimateIterateCost();
        os << " (estimate_iterate_cost: " << level << ", " << cost << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `count`

```
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: " << children_.size() << ")";
    os << '\n';
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost`

```
        auto [level, cost] = GetEstimateIterateCost();
        os << " (estimate_iterate_cost: " << level << ", " << cost << ")";
    }
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## F

### `false`

```
    for (u32 i = 0; i + 1 < children_.size(); ++i) {
        children_[i]->PrintTree(os, next_prefix, false);
    }
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
    {
        auto [level, cost] = GetEstimateIterateCost();
        os << " (estimate_iterate_cost: " << level << ", " << cost << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `import`

```

import :multi_doc_iterator;
import :infinity_exception;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:multi_doc_iterator.impl;

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:multi_doc_iterator.impl;

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :multi_doc_iterator;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `is_final`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `level`

```
    {
        auto [level, cost] = GetEstimateIterateCost();
        os << " (estimate_iterate_cost: " << level << ", " << cost << ")";
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :multi_doc_iterator;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## M

### `MultiDocIterator`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `module`

```

module infinity_core:multi_doc_iterator.impl;

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```

module infinity_core:multi_doc_iterator.impl;

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## N

### `Name`

```
    os << (is_final ? "└──" : "├──");
    os << Name();
    {
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `next_prefix`

```
    os << '\n';
    std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    for (u32 i = 0; i + 1 < children_.size(); ++i) {
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `ostream`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## P

### `PrintTree`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `prefix`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `size`

```
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: " << children_.size() << ")";
    os << '\n';
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `string`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## T

### `Threshold`

```
    os << " (bm25_score_upper_bound: " << BM25ScoreUpperBound() << ")";
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `threshold`

```
    os << " (bm25_score_upper_bound: " << BM25ScoreUpperBound() << ")";
    os << " (threshold: " << Threshold() << ")";
    os << " (children count: ...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `true`

```
    }
    children_.back()->PrintTree(os, next_prefix, true);
}
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `u32`

```
    std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    for (u32 i = 0; i + 1 < children_.size(); ++i) {
        children_[i]->PrintT...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `void`

```

void MultiDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multi_doc_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
