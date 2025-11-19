# Keywords Index: query_builder.py

**Source:** `python/infinity_embedded/local_infinity/query_builder.py`
**Total Keywords:** 363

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

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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

                    order_by_expr = WrapOrderByExpr(parsed_expr, order_by_expr[1] == SortType.Asc)
                    sort_list.append(order_by_expr...
```

[↑ Back to docs](query_builder_py_docs.md)

### `abc`

```

from abc import ABC
from typing import List, Optional, Any
```

[↑ Back to docs](query_builder_py_docs.md)

### `add`

```
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # However `list add list` still works.
        # self._...
```

[↑ Back to docs](query_builder_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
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
                    func_expr.func_name = "row_id"
                    func_expr.arguments = []

```

[↑ Back to docs](query_builder_py_docs.md)

### `assert`

```
        # self._search.fusion_exprs.append(fusion_expr)
        assert len(self._search.fusion_exprs) > 0
        return self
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

### `BaseExplainType`

```
from infinity_embedded.local_infinity.utils import get_search_optional_filter_from_opt_params
from infinity_embedded.table import ExplainType as BaseE...
```

[↑ Back to docs](query_builder_py_docs.md)

### `bf16_array_value`

```
            elem_type = EmbeddingDataType.kElemBFloat16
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

### `bigint`

```
        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                 ...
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
            sort: Optional[List[WrapOrderByExpr]],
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

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `case`

```
        match sparse_data:
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = Li...
```

[↑ Back to docs](query_builder_py_docs.md)

### `casting`

```

        # type casting
        if isinstance(embedding_data, list):
```

[↑ Back to docs](query_builder_py_docs.md)

### `check`

```
        if knn_params is not None:
            # check if there is a filter
            optional_filter = get_search_optional_filter_from_opt_params(k...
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
            columns: Optional[List[WrapParsedExpr]],
            highlight: Optional[List[WrapParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `column_expr`

```

        column_expr = WrapColumnExpr()
        column_expr.names = [vector_column_name]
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
            columns: Optional[List[WrapParsedExpr]],
            highlight: Optional[List[WrapParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `common`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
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

### `constant_exp`

```
    def limit(self, limit: Optional[int]) -> InfinityLocalQueryBuilder:
        constant_exp = WrapConstantExpr()
        constant_exp.literal_type = ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `constant_expr`

```
        limit_expr = WrapParsedExpr(ParsedExprType.kConstant)
        limit_expr.constant_expr = constant_exp
        self._limit = limit_expr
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
            dist_type = KnnDistanceType.kL2
        elif distance_type == "cosine" or distance_type == "cos":
            dist_type = KnnDistanceType....
```

[↑ Back to docs](query_builder_py_docs.md)

### `cosine`

```
            dist_type = KnnDistanceType.kL2
        elif distance_type == "cosine" or distance_type == "cos":
            dist_type = KnnDistanceType....
```

[↑ Back to docs](query_builder_py_docs.md)

### `create_timestamp`

```
                    select_list.append(parsed_expr)
                case "_create_timestamp":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)


## D

### `DataFrame`

```

    def to_df(self) -> (pd.DataFrame, {}):
        df_dict = {}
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
                    func_expr = WrapFunctionExpr()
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

### `dist_type`

```

        dist_type = KnnDistanceType.kInvalid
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
                    func_expr = WrapFunctionExpr()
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

### `does`

```
                raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                        "No values! Sparse data does not supp...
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
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)


## E

### `EmbeddingData`

```

        data = EmbeddingData()
        elem_type = EmbeddingDataType.kElemFloat
```

[↑ Back to docs](query_builder_py_docs.md)

### `EmbeddingDataType`

```
        data = EmbeddingData()
        elem_type = EmbeddingDataType.kElemFloat
        if embedding_data_type == "bit":
```

[↑ Back to docs](query_builder_py_docs.md)

### `Embeddings`

```
                    ErrorCode.INVALID_EMBEDDING_DATA_TYPE,
                    f"Embeddings with data bit must have dimension of times of 8!"
        ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `Empty`

```
                if len(sparse_data) == 0:
                    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
           ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `ErrorCode`

```
from infinity_embedded.table import ExplainType as BaseExplainType
from infinity_embedded.errors import ErrorCode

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
from infinity_embedded.local_infinity.utils import get_search_optional_filter_from_opt_params
from infinity_embedded.table import ExplainType as BaseE...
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
        elem_type = EmbeddingDataType.kElemFloat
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
                )
            else:
                new_embedding_data = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedded`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
from infinit...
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
from infinity_embedded.table import ExplainType as BaseExplainType
from infinity_embedded.errors import ErrorCode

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
            sort: Optional[List[WrapOrderByExpr]],
            explain_type: Optional[BaseExplainType],
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `explain_type`

```
            sort: Optional[List[WrapOrderByExpr]],
            explain_type: Optional[BaseExplainType],
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `expr_type`

```

                    expr_type = ParsedExprType(ParsedExprType.kFunction)
                    parsed_expr = WrapParsedExpr(expr_type)
```

[↑ Back to docs](query_builder_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `extra_option`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityLocalQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `extra_options`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityLocalQueryBuilder:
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

### `False`

```
        column_expr.names = [vector_column_name]
        column_expr.star = False

```

[↑ Back to docs](query_builder_py_docs.md)

### `f16_array_value`

```
            elem_type = EmbeddingDataType.kElemFloat16
            data.f16_array_value = embedding_data
        elif embedding_data_type in ["bfloat1...
```

[↑ Back to docs](query_builder_py_docs.md)

### `f32_array_value`

```
            elem_type = EmbeddingDataType.kElemFloat
            data.f32_array_value = embedding_data
        elif embedding_data_type in ["double", ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `f64_array_value`

```
            elem_type = EmbeddingDataType.kElemDouble
            data.f64_array_value = embedding_data
        elif embedding_data_type in ["float16"...
```

[↑ Back to docs](query_builder_py_docs.md)

### `field`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityLocalQueryBuilder:
```

[↑ Back to docs](query_builder_py_docs.md)

### `fields`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityLocalQueryBuilder:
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
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `filter_expr`

```
        if optional_filter is not None:
            knn_expr.filter_expr = optional_filter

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
                    func_expr = WrapFunctionExpr()
                    func_expr.func_name = "row_id"
```

[↑ Back to docs](query_builder_py_docs.md)

### `func_name`

```
                    func_expr = WrapFunctionExpr()
                    func_expr.func_name = "row_id"
                    func_expr.arguments = []
```

[↑ Back to docs](query_builder_py_docs.md)

### `function_expr`

```
                    parsed_expr = WrapParsedExpr(expr_type)
                    parsed_expr.function_expr = func_expr

```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion`

```

    def fusion(self, method: str, topn: int, fusion_params: Optional[dict]) -> InfinityLocalQueryBuilder:
        if self._search is None:
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_expr`

```
            self._search = WrapSearchExpr()
        fusion_expr = WrapFusionExpr()
        fusion_expr.method = method
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_exprs`

```
        fusion_expr.options_text = final_option_text
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped o...
```

[↑ Back to docs](query_builder_py_docs.md)

### `fusion_params`

```

    def fusion(self, method: str, topn: int, fusion_params: Optional[dict]) -> InfinityLocalQueryBuilder:
        if self._search is None:
```

[↑ Back to docs](query_builder_py_docs.md)


## G

### `generic_match_expr`

```

        generic_match_expr = WrapParsedExpr()
        generic_match_expr.type = ParsedExprType.kKnn
```

[↑ Back to docs](query_builder_py_docs.md)

### `get`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `get_search_optional_filter_from_opt_params`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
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
            filter: Optional[WrapParsedExpr],
            group_by: Optional[List[WrapParsedExpr]],
            having: Optional[WrapParsedExpr],
```

[↑ Back to docs](query_builder_py_docs.md)

### `group_by_list`

```
    def group_by(self, columns: List[str] | str) -> InfinityLocalQueryBuilder:
        group_by_list = []
        if isinstance(columns, list):
```

[↑ Back to docs](query_builder_py_docs.md)


## H

### `However`

```
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # However `list add list` still works.
        # self._...
```

[↑ Back to docs](query_builder_py_docs.md)

### `hamming`

```
            dist_type = KnnDistanceType.kInnerProduct
        elif distance_type == "hamming":
            dist_type = KnnDistanceType.kHamming
```

[↑ Back to docs](query_builder_py_docs.md)

### `has_match_tensor_expr`

```
        elif method in ["match_tensor"]:
            fusion_expr.has_match_tensor_expr = True
            fusion_expr.match_tensor_expr = make_match_t...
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
            group_by: Optional[List[WrapParsedExpr]],
            having: Optional[WrapParsedExpr],
            limit: Optional[WrapParsedExpr],
```

[↑ Back to docs](query_builder_py_docs.md)

### `having_expr`

```
    def having(self, having: Optional[str]) -> InfinityLocalQueryBuilder:
        having_expr = traverse_conditions(condition(having))
        self._h...
```

[↑ Back to docs](query_builder_py_docs.md)

### `highlight`

```
            columns: Optional[List[WrapParsedExpr]],
            highlight: Optional[List[WrapParsedExpr]],
            search: Optional[WrapSearchExp...
```

[↑ Back to docs](query_builder_py_docs.md)

### `highlight_list`

```
    def highlight(self, columns: Optional[list]) -> InfinityLocalQueryBuilder:
        highlight_list: List[WrapParsedExpr] = []
        for column in...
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

### `INVALID_CONSTANT_TYPE`

```
            case SparseVector([int(), *_], None):
                raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                           ...
```

[↑ Back to docs](query_builder_py_docs.md)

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
                if len(sparse_data) == 0:
                    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
           ...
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
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfinityException`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `InfinityLocalQueryBuilder`

```

class InfinityLocalQueryBuilder(ABC):
    def __init__(self, table):
```

[↑ Back to docs](query_builder_py_docs.md)

### `InitParameter`

```
                value = v.lower()
                tmp_param = InitParameter()
                tmp_param.param_name = key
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
            elem_type = EmbeddingDataType.kElemInt16
            data.i16_array_value = embedding_data
        elif embedding_data_type in ["int", "in...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i32_array_value`

```
            elem_type = EmbeddingDataType.kElemInt32
            data.i32_array_value = embedding_data
        elif embedding_data_type in ["bigint", ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i64_array_idx`

```
                sparse_expr.literal_type = LiteralType.kLongSparseArray
                sparse_expr.i64_array_idx = indices
                sparse_exp...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i64_array_value`

```
            elem_type = EmbeddingDataType.kElemInt64
            data.i64_array_value = embedding_data
        elif embedding_data_type in ["float", "...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i64_value`

```
        constant_exp.literal_type = LiteralType.kInteger
        constant_exp.i64_value = limit
        limit_expr = WrapParsedExpr(ParsedExprType.kCo...
```

[↑ Back to docs](query_builder_py_docs.md)

### `i8_array_value`

```
            elem_type = EmbeddingDataType.kElemInt8
            data.i8_array_value = embedding_data
        elif embedding_data_type in ["smallint", ...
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

### `indices`

```
        match sparse_data:
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = Li...
```

[↑ Back to docs](query_builder_py_docs.md)

### `infinity_embedded`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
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

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `int32`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `int64`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `int8`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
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

### `iter`

```
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = LiteralType.kLongSparseArray
...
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

        dist_type = KnnDistanceType.kInvalid
        if distance_type == "l2":
```

[↑ Back to docs](query_builder_py_docs.md)

### `key`

```
            for k, v in knn_params.items():
                key = k.lower()
                value = v.lower()
```

[↑ Back to docs](query_builder_py_docs.md)

### `keys`

```
                        sparse_expr.literal_type = LiteralType.kLongSparseArray
                        sparse_expr.i64_array_idx = [int(kk) for kk in...
```

[↑ Back to docs](query_builder_py_docs.md)

### `knn_expr`

```

        knn_expr = WrapKnnExpr()
        knn_expr.column_expr = column_expr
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
    ) -> InfinityLocalQueryBuilder:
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
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = LiteralType.kLongSparseArray
...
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
        constant_exp.i64_value = limit
        limit_expr = WrapParsedExpr(ParsedExprType.kConstant)
        limit_expr.constant_expr = constant_exp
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
        # type casting
        if isinstance(embedding_data, list):
            embedding_data = embedding_data
```

[↑ Back to docs](query_builder_py_docs.md)

### `literal_type`

```
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = LiteralType.kLongSparseArray
...
```

[↑ Back to docs](query_builder_py_docs.md)

### `local_infinity`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `logic_type_to_dtype`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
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

### `make_match_tensor_expr`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `match`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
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
            self._search = WrapSearchExpr()
            self._search.match_exprs = []

```

[↑ Back to docs](query_builder_py_docs.md)

### `match_exprs`

```
            self._search = WrapSearchExpr()
            self._search.match_exprs = []

```

[↑ Back to docs](query_builder_py_docs.md)

### `match_sparse`

```

    def match_sparse(
            self,
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_sparse_expr`

```
                sparse_opt_params.append(params)
        match_sparse_expr = WrapMatchSparseExpr()
        match_sparse_expr.column_expr = column_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_tensor`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_tensor_expr`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `match_text`

```

    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
```

[↑ Back to docs](query_builder_py_docs.md)

### `matching_text`

```
    def match_text(
            self, fields: str, matching_text: str, topn: int, extra_options: Optional[dict]
    ) -> InfinityLocalQueryBuilder:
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
    ):
        super().__init__(columns, highlight, search, filter, group_by, having, limit, offset, sort, None)
        self.explain_type = explain_t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `names`

```
        column_expr = WrapColumnExpr()
        column_expr.names = [vector_column_name]
        column_expr.star = False
```

[↑ Back to docs](query_builder_py_docs.md)

### `nanobind`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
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

### `next`

```
                    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
                match next(iter(sparse_data.values())...
```

[↑ Back to docs](query_builder_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `nothing`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
```

[↑ Back to docs](query_builder_py_docs.md)

### `now`

```
                raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                        "No values! Sparse data does not supp...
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

### `object`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
```

[↑ Back to docs](query_builder_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `odd`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
```

[↑ Back to docs](query_builder_py_docs.md)

### `offset`

```
            limit: Optional[WrapParsedExpr],
            offset: Optional[WrapParsedExpr],
            sort: Optional[List[WrapOrderByExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `offset_expr`

```
        constant_exp.i64_value = offset
        offset_expr = WrapParsedExpr(ParsedExprType.kConstant)
        offset_expr.constant_expr = constant_ex...
```

[↑ Back to docs](query_builder_py_docs.md)

### `opt_params`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `option`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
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

### `optional_filter`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `options_text`

```
        match_expr.matching_text = matching_text
        options_text = f"topn={topn}"
        optional_filter = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityLocalQueryBuilder:
        sort_list: List[WrapOrderByExpr] = ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr_list`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityLocalQueryBuilder:
        sort_list: List[WrapOrderByExpr] = ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `order_by_expr_str`

```

        order_by_expr_str = str
        for order_by_expr in order_by_expr_list:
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

    def output(self, columns: Optional[list]) -> InfinityLocalQueryBuilder:
        self._columns = columns
```

[↑ Back to docs](query_builder_py_docs.md)


## P

### `ParsedExprType`

```
        generic_match_expr = WrapParsedExpr()
        generic_match_expr.type = ParsedExprType.kKnn
        generic_match_expr.knn_expr = knn_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `pandas`

```
import numpy as np
import pandas as pd
import polars as pl
```

[↑ Back to docs](query_builder_py_docs.md)

### `param_name`

```
                tmp_param = InitParameter()
                tmp_param.param_name = key
                tmp_param.param_value = value
```

[↑ Back to docs](query_builder_py_docs.md)

### `param_value`

```
                tmp_param.param_name = key
                tmp_param.param_value = value
                knn_opt_params.append(tmp_param)
```

[↑ Back to docs](query_builder_py_docs.md)

### `params`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `parse_expr`

```
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
from infinity_embedded.local_infinity.utils import trav...
```

[↑ Back to docs](query_builder_py_docs.md)

### `parsed_expr`

```
            for column in columns:
                parsed_expr = parse_expr(maybe_parse(column))
                group_by_list.append(parsed_expr)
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

### `query_tensor`

```
            fusion_expr.match_tensor_expr = make_match_tensor_expr(
                vector_column_name=fusion_params["field"], embedding_data=fusion_p...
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

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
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
        self._search.match_exprs += [generic_match_expr]
        return self

```

[↑ Back to docs](query_builder_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](query_builder_py_docs.md)

### `row_id`

```
                    select_list.append(parsed_expr)
                case "_row_id":
                    func_expr = WrapFunctionExpr()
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

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `Sparse`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `SparseVector`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `score`

```
                    select_list.append(parsed_expr)
                case "_score":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `score_factors`

```
                    select_list.append(parsed_expr)
                case "_score_factors":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `search`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `select_list`

```
        self._columns = columns
        select_list: List[WrapParsedExpr] = []
        for column in columns:
```

[↑ Back to docs](query_builder_py_docs.md)

### `self`

```
    def __init__(
            self,
            columns: Optional[List[WrapParsedExpr]],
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

                case "_similarity":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `similarity_factors`

```

                case "_similarity_factors":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `smallint`

```
        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                 ...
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
            offset: Optional[WrapParsedExpr],
            sort: Optional[List[WrapOrderByExpr]],
            total_hits_count: Optional[bool]
```

[↑ Back to docs](query_builder_py_docs.md)

### `sort_list`

```
    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]) -> InfinityLocalQueryBuilder:
        sort_list: List[WrapOrderByExpr] = [...
```

[↑ Back to docs](query_builder_py_docs.md)

### `sparse`

```

    def match_sparse(
            self,
```

[↑ Back to docs](query_builder_py_docs.md)

### `sparse_data`

```
            vector_column_name: str,
            sparse_data: SparseVector | dict,
            metric_type: str,
```

[↑ Back to docs](query_builder_py_docs.md)

### `sparse_expr`

```
                sparse_opt_params.append(params)
        match_sparse_expr = WrapMatchSparseExpr()
        match_sparse_expr.column_expr = column_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `sparse_opt_params`

```

        sparse_opt_params = []
        optional_filter = None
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
        column_expr.names = [vector_column_name]
        column_expr.star = False

```

[↑ Back to docs](query_builder_py_docs.md)

### `still`

```
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # However `list add list` still works.
        # self._...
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
        super().__init__(columns, highlight, search, filter, group_by, having, limit, offset, sort, None)
        self.explain_type = explain_t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `support`

```
                raise InfinityException(ErrorCode.INVALID_CONSTANT_TYPE,
                                        "No values! Sparse data does not supp...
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

### `True`

```
        elif method in ["match_tensor"]:
            fusion_expr.has_match_tensor_expr = True
            fusion_expr.match_tensor_expr = make_match_t...
```

[↑ Back to docs](query_builder_py_docs.md)

### `table`

```
from infinity_embedded.local_infinity.utils import get_search_optional_filter_from_opt_params
from infinity_embedded.table import ExplainType as BaseE...
```

[↑ Back to docs](query_builder_py_docs.md)

### `that`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
```

[↑ Back to docs](query_builder_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `there`

```
        if knn_params is not None:
            # check if there is a filter
            optional_filter = get_search_optional_filter_from_opt_params(k...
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

### `tinyint`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `tmp_param`

```
                value = v.lower()
                tmp_param = InitParameter()
                tmp_param.param_name = key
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
            sort: Optional[List[WrapOrderByExpr]],
            total_hits_count: Optional[bool]
    ):
```

[↑ Back to docs](query_builder_py_docs.md)

### `traverse_conditions`

```
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
from infinity_embedded.local_infinity.utils import trav...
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
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
```

[↑ Back to docs](query_builder_py_docs.md)

### `types`

```
from infinity_embedded.embedded_infinity_ext import *
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
f...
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
            elem_type = EmbeddingDataType.kElemBit
            data.u8_array_value = embedding_data
        elif embedding_data_type in ["unsigned tin...
```

[↑ Back to docs](query_builder_py_docs.md)

### `uint8`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `unsigned`

```

        if embedding_data_type in ["int", "uint8", "int8", "int16", "int32", "int64", "tinyint", "unsigned tinyint",
                                ...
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
from infinity_embedded.local_infinity.types import logic_type_to_dtype, make_match_tensor_expr
from infinity_embedded.local_infinity.utils import trav...
```

[↑ Back to docs](query_builder_py_docs.md)


## V

### `VEC`

```

from infinity_embedded.common import VEC, SparseVector, InfinityException, SortType
from infinity_embedded.embedded_infinity_ext import *
```

[↑ Back to docs](query_builder_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_py_docs.md)

### `value`

```
            elem_type = EmbeddingDataType.kElemBit
            data.u8_array_value = embedding_data
        elif embedding_data_type in ["unsigned tin...
```

[↑ Back to docs](query_builder_py_docs.md)

### `values`

```
        match sparse_data:
            case SparseVector([int(), *_] as indices, [int(), *_] as values):
                sparse_expr.literal_type = Li...
```

[↑ Back to docs](query_builder_py_docs.md)

### `vector`

```
            self,
            vector_column_name: str,
            embedding_data: VEC,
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

### `WARN`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
```

[↑ Back to docs](query_builder_py_docs.md)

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

### `WrapColumnExpr`

```

        column_expr = WrapColumnExpr()
        column_expr.names = [vector_column_name]
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapConstantExpr`

```

        sparse_expr = WrapConstantExpr()
        match sparse_data:
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapFunctionExpr`

```
                case "_row_id":
                    func_expr = WrapFunctionExpr()
                    func_expr.func_name = "row_id"
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapFusionExpr`

```
            self._search = WrapSearchExpr()
        fusion_expr = WrapFusionExpr()
        fusion_expr.method = method
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapKnnExpr`

```

        knn_expr = WrapKnnExpr()
        knn_expr.column_expr = column_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapMatchExpr`

```
            self._search.match_exprs = list()
        match_expr = WrapMatchExpr()
        match_expr.fields = fields
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapMatchSparseExpr`

```
                sparse_opt_params.append(params)
        match_sparse_expr = WrapMatchSparseExpr()
        match_sparse_expr.column_expr = column_expr
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapOrderByExpr`

```
            offset: Optional[WrapParsedExpr],
            sort: Optional[List[WrapOrderByExpr]],
            total_hits_count: Optional[bool]
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapParsedExpr`

```
            self,
            columns: Optional[List[WrapParsedExpr]],
            highlight: Optional[List[WrapParsedExpr]],
```

[↑ Back to docs](query_builder_py_docs.md)

### `WrapSearchExpr`

```
            highlight: Optional[List[WrapParsedExpr]],
            search: Optional[WrapSearchExpr],
            filter: Optional[WrapParsedExpr],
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

    def filter(self, where: Optional[str]) -> InfinityLocalQueryBuilder:
        where_expr = traverse_conditions(condition(where))
```

[↑ Back to docs](query_builder_py_docs.md)

### `where_expr`

```
    def filter(self, where: Optional[str]) -> InfinityLocalQueryBuilder:
        where_expr = traverse_conditions(condition(where))
        self._filt...
```

[↑ Back to docs](query_builder_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](query_builder_py_docs.md)

### `works`

```
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # However `list add list` still works.
        # self._...
```

[↑ Back to docs](query_builder_py_docs.md)

### `wrapped`

```
        self._search.fusion_exprs += [fusion_expr]
        # *WARN*: A list in nanobind wrapped object is odd that append() does nothing!
        # Ho...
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
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_delete_timestamp`

```
                    select_list.append(parsed_expr)
                case "_delete_timestamp":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_distance`

```
                    select_list.append(parsed_expr)
                case "_distance":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_distance_factors`

```
                    select_list.append(parsed_expr)
                case "_distance_factors":
                    func_expr = WrapFunctionExpr()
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
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_group_by`

```
        self._filter = None
        self._group_by = None
        self._having = None
```

[↑ Back to docs](query_builder_py_docs.md)

### `_having`

```
        self._group_by = None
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
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_score`

```
                    select_list.append(parsed_expr)
                case "_score":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_score_factors`

```
                    select_list.append(parsed_expr)
                case "_score_factors":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_search`

```
from infinity_embedded.local_infinity.utils import traverse_conditions, parse_expr
from infinity_embedded.local_infinity.utils import get_search_optio...
```

[↑ Back to docs](query_builder_py_docs.md)

### `_similarity`

```

                case "_similarity":
                    func_expr = WrapFunctionExpr()
```

[↑ Back to docs](query_builder_py_docs.md)

### `_similarity_factors`

```

                case "_similarity_factors":
                    func_expr = WrapFunctionExpr()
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

### `_total_hits_count`

```
        self._sort = None
        self._total_hits_count = None

```

[↑ Back to docs](query_builder_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
