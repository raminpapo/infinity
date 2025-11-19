# Keywords Index: index_full_text.cppm

**Source:** `src/storage/definition/index_full_text.cppm`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `analyzer`

```
                  std::vector<std::string> column_names,
                  const std::string &analyzer,
                  optionflag_t flag = OPTION_F...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `analyzer_`

```
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_name, index_comment, file_name, std::move(colum...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `BaseTableRef`

```
public:
    static void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `BuildOtherParamsString`

```

    virtual std::string BuildOtherParamsString() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `base_table_ref`

```
import :index_base;
import :base_table_ref;
import :index_defines;
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `bool`

```

    bool operator==(const IndexFullText &other) const;

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `char`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `class`

```

export class IndexFullText final : public IndexBase {
public:
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `column_name`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `column_names`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `const`

```
                                           std::shared_ptr<std::string> index_comment,
                                           const std::string &f...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `create_index_info`

```

import create_index_info;
import statement_common;
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## D

### `Deserialize`

```

    static std::shared_ptr<IndexFullText> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `default`

```

    ~IndexFullText() final = default;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `export`

```

export module infinity_core:index_full_text;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## F

### `FlagIsRealtime`

```

    bool IsRealtime() const { return FlagIsRealtime(flag_); }

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `file_name`

```
                                           std::shared_ptr<std::string> index_comment,
                                           const std::string &f...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `final`

```

export class IndexFullText final : public IndexBase {
public:
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `flag`

```
                  const std::string &analyzer,
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `flag_`

```
                  const std::string &analyzer,
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## G

### `GetSizeInBytes`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `IndexBase`

```

export class IndexFullText final : public IndexBase {
public:
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `IndexFullText`

```

export class IndexFullText final : public IndexBase {
public:
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `IndexType`

```
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_name, index_comment, file_name, std::move(colum...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `InitParameter`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `IsRealtime`

```

    bool IsRealtime() const { return FlagIsRealtime(flag_); }

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `i32`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `import`

```

import :index_base;
import :index_base;
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_base`

```

import :index_base;
import :index_base;
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_comment`

```
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::st...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_def_str`

```

    static std::shared_ptr<IndexFullText> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_defines`

```
import :base_table_ref;
import :index_defines;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_full_text`

```

export module infinity_core:index_full_text;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_name`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `index_param_list`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_full_text;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_full_text;

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## J

### `json`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `maxbytes`

```

    static std::shared_ptr<IndexBase> ReadAdv(char *&ptr, i32 maxbytes);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `module`

```

export module infinity_core:index_full_text;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `move`

```
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_name, index_comment, file_name, std::move(colum...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `nlohmann`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## O

### `OPTION_FLAG_ALL`

```
                  const std::string &analyzer,
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `operator`

```

    bool operator==(const IndexFullText &other) const;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `optionflag_t`

```
                  const std::string &analyzer,
                  optionflag_t flag = OPTION_FLAG_ALL)
        : IndexBase(IndexType::kFullText, index_...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `other`

```

    bool operator==(const IndexFullText &other) const;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `override`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `ptr`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `public`

```

export class IndexFullText final : public IndexBase {
public:
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## R

### `ReadAdv`

```

    static std::shared_ptr<IndexBase> ReadAdv(char *&ptr, i32 maxbytes);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `return`

```

    bool IsRealtime() const { return FlagIsRealtime(flag_); }

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `Serialize`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `statement_common`

```
import create_index_info;
import statement_common;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `std`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `string`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `string_view`

```

    static std::shared_ptr<IndexFullText> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## T

### `ToString`

```

    virtual std::string ToString() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## V

### `ValidateColumnDataType`

```
public:
    static void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `vector`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `virtual`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `void`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `WriteAdv`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_full_text_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_full_text_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
