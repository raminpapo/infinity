# Keywords Index: filter_value_type_classification.cppm

**Source:** `src/storage/fast_rough_filter/filter_value_type_classification.cppm`
**Total Keywords:** 120

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `AddTypeList`

```
template <typename L1, typename L2, typename... L>
struct AddTypeListT {
    using Type = typename AddTypeListT<L1, typename AddTypeListT<L2, L...>::T...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `AddTypeListT`

```
template <typename L1, typename L2, typename... L>
struct AddTypeListT {
    using Type = typename AddTypeListT<L1, typename AddTypeListT<L2, L...>::T...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Arg1`

```

template <typename... Arg1, typename... Arg2>
struct AddTypeListT<TypeList<Arg1...>, TypeList<Arg2...>> {
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Arg2`

```

template <typename... Arg1, typename... Arg2>
struct AddTypeListT<TypeList<Arg1...>, TypeList<Arg2...>> {
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Args`

```

export template <typename... Args>
struct TypeList;
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `BigIntT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `BooleanT`

```

using TypeListOnlyProbabilisticFilterAcceptedTypes = TypeList<BooleanT, DecimalT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `bool`

```
struct IsAnyOfListT<T, TypeList<Args...>> {
    static constexpr bool value = IsAnyOf<T, Args...>;
};
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `CanBuildBloomFilter`

```
export template <typename T>
concept CanBuildBloomFilter = IsAnyOfList<T, typeListProbabilisticFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `CanBuildMinMaxFilter`

```
export template <typename T>
concept CanBuildMinMaxFilterAndBloomFilter = IsAnyOfList<T, TypeListProbabilisticAndMinMaxFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `CanBuildMinMaxFilterAndBloomFilter`

```
export template <typename T>
concept CanBuildMinMaxFilterAndBloomFilter = IsAnyOfList<T, TypeListProbabilisticAndMinMaxFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `CanOnlyBuildBloomFilter`

```
export template <typename T>
concept CanOnlyBuildBloomFilter = IsAnyOfList<T, TypeListOnlyProbabilisticFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `CanOnlyBuildMinMaxFilter`

```
export template <typename T>
concept CanOnlyBuildMinMaxFilter = IsAnyOfList<T, TypeListOnlyMinMaxFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `class`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `column_vector`

```

import :column_vector;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `concept`

```
template <typename T, typename L>
concept IsAnyOfList = IsAnyOfListT<T, L>::value;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `constexpr`

```
struct IsAnyOfListT<T, TypeList<Args...>> {
    static constexpr bool value = IsAnyOf<T, Args...>;
};
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## D

### `DateT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `DateTimeT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `DecimalT`

```

using TypeListOnlyProbabilisticFilterAcceptedTypes = TypeList<BooleanT, DecimalT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `DoubleT`

```

using TypeListOnlyMinMaxFilterAcceptedTypes = TypeList<FloatT, DoubleT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `deduction`

```

// explicit deduction guide
export template <class... Fs>
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `explicit`

```

// explicit deduction guide
export template <class... Fs>
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `export`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## F

### `FloatT`

```

using TypeListOnlyMinMaxFilterAcceptedTypes = TypeList<FloatT, DoubleT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `filter_value_type_classification`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `guide`

```

// explicit deduction guide
export template <class... Fs>
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## H

### `HugeIntT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IntegerT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsAnyOf`

```
template <typename T, typename U>
struct IsAnyOfListT;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsAnyOfList`

```
template <typename T, typename U>
struct IsAnyOfListT;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsAnyOfListT`

```
template <typename T, typename U>
struct IsAnyOfListT;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsMinMaxFilterAcceptedTypes`

```
export template <typename T>
concept IsMinMaxFilterAcceptedTypes = IsAnyOfList<T, TypeListMinMaxFilterAcceptedTypes>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsMinMaxInnerValUnchanged`

```
export template <typename T>
concept IsMinMaxInnerValUnchanged = IsAnyOfList<T, TypeListMinMaxInnerValUnchanged>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `IsVarchar`

```

using TypeListIsVarchar = TypeList<VarcharT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `import`

```

import :column_vector;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `infinity`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## M

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `module`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## O

### `Overload`

```
export template <class... Fs>
struct Overload : Fs... {
    using Fs::operator()...;
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `operator`

```
struct Overload : Fs... {
    using Fs::operator()...;
};
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `SmallIntT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `static`

```
struct IsAnyOfListT<T, TypeList<Args...>> {
    static constexpr bool value = IsAnyOf<T, Args...>;
};
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `std`

```

// for std::visit
export template <class... Fs>
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `struct`

```
export template <class... Fs>
struct Overload : Fs... {
    using Fs::operator()...;
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## T

### `TimeT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TimestampT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TinyIntT`

```
using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, Da...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Type`

```
export template <typename... Args>
struct TypeList;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeList`

```
export template <typename... Args>
struct TypeList;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListIsVarchar`

```

using TypeListIsVarchar = TypeList<VarcharT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListMinMaxFilterAcceptedTypes`

```

export using TypeListMinMaxFilterAcceptedTypes =
    AddTypeList<TypeListProbabilisticAndMinMaxFilterAcceptedTypes, TypeListOnlyMinMaxFilterAcceptedT...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListMinMaxInnerValUnchanged`

```

using TypeListMinMaxInnerValUnchanged =
    AddTypeList<TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar, TypeListOnlyMinMaxFilterAccep...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListOnlyMinMaxFilterAcceptedTypes`

```

using TypeListOnlyMinMaxFilterAcceptedTypes = TypeList<FloatT, DoubleT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListOnlyProbabilisticFilterAcceptedTypes`

```

using TypeListOnlyProbabilisticFilterAcceptedTypes = TypeList<BooleanT, DecimalT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListProbabilisticAndMinMaxFilterAcceptedTypes`

```

using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, D...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar`

```

using TypeListProbabilisticAndMinMaxFilterAcceptedTypesExceptVarchar =
    TypeList<TinyIntT, SmallIntT, IntegerT, BigIntT, HugeIntT, DateT, TimeT, D...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `template`

```
// for std::visit
export template <class... Fs>
struct Overload : Fs... {
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `typename`

```

export template <typename... Args>
struct TypeList;
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `using`

```
struct Overload : Fs... {
    using Fs::operator()...;
};
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## V

### `VarcharT`

```

using TypeListIsVarchar = TypeList<VarcharT>;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `value`

```

export module infinity_core:filter_value_type_classification;

```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `visit`

```

// for std::visit
export template <class... Fs>
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_value_type_classification_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
