# Keywords Index: search_driver.cppm

**Source:** `src/storage/invertedindex/search/search_driver.cppm`
**Total Keywords:** 118

---


## A

### `AND`

```
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
    kOr,             // combine all terms with OR
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `AnalyzeAndBuildQueryNode`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Assumes`

```

    // used in SearchParser in ParseSingle. Assumes field and text are both unescaped.
    [[nodiscard]] std::unique_ptr<QueryNode>
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `all`

```
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
    kOr,             // combine all terms with OR
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `bool`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `both`

```

    // used in SearchParser in ParseSingle. Assumes field and text are both unescaped.
    [[nodiscard]] std::unique_ptr<QueryNode>
```

[↑ Back to docs](search_driver_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Conducting`

```
/**
 * Conducting the whole scanning and parsing.
 */
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `class`

```

export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `combine`

```
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
    kOr,             // combine all terms with OR
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `const`

```
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field,
      ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_cppm_docs.md)


## D

### `default_field`

```
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field,
      ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `default_field_`

```
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::kInfinitySyntax)
        : field2analyzer_{std::move...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `default_field_ptr`

```
    // used in ParseSingleWithFields and unit_test
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingle(const std::string &query, const std::strin...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `enum`

```

export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `export`

```

export module infinity_core:search_driver;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## F

### `FulltextQueryOperatorOption`

```

export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `field`

```
public:
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `field2analyzer`

```
public:
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `field2analyzer_`

```
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::kInfinitySyntax)
        : field2analyzer_{std::move...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `field_index`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `fields_str`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `from_quoted`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `import`

```

import :query_node;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `infinity`

```

export module infinity_core:search_driver;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:search_driver;

```

[↑ Back to docs](search_driver_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `long`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## M

### `map`

```
public:
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `module`

```

export module infinity_core:search_driver;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `move`

```
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::kInfinitySyntax)
        : field2analyzer_{std::move...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `nodiscard`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `nullptr`

```
    // used in ParseSingleWithFields and unit_test
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingle(const std::string &query, const std::strin...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `operator_option`

```
                 const std::string &default_field,
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::k...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `operator_option_`

```
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::kInfinitySyntax)
        : field2analyzer_{std::move...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `options`

```
    /**
     * parsing options
     */
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)


## P

### `ParseSingle`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `ParseSingleWithFields`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `PhysicalMatch`

```

    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &que...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `parser`

```
export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `parsing`

```
/**
 * Conducting the whole scanning and parsing.
 */
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `public`

```
export class SearchDriver {
public:
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
```

[↑ Back to docs](search_driver_cppm_docs.md)


## Q

### `QueryNode`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `query`

```

import :query_node;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `query_node`

```

import :query_node;

```

[↑ Back to docs](search_driver_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_cppm_docs.md)


## S

### `SearchDriver`

```
 */
export class SearchDriver {
public:
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `SearchParser`

```

    // used in SearchParser in ParseSingle. Assumes field and text are both unescaped.
    [[nodiscard]] std::unique_ptr<QueryNode>
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `scanning`

```
/**
 * Conducting the whole scanning and parsing.
 */
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `search_driver`

```

export module infinity_core:search_driver;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `slop`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `static`

```

    [[nodiscard]] static std::string Unescape(const std::string &text);

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](search_driver_cppm_docs.md)

### `string`

```
public:
    SearchDriver(std::map<std::string, std::map<std::string, std::string>> &&field2analyzer,
                 const std::string &default_field...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `syntax`

```
export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
```

[↑ Back to docs](search_driver_cppm_docs.md)


## T

### `terms`

```
    kInfinitySyntax, // use parser's syntax
    kAnd,            // combine all terms with AND
    kOr,             // combine all terms with OR
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `text`

```

export enum class FulltextQueryOperatorOption {
    kInfinitySyntax, // use parser's syntax
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## U

### `Unescape`

```
                 const FulltextQueryOperatorOption operator_option = FulltextQueryOperatorOption::kInfinitySyntax)
        : field2analyzer_{std::move...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `unescaped`

```

    // used in SearchParser in ParseSingle. Assumes field and text are both unescaped.
    [[nodiscard]] std::unique_ptr<QueryNode>
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `unique_ptr`

```
    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &quer...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `unit_test`

```

    // used in ParseSingleWithFields and unit_test
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingle(const std::string &query, const std::stri...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `unsigned`

```
    [[nodiscard]] std::unique_ptr<QueryNode>
    AnalyzeAndBuildQueryNode(const std::string &field_index, const std::string &text, bool from_quoted, u...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `used`

```

    // used in PhysicalMatch
    [[nodiscard]] std::unique_ptr<QueryNode> ParseSingleWithFields(const std::string &fields_str, const std::string &que...
```

[↑ Back to docs](search_driver_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `whole`

```
/**
 * Conducting the whole scanning and parsing.
 */
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
