# Keywords Index: cast_table_impl.cpp

**Source:** `src/function/cast/cast_table_impl.cpp`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `arr`

```
CastTable::CastTable() {
    for (auto &arr : matrix_) {
        arr.fill(-1);
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `array`

```

    // From array to other type
    // From tuple to other type
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `auto`

```
CastTable::CastTable() {
    for (auto &arr : matrix_) {
        arr.fill(-1);
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `bfloat16`

```

    // From bfloat16 to other type
    matrix_[to_underlying_val(LogicalType::kBFloat16)][to_underlying_val(LogicalType::kBFloat16)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `big`

```

    // From big int to other type
    matrix_[to_underlying_val(LogicalType::kBigInt)][to_underlying_val(LogicalType::kBigInt)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `bitmap`

```

    // From bitmap to other type
    //    matrix_[kBitmap][kBitmap] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `blob`

```

    // From cast blob to other type
    //    matrix_[kBlob][kBlob] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `boolean`

```

    // From boolean to other type
    matrix_[to_underlying_val(LogicalType::kBoolean)][to_underlying_val(LogicalType::kBoolean)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `box`

```

    // From box to other type
    matrix_[to_underlying_val(LogicalType::kBox)][to_underlying_val(LogicalType::kBox)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `CastTable`

```

CastTable::CastTable() {
    for (auto &arr : matrix_) {
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `cast`

```

module infinity_core:cast_table.impl;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `cast_table`

```

module infinity_core:cast_table.impl;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `circle`

```

    // From circle to other type
    matrix_[to_underlying_val(LogicalType::kCircle)][to_underlying_val(LogicalType::kCircle)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `const`

```

i64 CastTable::GetCastCost(LogicalType from, LogicalType to) const { return matrix_[to_underlying_val(from)][to_underlying_val(to)]; }

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## D

### `date`

```

    // From date to other type
    matrix_[to_underlying_val(LogicalType::kDate)][to_underlying_val(LogicalType::kDate)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `datetime`

```

    // From datetime to other type
    matrix_[to_underlying_val(LogicalType::kDateTime)][to_underlying_val(LogicalType::kDateTime)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `decimal128`

```

    // From decimal128 to other type
    matrix_[to_underlying_val(LogicalType::kDecimal)][to_underlying_val(LogicalType::kDecimal)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `double`

```

    // From double to other type
    matrix_[to_underlying_val(LogicalType::kDouble)][to_underlying_val(LogicalType::kDouble)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_type;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `embedding_type`

```
import logical_type;
import embedding_type;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## F

### `From`

```

    // From boolean to other type
    matrix_[to_underlying_val(LogicalType::kBoolean)][to_underlying_val(LogicalType::kBoolean)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `fill`

```
    for (auto &arr : matrix_) {
        arr.fill(-1);
    }
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `float`

```

    // From float16 to other type
    matrix_[to_underlying_val(LogicalType::kFloat16)][to_underlying_val(LogicalType::kFloat16)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `float16`

```

    // From float16 to other type
    matrix_[to_underlying_val(LogicalType::kFloat16)][to_underlying_val(LogicalType::kFloat16)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `from`

```

i64 CastTable::GetCastCost(LogicalType from, LogicalType to) const { return matrix_[to_underlying_val(from)][to_underlying_val(to)]; }

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## G

### `GetCastCost`

```

i64 CastTable::GetCastCost(LogicalType from, LogicalType to) const { return matrix_[to_underlying_val(from)][to_underlying_val(to)]; }

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `huge`

```

    // From huge int to other type
    matrix_[to_underlying_val(LogicalType::kHugeInt)][to_underlying_val(LogicalType::kHugeInt)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `i64`

```

i64 CastTable::GetCastCost(LogicalType from, LogicalType to) const { return matrix_[to_underlying_val(from)][to_underlying_val(to)]; }

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `import`

```

import :cast_table;
import :cast_table;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cast_table.impl;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cast_table.impl;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `int`

```

    // From tinyint to other type
    matrix_[to_underlying_val(LogicalType::kTinyInt)][to_underlying_val(LogicalType::kTinyInt)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `integer`

```

    // From integer to other type
    matrix_[to_underlying_val(LogicalType::kInteger)][to_underlying_val(LogicalType::kInteger)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `interval`

```

    // From interval to other type
    matrix_[to_underlying_val(LogicalType::kInterval)][to_underlying_val(LogicalType::kInterval)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `LogicalType`

```
    // From boolean to other type
    matrix_[to_underlying_val(LogicalType::kBoolean)][to_underlying_val(LogicalType::kBoolean)] = 0;
    matrix_[to_...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `line`

```

    // From line to other type
    matrix_[to_underlying_val(LogicalType::kLine)][to_underlying_val(LogicalType::kLine)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import embedding_type;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## M

### `matrix_`

```
CastTable::CastTable() {
    for (auto &arr : matrix_) {
        arr.fill(-1);
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `module`

```

module infinity_core:cast_table.impl;

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `null`

```

    // From null to other type
    matrix_[to_underlying_val(LogicalType::kNull)][to_underlying_val(LogicalType::kNull)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `other`

```

    // From boolean to other type
    matrix_[to_underlying_val(LogicalType::kBoolean)][to_underlying_val(LogicalType::kBoolean)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## P

### `path`

```

    // From path to other type
    //    matrix_[kPath][kPath] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `point`

```

    // From point to other type
    matrix_[to_underlying_val(LogicalType::kPoint)][to_underlying_val(LogicalType::kPoint)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `polygon`

```

    // From polygon to other type
    //    matrix_[kPolygon][kPolygon] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `return`

```

i64 CastTable::GetCastCost(LogicalType from, LogicalType to) const { return matrix_[to_underlying_val(from)][to_underlying_val(to)]; }

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `row_id`

```

    // From row_id to other type
    matrix_[to_underlying_val(LogicalType::kRowID)][to_underlying_val(LogicalType::kRowID)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `segment`

```

    // From line segment to other type
    matrix_[to_underlying_val(LogicalType::kLineSeg)][to_underlying_val(LogicalType::kLineSeg)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `smallint`

```

    // From smallint to other type
    matrix_[to_underlying_val(LogicalType::kSmallInt)][to_underlying_val(LogicalType::kSmallInt)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `sparse`

```

    // From sparse to other type
    matrix_[to_underlying_val(LogicalType::kSparse)][to_underlying_val(LogicalType::kSparse)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `time`

```

    // From time to other type
    matrix_[to_underlying_val(LogicalType::kTime)][to_underlying_val(LogicalType::kTime)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `timestamp`

```

    // From timestamp to other type
    matrix_[to_underlying_val(LogicalType::kTimestamp)][to_underlying_val(LogicalType::kTimestamp)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `tinyint`

```

    // From tinyint to other type
    matrix_[to_underlying_val(LogicalType::kTinyInt)][to_underlying_val(LogicalType::kTinyInt)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `to_underlying_val`

```
    // From boolean to other type
    matrix_[to_underlying_val(LogicalType::kBoolean)][to_underlying_val(LogicalType::kBoolean)] = 0;
    matrix_[to_...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `tuple`

```
    // From array to other type
    // From tuple to other type

```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `type`

```

import logical_type;
import embedding_type;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `uuid`

```

    // From uuid to other type
    matrix_[to_underlying_val(LogicalType::kUuid)][to_underlying_val(LogicalType::kUuid)] = 0;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `varchar`

```

    // From varchar to other type
    matrix_[to_underlying_val(LogicalType::kVarchar)][to_underlying_val(LogicalType::kNull)] = 2;
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_table_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
