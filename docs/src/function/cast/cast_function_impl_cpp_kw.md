# Keywords Index: cast_function_impl.cpp

**Source:** `src/function/cast/cast_function_impl.cpp`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `Attempt`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `array_cast`

```
import :tensor_cast;
import :tensor_array_cast;
import :multi_vector_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BFloat16T`

```
        case LogicalType::kBFloat16: {
            return BindFloatCast<BFloat16T>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return BindIntegerCast<BigIntT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindArrayCast`

```
        case LogicalType::kArray: {
            return BindArrayCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindBoolCast`

```
        case LogicalType::kBoolean: {
            return BindBoolCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindEmbeddingCast`

```
        case LogicalType::kEmbedding: {
            return BindEmbeddingCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindEmptyArrayCast`

```
        case LogicalType::kEmptyArray: {
            return BindEmptyArrayCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindFloatCast`

```
        case LogicalType::kFloat16: {
            return BindFloatCast<Float16T>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindIntegerCast`

```
        case LogicalType::kTinyInt: {
            return BindIntegerCast<TinyIntT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindMultiVectorCast`

```
        case LogicalType::kMultiVector: {
            return BindMultiVectorCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindSparseCast`

```
        case LogicalType::kSparse: {
            return BindSparseCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindTensorArrayCast`

```
        case LogicalType::kTensorArray: {
            return BindTensorArrayCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindTensorCast`

```
        case LogicalType::kTensor: {
            return BindTensorCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BindVarcharCast`

```
        case LogicalType::kVarchar: {
            return BindVarcharCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `BoundCastFunc`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `bool_cast`

```
import :bound_cast_func;
import :bool_cast;
import :integer_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `bound_cast_func`

```
import :infinity_exception;
import :bound_cast_func;
import :bool_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `break`

```
            UnrecoverableError(fmt::format("Can't cast from {} to {}", source.ToString(), target.ToString()));
            break;
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `Can`

```
        case LogicalType::kInvalid: {
            UnrecoverableError(fmt::format("Can't cast from {} to {}", source.ToString(), target.ToString()));
 ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `CastFunction`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `case`

```
    switch (source.type()) {
        case LogicalType::kBoolean: {
            return BindBoolCast(source, target);
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `cast`

```

module infinity_core:cast_function.impl;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `cast_function`

```

module infinity_core:cast_function.impl;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `const`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## D

### `DataType`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `DoubleT`

```
        case LogicalType::kDouble: {
            return BindFloatCast<DoubleT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `embedding_cast`

```
import :float_cast;
import :embedding_cast;
import :varchar_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `empty_array_cast`

```
import :multi_vector_cast;
import :empty_array_cast;
import :array_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## F

### `Float16T`

```
        case LogicalType::kFloat16: {
            return BindFloatCast<Float16T>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `FloatT`

```
        case LogicalType::kFloat: {
            return BindFloatCast<FloatT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `float_cast`

```
import :integer_cast;
import :float_cast;
import :embedding_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `fmt`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `format`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `from`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## G

### `GetBoundFunc`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## H

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return BindIntegerCast<HugeIntT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return BindIntegerCast<IntegerT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `import`

```

import :cast_function;
import :infinity_exception;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:cast_function.impl;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:cast_function.impl;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `infinity_exception`

```
import :cast_function;
import :infinity_exception;
import :bound_cast_func;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `integer_cast`

```
import :bool_cast;
import :integer_cast;
import :float_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `LogicalType`

```
    switch (source.type()) {
        case LogicalType::kBoolean: {
            return BindBoolCast(source, target);
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `module`

```

module infinity_core:cast_function.impl;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `multi_vector_cast`

```
import :tensor_array_cast;
import :multi_vector_cast;
import :empty_array_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `return`

```
        case LogicalType::kBoolean: {
            return BindBoolCast(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return BindIntegerCast<SmallIntT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `source`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `sparse_cast`

```
import :array_cast;
import :sparse_cast;

```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `switch`

```

    switch (source.type()) {
        case LogicalType::kBoolean: {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## T

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return BindIntegerCast<TinyIntT>(source, target);
        }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `ToString`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `target`

```

BoundCastFunc CastFunction::GetBoundFunc(const DataType &source, const DataType &target) {
    if (source == target) {
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `tensor_array_cast`

```
import :tensor_cast;
import :tensor_array_cast;
import :multi_vector_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `tensor_cast`

```
import :varchar_cast;
import :tensor_cast;
import :tensor_array_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (source == target) {
        UnrecoverableError(fmt::format("Attempt to cast from {} to {}", source.ToString(), target.ToString()));
    }
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `varchar_cast`

```
import :embedding_cast;
import :varchar_cast;
import :tensor_cast;
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cast_function_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
