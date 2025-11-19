# Keywords Index: query_builder.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/query_builder.py`
**Total Keywords:** 390

---


## A

### `ABC`

```

from abc import ABC
from typing import List, Optional, Any
```

[↑ Back to docs](query_builder_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Add`

```

        # Add arguments to function
        tensor_parsed_expr = ParsedExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `Any`

```
from abc import ABC
from typing import List, Optional, Any

```

[↑ Back to docs](query_builder_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `Asc`

```
                    parsed_expr = ParsedExpr(type=expr_type)
                    order_by_flag: bool = order_by_expr[1] == SortType.Asc
              ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `abc`

```

from abc import ABC
from typing import List, Optional, Any
```

[↑ Back to docs](query_builder_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `all`

```
        if isinstance(embedding_data, FDE):
            # Handle FDE function call
            return self._handle_fde_match_dense(
```

[↑ Back to docs](query_builder_py_docs.md)

### `allowed`

```
                    if k == "topn":
                        raise InfinityException(ErrorCode.INVALID_EXPRESSION, "topn is not allowed in fusion param...
```

[↑ Back to docs](query_builder_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `annotations`

```

from __future__ import annotations

```

[↑ Back to docs](query_builder_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `append`

```
                            bitunit |= (1 << bit_idx)
                    new_embedding_data.append(bitunit)
                embedding_data = new_embe...
```

[↑ Back to docs](query_builder_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `arguments`

```
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id", arguments=[])
                    expr_type = Par...
```

[↑ Back to docs](query_builder_py_docs.md)

### `as`

```

import numpy as np
import pandas as pd
```

[↑ Back to docs](query_builder_py_docs.md)

### `asc`

```
                    order_by_flag: bool = order_by_expr[1] == SortType.Asc
                    order_by_expr = OrderByExpr(expr=parsed_expr, asc=order...
```

[↑ Back to docs](query_builder_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](query_builder_py_docs.md)

### `bf16_array_value`

```
            elem_type = ElementType.ElementBFloat16
            data.bf16_array_value = embedding_data
        else:
```

[↑ Back to docs](query_builder_py_docs.md)

### `bfloat16`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `bit`

```

        if embedding_data_type == "bit":
            if len(embedding_data) % 8 != 0:
```

[↑ Back to docs](query_builder_py_docs.md)

### `bit_idx`

```
                    bitunit = 0
                    for bit_idx in range(8):
                        if embedding_data[i * 8 + bit_idx] > 0:
```

[↑ Back to docs](query_builder_py_docs.md)

### `bitunit`

```
                for i in range(dimesions):
                    bitunit = 0
                    for bit_idx in range(8):
```

[↑ Back to docs](query_builder_py_docs.md)

### `bool`

```
            sort: Optional[List[OrderByExpr]],
            total_hits_count: Optional[bool]
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `but`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](query_builder_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Check`

```

        # Check if this is an FDE object
        if isinstance(embedding_data, FDE):
```

[↑ Back to docs](query_builder_py_docs.md)

### `ColumnExpr`

```

        column_expr = ColumnExpr(column_name=[vector_column_name], star=False)

```

[↑ Back to docs](query_builder_py_docs.md)

### `ConstantExpr`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Convert`

```

        # Convert distance type
        dist_type = KnnDistanceType.L2
```

[↑ Back to docs](query_builder_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `Cosine`

```
        elif distance_type == "cosine" or distance_type == "cos":
            dist_type = KnnDistanceType.Cosine
        elif distance_type == "ip":
```

[↑ Back to docs](query_builder_py_docs.md)

### `Create`

```

        # Create FDE function expression
        fde_function = FunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `call`

```
        if isinstance(embedding_data, FDE):
            # Handle FDE function call
            return self._handle_fde_match_dense(
```

[↑ Back to docs](query_builder_py_docs.md)

### `case`

```
            match column:
                case "*":
                    column_expr = ColumnExpr(star=True, column_name=[])
```

[↑ Back to docs](query_builder_py_docs.md)

### `casting`

```

        # type casting for regular embedding data
        if isinstance(embedding_data, list):
```

[↑ Back to docs](query_builder_py_docs.md)

### `class`

```

class Query(ABC):
    def __init__(
```

[↑ Back to docs](query_builder_py_docs.md)

### `column`

```
            self,
            columns: Optional[List[ParsedExpr]],
            highlight: Optional[List[ParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `column_expr`

```

        column_expr = ColumnExpr(column_name=[vector_column_name], star=False)

```

[↑ Back to docs](query_builder_py_docs.md)

### `column_name`

```
            self,
            vector_column_name: str,
            embedding_data: VEC,
```

[↑ Back to docs](query_builder_py_docs.md)

### `columns`

```
            self,
            columns: Optional[List[ParsedExpr]],
            highlight: Optional[List[ParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `common`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `condition`

```
from pyarrow import Table
from sqlglot import condition, maybe_parse

```

[↑ Back to docs](query_builder_py_docs.md)

### `constant`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `constant_exp`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `constant_expr`

```
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value=limit)
        expr_type = ParsedExprType(constant_expr=constant_exp)
  ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `cos`

```
            dist_type = KnnDistanceType.L2
        elif distance_type == "cosine" or distance_type == "cos":
            dist_type = KnnDistanceType.C...
```

[↑ Back to docs](query_builder_py_docs.md)

### `cosine`

```
            dist_type = KnnDistanceType.L2
        elif distance_type == "cosine" or distance_type == "cos":
            dist_type = KnnDistanceType.C...
```

[↑ Back to docs](query_builder_py_docs.md)

### `create_timestamp`

```
                    select_list.append(parsed_expr)
                case "_create_timestamp":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)


## D

### `DataFrame`

```

    def to_df(self) -> (pd.DataFrame, {}):
        df_dict = {}
```

[↑ Back to docs](query_builder_py_docs.md)

### `Don`

```
        )
        # Don't set embedding_data at all for FDE queries

```

[↑ Back to docs](query_builder_py_docs.md)

### `DoubleTensor`

```
        tensor_constant = ConstantExpr()
        tensor_constant.literal_type = LiteralType.DoubleTensor
        tensor_constant.f64_tensor_value = fd...
```

[↑ Back to docs](query_builder_py_docs.md)

### `data`

```
            vector_column_name: str,
            embedding_data: VEC,
            embedding_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `data_dict`

```
        df_dict = {}
        data_dict, data_type_dict, extra_result = self.to_result()
        for k, v in data_dict.items():
```

[↑ Back to docs](query_builder_py_docs.md)

### `data_series`

```
        for k, v in data_dict.items():
            data_series = pd.Series(v, dtype=logic_type_to_dtype(data_type_dict[k]))
            df_dict[k] = d...
```

[↑ Back to docs](query_builder_py_docs.md)

### `data_type_dict`

```
        df_dict = {}
        data_dict, data_type_dict, extra_result = self.to_result()
        for k, v in data_dict.items():
```

[↑ Back to docs](query_builder_py_docs.md)

### `dataframe`

```
    def to_pl(self) -> (pl.DataFrame, {}):
        dataframe, extra_result = self.to_df()
        return pl.from_pandas(dataframe), extra_result
```

[↑ Back to docs](query_builder_py_docs.md)

### `def`

```
class Query(ABC):
    def __init__(
            self,
```

[↑ Back to docs](query_builder_py_docs.md)

### `delete_timestamp`

```
                    select_list.append(parsed_expr)
                case "_delete_timestamp":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `df_dict`

```
    def to_df(self) -> (pd.DataFrame, {}):
        df_dict = {}
        data_dict, data_type_dict, extra_result = self.to_result()
```

[↑ Back to docs](query_builder_py_docs.md)

### `dict`

```
            vector_column_name: str,
            sparse_data: SparseVector | dict,
            metric_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `difference`

```
            filter_expr=optional_filter,
            query_embedding_expr=fde_function,  # This is the key difference
        )
```

[↑ Back to docs](query_builder_py_docs.md)

### `dimension`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `dimesions`

```
                new_embedding_data = []
                dimesions = int(len(embedding_data) / 8)
                for i in range(dimesions):
```

[↑ Back to docs](query_builder_py_docs.md)

### `disable`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `dist_type`

```

        dist_type = KnnDistanceType.L2
        if distance_type == "l2":
```

[↑ Back to docs](query_builder_py_docs.md)

### `distance`

```
            embedding_data_type: str,
            distance_type: str,
            topn: int,
```

[↑ Back to docs](query_builder_py_docs.md)

### `distance_factors`

```
                    select_list.append(parsed_expr)
                case "_distance_factors":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `distance_type`

```
            embedding_data_type: str,
            distance_type: str,
            topn: int,
```

[↑ Back to docs](query_builder_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](query_builder_py_docs.md)

### `double`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `dtype`

```
from infinity.remote_thrift.types import (
    logic_type_to_dtype,
    make_match_tensor_expr,
```

[↑ Back to docs](query_builder_py_docs.md)


## E

### `ElementBFloat16`

```
        elif embedding_data_type == "bfloat16":
            elem_type = ElementType.ElementBFloat16
            data.bf16_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementBit`

```
        if embedding_data_type == "bit":
            elem_type = ElementType.ElementBit
            data.u8_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementFloat16`

```
        elif embedding_data_type == "float16":
            elem_type = ElementType.ElementFloat16
            data.f16_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementFloat32`

```
        data = EmbeddingData()
        elem_type = ElementType.ElementFloat32
        if embedding_data_type == "bit":
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementFloat64`

```
        elif embedding_data_type in ["double", "float64"]:
            elem_type = ElementType.ElementFloat64
            data.f64_array_value = embed...
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementInt16`

```
        elif embedding_data_type == "int16":
            elem_type = ElementType.ElementInt16
            data.i16_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementInt32`

```
        elif embedding_data_type in ["int", "int32"]:
            elem_type = ElementType.ElementInt32
            data.i32_array_value = embedding_da...
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementInt64`

```
        elif embedding_data_type == "int64":
            elem_type = ElementType.ElementInt64
            data.i64_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementInt8`

```
        elif embedding_data_type == "int8":
            elem_type = ElementType.ElementInt8
            data.i8_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementType`

```
        data = EmbeddingData()
        elem_type = ElementType.ElementFloat32
        if embedding_data_type == "bit":
```

[↑ Back to docs](query_builder_py_docs.md)

### `ElementUInt8`

```
        elif embedding_data_type == "uint8":
            elem_type = ElementType.ElementUInt8
            data.u8_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `EmbeddingData`

```

        data = EmbeddingData()
        elem_type = ElementType.ElementFloat32
```

[↑ Back to docs](query_builder_py_docs.md)

### `Embeddings`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `ErrorCode`

```
from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
from infinity.remote_thrift.infi...
```

[↑ Back to docs](query_builder_py_docs.md)

### `ExplainQuery`

```

class ExplainQuery(Query):
    def __init__(
```

[↑ Back to docs](query_builder_py_docs.md)

### `ExplainType`

```
            sort: Optional[List[OrderByExpr]],
            explain_type: Optional[ExplainType],
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `elem_type`

```
        data = EmbeddingData()
        elem_type = ElementType.ElementFloat32
        if embedding_data_type == "bit":
```

[↑ Back to docs](query_builder_py_docs.md)

### `element_type`

```
                vector_column_name=fusion_params["field"], embedding_data=fusion_params["query_tensor"],
                embedding_data_type=fusion_pa...
```

[↑ Back to docs](query_builder_py_docs.md)

### `elif`

```
            embedding_data = embedding_data
        elif isinstance(embedding_data, tuple):
            embedding_data = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `else`

```
            embedding_data = embedding_data.tolist()
        else:
            raise InfinityException(
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedded`

```
            raise InfinityException(
                ErrorCode.INVALID_TOPK_TYPE, f"Invalid topn, type should be embedded, but get {type(topn)}"
     ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedding`

```
            vector_column_name: str,
            embedding_data: VEC,
            embedding_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedding_data`

```
            vector_column_name: str,
            embedding_data: VEC,
            embedding_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedding_data_type`

```
            embedding_data: VEC,
            embedding_data_type: str,
            distance_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `errors`

```
from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
from infinity.remote_thrift.infi...
```

[↑ Back to docs](query_builder_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `explain`

```
            sort: Optional[List[OrderByExpr]],
            explain_type: Optional[ExplainType],
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `explain_type`

```
            sort: Optional[List[OrderByExpr]],
            explain_type: Optional[ExplainType],
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `expr`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `expr_type`

```
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value=limit)
        expr_type = ParsedExprType(constant_expr=constant_exp)
  ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `expression`

```

        # Create FDE function expression
        fde_function = FunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `extra_option`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityThriftQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `extra_options`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityThriftQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `extra_result`

```
        df_dict = {}
        data_dict, data_type_dict, extra_result = self.to_result()
        for k, v in data_dict.items():
```

[↑ Back to docs](query_builder_py_docs.md)


## F

### `FDE`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `FIXME`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `False`

```
    ):
        super().__init__(columns, highlight, search, filter, groupby, having, limit, offset, sort, False)
        self.explain_type = explain_t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `FunctionExpr`

```
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id", arguments=[])
                    expr_type = Par...
```

[↑ Back to docs](query_builder_py_docs.md)

### `FusionExpr`

```
            self._search.fusion_exprs = list()
        fusion_expr = FusionExpr()
        fusion_expr.method = method
```

[↑ Back to docs](query_builder_py_docs.md)

### `f16_array_value`

```
            elem_type = ElementType.ElementFloat16
            data.f16_array_value = embedding_data
        elif embedding_data_type == "bfloat16":
```

[↑ Back to docs](query_builder_py_docs.md)

### `f32_array_value`

```
            elem_type = ElementType.ElementFloat32
            data.f32_array_value = embedding_data
        elif embedding_data_type in ["double", "f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `f64_array_value`

```
            elem_type = ElementType.ElementFloat64
            data.f64_array_value = embedding_data
        elif embedding_data_type == "float16":
```

[↑ Back to docs](query_builder_py_docs.md)

### `f64_tensor_value`

```
        tensor_constant.literal_type = LiteralType.DoubleTensor
        tensor_constant.f64_tensor_value = fde_data.tensor_data

```

[↑ Back to docs](query_builder_py_docs.md)

### `fde_data`

```
            column_expr: ColumnExpr,
            fde_data: FDE,
            embedding_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `fde_function`

```
        # Create FDE function expression
        fde_function = FunctionExpr()
        fde_function.function_name = "FDE"
```

[↑ Back to docs](query_builder_py_docs.md)

### `field`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `fields`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityThriftQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `filter`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `filter_expr`

```
            opt_params=knn_opt_params,
            filter_expr=optional_filter,
        )
```

[↑ Back to docs](query_builder_py_docs.md)

### `final_option_text`

```
        fusion_expr.method = method
        final_option_text = f"topn={topn}"
        if method in ["rrf", "weighted_sum"]:
```

[↑ Back to docs](query_builder_py_docs.md)

### `float`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `float16`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `float32`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `float64`

```

        if embedding_data_type in ["float", "float32", "double", "float64", "float16", "bfloat16"]:
            embedding_data = [float(x) for x in e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `from`

```

from __future__ import annotations

```

[↑ Back to docs](query_builder_py_docs.md)

### `from_pandas`

```
        dataframe, extra_result = self.to_df()
        return pl.from_pandas(dataframe), extra_result

```

[↑ Back to docs](query_builder_py_docs.md)

### `func_expr`

```
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id", arguments=[])
                    expr_type = Par...
```

[↑ Back to docs](query_builder_py_docs.md)

### `function`

```
        if isinstance(embedding_data, FDE):
            # Handle FDE function call
            return self._handle_fde_match_dense(
```

[↑ Back to docs](query_builder_py_docs.md)

### `function_expr`

```
                    func_expr = FunctionExpr(function_name="row_id", arguments=[])
                    expr_type = ParsedExprType(function_expr=func_e...
```

[↑ Back to docs](query_builder_py_docs.md)

### `function_name`

```
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id", arguments=[])
                    expr_type = Par...
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion`

```

    def fusion(self, method: str, topn: int, fusion_params: Optional[dict]) -> InfinityThriftQueryBuilder:
        if self._search is None:
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_expr`

```
            self._search = SearchExpr()
        if self._search.fusion_exprs is None:
            self._search.fusion_exprs = list()
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_exprs`

```
            self._search = SearchExpr()
        if self._search.fusion_exprs is None:
            self._search.fusion_exprs = list()
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_params`

```

    def fusion(self, method: str, topn: int, fusion_params: Optional[dict]) -> InfinityThriftQueryBuilder:
        if self._search is None:
```

[↑ Back to docs](query_builder_py_docs.md)


## G

### `GenericMatchExpr`

```
        )
        generic_match_expr = GenericMatchExpr(match_vector_expr=knn_expr)
        self._search.match_exprs.append(generic_match_expr)
```

[↑ Back to docs](query_builder_py_docs.md)

### `generic_match_expr`

```
        )
        generic_match_expr = GenericMatchExpr(match_vector_expr=knn_expr)
        self._search.match_exprs.append(generic_match_expr)
```

[↑ Back to docs](query_builder_py_docs.md)

### `get`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `get_search_optional_filter_from_opt_params`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `group_by`

```
    
    def group_by(self, columns: List[str] | str) -> InfinityThriftQueryBuilder:
        group_by_list: List[ParsedExpr] = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `group_by_list`

```
    def group_by(self, columns: List[str] | str) -> InfinityThriftQueryBuilder:
        group_by_list: List[ParsedExpr] = []
        if isinstance(col...
```

[↑ Back to docs](query_builder_py_docs.md)

### `groupby`

```
            filter: Optional[ParsedExpr],
            groupby: Optional[List[ParsedExpr]],
            having: Optional[ParsedExpr],
```

[↑ Back to docs](query_builder_py_docs.md)


## H

### `Hamming`

```
        elif distance_type == "hamming":
            dist_type = KnnDistanceType.Hamming
        else:
```

[↑ Back to docs](query_builder_py_docs.md)

### `Handle`

```
        if isinstance(embedding_data, FDE):
            # Handle FDE function call
            return self._handle_fde_match_dense(
```

[↑ Back to docs](query_builder_py_docs.md)

### `How`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `hamming`

```
            dist_type = KnnDistanceType.InnerProduct
        elif distance_type == "hamming":
            dist_type = KnnDistanceType.Hamming
```

[↑ Back to docs](query_builder_py_docs.md)

### `have`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `having`

```
            groupby: Optional[List[ParsedExpr]],
            having: Optional[ParsedExpr],
            limit: Optional[ParsedExpr],
```

[↑ Back to docs](query_builder_py_docs.md)

### `having_expr`

```
    def having(self, having: Optional[str]) -> InfinityThriftQueryBuilder:
        having_expr = traverse_conditions(condition(having))
        self._...
```

[↑ Back to docs](query_builder_py_docs.md)

### `highlight`

```
            columns: Optional[List[ParsedExpr]],
            highlight: Optional[List[ParsedExpr]],
            search: Optional[SearchExpr],
```

[↑ Back to docs](query_builder_py_docs.md)

### `highlight_list`

```
    def highlight(self, columns: Optional[list]) -> InfinityThriftQueryBuilder:
        highlight_list: List[ParsedExpr] = []
        for column in co...
```

[↑ Back to docs](query_builder_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)


## I

### `INVALID_DATA_TYPE`

```
            raise InfinityException(
                ErrorCode.INVALID_DATA_TYPE,
                f"Invalid embedding data, type should be embedded, b...
```

[↑ Back to docs](query_builder_py_docs.md)

### `INVALID_EMBEDDING_DATA_TYPE`

```
                raise InfinityException(
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit mus...
```

[↑ Back to docs](query_builder_py_docs.md)

### `INVALID_EXPRESSION`

```
                    if k == "topn":
                        raise InfinityException(ErrorCode.INVALID_EXPRESSION, "topn is not allowed in fusion param...
```

[↑ Back to docs](query_builder_py_docs.md)

### `INVALID_KNN_DISTANCE_TYPE`

```
        else:
            raise InfinityException(ErrorCode.INVALID_KNN_DISTANCE_TYPE, f"Invalid distance type {distance_type}")

```

[↑ Back to docs](query_builder_py_docs.md)

### `INVALID_TOPK_TYPE`

```
            raise InfinityException(
                ErrorCode.INVALID_TOPK_TYPE, f"Invalid topn, type should be embedded, but get {type(topn)}"
     ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfinityException`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfinityThriftQueryBuilder`

```

class InfinityThriftQueryBuilder(ABC):
    def __init__(self, table):
```

[↑ Back to docs](query_builder_py_docs.md)

### `InitParameter`

```
                value = v.lower()
                knn_opt_params.append(InitParameter(key, value))

```

[↑ Back to docs](query_builder_py_docs.md)

### `InnerProduct`

```
        elif distance_type == "ip":
            dist_type = KnnDistanceType.InnerProduct
        elif distance_type == "hamming":
```

[↑ Back to docs](query_builder_py_docs.md)

### `Int64`

```
        elif embedding_data_type == "int64":
            elem_type = ElementType.ElementInt64
            data.i64_array_value = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `Invalid`

```
            raise InfinityException(
                ErrorCode.INVALID_TOPK_TYPE, f"Invalid topn, type should be embedded, but get {type(topn)}"
     ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i16_array_value`

```
            elem_type = ElementType.ElementInt16
            data.i16_array_value = embedding_data
        elif embedding_data_type in ["int", "int32"...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i32_array_value`

```
            elem_type = ElementType.ElementInt32
            data.i32_array_value = embedding_data
        elif embedding_data_type == "int64":
```

[↑ Back to docs](query_builder_py_docs.md)

### `i64_array_value`

```
            elem_type = ElementType.ElementInt64
            data.i64_array_value = embedding_data
        elif embedding_data_type in ["float", "floa...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i64_value`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i8_array_value`

```
            elem_type = ElementType.ElementInt8
            data.i8_array_value = embedding_data
        elif embedding_data_type == "int16":
```

[↑ Back to docs](query_builder_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `import`

```

from __future__ import annotations

```

[↑ Back to docs](query_builder_py_docs.md)

### `infinity`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `infinity_thrift_rpc`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.remote_thrift.types import (
```

[↑ Back to docs](query_builder_py_docs.md)

### `int`

```
            distance_type: str,
            topn: int,
            knn_params: {} = None,
```

[↑ Back to docs](query_builder_py_docs.md)

### `int16`

```

        if embedding_data_type in ["uint8", "int8", "int16", "int32", "int", "int64"]:
            embedding_data = [int(x) for x in embedding_data]
```

[↑ Back to docs](query_builder_py_docs.md)

### `int32`

```

        if embedding_data_type in ["uint8", "int8", "int16", "int32", "int", "int64"]:
            embedding_data = [int(x) for x in embedding_data]
```

[↑ Back to docs](query_builder_py_docs.md)

### `int64`

```

        if embedding_data_type in ["uint8", "int8", "int16", "int32", "int", "int64"]:
            embedding_data = [int(x) for x in embedding_data]
```

[↑ Back to docs](query_builder_py_docs.md)

### `int8`

```

        if embedding_data_type in ["uint8", "int8", "int16", "int32", "int", "int64"]:
            embedding_data = [int(x) for x in embedding_data]
```

[↑ Back to docs](query_builder_py_docs.md)

### `isinstance`

```

        if not isinstance(topn, int):
            raise InfinityException(
```

[↑ Back to docs](query_builder_py_docs.md)

### `items`

```
            optional_filter = get_search_optional_filter_from_opt_params(knn_params)
            for k, v in knn_params.items():
                key =...
```

[↑ Back to docs](query_builder_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `KnnDistanceType`

```

        dist_type = KnnDistanceType.L2
        if distance_type == "l2":
```

[↑ Back to docs](query_builder_py_docs.md)

### `KnnExpr`

```

        knn_expr = KnnExpr(
            column_expr=column_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `key`

```
            for k, v in knn_params.items():
                key = k.lower()
                value = v.lower()
```

[↑ Back to docs](query_builder_py_docs.md)

### `knn_expr`

```

        knn_expr = KnnExpr(
            column_expr=column_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `knn_opt_params`

```

        knn_opt_params = []
        optional_filter = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `knn_params`

```
            topn: int,
            knn_params: {} = None,
    ) -> InfinityThriftQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `List`

```
from abc import ABC
from typing import List, Optional, Any

```

[↑ Back to docs](query_builder_py_docs.md)

### `LiteralType`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `len`

```
        if embedding_data_type == "bit":
            if len(embedding_data) % 8 != 0:
                raise InfinityException(
```

[↑ Back to docs](query_builder_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `limit`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](query_builder_py_docs.md)

### `limit_expr`

```
        expr_type = ParsedExprType(constant_expr=constant_exp)
        limit_expr = ParsedExpr(type=expr_type)
        self._limit = limit_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](query_builder_py_docs.md)

### `list`

```
            self._search = SearchExpr()
            self._search.match_exprs = list()

```

[↑ Back to docs](query_builder_py_docs.md)

### `literal_type`

```
    def limit(self, limit: Optional[int]) -> InfinityThriftQueryBuilder:
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value...
```

[↑ Back to docs](query_builder_py_docs.md)

### `logic_type_to_dtype`

```
from infinity.remote_thrift.types import (
    logic_type_to_dtype,
    make_match_tensor_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `lower`

```
            for k, v in knn_params.items():
                key = k.lower()
                value = v.lower()
```

[↑ Back to docs](query_builder_py_docs.md)


## M

### `MatchExpr`

```
        )
        generic_match_expr = GenericMatchExpr(match_vector_expr=knn_expr)
        self._search.match_exprs.append(generic_match_expr)
```

[↑ Back to docs](query_builder_py_docs.md)

### `make_match_sparse_expr`

```
    make_match_tensor_expr,
    make_match_sparse_expr,
)
```

[↑ Back to docs](query_builder_py_docs.md)

### `make_match_tensor_expr`

```
    logic_type_to_dtype,
    make_match_tensor_expr,
    make_match_sparse_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match`

```
    logic_type_to_dtype,
    make_match_tensor_expr,
    make_match_sparse_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_dense`

```

    def match_dense(
            self,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_expr`

```
            self._search = SearchExpr()
            self._search.match_exprs = list()

```

[↑ Back to docs](query_builder_py_docs.md)

### `match_exprs`

```
            self._search = SearchExpr()
            self._search.match_exprs = list()

```

[↑ Back to docs](query_builder_py_docs.md)

### `match_sparse`

```
    make_match_tensor_expr,
    make_match_sparse_expr,
)
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_sparse_expr`

```
    make_match_tensor_expr,
    make_match_sparse_expr,
)
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_tensor`

```
    logic_type_to_dtype,
    make_match_tensor_expr,
    make_match_sparse_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_tensor_expr`

```
    logic_type_to_dtype,
    make_match_tensor_expr,
    make_match_sparse_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_text`

```

    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_text_expr`

```
        match_expr.options_text = options_text
        generic_match_expr = GenericMatchExpr(match_text_expr=match_expr)
        self._search.match_ex...
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_vector_expr`

```
        )
        generic_match_expr = GenericMatchExpr(match_vector_expr=knn_expr)
        self._search.match_exprs.append(generic_match_expr)
```

[↑ Back to docs](query_builder_py_docs.md)

### `matching_text`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityThriftQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `maxsim`

```
            embedding_data_type=query_data_type,
            method_type="maxsim",
            extra_option=option_str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `maybe_parse`

```
from pyarrow import Table
from sqlglot import condition, maybe_parse

```

[↑ Back to docs](query_builder_py_docs.md)

### `method`

```
            embedding_data_type=query_data_type,
            method_type="maxsim",
            extra_option=option_str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `method_type`

```
            embedding_data_type=query_data_type,
            method_type="maxsim",
            extra_option=option_str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `metric_type`

```
            sparse_data: SparseVector | dict,
            metric_type: str,
            topn: int,
```

[↑ Back to docs](query_builder_py_docs.md)

### `must`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)


## N

### `None`

```
        self._table = table
        self._columns = None
        self._highlight = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `ndarray`

```
            embedding_data = embedding_data
        elif isinstance(embedding_data, np.ndarray):
            embedding_data = embedding_data.tolist()
```

[↑ Back to docs](query_builder_py_docs.md)

### `new_embedding_data`

```
            else:
                new_embedding_data = []
                dimesions = int(len(embedding_data) / 8)
```

[↑ Back to docs](query_builder_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `numpy`

```

import numpy as np
import pandas as pd
```

[↑ Back to docs](query_builder_py_docs.md)


## O

### `Optional`

```
from abc import ABC
from typing import List, Optional, Any

```

[↑ Back to docs](query_builder_py_docs.md)

### `OrderByExpr`

```
            offset: Optional[ParsedExpr],
            sort: Optional[List[OrderByExpr]],
            total_hits_count: Optional[bool]
```

[↑ Back to docs](query_builder_py_docs.md)

### `object`

```

        # Check if this is an FDE object
        if isinstance(embedding_data, FDE):
```

[↑ Back to docs](query_builder_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `offset`

```
            limit: Optional[ParsedExpr],
            offset: Optional[ParsedExpr],
            sort: Optional[List[OrderByExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `offset_expr`

```
        expr_type = ParsedExprType(constant_expr=constant_exp)
        offset_expr = ParsedExpr(type=expr_type)
        self._offset = offset_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `only`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `opt_params`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `option`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `option_kv`

```

    def option(self, option_kv: {}):
        if 'total_hits_count' in option_kv:
```

[↑ Back to docs](query_builder_py_docs.md)

### `option_str`

```
            self._search.match_exprs = list()
        option_str = f"topn={topn}"
        optional_filter = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `optional`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `optional_filter`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `optional_match_tensor_expr`

```
        elif method in ["match_tensor"]:
            fusion_expr.optional_match_tensor_expr = make_match_tensor_expr(
                vector_column_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `options_text`

```
        match_expr.matching_text = matching_text
        options_text = f"topn={topn}"
        if extra_options is not None:
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityThriftQueryBuilder:
        sort_list: List[OrderByExpr] = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr_list`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityThriftQueryBuilder:
        sort_list: List[OrderByExpr] = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr_str`

```
        for order_by_expr in order_by_expr_list:
            order_by_expr_str = str

```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_flag`

```
                    parsed_expr = ParsedExpr(type=expr_type)
                    order_by_flag: bool = order_by_expr[1] == SortType.Asc
              ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `output`

```

    def output(self, columns: Optional[list]) -> InfinityThriftQueryBuilder:
        self._columns = columns
```

[↑ Back to docs](query_builder_py_docs.md)


## P

### `ParsedExpr`

```
            self,
            columns: Optional[List[ParsedExpr]],
            highlight: Optional[List[ParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `ParsedExprType`

```
        constant_exp = ConstantExpr(literal_type=LiteralType.Int64, i64_value=limit)
        expr_type = ParsedExprType(constant_expr=constant_exp)
  ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Physical`

```

    def explain(self, explain_type=ExplainType.Physical) -> Any:
        query = ExplainQuery(
```

[↑ Back to docs](query_builder_py_docs.md)

### `pandas`

```
import numpy as np
import pandas as pd
import polars as pl
```

[↑ Back to docs](query_builder_py_docs.md)

### `parameters`

```

        # Handle optional parameters
        knn_opt_params = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `params`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `parse_expr`

```
    make_match_tensor_expr,
    make_match_sparse_expr,
)
```

[↑ Back to docs](query_builder_py_docs.md)

### `parsed_expr`

```
                    expr_type = ParsedExprType(column_expr=column_expr)
                    parsed_expr = ParsedExpr(type=expr_type)
                 ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `polars`

```
import pandas as pd
import polars as pl
import pyarrow as pa
```

[↑ Back to docs](query_builder_py_docs.md)

### `pyarrow`

```
import polars as pl
import pyarrow as pa
from pyarrow import Table
```

[↑ Back to docs](query_builder_py_docs.md)


## Q

### `Query`

```

class Query(ABC):
    def __init__(
```

[↑ Back to docs](query_builder_py_docs.md)

### `queries`

```
        )
        # Don't set embedding_data at all for FDE queries

```

[↑ Back to docs](query_builder_py_docs.md)

### `query`

```
            column_name: str,
            query_data: VEC,
            query_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `query_data`

```
            column_name: str,
            query_data: VEC,
            query_data_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `query_data_type`

```
            query_data: VEC,
            query_data_type: str,
            topn: int,
```

[↑ Back to docs](query_builder_py_docs.md)

### `query_embedding_expr`

```

        # Create KnnExpr with FDE function as query_embedding_expr
        knn_expr = KnnExpr(
```

[↑ Back to docs](query_builder_py_docs.md)

### `query_tensor`

```
            fusion_expr.optional_match_tensor_expr = make_match_tensor_expr(
                vector_column_name=fusion_params["field"], embedding_data...
```

[↑ Back to docs](query_builder_py_docs.md)


## R

### `raise`

```
        if not isinstance(topn, int):
            raise InfinityException(
                ErrorCode.INVALID_TOPK_TYPE, f"Invalid topn, type should be...
```

[↑ Back to docs](query_builder_py_docs.md)

### `range`

```
                dimesions = int(len(embedding_data) / 8)
                for i in range(dimesions):
                    bitunit = 0
```

[↑ Back to docs](query_builder_py_docs.md)

### `regular`

```

        # type casting for regular embedding data
        if isinstance(embedding_data, list):
```

[↑ Back to docs](query_builder_py_docs.md)

### `remote_thrift`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.remote_thrift.types import (
```

[↑ Back to docs](query_builder_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `reset`

```

    def reset(self):
        self._columns = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `return`

```
            # Handle FDE function call
            return self._handle_fde_match_dense(
                column_expr, embedding_data, embedding_data_ty...
```

[↑ Back to docs](query_builder_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `row_id`

```
                    select_list.append(parsed_expr)
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id...
```

[↑ Back to docs](query_builder_py_docs.md)

### `rrf`

```
        final_option_text = f"topn={topn}"
        if method in ["rrf", "weighted_sum"]:
            if isinstance(fusion_params, dict):
```

[↑ Back to docs](query_builder_py_docs.md)


## S

### `SearchExpr`

```
            highlight: Optional[List[ParsedExpr]],
            search: Optional[SearchExpr],
            filter: Optional[ParsedExpr],
```

[↑ Back to docs](query_builder_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Series`

```
        for k, v in data_dict.items():
            data_series = pd.Series(v, dtype=logic_type_to_dtype(data_type_dict[k]))
            df_dict[k] = d...
```

[↑ Back to docs](query_builder_py_docs.md)

### `SortType`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `SparseVector`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `score`

```
                    select_list.append(parsed_expr)
                case "_score":
                    func_expr = FunctionExpr(function_name="score",...
```

[↑ Back to docs](query_builder_py_docs.md)

### `score_factors`

```
                    select_list.append(parsed_expr)
                case "_score_factors":
                    func_expr = FunctionExpr(function_name=...
```

[↑ Back to docs](query_builder_py_docs.md)

### `search`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `select_list`

```
        self._columns = columns
        select_list: List[ParsedExpr] = []
        for column in columns:
```

[↑ Back to docs](query_builder_py_docs.md)

### `self`

```
    def __init__(
            self,
            columns: Optional[List[ParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `set`

```
            limit: Optional[ParsedExpr],
            offset: Optional[ParsedExpr],
            sort: Optional[List[OrderByExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `should`

```
            raise InfinityException(
                ErrorCode.INVALID_TOPK_TYPE, f"Invalid topn, type should be embedded, but get {type(topn)}"
     ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `similarity`

```
                    select_list.append(parsed_expr)
                case "_similarity":
                    func_expr = FunctionExpr(function_name="si...
```

[↑ Back to docs](query_builder_py_docs.md)

### `similarity_factors`

```
                    select_list.append(parsed_expr)
                case "_similarity_factors":
                    func_expr = FunctionExpr(function_...
```

[↑ Back to docs](query_builder_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `sort`

```
            offset: Optional[ParsedExpr],
            sort: Optional[List[OrderByExpr]],
            total_hits_count: Optional[bool]
```

[↑ Back to docs](query_builder_py_docs.md)

### `sort_list`

```
    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityThriftQueryBuilder:
        sort_list: List[OrderByExpr] = []
 ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `sparse_data`

```
            vector_column_name: str,
            sparse_data: SparseVector | dict,
            metric_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](query_builder_py_docs.md)

### `sqlglot`

```
from pyarrow import Table
from sqlglot import condition, maybe_parse

```

[↑ Back to docs](query_builder_py_docs.md)

### `star`

```

        column_expr = ColumnExpr(column_name=[vector_column_name], star=False)

```

[↑ Back to docs](query_builder_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](query_builder_py_docs.md)

### `super`

```
    ):
        super().__init__(columns, highlight, search, filter, groupby, having, limit, offset, sort, False)
        self.explain_type = explain_t...
```

[↑ Back to docs](query_builder_py_docs.md)


## T

### `Table`

```
import pyarrow as pa
from pyarrow import Table
from sqlglot import condition, maybe_parse
```

[↑ Back to docs](query_builder_py_docs.md)

### `This`

```
            filter_expr=optional_filter,
            query_embedding_expr=fde_function,  # This is the key difference
        )
```

[↑ Back to docs](query_builder_py_docs.md)

### `True`

```
                case "*":
                    column_expr = ColumnExpr(star=True, column_name=[])
                    expr_type = ParsedExprType(colum...
```

[↑ Back to docs](query_builder_py_docs.md)

### `table`

```
class InfinityThriftQueryBuilder(ABC):
    def __init__(self, table):
        self._table = table
```

[↑ Back to docs](query_builder_py_docs.md)

### `target`

```

        # Create target dimension constant expression
        target_dim_constant = ConstantExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `target_dim_constant`

```
        # Create target dimension constant expression
        target_dim_constant = ConstantExpr()
        target_dim_constant.literal_type = LiteralT...
```

[↑ Back to docs](query_builder_py_docs.md)

### `target_dim_parsed_expr`

```

        target_dim_parsed_expr = ParsedExpr()
        target_dim_parsed_expr.type = ParsedExprType(constant_expr=target_dim_constant)
```

[↑ Back to docs](query_builder_py_docs.md)

### `target_dimension`

```
        target_dim_constant.literal_type = LiteralType.Int64
        target_dim_constant.i64_value = fde_data.target_dimension

```

[↑ Back to docs](query_builder_py_docs.md)

### `tensor`

```
    logic_type_to_dtype,
    make_match_tensor_expr,
    make_match_sparse_expr,
```

[↑ Back to docs](query_builder_py_docs.md)

### `tensor_constant`

```
        # Create tensor data constant expression
        tensor_constant = ConstantExpr()
        tensor_constant.literal_type = LiteralType.DoubleTen...
```

[↑ Back to docs](query_builder_py_docs.md)

### `tensor_data`

```
        tensor_constant.literal_type = LiteralType.DoubleTensor
        tensor_constant.f64_tensor_value = fde_data.tensor_data

```

[↑ Back to docs](query_builder_py_docs.md)

### `tensor_parsed_expr`

```
        # Add arguments to function
        tensor_parsed_expr = ParsedExpr()
        tensor_parsed_expr.type = ParsedExprType(constant_expr=tensor_co...
```

[↑ Back to docs](query_builder_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `times`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `to_arrow`

```

    def to_arrow(self) -> (Table, {}):
        dataframe, extra_result = self.to_df()
```

[↑ Back to docs](query_builder_py_docs.md)

### `to_df`

```

    def to_df(self) -> (pd.DataFrame, {}):
        df_dict = {}
```

[↑ Back to docs](query_builder_py_docs.md)

### `to_pl`

```

    def to_pl(self) -> (pl.DataFrame, {}):
        dataframe, extra_result = self.to_df()
```

[↑ Back to docs](query_builder_py_docs.md)

### `to_result`

```

    def to_result(self) -> tuple[dict[str, list[Any]], dict[str, Any], {}]:
        query = Query(
```

[↑ Back to docs](query_builder_py_docs.md)

### `to_string`

```

    def to_string(self) -> str:
        query = Query(
```

[↑ Back to docs](query_builder_py_docs.md)

### `tolist`

```
        elif isinstance(embedding_data, np.ndarray):
            embedding_data = embedding_data.tolist()
        else:
```

[↑ Back to docs](query_builder_py_docs.md)

### `topn`

```
            distance_type: str,
            topn: int,
            knn_params: {} = None,
```

[↑ Back to docs](query_builder_py_docs.md)

### `total_hits_count`

```
            sort: Optional[List[OrderByExpr]],
            total_hits_count: Optional[bool]
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `traverse_conditions`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `ttypes`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.remote_thrift.types import (
```

[↑ Back to docs](query_builder_py_docs.md)

### `tuple`

```
            embedding_data = embedding_data
        elif isinstance(embedding_data, tuple):
            embedding_data = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `type`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.remote_thrift.types import (
```

[↑ Back to docs](query_builder_py_docs.md)

### `types`

```
from infinity.errors import ErrorCode
from infinity.remote_thrift.infinity_thrift_rpc.ttypes import *
from infinity.remote_thrift.types import (
```

[↑ Back to docs](query_builder_py_docs.md)

### `typing`

```
from abc import ABC
from typing import List, Optional, Any

```

[↑ Back to docs](query_builder_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `u8_array_value`

```
            elem_type = ElementType.ElementBit
            data.u8_array_value = embedding_data
        elif embedding_data_type == "uint8":
```

[↑ Back to docs](query_builder_py_docs.md)

### `uint8`

```

        if embedding_data_type in ["uint8", "int8", "int16", "int32", "int", "int64"]:
            embedding_data = [int(x) for x in embedding_data]
```

[↑ Back to docs](query_builder_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `unknown_expr`

```
                case _:
                    unknown_expr = maybe_parse(column)
                    select_list.append(parse_expr(unknown_expr))
```

[↑ Back to docs](query_builder_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `utils`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)


## V

### `VEC`

```

from infinity.common import VEC, SparseVector, InfinityException, SortType, FDE
from infinity.errors import ErrorCode
```

[↑ Back to docs](query_builder_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `validation`

```

"""FIXME: How to disable validation of only the search field?"""

```

[↑ Back to docs](query_builder_py_docs.md)

### `value`

```
            elem_type = ElementType.ElementBit
            data.u8_array_value = embedding_data
        elif embedding_data_type == "uint8":
```

[↑ Back to docs](query_builder_py_docs.md)

### `vector_column_name`

```
            self,
            vector_column_name: str,
            embedding_data: VEC,
```

[↑ Back to docs](query_builder_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `weighted_sum`

```
        final_option_text = f"topn={topn}"
        if method in ["rrf", "weighted_sum"]:
            if isinstance(fusion_params, dict):
```

[↑ Back to docs](query_builder_py_docs.md)

### `where`

```

    def filter(self, where: Optional[str]) -> InfinityThriftQueryBuilder:
        where_expr = traverse_conditions(condition(where))
```

[↑ Back to docs](query_builder_py_docs.md)

### `where_expr`

```
    def filter(self, where: Optional[str]) -> InfinityThriftQueryBuilder:
        where_expr = traverse_conditions(condition(where))
        self._fil...
```

[↑ Back to docs](query_builder_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](query_builder_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)


## _

### `__init__`

```
class Query(ABC):
    def __init__(
            self,
```

[↑ Back to docs](query_builder_py_docs.md)

### `_columns`

```
        self._table = table
        self._columns = None
        self._highlight = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_create_timestamp`

```
                    select_list.append(parsed_expr)
                case "_create_timestamp":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_delete_timestamp`

```
                    select_list.append(parsed_expr)
                case "_delete_timestamp":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_distance`

```
                    select_list.append(parsed_expr)
                case "_distance":
                    func_expr = FunctionExpr(function_name="dist...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_distance_factors`

```
                    select_list.append(parsed_expr)
                case "_distance_factors":
                    func_expr = FunctionExpr(function_na...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_execute_query`

```
        self.reset()
        return self._table._execute_query(query)

```

[↑ Back to docs](query_builder_py_docs.md)

### `_explain_query`

```
        )
        return self._table._explain_query(query)

```

[↑ Back to docs](query_builder_py_docs.md)

### `_filter`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `_groupby`

```
        self._filter = None
        self._groupby = None
        self._having = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_handle_fde_match_dense`

```
            # Handle FDE function call
            return self._handle_fde_match_dense(
                column_expr, embedding_data, embedding_data_ty...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_having`

```
        self._groupby = None
        self._having = None
        self._limit = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_highlight`

```
        self._columns = None
        self._highlight = None
        self._search = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_limit`

```
        self._having = None
        self._limit = None
        self._offset = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_offset`

```
        self._limit = None
        self._offset = None
        self._sort = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_row_id`

```
                    select_list.append(parsed_expr)
                case "_row_id":
                    func_expr = FunctionExpr(function_name="row_id...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_score`

```
                    select_list.append(parsed_expr)
                case "_score":
                    func_expr = FunctionExpr(function_name="score",...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_score_factors`

```
                    select_list.append(parsed_expr)
                case "_score_factors":
                    func_expr = FunctionExpr(function_name=...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_search`

```
)
from infinity.remote_thrift.utils import traverse_conditions, parse_expr, get_search_optional_filter_from_opt_params

```

[↑ Back to docs](query_builder_py_docs.md)

### `_similarity`

```
                    select_list.append(parsed_expr)
                case "_similarity":
                    func_expr = FunctionExpr(function_name="si...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_similarity_factors`

```
                    select_list.append(parsed_expr)
                case "_similarity_factors":
                    func_expr = FunctionExpr(function_...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_sort`

```
        self._offset = None
        self._sort = None
        self._total_hits_count = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_table`

```
    def __init__(self, table):
        self._table = table
        self._columns = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_to_string`

```
        )
        return self._table._to_string(query)

```

[↑ Back to docs](query_builder_py_docs.md)

### `_total_hits_count`

```
        self._sort = None
        self._total_hits_count = None

```

[↑ Back to docs](query_builder_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
