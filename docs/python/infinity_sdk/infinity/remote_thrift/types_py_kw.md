# Keywords Index: types.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/types.py`
**Total Keywords:** 378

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
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `Any`

```
from collections import defaultdict
from typing import Any, Optional
from datetime import date, time, datetime, timedelta
```

[↑ Back to docs](types_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](types_py_docs.md)

### `Array`

```
            return object
        case ttypes.LogicType.TensorArray:
            return object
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
            if column_data_type.physical_type.embedding_type.element_type == ttypes.ElementType.ElementUInt8:
                all_list = list(struct.u...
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
                    result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1...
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
    element_data_type: ttypes.DataType = column_data_type.physical_type.array_type.element_data_type
    array_element_cnt = struct.unpack('I', bytes_...
```

[↑ Back to docs](types_py_docs.md)

### `array_type`

```
    assert column_data_type.logic_type == ttypes.LogicType.Array
    element_data_type: ttypes.DataType = column_data_type.physical_type.array_type.el...
```

[↑ Back to docs](types_py_docs.md)

### `asarray`

```
        elem_type = ElementType.ElementUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding_dat...
```

[↑ Back to docs](types_py_docs.md)

### `assert`

```
def parse_single_array_bytes(column_data_type: ttypes.DataType, bytes_data, offset):
    assert column_data_type.logic_type == ttypes.LogicType.Array
...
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

### `BFloat16`

```
            return dtype('float32')
        case ttypes.LogicType.BFloat16:
            return dtype('float32')
```

[↑ Back to docs](types_py_docs.md)

### `BigInt`

```
            return dtype('int32')
        case ttypes.LogicType.BigInt:
            return dtype('int64')
```

[↑ Back to docs](types_py_docs.md)

### `Boolean`

```
    match ttype.logic_type:
        case ttypes.LogicType.Boolean:
            return dtype('bool')
```

[↑ Back to docs](types_py_docs.md)

### `bf16`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `bf16_array_value`

```
        elem_type = ElementType.ElementBFloat16
        data.bf16_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    else:
```

[↑ Back to docs](types_py_docs.md)

### `bf16_bytes_to_float32_list`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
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

def tensor_to_list(column_data_type: ttypes.DataType, binary_data) -> list[list[Any]]:
    dimension = column_data_type.physical_type.embedding_type....
```

[↑ Back to docs](types_py_docs.md)

### `bit`

```
    data = EmbeddingData()
    if embedding_data_type == 'bit':
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embed...
```

[↑ Back to docs](types_py_docs.md)

### `bool`

```
        case ttypes.LogicType.Boolean:
            return dtype('bool')
        case ttypes.LogicType.TinyInt:
```

[↑ Back to docs](types_py_docs.md)

### `build_result`

```

def build_result(res: ttypes.SelectResponse) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], {}]:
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

def parse_array_bytes(column_data_type: ttypes.DataType, bytes_data):
    results = []
```

[↑ Back to docs](types_py_docs.md)

### `bytes_len`

```
    assert tmp_column_type is not None
    bytes_len = array_element_cnt * single_pod_element_size
    array_data = column_vector_to_list(tmp_column_t...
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

### `ColumnArray`

```
            return parse_interval_bytes(column_vector)
        case ttypes.ColumnType.ColumnArray:
            return parse_array_bytes(column_data_ty...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnBFloat16`

```
            return list(struct.unpack('<{}e'.format(len(column_vector) // 2), column_vector))
        case ttypes.ColumnType.ColumnBFloat16:
         ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnBool`

```
            return list(parse_bytes(column_vector))
        case ttypes.ColumnType.ColumnBool:
            return list(struct.unpack('<{}?'.format(len...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnDate`

```
            return parse_sparse_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.ColumnDate:
            return parse_date_bytes(...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnDateTime`

```
            return parse_time_bytes(column_vector)
        case ttypes.ColumnType.ColumnDateTime:
            return parse_datetime_bytes(column_vecto...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnDef`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `ColumnEmbedding`

```
            return list(struct.unpack('<{}q'.format(len(column_vector) // 8), column_vector))
        case ttypes.ColumnType.ColumnEmbedding:
        ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnExpr`

```
    match_tensor_expr = MatchTensorExpr()
    match_tensor_expr.column_expr = ColumnExpr(column_name=[vector_column_name], star=False)
    match_tenso...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnFloat16`

```
            return list(struct.unpack('<{}d'.format(len(column_vector) // 8), column_vector))
        case ttypes.ColumnType.ColumnFloat16:
          ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnFloat32`

```
            return list(struct.unpack('<{}q'.format(len(column_vector) // 8), column_vector))
        case ttypes.ColumnType.ColumnFloat32:
          ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnFloat64`

```
            return list(struct.unpack('<{}f'.format(len(column_vector) // 4), column_vector))
        case ttypes.ColumnType.ColumnFloat64:
          ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnInt16`

```
            return list(struct.unpack('<{}b'.format(len(column_vector)), column_vector))
        case ttypes.ColumnType.ColumnInt16:
            retur...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnInt32`

```
    match column_type:
        case ttypes.ColumnType.ColumnInt32:
            return list(struct.unpack('<{}i'.format(len(column_vector) // 4), colum...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnInt64`

```
            return list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
        case ttypes.ColumnType.ColumnInt64:
            ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnInt8`

```
            return list(struct.unpack('<{}?'.format(len(column_vector)), column_vector))
        case ttypes.ColumnType.ColumnInt8:
            return...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnInterval`

```
            return parse_datetime_bytes(column_vector)
        case ttypes.ColumnType.ColumnInterval:
            return parse_interval_bytes(column_v...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnMultiVector`

```
                    f"Unsupported type {column_data_type.physical_type.embedding_type.element_type}")
        case ttypes.ColumnType.ColumnMultiVector...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnRowID`

```
            return list(struct.unpack('<{}h'.format(len(column_vector) // 2), column_vector))
        case ttypes.ColumnType.ColumnRowID:
            ...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnSparse`

```
            return parse_tensorarray_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.ColumnSparse:
            return parse_spar...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnTensor`

```
            return parse_tensor_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.ColumnTensor:
            return parse_tensor_by...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnTensorArray`

```
            return parse_tensor_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.ColumnTensorArray:
            return parse_tens...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnTime`

```
            return parse_date_bytes(column_vector)
        case ttypes.ColumnType.ColumnTime:
            return parse_time_bytes(column_vector)
```

[↑ Back to docs](types_py_docs.md)

### `ColumnTimestamp`

```
            return parse_datetime_bytes(column_vector)
        case ttypes.ColumnType.ColumnTimestamp:
            return parse_datetime_bytes(column_...
```

[↑ Back to docs](types_py_docs.md)

### `ColumnType`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `ColumnVarchar`

```
            return bf16_bytes_to_float32_list(column_vector)
        case ttypes.ColumnType.ColumnVarchar:
            return list(parse_bytes(column_...
```

[↑ Back to docs](types_py_docs.md)

### `ConstantExpr`

```

    query_sparse_expr = ConstantExpr()

```

[↑ Back to docs](types_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `case`

```
    match ttype.logic_type:
        case ttypes.LogicType.Boolean:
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
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections import defaultdict
from typing import Any, Optional
```

[↑ Back to docs](types_py_docs.md)

### `column`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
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

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `column_def`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `column_defs`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `column_expr`

```
    match_tensor_expr = MatchTensorExpr()
    match_tensor_expr.column_expr = ColumnExpr(column_name=[vector_column_name], star=False)
    match_tenso...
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

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `column_type`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `column_vector`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `column_vector_to_list`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `column_vectors`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `common`

```
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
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

### `DataType`

```

def logic_type_to_dtype(ttype: ttypes.DataType):
    match ttype.logic_type:
```

[↑ Back to docs](types_py_docs.md)

### `Date`

```
            return object
        case ttypes.LogicType.Date:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `DateTime`

```
            return object
        case ttypes.LogicType.DateTime:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `Double`

```
            return dtype('float32')
        case ttypes.LogicType.Double:
            return dtype('float64')
```

[↑ Back to docs](types_py_docs.md)

### `data`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
```

[↑ Back to docs](types_py_docs.md)

### `data_dict`

```
def build_result(res: ttypes.SelectResponse) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], {}]:
    data_dict = {}
    data_type_dic...
```

[↑ Back to docs](types_py_docs.md)

### `data_list`

```

        data_list = column_vector_to_list(column_type, column_data_type, column_vectors)
        # data_series = pd.Series(data_list, dtype=logic_typ...
```

[↑ Back to docs](types_py_docs.md)

### `data_series`

```
        data_list = column_vector_to_list(column_type, column_data_type, column_vectors)
        # data_series = pd.Series(data_list, dtype=logic_type...
```

[↑ Back to docs](types_py_docs.md)

### `data_type`

```

def column_vector_to_list(column_type: ttypes.ColumnType, column_data_type: ttypes.DataType, column_vectors) -> \
        list[Any, ...]:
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
from typing import Any, Optional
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
from typing import Any, Optional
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
        date_list.append((epoch + timedelta(days=value)).strftime('%Y-%m-%d'))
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
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections import defaultdict
from typing import Any, Optional
```

[↑ Back to docs](types_py_docs.md)

### `defaultdict`

```
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections import defaultdict
from typing import Any, Optional
```

[↑ Back to docs](types_py_docs.md)

### `defs`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `dict`

```
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections import defaultdict
from typing import Any, Optional
```

[↑ Back to docs](types_py_docs.md)

### `dimension`

```
        case ttypes.ColumnType.ColumnEmbedding:
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_...
```

[↑ Back to docs](types_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](types_py_docs.md)

### `does`

```
            raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                    f"No values! Sparse data does not support boo...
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
import polars as pl
from numpy import dtype
from infinity.errors import ErrorCode
```

[↑ Back to docs](types_py_docs.md)


## E

### `ElementBFloat16`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementBit`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementFloat16`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementFloat32`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementFloat64`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementInt16`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementInt32`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementInt64`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementInt8`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `ElementType`

```
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_data_type.physical_type.embedding_type.element_t...
```

[↑ Back to docs](types_py_docs.md)

### `ElementUInt8`

```
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_data_type.physical_type.embedding_type.element_t...
```

[↑ Back to docs](types_py_docs.md)

### `Embedding`

```
            return dtype('str')
        case ttypes.LogicType.Embedding:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `EmbeddingData`

```
    match_tensor_expr.filter_expr = filter_expr
    data = EmbeddingData()
    if embedding_data_type == 'bit':
```

[↑ Back to docs](types_py_docs.md)

### `Empty`

```
            if len(sparse_data) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match n...
```

[↑ Back to docs](types_py_docs.md)

### `ErrorCode`

```
from numpy import dtype
from infinity.errors import ErrorCode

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
    elif embedding_data_type in ['unsigned tinyint', 'uint8', 'u8']:
        elem_type = ElementType.ElementUInt8
        data.u8_array_value = np.asa...
```

[↑ Back to docs](types_py_docs.md)

### `element_data`

```
    assert column_data_type.logic_type == ttypes.LogicType.Array
    element_data_type: ttypes.DataType = column_data_type.physical_type.array_type.el...
```

[↑ Back to docs](types_py_docs.md)

### `element_data_type`

```
    assert column_data_type.logic_type == ttypes.LogicType.Array
    element_data_type: ttypes.DataType = column_data_type.physical_type.array_type.el...
```

[↑ Back to docs](types_py_docs.md)

### `element_type`

```
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_data_type.physical_type.embedding_type.element_t...
```

[↑ Back to docs](types_py_docs.md)

### `elif`

```
                return [all_list[i:i + dimension] for i in range(0, len(all_list), dimension)]
            elif column_data_type.physical_type.embeddi...
```

[↑ Back to docs](types_py_docs.md)

### `else`

```
                return result
            else:
                raise NotImplementedError(
```

[↑ Back to docs](types_py_docs.md)

### `embedding`

```
        case ttypes.ColumnType.ColumnEmbedding:
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_data`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_data_type`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_dimension`

```
            tmp_column_type = ttypes.ColumnType.ColumnEmbedding
            embedding_dimension = column_data_type.physical_type.embedding_type.dimens...
```

[↑ Back to docs](types_py_docs.md)

### `embedding_type`

```
        case ttypes.ColumnType.ColumnEmbedding:
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_...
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
from numpy import dtype
from infinity.errors import ErrorCode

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
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra_...
```

[↑ Back to docs](types_py_docs.md)

### `extra_options`

```
    match_tensor_expr.search_method = method_type
    match_tensor_expr.extra_options = extra_option
    match_tensor_expr.filter_expr = filter_expr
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
    match_tensor_expr = MatchTensorExpr()
    match_tensor_expr.column_expr = ColumnExpr(column_name=[vector_column_name], star=False)
    match_tenso...
```

[↑ Back to docs](types_py_docs.md)

### `Float`

```
            return dtype('int64')
        case ttypes.LogicType.Float:
            return dtype('float32')
```

[↑ Back to docs](types_py_docs.md)

### `Float16`

```
            return dtype('float64')
        case ttypes.LogicType.Float16:
            return dtype('float32')
```

[↑ Back to docs](types_py_docs.md)

### `f16`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `f16_array_value`

```
        elem_type = ElementType.ElementFloat16
        data.f16_array_value = np.asarray(embedding_data, dtype=np.float16).flatten()
    elif embeddin...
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
        elem_type = ElementType.ElementFloat32
        data.f32_array_value = np.asarray(embedding_data, dtype=np.float32).flatten()
    elif embeddin...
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
        elem_type = ElementType.ElementFloat64
        data.f64_array_value = np.asarray(embedding_data, dtype=np.float64).flatten()
    elif embeddin...
```

[↑ Back to docs](types_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `filter_expr`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra_...
```

[↑ Back to docs](types_py_docs.md)

### `find_data_type`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `flatten`

```
        elem_type = ElementType.ElementUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding_dat...
```

[↑ Back to docs](types_py_docs.md)

### `float`

```
        case ttypes.LogicType.Float:
            return dtype('float32')
        case ttypes.LogicType.Double:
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
        case ttypes.LogicType.Float:
            return dtype('float32')
        case ttypes.LogicType.Double:
```

[↑ Back to docs](types_py_docs.md)

### `float64`

```
        case ttypes.LogicType.Double:
            return dtype('float64')
        case ttypes.LogicType.Float16:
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
        case ttypes.ColumnType.ColumnInt32:
            return list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
        case...
```

[↑ Back to docs](types_py_docs.md)

### `found`

```
            return column_def.data_type
    raise KeyError(f"column name {column_name} not found in column defs")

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
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `frombuffer`

```
def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dty...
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

### `INVALID_CONSTANT_TYPE`

```
        case SparseVector([int(), *_], None):
            raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                   ...
```

[↑ Back to docs](types_py_docs.md)

### `INVALID_EMBEDDING_DATA_TYPE`

```
    if embedding_data_type == 'bit':
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} ty...
```

[↑ Back to docs](types_py_docs.md)

### `INVALID_EXPRESSION`

```
            if len(sparse_data) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match n...
```

[↑ Back to docs](types_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `InfinityException`

```
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `InitParameter`

```
        for k, v in opt_params.items():
            match_sparse_options.append(InitParameter(param_name=k, param_value=v))

```

[↑ Back to docs](types_py_docs.md)

### `Integer`

```
            return dtype('int16')
        case ttypes.LogicType.Integer:
            return dtype('int32')
```

[↑ Back to docs](types_py_docs.md)

### `Interval`

```
            return object
        case ttypes.LogicType.Interval:
            return object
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
        elem_type = ElementType.ElementInt16
        data.i16_array_value = np.asarray(embedding_data, dtype=np.int16).flatten()
    elif embedding_da...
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
        elem_type = ElementType.ElementInt32
        data.i32_array_value = np.asarray(embedding_data, dtype=np.int32).flatten()
    elif embedding_da...
```

[↑ Back to docs](types_py_docs.md)

### `i64`

```
        data.i32_array_value = np.asarray(embedding_data, dtype=np.int32).flatten()
    elif embedding_data_type in ['bigint', 'int64', 'i64']:
      ...
```

[↑ Back to docs](types_py_docs.md)

### `i64_array_idx`

```
            query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
            query_sparse_expr.i64_array_idx = indices
            query_sp...
```

[↑ Back to docs](types_py_docs.md)

### `i64_array_value`

```
        elem_type = ElementType.ElementInt64
        data.i64_array_value = np.asarray(embedding_data, dtype=np.int64).flatten()
    elif embedding_da...
```

[↑ Back to docs](types_py_docs.md)

### `i8_array_value`

```
        elem_type = ElementType.ElementInt8
        data.i8_array_value = np.asarray(embedding_data, dtype=np.int8).flatten()
    elif embedding_data_...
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
    element_type = column_data_type.physical_type.sparse_type.element_type
    index_type = column_data_type.physical_type.sparse_type.index_type
    ...
```

[↑ Back to docs](types_py_docs.md)

### `indices`

```
        case ttypes.ElementType.ElementInt8:
            indices = struct.unpack('<{}b'.format(nnz), column_vector[offset:offset + nnz])
            o...
```

[↑ Back to docs](types_py_docs.md)

### `infinity`

```
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `infinity_thrift_rpc`

```
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections impo...
```

[↑ Back to docs](types_py_docs.md)

### `int`

```
        case ttypes.LogicType.TinyInt:
            return dtype('int8')
        case ttypes.LogicType.SmallInt:
```

[↑ Back to docs](types_py_docs.md)

### `int16`

```
        case ttypes.LogicType.SmallInt:
            return dtype('int16')
        case ttypes.LogicType.Integer:
```

[↑ Back to docs](types_py_docs.md)

### `int32`

```
        case ttypes.LogicType.Integer:
            return dtype('int32')
        case ttypes.LogicType.BigInt:
```

[↑ Back to docs](types_py_docs.md)

### `int64`

```
        case ttypes.LogicType.BigInt:
            return dtype('int64')
        case ttypes.LogicType.Float:
```

[↑ Back to docs](types_py_docs.md)

### `int8`

```
        case ttypes.LogicType.TinyInt:
            return dtype('int8')
        case ttypes.LogicType.SmallInt:
```

[↑ Back to docs](types_py_docs.md)

### `interval_list`

```
    parsed_list = list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
    interval_list = []
    for value in parsed_list:
```

[↑ Back to docs](types_py_docs.md)

### `items`

```
    if opt_params is not None:
        for k, v in opt_params.items():
            match_sparse_options.append(InitParameter(param_name=k, param_value...
```

[↑ Back to docs](types_py_docs.md)

### `iter`

```
        case SparseVector([int(), *_] as indices, [int(), *_] as values):
            query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
...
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
import numpy as np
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

### `KeyError`

```
            return column_def.data_type
    raise KeyError(f"column name {column_name} not found in column defs")

```

[↑ Back to docs](types_py_docs.md)

### `keys`

```
                    query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
                    query_sparse_expr.i64_array_idx = [int(kk) for...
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

### `LiteralType`

```
        case SparseVector([int(), *_] as indices, [int(), *_] as values):
            query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
...
```

[↑ Back to docs](types_py_docs.md)

### `LogicType`

```
    match ttype.logic_type:
        case ttypes.LogicType.Boolean:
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
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `length`

```
def parse_single_str_bytes(_, bytes_data, offset):
    length = struct.unpack('I', bytes_data[offset:offset + 4])[0]
    offset += 4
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

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `literal_type`

```
        case SparseVector([int(), *_] as indices, [int(), *_] as values):
            query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
...
```

[↑ Back to docs](types_py_docs.md)

### `loads`

```
        try:
            extra_result = json.loads(res.extra_result)
        except json.JSONDecodeError:
```

[↑ Back to docs](types_py_docs.md)

### `logic_type`

```

def logic_type_to_dtype(ttype: ttypes.DataType):
    match ttype.logic_type:
```

[↑ Back to docs](types_py_docs.md)

### `logic_type_to_dtype`

```

def logic_type_to_dtype(ttype: ttypes.DataType):
    match ttype.logic_type:
```

[↑ Back to docs](types_py_docs.md)


## M

### `MatchSparseExpr`

```

    match_sparse_expr = MatchSparseExpr(column_expr=column_expr, query_sparse_expr=query_sparse_expr,
                                        metric_...
```

[↑ Back to docs](types_py_docs.md)

### `MatchTensorExpr`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra_...
```

[↑ Back to docs](types_py_docs.md)

### `MultiVector`

```
            return object
        case ttypes.LogicType.MultiVector:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `make_match_sparse_expr`

```

def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_par...
```

[↑ Back to docs](types_py_docs.md)

### `make_match_tensor_expr`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
```

[↑ Back to docs](types_py_docs.md)

### `match`

```
def logic_type_to_dtype(ttype: ttypes.DataType):
    match ttype.logic_type:
        case ttypes.LogicType.Boolean:
```

[↑ Back to docs](types_py_docs.md)

### `match_sparse_expr`

```

def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_par...
```

[↑ Back to docs](types_py_docs.md)

### `match_sparse_options`

```

    match_sparse_options = []
    if opt_params is not None:
```

[↑ Back to docs](types_py_docs.md)

### `match_tensor_expr`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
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

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
```

[↑ Back to docs](types_py_docs.md)

### `metric_type`

```

def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_par...
```

[↑ Back to docs](types_py_docs.md)

### `mid_res`

```
                for i in range(0, len(all_list), sub_dim):
                    mid_res = all_list[i:i + sub_dim]
                    mid_res_int: int ...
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
    offset += 4
    tmp_column_type = None
    single_pod_element_size = 0
```

[↑ Back to docs](types_py_docs.md)

### `NotImplementedError`

```
        case _:
            raise NotImplementedError(f"Unsupported type {ttype}")

```

[↑ Back to docs](types_py_docs.md)

### `name`

```

def find_data_type(column_name: str, column_defs: list[ttypes.ColumnDef]) -> ttypes.DataType:
    for column_def in column_defs:
```

[↑ Back to docs](types_py_docs.md)

### `next`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match next(iter(sparse_data.values())):
     ...
```

[↑ Back to docs](types_py_docs.md)

### `nnz`

```
    index_type = column_data_type.physical_type.sparse_type.index_type
    nnz = struct.unpack('I', column_vector[offset:offset + 4])[0]
    offset +=...
```

[↑ Back to docs](types_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](types_py_docs.md)

### `now`

```
            raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                    f"No values! Sparse data does not support boo...
```

[↑ Back to docs](types_py_docs.md)

### `numpy`

```
import json
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
```

[↑ Back to docs](types_py_docs.md)


## O

### `Optional`

```
from collections import defaultdict
from typing import Any, Optional
from datetime import date, time, datetime, timedelta
```

[↑ Back to docs](types_py_docs.md)

### `object`

```
        case ttypes.LogicType.Embedding:
            return object
        case ttypes.LogicType.MultiVector:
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

### `opt_params`

```
def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_para...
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
        original_column_name = column_def.name
        column_counter[ori...
```

[↑ Back to docs](types_py_docs.md)


## P

### `ParsedExpr`

```
def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra_...
```

[↑ Back to docs](types_py_docs.md)

### `param_name`

```
        for k, v in opt_params.items():
            match_sparse_options.append(InitParameter(param_name=k, param_value=v))

```

[↑ Back to docs](types_py_docs.md)

### `param_value`

```
        for k, v in opt_params.items():
            match_sparse_options.append(InitParameter(param_name=k, param_value=v))

```

[↑ Back to docs](types_py_docs.md)

### `parse_array_bytes`

```
        case ttypes.ColumnType.ColumnArray:
            return parse_array_bytes(column_data_type, column_vector)
        case _:
```

[↑ Back to docs](types_py_docs.md)

### `parse_bytes`

```
        case ttypes.ColumnType.ColumnVarchar:
            return list(parse_bytes(column_vector))
        case ttypes.ColumnType.ColumnBool:
```

[↑ Back to docs](types_py_docs.md)

### `parse_date_bytes`

```
        case ttypes.ColumnType.ColumnDate:
            return parse_date_bytes(column_vector)
        case ttypes.ColumnType.ColumnTime:
```

[↑ Back to docs](types_py_docs.md)

### `parse_datetime_bytes`

```
        case ttypes.ColumnType.ColumnDateTime:
            return parse_datetime_bytes(column_vector)
        case ttypes.ColumnType.ColumnTimestamp:
```

[↑ Back to docs](types_py_docs.md)

### `parse_interval_bytes`

```
        case ttypes.ColumnType.ColumnInterval:
            return parse_interval_bytes(column_vector)
        case ttypes.ColumnType.ColumnArray:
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
        case ttypes.LogicType.Sparse:
            parse_single_element_func = parse_single_sparse_bytes
        case ttypes.LogicType.Array:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_str_bytes`

```
        case ttypes.LogicType.Varchar:
            parse_single_element_func = parse_single_str_bytes
        case ttypes.LogicType.MultiVector:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_tensor_bytes`

```
        case ttypes.LogicType.MultiVector:
            parse_single_element_func = parse_single_tensor_bytes
        case ttypes.LogicType.Tensor:
```

[↑ Back to docs](types_py_docs.md)

### `parse_single_tensorarray_bytes`

```
        case ttypes.LogicType.TensorArray:
            parse_single_element_func = parse_single_tensorarray_bytes
        case ttypes.LogicType.Sparse...
```

[↑ Back to docs](types_py_docs.md)

### `parse_sparse_bytes`

```
        case ttypes.ColumnType.ColumnSparse:
            return parse_sparse_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.Col...
```

[↑ Back to docs](types_py_docs.md)

### `parse_tensor_bytes`

```
        case ttypes.ColumnType.ColumnMultiVector:
            return parse_tensor_bytes(column_data_type, column_vector)
        case ttypes.ColumnTyp...
```

[↑ Back to docs](types_py_docs.md)

### `parse_tensorarray_bytes`

```
        case ttypes.ColumnType.ColumnTensorArray:
            return parse_tensorarray_bytes(column_data_type, column_vector)
        case ttypes.Colu...
```

[↑ Back to docs](types_py_docs.md)

### `parse_time_bytes`

```
        case ttypes.ColumnType.ColumnTime:
            return parse_time_bytes(column_vector)
        case ttypes.ColumnType.ColumnDateTime:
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
        except json.JSONDecodeError:
            pass

```

[↑ Back to docs](types_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](types_py_docs.md)

### `physical_type`

```
        case ttypes.ColumnType.ColumnEmbedding:
            dimension = column_data_type.physical_type.embedding_type.dimension
            if column_...
```

[↑ Back to docs](types_py_docs.md)

### `polars`

```

import polars as pl
from numpy import dtype
```

[↑ Back to docs](types_py_docs.md)

### `print`

```
    offset = 0
    # print(len(column_vector))
    while offset < len(column_vector):
```

[↑ Back to docs](types_py_docs.md)


## Q

### `query_sparse_expr`

```

    query_sparse_expr = ConstantExpr()

```

[↑ Back to docs](types_py_docs.md)


## R

### `RowID`

```
            return list(struct.unpack('<{}h'.format(len(column_vector) // 2), column_vector))
        case ttypes.ColumnType.ColumnRowID:
            ...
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
                all_list = list(struct.unpack('<{}B'.format(len(column_vector)), column_vector))
                return [all_list[i:i + dimension] for...
```

[↑ Back to docs](types_py_docs.md)

### `remote_thrift`

```
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections impo...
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
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](types_py_docs.md)

### `result`

```
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `result_arr`

```
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dtype='<i2')
    result_arr[1::2] = tmp_u16
```

[↑ Back to docs](types_py_docs.md)

### `results`

```
def parse_array_bytes(column_data_type: ttypes.DataType, bytes_data):
    results = []
    offset = 0
```

[↑ Back to docs](types_py_docs.md)

### `return`

```
        case ttypes.LogicType.Boolean:
            return dtype('bool')
        case ttypes.LogicType.TinyInt:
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
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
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

### `SelectResponse`

```

def build_result(res: ttypes.SelectResponse) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], {}]:
    data_dict = {}
```

[↑ Back to docs](types_py_docs.md)

### `Series`

```
        data_list = column_vector_to_list(column_type, column_data_type, column_vectors)
        # data_series = pd.Series(data_list, dtype=logic_type...
```

[↑ Back to docs](types_py_docs.md)

### `SmallInt`

```
            return dtype('int8')
        case ttypes.LogicType.SmallInt:
            return dtype('int16')
```

[↑ Back to docs](types_py_docs.md)

### `Sparse`

```
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `SparseDoubleArray`

```
        case SparseVector([int(), *_] as indices, [float(), *_] as values):
            query_sparse_expr.literal_type = LiteralType.SparseDoubleArray...
```

[↑ Back to docs](types_py_docs.md)

### `SparseIntegerArray`

```
        case SparseVector([int(), *_] as indices, [int(), *_] as values):
            query_sparse_expr.literal_type = LiteralType.SparseIntegerArray
...
```

[↑ Back to docs](types_py_docs.md)

### `SparseVector`

```
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `search_method`

```
    match_tensor_expr.column_expr = ColumnExpr(column_name=[vector_column_name], star=False)
    match_tensor_expr.search_method = method_type
    mat...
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
    tmp_column_type = None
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

### `sparse`

```
        case ttypes.ColumnType.ColumnSparse:
            return parse_sparse_bytes(column_data_type, column_vector)
        case ttypes.ColumnType.Col...
```

[↑ Back to docs](types_py_docs.md)

### `sparse_data`

```

def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_par...
```

[↑ Back to docs](types_py_docs.md)

### `sparse_type`

```
def parse_single_sparse_bytes(column_data_type: ttypes.DataType, column_vector, offset):
    dimension = column_data_type.physical_type.sparse_type.di...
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
    match_tensor_expr = MatchTensorExpr()
    match_tensor_expr.column_expr = ColumnExpr(column_name=[vector_column_name], star=False)
    match_tenso...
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
        date_list.append((epoch + timedelta(days=value)).strftime('%Y-%m-%d'))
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
                for i in rang...
```

[↑ Back to docs](types_py_docs.md)

### `support`

```
        case _:
            raise NotImplementedError(f"Unsupported type {ttype}")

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

### `Tensor`

```
            return object
        case ttypes.LogicType.Tensor:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `TensorArray`

```
            return object
        case ttypes.LogicType.TensorArray:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `Time`

```
            return object
        case ttypes.LogicType.Time:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `Timestamp`

```
            return object
        case ttypes.LogicType.Timestamp:
            return object
```

[↑ Back to docs](types_py_docs.md)

### `TinyInt`

```
            return dtype('bool')
        case ttypes.LogicType.TinyInt:
            return dtype('int8')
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
    offset += 4
    tensor_data = tensor_to_list(column_data_type, bytes_data[offset:offset + length])
    offset += length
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
from typing import Any, Optional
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
from typing import Any, Optional
from datetime import date, time, datetime, timedelta

```

[↑ Back to docs](types_py_docs.md)

### `tinyint`

```
        raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Invalid embedding {embedding_data[0]} type")
    elif embedding_data_type in ...
```

[↑ Back to docs](types_py_docs.md)

### `tmp_column_type`

```
    offset += 4
    tmp_column_type = None
    single_pod_element_size = 0
```

[↑ Back to docs](types_py_docs.md)

### `tmp_u16`

```
def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
    result_arr = np.zeros(2 * len(tmp_u16), dty...
```

[↑ Back to docs](types_py_docs.md)

### `to_dict`

```
    # print("indices: {}, values: {}".format(indices, values))
    return SparseVector(list(indices), list(values)).to_dict(), offset

```

[↑ Back to docs](types_py_docs.md)

### `topn`

```

def make_match_sparse_expr(vector_column_name: str, sparse_data: SparseVector | dict, metric_type: str, topn: int,
                           opt_par...
```

[↑ Back to docs](types_py_docs.md)

### `total_seconds`

```
    for value in parsed_list:
        interval_list.append(str(timedelta(seconds=value).total_seconds()) + 's')
    return interval_list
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
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections impo...
```

[↑ Back to docs](types_py_docs.md)

### `ttypes`

```
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections impo...
```

[↑ Back to docs](types_py_docs.md)

### `tuple`

```

def build_result(res: ttypes.SelectResponse) -> tuple[dict[str | Any, list[Any, Any]], dict[str | Any, Any], {}]:
    data_dict = {}
```

[↑ Back to docs](types_py_docs.md)

### `type`

```
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from collections impo...
```

[↑ Back to docs](types_py_docs.md)

### `typing`

```
from collections import defaultdict
from typing import Any, Optional
from datetime import date, time, datetime, timedelta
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
                    result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1...
```

[↑ Back to docs](types_py_docs.md)

### `u007d`

```
                        mid_res_int = mid_res_int * 256 + j
                    result.append([f"\u007b0:0{dimension}b\u007d".format(mid_res_int)[::-1...
```

[↑ Back to docs](types_py_docs.md)

### `u8_array_value`

```
        elem_type = ElementType.ElementUInt8
        data.u8_array_value = np.asarray(embedding_data, dtype=np.uint8).flatten()
    elif embedding_dat...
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
        case ttypes.ColumnType.ColumnInt32:
            return list(struct.unpack('<{}i'.format(len(column_vector) // 4), column_vector))
        case...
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
import numpy as np
from infinity.common import VEC, SparseVector, InfinityException
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
```

[↑ Back to docs](types_py_docs.md)

### `ValueError`

```
                if dimension % 8 != 0:
                    raise ValueError(f"Unsupported dimension {dimension}")
                sub_dim: int = dimen...
```

[↑ Back to docs](types_py_docs.md)

### `Varchar`

```
            return dtype('float32')
        case ttypes.LogicType.Varchar:
            return dtype('str')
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
        date_list.append((epoch + timedelta(days=value)).strftime('%Y-%m-%d'))
```

[↑ Back to docs](types_py_docs.md)

### `values`

```
        case ttypes.ElementType.ElementUInt8:
            values = struct.unpack('<{}B'.format(nnz), column_vector[offset:offset + nnz])
            o...
```

[↑ Back to docs](types_py_docs.md)

### `vector`

```

def bf16_bytes_to_float32_list(column_vector):
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
```

[↑ Back to docs](types_py_docs.md)

### `vector_column_name`

```

def make_match_tensor_expr(vector_column_name: str, embedding_data: VEC, embedding_data_type: str, method_type: str,
                           extra...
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
    tmp_u16 = np.frombuffer(column_vector, dtype='<i2')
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
