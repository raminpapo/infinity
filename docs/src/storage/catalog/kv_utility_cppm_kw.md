# Keywords Index: kv_utility.cppm

**Source:** `src/storage/catalog/kv_utility.cppm`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `BlockID`

```

export std::vector<BlockID> GetTableSegmentBlocks(KVInstance *kv_instance,
                                                  const std::string &db_id...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `begin_ts`

```
                                                                const std::string &table_id_str,
                                                     ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `block_id`

```
                               SegmentID segment_id,
                               BlockID block_id,
                               TxnTimeStamp begi...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `char`

```

export std::string GetLastPartOfKey(const std::string &key, char delimiter = '|');

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `class`

```

class KVInstance;
class IndexBase;
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `commit_ts`

```
                                                                TxnTimeStamp begin_ts,
                                                               ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `const`

```
export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                             ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## D

### `db_id_str`

```
export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                             ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `delimiter`

```

export std::string GetLastPartOfKey(const std::string &key, char delimiter = '|');

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `export`

```

export module infinity_core:kv_utility;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## G

### `GetBlockRowCount`

```

export size_t GetBlockRowCount(KVInstance *kv_instance,
                               const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetLastPartOfKey`

```

export std::string GetLastPartOfKey(const std::string &key, char delimiter = '|');

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetSegmentRowCount`

```

export size_t GetSegmentRowCount(KVInstance *kv_instance,
                                 const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetTableIndexDef`

```

export std::shared_ptr<IndexBase> GetTableIndexDef(KVInstance *kv_instance,
                                                   const std::string &db_...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetTableIndexSegments`

```

export std::vector<SegmentID> GetTableIndexSegments(KVInstance *kv_instance,
                                                    const std::string &d...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetTableSegmentBlocks`

```

export std::vector<BlockID> GetTableSegmentBlocks(KVInstance *kv_instance,
                                                  const std::string &db_id...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetTableSegments`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `GetTimestampFromKey`

```

export u64 GetTimestampFromKey(const std::string &key);

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `IndexBase`

```
class KVInstance;
class IndexBase;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `index_id_str`

```
                                                    const std::string &table_id_str,
                                                    const std::st...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `infinity`

```

export module infinity_core:kv_utility;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:kv_utility;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](kv_utility_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class IndexBase;
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `key`

```

export std::string GetLastPartOfKey(const std::string &key, char delimiter = '|');

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `kv_instance`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `kv_utility`

```

export module infinity_core:kv_utility;

```

[↑ Back to docs](kv_utility_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_utility_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `module`

```

export module infinity_core:kv_utility;

```

[↑ Back to docs](kv_utility_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `SegmentID`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `segment_id`

```
                                                  const std::string &table_id_str,
                                                  SegmentID segment...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `shared_ptr`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `size_t`

```

export size_t GetBlockRowCount(KVInstance *kv_instance,
                               const std::string &db_id_str,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `std`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `string`

```
export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                             ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## T

### `TxnTimeStamp`

```
                                                                const std::string &table_id_str,
                                                     ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `table_id_str`

```
                                                                const std::string &db_id_str,
                                                        ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `u64`

```

export u64 GetTimestampFromKey(const std::string &key);

```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `vector`

```

export std::shared_ptr<std::vector<SegmentID>> GetTableSegments(KVInstance *kv_instance,
                                                            ...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_utility_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_utility_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
