# Keywords Index: score_threshold_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/score_threshold_iterator_impl.cpp`
**Total Keywords:** 92

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `bool`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `check`

```
        doc_id = query_iterator_->DocID();
        // check score
        if (Score() >= score_threshold_) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `const`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
        }
        doc_id = query_iterator_->DocID();
        // check score
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `doc_id_`

```
        if (!(query_iterator_->Next(doc_id))) {
            doc_id_ = INVALID_ROWID;
            return false;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `doc_iterator`

```
import :score_threshold_iterator;
import :doc_iterator;
import :index_defines;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## F

### `false`

```
            doc_id_ = INVALID_ROWID;
            return false;
        }
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
        if (!(query_iterator_->Next(doc_id))) {
            doc_id_ = INVALID_ROWID;
            return false;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `import`

```

import :score_threshold_iterator;
import :doc_iterator;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :doc_iterator;
import :index_defines;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `is_final`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `module`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `next_prefix`

```
    os << "ScoreThresholdIterator (score_threshold: " << score_threshold_ << ")\n";
    const std::string next_prefix = prefix + (is_final ? "    " : ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `ostream`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## P

### `PrintTree`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `prefix`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## Q

### `query_iterator_`

```
    while (true) {
        if (!(query_iterator_->Next(doc_id))) {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `return`

```
            doc_id_ = INVALID_ROWID;
            return false;
        }
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## S

### `Score`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `ScoreThresholdIterator`

```

bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `score`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `score_threshold`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `score_threshold_`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `score_threshold_iterator`

```

module infinity_core:score_threshold_iterator.impl;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `string`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `true`

```
bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
        if (!(query_iterator_->Next(doc_id))) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `void`

```

void ScoreThresholdIterator::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `while`

```
bool ScoreThresholdIterator::Next(RowID doc_id) {
    while (true) {
        if (!(query_iterator_->Next(doc_id))) {
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](score_threshold_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
