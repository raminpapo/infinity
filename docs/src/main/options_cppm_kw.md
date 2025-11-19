# Keywords Index: options.cppm

**Source:** `src/main/options.cppm`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `AddOption`

```
    GlobalOptions();
    Status AddOption(std::unique_ptr<BaseOption> option);
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) co...
```

[↑ Back to docs](options_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](options_cppm_docs.md)

### `BaseOption`

```

export enum class BaseOptionDataType {
    kInteger,
```

[↑ Back to docs](options_cppm_docs.md)

### `BaseOptionDataType`

```

export enum class BaseOptionDataType {
    kInteger,
```

[↑ Back to docs](options_cppm_docs.md)

### `BooleanOption`

```

export struct BooleanOption : public BaseOption {
    explicit BooleanOption(std::string_view name, bool default_value)
```

[↑ Back to docs](options_cppm_docs.md)

### `bool`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)

### `break`

```
            flush_str = "FlushAtOnce";
            break;
        }
```

[↑ Back to docs](options_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)

### `case`

```
    switch (flush_option_type) {
        case FlushOptionType::kFlushAtOnce: {
            flush_str = "FlushAtOnce";
```

[↑ Back to docs](options_cppm_docs.md)

### `class`

```

export enum class BaseOptionDataType {
    kInteger,
```

[↑ Back to docs](options_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `config`

```
export enum class GlobalOptionIndex : i8 {
    // System config
    kVersion = 0,
```

[↑ Back to docs](options_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_cppm_docs.md)


## D

### `data_type`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `data_type_`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `default`

```
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type) {}
    virtual ~BaseOptio...
```

[↑ Back to docs](options_cppm_docs.md)

### `default_value`

```
export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_boun...
```

[↑ Back to docs](options_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](options_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `enum`

```

export enum class BaseOptionDataType {
    kInteger,
```

[↑ Back to docs](options_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `explicit`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `export`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)


## F

### `FloatOption`

```

export struct FloatOption : public BaseOption {
    explicit FloatOption(std::string_view name, f64 default_value, f64 upper_bound, f64 lower_bound)
```

[↑ Back to docs](options_cppm_docs.md)

### `FlushAtOnce`

```
export enum class FlushOptionType {
    kFlushAtOnce,
    kOnlyWrite,
```

[↑ Back to docs](options_cppm_docs.md)

### `FlushOption`

```

export enum class FlushOptionType {
    kFlushAtOnce,
```

[↑ Back to docs](options_cppm_docs.md)

### `FlushOptionType`

```

export enum class FlushOptionType {
    kFlushAtOnce,
```

[↑ Back to docs](options_cppm_docs.md)

### `FlushOptionTypeToString`

```

export std::string FlushOptionTypeToString(FlushOptionType flush_option_type) {
    std::string flush_str;
```

[↑ Back to docs](options_cppm_docs.md)

### `FlushPerSecond`

```
    kOnlyWrite,
    kFlushPerSecond,
};
```

[↑ Back to docs](options_cppm_docs.md)

### `f64`

```
export struct FloatOption : public BaseOption {
    explicit FloatOption(std::string_view name, f64 default_value, f64 upper_bound, f64 lower_bound)
 ...
```

[↑ Back to docs](options_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `flush_option_type`

```

export std::string FlushOptionTypeToString(FlushOptionType flush_option_type) {
    std::string flush_str;
```

[↑ Back to docs](options_cppm_docs.md)

### `flush_str`

```
export std::string FlushOptionTypeToString(FlushOptionType flush_option_type) {
    std::string flush_str;
    switch (flush_option_type) {
```

[↑ Back to docs](options_cppm_docs.md)

### `flush_type`

```
export struct FlushOption : public BaseOption {
    explicit FlushOption(std::string_view name, FlushOptionType flush_type)
        : BaseOption(std::...
```

[↑ Back to docs](options_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)


## G

### `GetBoolValue`

```
    i64 GetIntegerValue(GlobalOptionIndex option_index);
    bool GetBoolValue(GlobalOptionIndex option_index);

```

[↑ Back to docs](options_cppm_docs.md)

### `GetIntegerValue`

```
    std::string GetStringValue(GlobalOptionIndex option_index);
    i64 GetIntegerValue(GlobalOptionIndex option_index);
    bool GetBoolValue(GlobalO...
```

[↑ Back to docs](options_cppm_docs.md)

### `GetOptionByIndex`

```
    std::tuple<BaseOption *, Status> GetOptionByName(const std::string &option_name);
    BaseOption *GetOptionByIndex(GlobalOptionIndex option_index)...
```

[↑ Back to docs](options_cppm_docs.md)

### `GetOptionByName`

```
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) const;
    std::tuple<BaseOption *, Status> GetOptionByName(const std::string &op...
```

[↑ Back to docs](options_cppm_docs.md)

### `GetOptionIndex`

```
    Status AddOption(std::unique_ptr<BaseOption> option);
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) const;
    std::tuple<B...
```

[↑ Back to docs](options_cppm_docs.md)

### `GetStringValue`

```

    std::string GetStringValue(GlobalOptionIndex option_index);
    i64 GetIntegerValue(GlobalOptionIndex option_index);
```

[↑ Back to docs](options_cppm_docs.md)

### `GlobalOptionIndex`

```

export enum class GlobalOptionIndex : i8 {
    // System config
```

[↑ Back to docs](options_cppm_docs.md)

### `GlobalOptions`

```

export struct GlobalOptions {
    GlobalOptions();
```

[↑ Back to docs](options_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)

### `IntegerOption`

```

export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_bou...
```

[↑ Back to docs](options_cppm_docs.md)

### `i64`

```
export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_boun...
```

[↑ Back to docs](options_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](options_cppm_docs.md)

### `infinity`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `LogLevel`

```
    kBoolean,
    kLogLevel,
    kFlush,
```

[↑ Back to docs](options_cppm_docs.md)

### `LogLevelOption`

```

export struct LogLevelOption : public BaseOption {
    explicit LogLevelOption(std::string_view name, LogLevel log_level)
```

[↑ Back to docs](options_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](options_cppm_docs.md)

### `log_level`

```
export struct LogLevelOption : public BaseOption {
    explicit LogLevelOption(std::string_view name, LogLevel log_level)
        : BaseOption(std::mo...
```

[↑ Back to docs](options_cppm_docs.md)

### `lower_bound`

```
export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_boun...
```

[↑ Back to docs](options_cppm_docs.md)

### `lower_bound_`

```
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_bound)
        : BaseOption(std::move(name), BaseOptio...
```

[↑ Back to docs](options_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `module`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `move`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](options_cppm_docs.md)

### `name2index_`

```
    std::vector<std::unique_ptr<BaseOption>> options_;
    std::unordered_map<std::string, GlobalOptionIndex> name2index_;
};
```

[↑ Back to docs](options_cppm_docs.md)

### `name_`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](options_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)


## O

### `OnlyWrite`

```
    kFlushAtOnce,
    kOnlyWrite,
    kFlushPerSecond,
```

[↑ Back to docs](options_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_cppm_docs.md)

### `option`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `option_index`

```
    std::tuple<BaseOption *, Status> GetOptionByName(const std::string &option_name);
    BaseOption *GetOptionByIndex(GlobalOptionIndex option_index)...
```

[↑ Back to docs](options_cppm_docs.md)

### `option_name`

```
    Status AddOption(std::unique_ptr<BaseOption> option);
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) const;
    std::tuple<B...
```

[↑ Back to docs](options_cppm_docs.md)

### `options`

```

export module infinity_core:options;

```

[↑ Back to docs](options_cppm_docs.md)

### `options_`

```

    std::vector<std::unique_ptr<BaseOption>> options_;
    std::unordered_map<std::string, GlobalOptionIndex> name2index_;
```

[↑ Back to docs](options_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)

### `public`

```

export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_bou...
```

[↑ Back to docs](options_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](options_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)

### `Status`

```
    GlobalOptions();
    Status AddOption(std::unique_ptr<BaseOption> option);
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) co...
```

[↑ Back to docs](options_cppm_docs.md)

### `StringOption`

```

export struct StringOption : public BaseOption {
    explicit StringOption(std::string_view name, std::string_view default_value)
```

[↑ Back to docs](options_cppm_docs.md)

### `System`

```
export enum class GlobalOptionIndex : i8 {
    // System config
    kVersion = 0,
```

[↑ Back to docs](options_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](options_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](options_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](options_cppm_docs.md)

### `string`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `string_view`

```
export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type...
```

[↑ Back to docs](options_cppm_docs.md)

### `struct`

```

export struct BaseOption {
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_typ...
```

[↑ Back to docs](options_cppm_docs.md)

### `switch`

```
    std::string flush_str;
    switch (flush_option_type) {
        case FlushOptionType::kFlushAtOnce: {
```

[↑ Back to docs](options_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](options_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `tuple`

```
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) const;
    std::tuple<BaseOption *, Status> GetOptionByName(const std::string &op...
```

[↑ Back to docs](options_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `unique_ptr`

```
    GlobalOptions();
    Status AddOption(std::unique_ptr<BaseOption> option);
    GlobalOptionIndex GetOptionIndex(const std::string &option_name) co...
```

[↑ Back to docs](options_cppm_docs.md)

### `unordered_map`

```
    std::vector<std::unique_ptr<BaseOption>> options_;
    std::unordered_map<std::string, GlobalOptionIndex> name2index_;
};
```

[↑ Back to docs](options_cppm_docs.md)

### `upper_bound`

```
export struct IntegerOption : public BaseOption {
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_boun...
```

[↑ Back to docs](options_cppm_docs.md)

### `upper_bound_`

```
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_bound)
        : BaseOption(std::move(name), BaseOptio...
```

[↑ Back to docs](options_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)


## V

### `Validate`

```

    [[nodiscard]] inline bool Validate() const { return value_ >= lower_bound_ && value_ <= upper_bound_; }

```

[↑ Back to docs](options_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](options_cppm_docs.md)

### `value_`

```
    explicit IntegerOption(std::string_view name, i64 default_value, i64 upper_bound, i64 lower_bound)
        : BaseOption(std::move(name), BaseOptio...
```

[↑ Back to docs](options_cppm_docs.md)

### `vector`

```

    std::vector<std::unique_ptr<BaseOption>> options_;
    std::unordered_map<std::string, GlobalOptionIndex> name2index_;
```

[↑ Back to docs](options_cppm_docs.md)

### `virtual`

```
    explicit BaseOption(std::string_view name, BaseOptionDataType data_type) : name_(std::move(name)), data_type_(data_type) {}
    virtual ~BaseOptio...
```

[↑ Back to docs](options_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](options_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](options_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](options_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](options_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](options_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
