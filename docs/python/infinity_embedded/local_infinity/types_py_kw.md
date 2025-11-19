# Keywords Index: types.py

**Source:** `python/infinity_embedded/local_infinity/types.py`
**Total Keywords:** 276

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `Any`

```
from collections import defaultdict
from typing import Any
import numpy as np
```

[↑ Back to docs](types_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `all_list`

```
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        all_list = list(struct.unpack('<{}B'.format(len(binary_data...
```

[↑ Back to docs](types_py_docs.md)

### `always`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)

### `append`

```
                mid_res_int = mid_res_int * 256 + j
            result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1]])
        retu...
```

[↑ Back to docs](types_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `array_data`

```
    while offset < len(bytes_data):
        array_data, offset = parse_single_array_bytes(column_data_type, bytes_data, offset)
        results.append...
```

[↑ Back to docs](types_py_docs.md)

### `array_element_cnt`

```
    element_data_type: WrapDataType = column_data_type.array_type
    array_element_cnt = struct.unpack('I', bytes_data[offset:offset + 4])[0]
    off...
```

[↑ Back to docs](types_py_docs.md)

### `array_type`

```
    assert column_data_type.logical_type == LogicalType.kArray
    element_data_type: WrapDataType = column_data_type.array_type
    array_element_cnt...
```

[↑ Back to docs](types_py_docs.md)

### `asarray`

```
        elem_type = EmbeddingDataType.kElemUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding...
```

[↑ Back to docs](types_py_docs.md)

### `assert`

```
def parse_single_array_bytes(column_data_type: WrapDataType, bytes_data, offset):
    assert column_data_type.logical_type == LogicalType.kArray
    e...
```

[↑ Back to docs](types_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](types_py_docs.md)

### `BigInt`

```
            return dtype('int32')
        case LogicalType.kBigInt:
            return dtype('int64')
```

[↑ Back to docs](types_py_docs.md)

### `bf16`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `bf16_array_value`

```
        elem_type = EmbeddingDataType.kElemBFloat16
        data.bf16_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    else:
```

[↑ Back to docs](types_py_docs.md)

### `bf16_bytes_to_float32_list`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `bfloat16`

```
        data.f16_array_value = np.asarray(embedding_data, dtype=np.float16).flatten()
    elif embedding_data_type in ['bfloat16', 'bf16']:
        el...
```

[↑ Back to docs](types_py_docs.md)

### `bigint`

```
        data.i32_array_value = np.asarray(embedding_data, dtype=np.int32).flatten()
    elif embedding_data_type in ['bigint', 'int64', 'i64']:
      ...
```

[↑ Back to docs](types_py_docs.md)

### `binary_data`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `bit`

```
    elem_type = EmbeddingDataType.kElemFloat
    if embedding_data_type == 'bit':
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYP...
```

[↑ Back to docs](types_py_docs.md)

### `bool`

```
        case LogicalType.kBoolean:
            return dtype('bool')
        case LogicalType.kTinyInt:
```

[↑ Back to docs](types_py_docs.md)

### `build_result`

```

def build_result(res: WrapQueryResult) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], Any]:
    data_dict = {}
```

[↑ Back to docs](types_py_docs.md)

### `builtin_functions`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `bytes_data`

```

def parse_array_bytes(column_data_type: WrapDataType, bytes_data):
    results = []
```

[↑ Back to docs](types_py_docs.md)

### `bytes_len`

```
    assert single_pod_element_size > 0
    bytes_len = array_element_cnt * single_pod_element_size
    array_data = column_vector_to_list(element_data...
```

[↑ Back to docs](types_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `case`

```
    match ttype.logical_type:
        case LogicalType.kBoolean:
            return dtype('bool')
```

[↑ Back to docs](types_py_docs.md)

### `check`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `collections`

```
import json
from collections import defaultdict
from typing import Any
```

[↑ Back to docs](types_py_docs.md)

### `column_counter`

```
    data_type_dict = {}
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
```

[↑ Back to docs](types_py_docs.md)

### `column_data_type`

```

def tensor_to_list(column_data_type, binary_data) -> list[list[Any]]:
    dimension = column_data_type.embedding_type.dimension
```

[↑ Back to docs](types_py_docs.md)

### `column_def`

```
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = colu...
```

[↑ Back to docs](types_py_docs.md)

### `column_defs`

```
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = colu...
```

[↑ Back to docs](types_py_docs.md)

### `column_expr`

```

    match_tensor_expr.column_expr = WrapColumnExpr()
    match_tensor_expr.column_expr.names = [vector_column_name]
```

[↑ Back to docs](types_py_docs.md)

### `column_field`

```
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = colu...
```

[↑ Back to docs](types_py_docs.md)

### `column_fields`

```
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = colu...
```

[↑ Back to docs](types_py_docs.md)

### `column_name`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `column_type`

```

def column_vector_to_list(column_type, column_data_type, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `column_vector`

```
    bytes_len = array_element_cnt * single_pod_element_size
    array_data = column_vector_to_list(element_data_type.logical_type, element_data_type,
...
```

[↑ Back to docs](types_py_docs.md)

### `column_vector_to_list`

```
    bytes_len = array_element_cnt * single_pod_element_size
    array_data = column_vector_to_list(element_data_type.logical_type, element_data_type,
...
```

[↑ Back to docs](types_py_docs.md)

### `column_vectors`

```

def column_vector_to_list(column_type, column_data_type, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `common`

```
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import ...
```

[↑ Back to docs](types_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `converted`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](types_py_docs.md)

### `cpp`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)


## D

### `data`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `data_dict`

```
def build_result(res: WrapQueryResult) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], Any]:
    data_dict = {}
    data_type_dict = {...
```

[↑ Back to docs](types_py_docs.md)

### `data_list`

```
        column_vectors = column_field.column_vectors
        data_list = column_vector_to_list(column_type, column_data_type, column_vectors)

```

[↑ Back to docs](types_py_docs.md)

### `data_type_dict`

```
    data_dict = {}
    data_type_dict = {}
    column_counter = defaultdict(int)
```

[↑ Back to docs](types_py_docs.md)

### `date`

```
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timedelta

```

[↑ Back to docs](types_py_docs.md)

### `date_list`

```
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    date_list = []
    epoch = date(1970, 1, 1)
```

[↑ Back to docs](types_py_docs.md)

### `datetime`

```
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timedelta

```

[↑ Back to docs](types_py_docs.md)

### `datetime_list`

```
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    datetime_list = []
    epoch = datetime(1970, 1, 1)
```

[↑ Back to docs](types_py_docs.md)

### `days`

```
    for value in parsed_list: 
        date_list.append((epoch + timedelta(days = value)).strftime('%Y-%m-%d'))
    return date_list
```

[↑ Back to docs](types_py_docs.md)

### `decode`

```
    offset += 4
    string_data = bytes_data[offset:offset + length].decode('utf-8')
    offset += length
```

[↑ Back to docs](types_py_docs.md)

### `def`

```
import json
from collections import defaultdict
from typing import Any
```

[↑ Back to docs](types_py_docs.md)

### `defaultdict`

```
import json
from collections import defaultdict
from typing import Any
```

[↑ Back to docs](types_py_docs.md)

### `dict`

```
import json
from collections import defaultdict
from typing import Any
```

[↑ Back to docs](types_py_docs.md)

### `dimension`

```
def tensor_to_list(column_data_type, binary_data) -> list[list[Any]]:
    dimension = column_data_type.embedding_type.dimension
    if column_data_typ...
```

[↑ Back to docs](types_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](types_py_docs.md)

### `double`

```
        data.f32_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    elif embedding_data_type in ['double', 'float64', 'f64']:
  ...
```

[↑ Back to docs](types_py_docs.md)

### `dtype`

```
import numpy as np
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
```

[↑ Back to docs](types_py_docs.md)


## E

### `EmbeddingData`

```
    dimension = column_data_type.embedding_type.dimension
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        a...
```

[↑ Back to docs](types_py_docs.md)

### `EmbeddingDataType`

```
    dimension = column_data_type.embedding_type.dimension
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        a...
```

[↑ Back to docs](types_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timede...
```

[↑ Back to docs](types_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `elem_type`

```
    data = EmbeddingData()
    elem_type = EmbeddingDataType.kElemFloat
    if embedding_data_type == 'bit':
```

[↑ Back to docs](types_py_docs.md)

### `element_data`

```
    assert column_data_type.logical_type == LogicalType.kArray
    element_data_type: WrapDataType = column_data_type.array_type
    array_element_cnt...
```

[↑ Back to docs](types_py_docs.md)

### `element_data_type`

```
    assert column_data_type.logical_type == LogicalType.kArray
    element_data_type: WrapDataType = column_data_type.array_type
    array_element_cnt...
```

[↑ Back to docs](types_py_docs.md)

### `element_type`

```
    dimension = column_data_type.embedding_type.dimension
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        a...
```

[↑ Back to docs](types_py_docs.md)

### `elif`

```
        return result
    elif column_data_type.embedding_type.element_type == EmbeddingDataType.kElemUInt8:
        all_list = list(struct.unpack('<{...
```

[↑ Back to docs](types_py_docs.md)

### `else`

```
        return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
    else:
        raise NotImplementedError(
```

[↑ Back to docs](types_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded...
```

[↑ Back to docs](types_py_docs.md)

### `embedding`

```
def tensor_to_list(column_data_type, binary_data) -> list[list[Any]]:
    dimension = column_data_type.embedding_type.dimension
    if column_data_typ...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_data`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_data_type`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_dimension`

```
        case LogicalType.kEmbedding:
            embedding_dimension = column_data_type.embedding_type.dimension
            match column_data_type.em...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_type`

```
def tensor_to_list(column_data_type, binary_data) -> list[list[Any]]:
    dimension = column_data_type.embedding_type.dimension
    if column_data_typ...
```

[↑ Back to docs](types_py_docs.md)

### `epoch`

```
    date_list = []
    epoch = date(1970, 1, 1)
    for value in parsed_list: 
```

[↑ Back to docs](types_py_docs.md)

### `errors`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timede...
```

[↑ Back to docs](types_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `extra_option`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra_...
```

[↑ Back to docs](types_py_docs.md)

### `extra_result`

```

    extra_result = None
    if res.extra_result is not None:
```

[↑ Back to docs](types_py_docs.md)


## F

### `False`

```
    match_tensor_expr.column_expr.names = [vector_column_name]
    match_tensor_expr.column_expr.star = False

```

[↑ Back to docs](types_py_docs.md)

### `f16`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `f16_array_value`

```
        elem_type = EmbeddingDataType.kElemFloat16
        data.f16_array_value = np.asarray(embedding_data, dtype=np.float16).flatten()
    elif embe...
```

[↑ Back to docs](types_py_docs.md)

### `f32`

```
        data.i64_array_value = np.asarray(embedding_data, dtype=np.int64).flatten()
    elif embedding_data_type in ['float', 'float32', 'f32']:
     ...
```

[↑ Back to docs](types_py_docs.md)

### `f32_array_value`

```
        elem_type = EmbeddingDataType.kElemFloat
        data.f32_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    elif embedd...
```

[↑ Back to docs](types_py_docs.md)

### `f64`

```
        data.f32_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    elif embedding_data_type in ['double', 'float64', 'f64']:
  ...
```

[↑ Back to docs](types_py_docs.md)

### `f64_array_value`

```
        elem_type = EmbeddingDataType.kElemDouble
        data.f64_array_value = np.asarray(embedding_data, dtype=np.float64).flatten()
    elif embed...
```

[↑ Back to docs](types_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `flatten`

```
        elem_type = EmbeddingDataType.kElemUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding...
```

[↑ Back to docs](types_py_docs.md)

### `float`

```
        case LogicalType.kFloat:
            return dtype('float32')
        case LogicalType.kDouble:
```

[↑ Back to docs](types_py_docs.md)

### `float16`

```
        data.f64_array_value = np.asarray(embedding_data, dtype=np.float64).flatten()
    elif embedding_data_type in ['float16', 'fp16', 'f16']:
    ...
```

[↑ Back to docs](types_py_docs.md)

### `float32`

```
        case LogicalType.kFloat:
            return dtype('float32')
        case LogicalType.kDouble:
```

[↑ Back to docs](types_py_docs.md)

### `float64`

```
        case LogicalType.kDouble:
            return dtype('float64')
        case LogicalType.kFloat16:
```

[↑ Back to docs](types_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `format`

```
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        all_list = list(struct.unpack('<{}B'.format(len(binary_data...
```

[↑ Back to docs](types_py_docs.md)

### `fp16`

```
        data.f64_array_value = np.asarray(embedding_data, dtype=np.float64).flatten()
    elif embedding_data_type in ['float16', 'fp16', 'f16']:
    ...
```

[↑ Back to docs](types_py_docs.md)

### `from`

```
import json
from collections import defaultdict
from typing import Any
```

[↑ Back to docs](types_py_docs.md)

### `frombuffer`

```
def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='...
```

[↑ Back to docs](types_py_docs.md)

### `function`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)


## H

### `hour`

```
    for value in parsed_list:
        hours = (value // 3600) % 24
        minutes = (value % 3600) // 60
```

[↑ Back to docs](types_py_docs.md)

### `hours`

```
    for value in parsed_list:
        hours = (value // 3600) % 24
        minutes = (value % 3600) // 60
```

[↑ Back to docs](types_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)


## I

### `INVALID_EMBEDDING_DATA_TYPE`

```
    if embedding_data_type == 'bit':
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} ty...
```

[↑ Back to docs](types_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `InfinityException`

```
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import ...
```

[↑ Back to docs](types_py_docs.md)

### `Invalid`

```
    if embedding_data_type == 'bit':
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} ty...
```

[↑ Back to docs](types_py_docs.md)

### `i16`

```
        data.i8_array_value = np.asarray(embedding_data, dtype=np.int8).flatten()
    elif embedding_data_type in ['smallint', 'int16', 'i16']:
      ...
```

[↑ Back to docs](types_py_docs.md)

### `i16_array_value`

```
        elem_type = EmbeddingDataType.kElemInt16
        data.i16_array_value = np.asarray(embedding_data, dtype=np.int16).flatten()
    elif embeddin...
```

[↑ Back to docs](types_py_docs.md)

### `i32`

```
        data.i16_array_value = np.asarray(embedding_data, dtype=np.int16).flatten()
    elif embedding_data_type in ['int', 'int32', 'i32']:
        e...
```

[↑ Back to docs](types_py_docs.md)

### `i32_array_value`

```
        elem_type = EmbeddingDataType.kElemInt32
        data.i32_array_value = np.asarray(embedding_data, dtype=np.int32).flatten()
    elif embeddin...
```

[↑ Back to docs](types_py_docs.md)

### `i64`

```
        data.i32_array_value = np.asarray(embedding_data, dtype=np.int32).flatten()
    elif embedding_data_type in ['bigint', 'int64', 'i64']:
      ...
```

[↑ Back to docs](types_py_docs.md)

### `i64_array_value`

```
        elem_type = EmbeddingDataType.kElemInt64
        data.i64_array_value = np.asarray(embedding_data, dtype=np.int64).flatten()
    elif embeddin...
```

[↑ Back to docs](types_py_docs.md)

### `i8_array_value`

```
        elem_type = EmbeddingDataType.kElemInt8
        data.i8_array_value = np.asarray(embedding_data, dtype=np.int8).flatten()
    elif embedding_d...
```

[↑ Back to docs](types_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `import`

```

import struct
import json
```

[↑ Back to docs](types_py_docs.md)

### `index_type`

```
    element_type = column_data_type.sparse_type.element_type
    index_type = column_data_type.sparse_type.index_type
    nnz = struct.unpack('I', col...
```

[↑ Back to docs](types_py_docs.md)

### `indices`

```
    offset += 4
    indices = []
    values = []
```

[↑ Back to docs](types_py_docs.md)

### `infinity_embedded`

```
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import ...
```

[↑ Back to docs](types_py_docs.md)

### `int`

```
        case LogicalType.kTinyInt:
            return dtype('int8')
        case LogicalType.kSmallInt:
```

[↑ Back to docs](types_py_docs.md)

### `int16`

```
        case LogicalType.kSmallInt:
            return dtype('int16')
        case LogicalType.kInteger:
```

[↑ Back to docs](types_py_docs.md)

### `int32`

```
        case LogicalType.kInteger:
            return dtype('int32')
        case LogicalType.kBigInt:
```

[↑ Back to docs](types_py_docs.md)

### `int64`

```
        case LogicalType.kBigInt:
            return dtype('int64')
        case LogicalType.kFloat:
```

[↑ Back to docs](types_py_docs.md)

### `int8`

```
        case LogicalType.kTinyInt:
            return dtype('int8')
        case LogicalType.kSmallInt:
```

[↑ Back to docs](types_py_docs.md)

### `interval_list`

```
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    interval_list = []
    for value in parsed_list:
```

[↑ Back to docs](types_py_docs.md)


## J

### `JSONDecodeError`

```
            extra_result = json.loads(res.extra_result)
        except json.JSONDecodeError:
            pass
```

[↑ Back to docs](types_py_docs.md)

### `join`

```
        list[Any, ...]:
    column_vector = b''.join(column_vectors)
    match column_type:
```

[↑ Back to docs](types_py_docs.md)

### `json`

```
import struct
import json
from collections import defaultdict
```

[↑ Back to docs](types_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `LogicalType`

```
    match ttype.logical_type:
        case LogicalType.kBoolean:
            return dtype('bool')
```

[↑ Back to docs](types_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `len`

```
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `length`

```
def parse_single_tensor_bytes(column_data_type: WrapDataType, bytes_data, offset):
    length = struct.unpack('I', bytes_data[offset:offset + 4])[0]
 ...
```

[↑ Back to docs](types_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](types_py_docs.md)

### `list`

```

def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `loads`

```
        try:
            extra_result = json.loads(res.extra_result)
        except json.JSONDecodeError:
```

[↑ Back to docs](types_py_docs.md)

### `logic_type_to_dtype`

```

def logic_type_to_dtype(ttype: WrapDataType):
    match ttype.logical_type:
```

[↑ Back to docs](types_py_docs.md)

### `logical_type`

```
def logic_type_to_dtype(ttype: WrapDataType):
    match ttype.logical_type:
        case LogicalType.kBoolean:
```

[↑ Back to docs](types_py_docs.md)


## M

### `make_match_tensor_expr`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `match`

```
def logic_type_to_dtype(ttype: WrapDataType):
    match ttype.logical_type:
        case LogicalType.kBoolean:
```

[↑ Back to docs](types_py_docs.md)

### `match_tensor_expr`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `method_type`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra_...
```

[↑ Back to docs](types_py_docs.md)

### `mid_res`

```
        for i in range(0, len(all_list), sub_dim):
            mid_res = all_list[i:i + sub_dim]
            mid_res_int: int = 0
```

[↑ Back to docs](types_py_docs.md)

### `mid_res_int`

```
            mid_res = all_list[i:i + sub_dim]
            mid_res_int: int = 0
            for j in reversed(mid_res):
```

[↑ Back to docs](types_py_docs.md)

### `minute`

```
        hours = (value // 3600) % 24
        minutes = (value % 3600) // 60
        seconds = value % 60
```

[↑ Back to docs](types_py_docs.md)

### `minutes`

```
        hours = (value // 3600) % 24
        minutes = (value % 3600) // 60
        seconds = value % 60
```

[↑ Back to docs](types_py_docs.md)


## N

### `None`

```
    single_pod_element_size = 0
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_funct...
```

[↑ Back to docs](types_py_docs.md)

### `NotImplementedError`

```
        case _:
            raise NotImplementedError(f"Unsupported type {ttype}")

```

[↑ Back to docs](types_py_docs.md)

### `names`

```
    match_tensor_expr.column_expr = WrapColumnExpr()
    match_tensor_expr.column_expr.names = [vector_column_name]
    match_tensor_expr.column_expr....
```

[↑ Back to docs](types_py_docs.md)

### `nnz`

```
    index_type = column_data_type.sparse_type.index_type
    nnz = struct.unpack('I', column_vector[offset:offset + 4])[0]
    offset += 4
```

[↑ Back to docs](types_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `numpy`

```
from typing import Any
import numpy as np
from numpy import dtype
```

[↑ Back to docs](types_py_docs.md)


## O

### `object`

```
        case LogicalType.kEmbedding:
            return object
        case LogicalType.kMultiVector:
```

[↑ Back to docs](types_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](types_py_docs.md)

### `offset`

```
    results = []
    offset = 0
    while offset < len(bytes_data):
```

[↑ Back to docs](types_py_docs.md)

### `options_text`

```
    if (extra_option is not None) and (extra_option != ''):
        match_tensor_expr.options_text = extra_option
    data = EmbeddingData()
```

[↑ Back to docs](types_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)

### `original_column_name`

```
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = column_def.column_name
        column_coun...
```

[↑ Back to docs](types_py_docs.md)


## P

### `parse_array_bytes`

```

def parse_array_bytes(column_data_type: WrapDataType, bytes_data):
    results = []
```

[↑ Back to docs](types_py_docs.md)

### `parse_bytes`

```
        case LogicalType.kSparse:
            parse_single_element_func = parse_single_sparse_bytes
        case LogicalType.kArray:
```

[↑ Back to docs](types_py_docs.md)

### `parse_date_bytes`

```
        case LogicalType.kDate:
            return parse_date_bytes(column_vector)
        case LogicalType.kTime:
```

[↑ Back to docs](types_py_docs.md)

### `parse_datetime_bytes`

```
        case LogicalType.kDateTime:
            return parse_datetime_bytes(column_vector)
        case LogicalType.kTimestamp:
```

[↑ Back to docs](types_py_docs.md)

### `parse_interval_bytes`

```
        case LogicalType.kInterval:
            return parse_interval_bytes(column_vector)
        case LogicalType.kArray:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_array_bytes`

```
    while offset < len(bytes_data):
        array_data, offset = parse_single_array_bytes(column_data_type, bytes_data, offset)
        results.append...
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_element_func`

```
    single_pod_element_size = 0
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_funct...
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_sparse_bytes`

```
        case LogicalType.kSparse:
            parse_single_element_func = parse_single_sparse_bytes
        case LogicalType.kArray:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_str_bytes`

```
        case LogicalType.kVarchar:
            parse_single_element_func = parse_single_str_bytes
        case LogicalType.kMultiVector:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_tensor_bytes`

```
        case LogicalType.kMultiVector:
            parse_single_element_func = parse_single_tensor_bytes
        case LogicalType.kTensor:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_tensorarray_bytes`

```
        case LogicalType.kTensorArray:
            parse_single_element_func = parse_single_tensorarray_bytes
        case LogicalType.kSparse:
```

[↑ Back to docs](types_py_docs.md)

### `parse_sparse_bytes`

```
        case LogicalType.kSparse:
            return parse_sparse_bytes(column_data_type, column_vector)
        case LogicalType.kMultiVector:
```

[↑ Back to docs](types_py_docs.md)

### `parse_tensor_bytes`

```

def parse_tensor_bytes(column_data_type: WrapDataType, bytes_data):
    results = []
```

[↑ Back to docs](types_py_docs.md)

### `parse_tensorarray_bytes`

```

def parse_tensorarray_bytes(column_data_type: WrapDataType, bytes_data):
    results = []
```

[↑ Back to docs](types_py_docs.md)

### `parse_time_bytes`

```
        case LogicalType.kTime:
            return parse_time_bytes(column_vector)
        case LogicalType.kDateTime:
```

[↑ Back to docs](types_py_docs.md)

### `parsed_list`

```
def parse_date_bytes(column_vector):
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    date_list = []
```

[↑ Back to docs](types_py_docs.md)

### `pass`

```
        case EmbeddingDataType.kElemBit:
            pass
        case _:
```

[↑ Back to docs](types_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)


## R

### `RowID`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `raise`

```
        case _:
            raise NotImplementedError(f"Unsupported type {ttype}")

```

[↑ Back to docs](types_py_docs.md)

### `range`

```
        sub_dim: int = dimension // 8
        for i in range(0, len(all_list), sub_dim):
            mid_res = all_list[i:i + sub_dim]
```

[↑ Back to docs](types_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `res`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `result`

```
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `result_arr`

```
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `results`

```
def parse_array_bytes(column_data_type: WrapDataType, bytes_data):
    results = []
    offset = 0
```

[↑ Back to docs](types_py_docs.md)

### `return`

```
        case LogicalType.kBoolean:
            return dtype('bool')
        case LogicalType.kTinyInt:
```

[↑ Back to docs](types_py_docs.md)

### `reversed`

```
            mid_res_int: int = 0
            for j in reversed(mid_res):
                mid_res_int = mid_res_int * 256 + j
```

[↑ Back to docs](types_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `SparseVector`

```
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import ...
```

[↑ Back to docs](types_py_docs.md)

### `search_method`

```

    match_tensor_expr.search_method = method_type
    if (extra_option is not None) and (extra_option != ''):
```

[↑ Back to docs](types_py_docs.md)

### `second`

```
        minutes = (value % 3600) // 60
        seconds = value % 60
        time_list.append(time(hour=hours, minute=minutes, second=seconds).strftime...
```

[↑ Back to docs](types_py_docs.md)

### `seconds`

```
        minutes = (value % 3600) // 60
        seconds = value % 60
        time_list.append(time(hour=hours, minute=minutes, second=seconds).strftime...
```

[↑ Back to docs](types_py_docs.md)

### `single_pod_element_size`

```
    offset += 4
    single_pod_element_size = 0
    parse_single_element_func = None
```

[↑ Back to docs](types_py_docs.md)

### `smallint`

```
        data.i8_array_value = np.asarray(embedding_data, dtype=np.int8).flatten()
    elif embedding_data_type in ['smallint', 'int16', 'i16']:
      ...
```

[↑ Back to docs](types_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `sparse_type`

```
def parse_single_sparse_bytes(column_data_type: WrapDataType, column_vector, offset):
    dimension = column_data_type.sparse_type.dimension
    eleme...
```

[↑ Back to docs](types_py_docs.md)

### `sparse_vector`

```
    while offset < len(column_vector):
        sparse_vector, offset = parse_single_sparse_bytes(column_data_type, column_vector, offset)
        res....
```

[↑ Back to docs](types_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `src`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `star`

```
    match_tensor_expr.column_expr.names = [vector_column_name]
    match_tensor_expr.column_expr.star = False

```

[↑ Back to docs](types_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](types_py_docs.md)

### `strftime`

```
    for value in parsed_list: 
        date_list.append((epoch + timedelta(days = value)).strftime('%Y-%m-%d'))
    return date_list
```

[↑ Back to docs](types_py_docs.md)

### `string_data`

```
    while offset < len(bytes_data):
        string_data, offset = parse_single_str_bytes(None, bytes_data, offset)
        results.append(string_data)
```

[↑ Back to docs](types_py_docs.md)

### `struct`

```

import struct
import json
```

[↑ Back to docs](types_py_docs.md)

### `sub_dim`

```
            raise ValueError(f"Unsupported dimension {dimension}")
        sub_dim: int = dimension // 8
        for i in range(0, len(all_list), sub_...
```

[↑ Back to docs](types_py_docs.md)


## T

### `TODO`

```
    parse_single_element_func = None
    # TODO: RowID is always converted to BigInt, check src/function/builtin_functions.cpp
    match element_data_...
```

[↑ Back to docs](types_py_docs.md)

### `tensor_data`

```
    while offset < len(bytes_data):
        tensor_data, offset = parse_single_tensor_bytes(column_data_type, bytes_data, offset)
        results.appe...
```

[↑ Back to docs](types_py_docs.md)

### `tensor_n`

```
    tensorarray_data = []
    tensor_n = struct.unpack('I', bytes_data[offset:offset + 4])[0]
    offset += 4
```

[↑ Back to docs](types_py_docs.md)

### `tensor_to_list`

```

def tensor_to_list(column_data_type, binary_data) -> list[list[Any]]:
    dimension = column_data_type.embedding_type.dimension
```

[↑ Back to docs](types_py_docs.md)

### `tensorarray_data`

```
    while offset < len(bytes_data):
        tensorarray_data, offset = parse_single_tensorarray_bytes(column_data_type, bytes_data, offset)
        re...
```

[↑ Back to docs](types_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `time`

```
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timedelta

```

[↑ Back to docs](types_py_docs.md)

### `time_list`

```
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    time_list = []
    for value in parsed_list:
```

[↑ Back to docs](types_py_docs.md)

### `timedelta`

```
from infinity_embedded.errors import ErrorCode
from datetime import date, time, datetime, timedelta

```

[↑ Back to docs](types_py_docs.md)

### `tinyint`

```
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} type")
    elif embedding_data_type in ...
```

[↑ Back to docs](types_py_docs.md)

### `tmp_u16`

```
def bf16_bytes_to_float32_list(binary_data):
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='...
```

[↑ Back to docs](types_py_docs.md)

### `to_dict`

```
            raise NotImplementedError(f"Unsupported type {element_type}")
    return SparseVector(list(indices), list(values)).to_dict(), offset

```

[↑ Back to docs](types_py_docs.md)

### `try`

```
    if res.extra_result is not None:
        try:
            extra_result = json.loads(res.extra_result)
```

[↑ Back to docs](types_py_docs.md)

### `ttype`

```

def logic_type_to_dtype(ttype: WrapDataType):
    match ttype.logical_type:
```

[↑ Back to docs](types_py_docs.md)

### `tuple`

```

def build_result(res: WrapQueryResult) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], Any]:
    data_dict = {}
```

[↑ Back to docs](types_py_docs.md)

### `type`

```
import numpy as np
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
```

[↑ Back to docs](types_py_docs.md)

### `typing`

```
from collections import defaultdict
from typing import Any
import numpy as np
```

[↑ Back to docs](types_py_docs.md)


## U

### `Unexpected`

```
        case _:
            raise NotImplementedError(f"Unexpected type {element_data_type}")
    if parse_single_element_func is not None:
```

[↑ Back to docs](types_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `Unsupported`

```
        case _:
            raise NotImplementedError(f"Unsupported type {ttype}")

```

[↑ Back to docs](types_py_docs.md)

### `u007b0`

```
                mid_res_int = mid_res_int * 256 + j
            result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1]])
        retu...
```

[↑ Back to docs](types_py_docs.md)

### `u007d`

```
                mid_res_int = mid_res_int * 256 + j
            result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1]])
        retu...
```

[↑ Back to docs](types_py_docs.md)

### `u8_array_value`

```
        elem_type = EmbeddingDataType.kElemUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding...
```

[↑ Back to docs](types_py_docs.md)

### `uint8`

```
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} type")
    elif embedding_data_type in ...
```

[↑ Back to docs](types_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `unpack`

```
    if column_data_type.embedding_type.element_type == EmbeddingDataType.kElemBit:
        all_list = list(struct.unpack('<{}B'.format(len(binary_data...
```

[↑ Back to docs](types_py_docs.md)

### `unsigned`

```
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} type")
    elif embedding_data_type in ...
```

[↑ Back to docs](types_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `utf`

```
    offset += 4
    string_data = bytes_data[offset:offset + length].decode('utf-8')
    offset += length
```

[↑ Back to docs](types_py_docs.md)


## V

### `VEC`

```
from numpy import dtype
from infinity_embedded.common import VEC, SparseVector, InfinityException
from infinity_embedded.embedded_infinity_ext import ...
```

[↑ Back to docs](types_py_docs.md)

### `ValueError`

```
        if dimension % 8 != 0:
            raise ValueError(f"Unsupported dimension {dimension}")
        sub_dim: int = dimension // 8
```

[↑ Back to docs](types_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `value`

```
    epoch = date(1970, 1, 1)
    for value in parsed_list: 
        date_list.append((epoch + timedelta(days = value)).strftime('%Y-%m-%d'))
```

[↑ Back to docs](types_py_docs.md)

### `values`

```
    indices = []
    values = []
    match index_type:
```

[↑ Back to docs](types_py_docs.md)

### `vector_column_name`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra...
```

[↑ Back to docs](types_py_docs.md)

### `view`

```
    result_arr[1::2] = tmp_u16
    view_float32 = result_arr.view('<f4')
    return list(view_float32)
```

[↑ Back to docs](types_py_docs.md)

### `view_float32`

```
    result_arr[1::2] = tmp_u16
    view_float32 = result_arr.view('<f4')
    return list(view_float32)
```

[↑ Back to docs](types_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](types_py_docs.md)

### `WrapColumnExpr`

```

    match_tensor_expr.column_expr = WrapColumnExpr()
    match_tensor_expr.column_expr.names = [vector_column_name]
```

[↑ Back to docs](types_py_docs.md)

### `WrapDataType`

```

def logic_type_to_dtype(ttype: WrapDataType):
    match ttype.logical_type:
```

[↑ Back to docs](types_py_docs.md)

### `WrapMatchTensorExpr`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str,
                           method_type: str, extra_...
```

[↑ Back to docs](types_py_docs.md)

### `WrapQueryResult`

```

def build_result(res: WrapQueryResult) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], Any]:
    data_dict = {}
```

[↑ Back to docs](types_py_docs.md)

### `while`

```
    offset = 0
    while offset < len(bytes_data):
        array_data, offset = parse_single_array_bytes(column_data_type, bytes_data, offset)
```

[↑ Back to docs](types_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](types_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](types_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](types_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)


## Z

### `zeros`

```
    tmp_u16 = np.frombuffer(binary_data, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `zip`

```
    column_counter = defaultdict(int)
    for column_def, column_field in zip(res.column_defs, res.column_fields):
        original_column_name = colu...
```

[↑ Back to docs](types_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
