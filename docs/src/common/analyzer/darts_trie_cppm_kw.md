# Keywords Index: darts_trie.cppm

**Source:** `src/common/analyzer/darts_trie.cppm`
**Total Keywords:** 116

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Add`

```

    void Add(const std::string &key, const int &value);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Build`

```

    void Build();

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `bool`

```

    bool HasKeysWithPrefix(std::string_view key) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `buffer_`

```
    std::unique_ptr<DartsCore> darts_;
    std::vector<DartsTuple> buffer_;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `char`

```

    const char *GetPOS(i32 index) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `class`

```

export class POSTable {
public:
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `const`

```
public:
    POSTable(const std::string &path);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## D

### `DartsCore`

```

export using DartsCore = DoubleArrayImpl<void, void, int, void>;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `DartsTrie`

```

export class DartsTrie {
    std::unique_ptr<DartsCore> darts_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `DartsTuple`

```

export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `DoubleArrayImpl`

```

export using DartsCore = DoubleArrayImpl<void, void, int, void>;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `darts`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `darts_`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `darts_trie`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `default`

```

    ~POSTable() = default;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `export`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `file_`

```
private:
    std::string file_;
    i32 table_size_{0};
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `file_name`

```

    void Load(const std::string &file_name);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## G

### `Get`

```

    const char *GetPOS(i32 index) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `GetPOS`

```

    const char *GetPOS(i32 index) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `GetPOSIndex`

```

    i32 GetPOSIndex(const std::string &tag) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## H

### `HasKeysWithPrefix`

```

    bool HasKeysWithPrefix(std::string_view key) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `i32`

```

    const char *GetPOS(i32 index) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `import`

```

import :darts;
import :status;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `index`

```

    const char *GetPOS(i32 index) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `infinity`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:darts_trie;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `infinity_type`

```
import :status;
import :infinity_type;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `int`

```

export using DartsCore = DoubleArrayImpl<void, void, int, void>;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `key`

```
export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
    std::string key_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `key_`

```
export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
    std::string key_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `key_pos`

```

    int Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, std::size_t length) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Load`

```

    Status Load();

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `length`

```

    int Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, std::size_t length) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## M

### `map`

```
    std::vector<std::string> pos_vec_;
    std::map<std::string, i32> pos_map_;
};
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `node_pos`

```

    int Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, std::size_t length) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## P

### `POSTable`

```

export class POSTable {
public:
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `path`

```
public:
    POSTable(const std::string &path);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `pos_map_`

```
    std::vector<std::string> pos_vec_;
    std::map<std::string, i32> pos_map_;
};
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `pos_vec_`

```
    i32 table_size_{0};
    std::vector<std::string> pos_vec_;
    std::map<std::string, i32> pos_map_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `private`

```

private:
    std::string file_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `public`

```
export class POSTable {
public:
    POSTable(const std::string &path);
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## S

### `Save`

```

    void Save(const std::string &file_name);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `size_t`

```

    int Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, std::size_t length) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `status`

```
import :darts;
import :status;
import :infinity_type;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `string`

```
public:
    POSTable(const std::string &path);

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `string_view`

```

    bool HasKeysWithPrefix(std::string_view key) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `struct`

```

export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## T

### `Traverse`

```

    int Traverse(const char *key, std::size_t &node_pos, std::size_t &key_pos, std::size_t length) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `table_size_`

```
    std::string file_;
    i32 table_size_{0};
    std::vector<std::string> pos_vec_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `tag`

```

    i32 GetPOSIndex(const std::string &tag) const;

```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `unique_ptr`

```
export class DartsTrie {
    std::unique_ptr<DartsCore> darts_;
    std::vector<DartsTuple> buffer_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `using`

```

export using DartsCore = DoubleArrayImpl<void, void, int, void>;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `value`

```
export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
    std::string key_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `value_`

```
export struct DartsTuple {
    DartsTuple(const std::string &k, const int &v) : key_(k), value_(v) {}
    std::string key_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `vector`

```
    i32 table_size_{0};
    std::vector<std::string> pos_vec_;
    std::map<std::string, i32> pos_map_;
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `void`

```

export using DartsCore = DoubleArrayImpl<void, void, int, void>;

```

[↑ Back to docs](darts_trie_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](darts_trie_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](darts_trie_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
