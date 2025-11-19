# Keywords Index: blockmax_leaf_iterator.cppm

**Source:** `src/storage/invertedindex/search/blockmax_leaf_iterator.cppm`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `after`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `BM25Score`

```

    virtual float BlockMaxBM25Score() = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `BlockLastDocID`

```

    virtual RowID BlockLastDocID() const = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `BlockMaxBM25Score`

```

    virtual float BlockMaxBM25Score() = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `BlockMaxLeafIterator`

```

export class BlockMaxLeafIterator : public DocIterator {
public:
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `BlockMinPossibleDocID`

```

    virtual RowID BlockMinPossibleDocID() const = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `block`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `blockmax_leaf_iterator`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `bool`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    virtual bool NextShallow(RowID doc_id) = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Caller`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `class`

```

export class BlockMaxLeafIterator : public DocIterator {
public:
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `column_length_io`

```
import :doc_iterator;
import :column_length_io;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `column_length_reader`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `const`

```

    virtual RowID BlockMinPossibleDocID() const = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `cursor`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## D

### `DocIterator`

```

export class BlockMaxLeafIterator : public DocIterator {
public:
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `decode`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `delta`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `doc_id`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `doc_id_`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `doc_iterator`

```

import :doc_iterator;
import :column_length_io;
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `doesn`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `ensure`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `exhausted`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## F

### `FullTextColumnLengthReader`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `false`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `float`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## G

### `given`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `InitBM25Info`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `import`

```

import :doc_iterator;
import :column_length_io;
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `invoke`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `iterator`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `its`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `last_doc_id`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## M

### `Move`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:blockmax_leaf_iterator;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## N

### `NextShallow`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    virtual bool NextShallow(RowID doc_id) = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `Note`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## O

### `Okapi_BM25`

```
public:
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `only`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `public`

```

export class BlockMaxLeafIterator : public DocIterator {
public:
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## R

### `Returns`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `RowID`

```

    virtual RowID BlockMinPossibleDocID() const = 0;

```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `ref`

```
public:
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `returns`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `routine`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `skip_list`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `std`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## T

### `than`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `that`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `true`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `unique_ptr`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `update`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `virtual`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `void`

```
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `when`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `wiki`

```
public:
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `wikipedia`

```
public:
    // ref: https://en.wikipedia.org/wiki/Okapi_BM25
    virtual void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](blockmax_leaf_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
