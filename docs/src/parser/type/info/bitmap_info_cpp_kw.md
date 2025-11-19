# Keywords Index: bitmap_info.cpp

**Source:** `src/parser/type/info/bitmap_info.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `auto`

```

    auto *varchar_info_ptr = (BitmapInfo *)(&other);

```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `Bitmap`

```

std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `BitmapInfo`

```

std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `bitmap_info`

```

#include "bitmap_info.h"
#include "default_value.h"
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `bool`

```

bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `can`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `const`

```

bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## D

### `default_value`

```
#include "bitmap_info.h"
#include "default_value.h"
#include "parser_assert.h"
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## E

### `eight`

```
std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    Parse...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## F

### `false`

```
    if (other.type() != TypeInfoType::kBitmap)
        return false;

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `include`

```

#include "bitmap_info.h"
#include "default_value.h"
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `int64_t`

```

std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## J

### `json`

```

nlohmann::json BitmapInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `larger`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `length`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `length_limit`

```

    return this->length_limit_ == varchar_info_ptr->length_limit_;
}
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `length_limit_`

```

    return this->length_limit_ == varchar_info_ptr->length_limit_;
}
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `make_shared`

```
                 "Bitmap type length can't be less than 1 or larger than " + std::to_string(PARSER_MAX_BITMAP_SIZE_INTERNAL));
    return std::make_sh...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `nlohmann`

```

nlohmann::json BitmapInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `operator`

```

bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `other`

```

bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `PARSER_MAX_BITMAP_SIZE_INTERNAL`

```
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `ParserAssert`

```
std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    Parse...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `parser_assert`

```
#include "default_value.h"
#include "parser_assert.h"

```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `return`

```
                 "Bitmap type length can't be less than 1 or larger than " + std::to_string(PARSER_MAX_BITMAP_SIZE_INTERNAL));
    return std::make_sh...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `Serialize`

```

nlohmann::json BitmapInfo::Serialize() const {
    nlohmann::json res;
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `should`

```
std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    Parse...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `size`

```
std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    Parse...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## T

### `TypeInfo`

```

bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `TypeInfoType`

```
bool BitmapInfo::operator==(const TypeInfo &other) const {
    if (other.type() != TypeInfoType::kBitmap)
        return false;
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `than`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `times`

```
std::shared_ptr<BitmapInfo> BitmapInfo::Make(int64_t limit) {
    ParserAssert(limit % 8 == 0, "Bitmap size should be the times of eight.");
    Parse...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `to_string`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `type`

```
    ParserAssert(limit >= 1 && limit <= PARSER_MAX_BITMAP_SIZE_INTERNAL,
                 "Bitmap type length can't be less than 1 or larger than " + ...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `varchar_info_ptr`

```

    auto *varchar_info_ptr = (BitmapInfo *)(&other);

```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
