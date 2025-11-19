# Keywords Index: utils.py

**Source:** `python/infinity_embedded/local_infinity/utils.py`
**Total Keywords:** 371

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `Alias`

```
def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(cons.args['this'])
```

[↑ Back to docs](utils_py_docs.md)

### `All`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `Anonymous`

```
        return parsed_expr
    elif isinstance(cons, exp.Anonymous):
        arguments = []
```

[↑ Back to docs](utils_py_docs.md)

### `Any`

```
import inspect
from typing import Any
import pandas as pd
```

[↑ Back to docs](utils_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `Array`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.loca...
```

[↑ Back to docs](utils_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `alias`

```
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
        return expr
```

[↑ Back to docs](utils_py_docs.md)

### `alias_name`

```
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
        return expr
```

[↑ Back to docs](utils_py_docs.md)

### `alias_or_name`

```
        column_expr = WrapColumnExpr()
        column_name = [cons.alias_or_name.lower()]
        if cons.alias_or_name == "*":
```

[↑ Back to docs](utils_py_docs.md)

### `allowed`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        "Only one filter is allowed in search op...
```

[↑ Back to docs](utils_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `append`

```
                expr = traverse_conditions(value)
            arguments.append(expr)
        function_expr.arguments = arguments
```

[↑ Back to docs](utils_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `appropriate`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not of appropriate l...
```

[↑ Back to docs](utils_py_docs.md)

### `arg`

```
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
```

[↑ Back to docs](utils_py_docs.md)

### `arg_name`

```

def name_validity_check(arg_name: str, name_type: str = "Table"):
    def decorator(func):
```

[↑ Back to docs](utils_py_docs.md)

### `arg_names`

```
            else:
                arg_names = list(inspect.signature(func).parameters.keys())
                name = args[arg_names.index(arg_name)]
```

[↑ Back to docs](utils_py_docs.md)

### `args`

```
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
```

[↑ Back to docs](utils_py_docs.md)

### `arguments`

```

        arguments = []
        for value in cons.hashable_args:
```

[↑ Back to docs](utils_py_docs.md)

### `array`

```

    # Create tensor data constant expression (2D array)
    tensor_const_expr = WrapConstantExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `array_type`

```
            proto_column_type.logical_type = LogicalType.kArray
            proto_column_type.array_type = get_data_type_from_column_big_info(column_b...
```

[↑ Back to docs](utils_py_docs.md)

### `asdf`

```
def get_ordinary_info(column_info_, column_defs, column_name, index):
    # "c1": {"type": "int", "constraints":["primary key", ...], "default": 1/"as...
```

[↑ Back to docs](utils_py_docs.md)

### `assert`

```
    column_type = WrapDataType()
    assert column_big_info[0] == "sparse"
    column_type.logical_type = LogicalType.kSparse
```

[↑ Back to docs](utils_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `Binary`

```

    if isinstance(cons, exp.Binary):
        parsed_expr = WrapParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `Boolean`

```

    elif isinstance(cons, exp.Boolean):
        parsed_expr = WrapParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `bf16`

```
            return EmbeddingDataType.kElemFloat16
        case "bfloat16" | "bf16":
            return EmbeddingDataType.kElemBFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `bfloat16`

```
            return EmbeddingDataType.kElemFloat16
        case "bfloat16" | "bf16":
            return EmbeddingDataType.kElemBFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `binary_exp_to_paser_exp`

```
from infinity_embedded.local_infinity.types import build_result, logic_type_to_dtype
from infinity_embedded.utils import binary_exp_to_paser_exp
from ...
```

[↑ Back to docs](utils_py_docs.md)

### `bit`

```
    match element_type:
        case "bit":
            return EmbeddingDataType.kElemBit
```

[↑ Back to docs](utils_py_docs.md)

### `bool`

```
        constant_expr.literal_type = LiteralType.kBoolean
        constant_expr.bool_value = cons.this
        parsed_expr.type = ParsedExprType.kCons...
```

[↑ Back to docs](utils_py_docs.md)

### `bool_value`

```
        constant_expr.literal_type = LiteralType.kBoolean
        constant_expr.bool_value = cons.this
        parsed_expr.type = ParsedExprType.kCons...
```

[↑ Back to docs](utils_py_docs.md)

### `build_result`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `but`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `Column`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `ConstantExpr`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `ConstraintType`

```
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef, WrapDataType, LogicalType, \
    EmbeddingDataType, WrapSparseTy...
```

[↑ Back to docs](utils_py_docs.md)

### `Copyright`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `Create`

```
def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity_embedded.com...
```

[↑ Back to docs](utils_py_docs.md)

### `call`

```
def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity_embedded.com...
```

[↑ Back to docs](utils_py_docs.md)

### `can`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `cannot`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](utils_py_docs.md)

### `case`

```
    match value:
        case str():
            constant_expression.literal_type = LiteralType.kString
```

[↑ Back to docs](utils_py_docs.md)

### `characters`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](utils_py_docs.md)

### `check_valid_name`

```

def check_valid_name(name, name_type: str = "Table"):
    if not isinstance(name, str):
```

[↑ Back to docs](utils_py_docs.md)

### `child`

```
            constant_expression.literal_type = LiteralType.kCurlyBracketsArray
            constant_expression.curly_brackets_array = [get_local_const...
```

[↑ Back to docs](utils_py_docs.md)

### `column`

```
        parsed_expr = WrapParsedExpr()
        column_expr = WrapColumnExpr()
        column_name = [cons.alias_or_name.lower()]
```

[↑ Back to docs](utils_py_docs.md)

### `column_big_info`

```

def get_embedding_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
```

[↑ Back to docs](utils_py_docs.md)

### `column_big_info_first_str`

```
def get_data_type_from_column_big_info(column_big_info: list) -> WrapDataType:
    column_big_info_first_str = column_big_info[0]
    match column_big...
```

[↑ Back to docs](utils_py_docs.md)

### `column_defs`

```
            return embedding_type
            # return get_embedding_info(column_info, column_defs, column_name, index)
        case "sparse":
```

[↑ Back to docs](utils_py_docs.md)

### `column_expr`

```
        parsed_expr = WrapParsedExpr()
        column_expr = WrapColumnExpr()
        column_name = [cons.alias_or_name.lower()]
```

[↑ Back to docs](utils_py_docs.md)

### `column_info`

```

def get_constant_expr(column_info):
    # process constant expression
```

[↑ Back to docs](utils_py_docs.md)

### `column_info_`

```

def get_ordinary_info(column_info_, column_defs, column_name, index):
    # "c1": {"type": "int", "constraints":["primary key", ...], "default": 1/"a...
```

[↑ Back to docs](utils_py_docs.md)

### `column_name`

```
        column_expr = WrapColumnExpr()
        column_name = [cons.alias_or_name.lower()]
        if cons.alias_or_name == "*":
```

[↑ Back to docs](utils_py_docs.md)

### `column_type`

```
def get_embedding_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
    match column_big_info[0]:
```

[↑ Back to docs](utils_py_docs.md)

### `comment`

```
    proto_column_def.constraints = get_constraints(column_info)
    if "comment" in column_info:
        proto_column_def.comment = column_info["comme...
```

[↑ Back to docs](utils_py_docs.md)

### `common`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.loca...
```

[↑ Back to docs](utils_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `composed`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](utils_py_docs.md)

### `condition`

```
import polars as pl
from sqlglot import condition
import sqlglot.expressions as exp
```

[↑ Back to docs](utils_py_docs.md)

### `cons`

```

def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `constant`

```
        parsed_expr = WrapParsedExpr()
        constant_expr = WrapConstantExpr()
        constant_expr.literal_type = LiteralType.kBoolean
```

[↑ Back to docs](utils_py_docs.md)

### `constant_expr`

```
        parsed_expr = WrapParsedExpr()
        constant_expr = WrapConstantExpr()
        constant_expr.literal_type = LiteralType.kBoolean
```

[↑ Back to docs](utils_py_docs.md)

### `constant_expression`

```
    # match ConstantExpr
    constant_expression = WrapConstantExpr()
    match value:
```

[↑ Back to docs](utils_py_docs.md)

### `constraint`

```

def get_constraints(column_info: dict) -> list[ConstraintType]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `constraints`

```

def get_constraints(column_info: dict) -> list[ConstraintType]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `contain`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `convert`

```
def get_local_constant_expr_from_python_value(value) -> WrapConstantExpr:
    # convert numpy types
    if isinstance(value, np.integer):
```

[↑ Back to docs](utils_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)

### `cover`

```
        function_expr.func_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and, or...
```

[↑ Back to docs](utils_py_docs.md)

### `curly_brackets_array`

```
            constant_expression.literal_type = LiteralType.kCurlyBracketsArray
            constant_expression.curly_brackets_array = [get_local_const...
```

[↑ Back to docs](utils_py_docs.md)


## D

### `DataFrame`

```

def select_res_to_polars(res) -> (pl.DataFrame, Any):
    df_dict = {}
```

[↑ Back to docs](utils_py_docs.md)

### `Duplicated`

```
                else:
                    raise InfinityException(ErrorCode.INVALID_CONSTRAINT_TYPE, f"Duplicated constraint: {constraint}")
         ...
```

[↑ Back to docs](utils_py_docs.md)

### `data`

```

    # Create tensor data constant expression (2D array)
    tensor_const_expr = WrapConstantExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `data_dict`

```
    df_dict = {}
    data_dict, data_type_dict, extra_result = build_result(res)
    for k, v in data_dict.items():
```

[↑ Back to docs](utils_py_docs.md)

### `data_series`

```
    for k, v in data_dict.items():
        data_series = pd.Series(v, dtype=logic_type_to_dtype(data_type_dict[k]))
        df_dict[k] = data_series
```

[↑ Back to docs](utils_py_docs.md)

### `data_type_dict`

```
    df_dict = {}
    data_dict, data_type_dict, extra_result = build_result(res)
    for k, v in data_dict.items():
```

[↑ Back to docs](utils_py_docs.md)

### `datatype`

```
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, f"Column definition without data type")
    datatype = column_info["type"].lower()
    co...
```

[↑ Back to docs](utils_py_docs.md)

### `date`

```
                    proto_column_type.logical_type = LogicalType.kBoolean
                case "date":
                    proto_column_type.logical_t...
```

[↑ Back to docs](utils_py_docs.md)

### `datetime`

```
                    proto_column_type.logical_type = LogicalType.kTime
                case "datetime":
                    proto_column_type.logical_...
```

[↑ Back to docs](utils_py_docs.md)

### `decorator`

```
def name_validity_check(arg_name: str, name_type: str = "Table"):
    def decorator(func):
        @functools.wraps(func)
```

[↑ Back to docs](utils_py_docs.md)

### `def`

```

def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `default`

```
    # process constant expression
    default = None
    if "default" in column_info:
```

[↑ Back to docs](utils_py_docs.md)

### `definition`

```
    if "type" not in column_info:
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, f"Column definition without data type")
    datatype = ...
```

[↑ Back to docs](utils_py_docs.md)

### `df_dict`

```
def select_res_to_polars(res) -> (pl.DataFrame, Any):
    df_dict = {}
    data_dict, data_type_dict, extra_result = build_result(res)
```

[↑ Back to docs](utils_py_docs.md)

### `dict`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `dim_const_expr`

```
    # Create target dimension constant expression
    dim_const_expr = WrapConstantExpr()
    dim_const_expr.literal_type = LiteralType.kInteger
```

[↑ Back to docs](utils_py_docs.md)

### `dim_parsed_expr`

```

    dim_parsed_expr = WrapParsedExpr(ParsedExprType.kConstant)
    dim_parsed_expr.constant_expr = dim_const_expr
```

[↑ Back to docs](utils_py_docs.md)

### `dimension`

```

    # Create target dimension constant expression
    dim_const_expr = WrapConstantExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `double`

```
            return EmbeddingDataType.kElemFloat
        case "float64" | "double" | "f64":
            return EmbeddingDataType.kElemDouble
```

[↑ Back to docs](utils_py_docs.md)

### `dtype`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)


## E

### `EmbeddingDataType`

```
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef, WrapDataType, LogicalType, \
    EmbeddingDataType, WrapSparseTy...
```

[↑ Back to docs](utils_py_docs.md)

### `Empty`

```
            if len(value) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match next(it...
```

[↑ Back to docs](utils_py_docs.md)

### `ErrorCode`

```
import numpy as np
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
```

[↑ Back to docs](utils_py_docs.md)

### `Exception`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.loca...
```

[↑ Back to docs](utils_py_docs.md)

### `Expected`

```
    if not isinstance(fde_obj, FDE):
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"Expected FDE object, got {type(fde_obj)}")

```

[↑ Back to docs](utils_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `element`

```
            constant_expression.curly_brackets_array = [get_local_constant_expr_from_python_value(child) for child in
                                ...
```

[↑ Back to docs](utils_py_docs.md)

### `element_type`

```

def get_embedding_element_type(element_type):
    match element_type:
```

[↑ Back to docs](utils_py_docs.md)

### `elements`

```
            constant_expression.curly_brackets_array = [get_local_constant_expr_from_python_value(child) for child in
                                ...
```

[↑ Back to docs](utils_py_docs.md)

### `elif`

```
        return parsed_expr
    elif isinstance(cons, exp.Not) and isinstance(cons.args['this'], exp.In) == False:
        parsed_expr = WrapParsedExpr...
```

[↑ Back to docs](utils_py_docs.md)

### `else`

```
                expr = fn(value)
            else:
                expr = traverse_conditions(value)
```

[↑ Back to docs](utils_py_docs.md)

### `embedded_infinity_ext`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `embedding_type`

```

def get_embedding_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
```

[↑ Back to docs](utils_py_docs.md)

### `errors`

```
import numpy as np
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
```

[↑ Back to docs](utils_py_docs.md)

### `etc`

```
        function_expr.func_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and, or...
```

[↑ Back to docs](utils_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `exp`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `expr`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `expression`

```
from sqlglot import condition
import sqlglot.expressions as exp
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `expressions`

```
from sqlglot import condition
import sqlglot.expressions as exp
import numpy as np
```

[↑ Back to docs](utils_py_docs.md)

### `extra_result`

```
    df_dict = {}
    data_dict, data_type_dict, extra_result = build_result(res)
    for k, v in data_dict.items():
```

[↑ Back to docs](utils_py_docs.md)


## F

### `FDE`

```
def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity_embedded.com...
```

[↑ Back to docs](utils_py_docs.md)

### `False`

```
        return parsed_expr
    elif isinstance(cons, exp.Not) and isinstance(cons.args['this'], exp.In) == False:
        parsed_expr = WrapParsedExpr...
```

[↑ Back to docs](utils_py_docs.md)

### `Func`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `FunctionExpr`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `f16`

```
            return EmbeddingDataType.kElemDouble
        case "float16" | "f16":
            return EmbeddingDataType.kElemFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `f32`

```
            return EmbeddingDataType.kElemBit
        case "float32" | "float" | "f32":
            return EmbeddingDataType.kElemFloat
```

[↑ Back to docs](utils_py_docs.md)

### `f64`

```
            constant_expr.literal_type = LiteralType.kDouble
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_array_value`

```
            constant_expression.literal_type = LiteralType.kDoubleArray
            constant_expression.f64_array_value = value
        case [[int(), ...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_tensor_array_value`

```
            constant_expression.literal_type = LiteralType.kSubArrayArray
            constant_expression.f64_tensor_array_value = value
        case ...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_tensor_value`

```
    tensor_const_expr.literal_type = LiteralType.kSubArrayArray
    tensor_const_expr.f64_tensor_value = fde_obj.tensor_data

```

[↑ Back to docs](utils_py_docs.md)

### `f64_value`

```
            constant_expr.literal_type = LiteralType.kDouble
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string...
```

[↑ Back to docs](utils_py_docs.md)

### `fde`

```

def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
```

[↑ Back to docs](utils_py_docs.md)

### `fde_obj`

```

def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
```

[↑ Back to docs](utils_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `filter`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `float`

```
            constant_expr.literal_type = LiteralType.kDouble
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string...
```

[↑ Back to docs](utils_py_docs.md)

### `float16`

```
            return EmbeddingDataType.kElemDouble
        case "float16" | "f16":
            return EmbeddingDataType.kElemFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `float32`

```
            return EmbeddingDataType.kElemBit
        case "float32" | "float" | "f32":
            return EmbeddingDataType.kElemFloat
```

[↑ Back to docs](utils_py_docs.md)

### `float64`

```
            return EmbeddingDataType.kElemFloat
        case "float64" | "double" | "f64":
            return EmbeddingDataType.kElemDouble
```

[↑ Back to docs](utils_py_docs.md)

### `floating`

```
        value = int(value)
    elif isinstance(value, np.floating):
        value = float(value)
```

[↑ Back to docs](utils_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `from`

```
import inspect
from typing import Any
import pandas as pd
```

[↑ Back to docs](utils_py_docs.md)

### `from_pandas`

```

    return pl.from_pandas(pd.DataFrame(df_dict))

```

[↑ Back to docs](utils_py_docs.md)

### `func`

```
import re
import functools
import inspect
```

[↑ Back to docs](utils_py_docs.md)

### `func_expr`

```
    elif isinstance(cons, exp.Neg):
        func_expr = WrapFunctionExpr()
        func_expr.func_name = '-'
```

[↑ Back to docs](utils_py_docs.md)

### `func_name`

```
        function_expr = WrapFunctionExpr()
        function_expr.func_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the func...
```

[↑ Back to docs](utils_py_docs.md)

### `function`

```
        parsed_expr = WrapParsedExpr()
        function_expr = WrapFunctionExpr()
        function_expr.func_name = binary_exp_to_paser_exp(
```

[↑ Back to docs](utils_py_docs.md)

### `function_expr`

```
        parsed_expr = WrapParsedExpr()
        function_expr = WrapFunctionExpr()
        function_expr.func_name = binary_exp_to_paser_exp(
```

[↑ Back to docs](utils_py_docs.md)

### `functools`

```
import re
import functools
import inspect
```

[↑ Back to docs](utils_py_docs.md)


## G

### `get`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `get_constant_expr`

```

def get_constant_expr(column_info):
    # process constant expression
```

[↑ Back to docs](utils_py_docs.md)

### `get_constraints`

```

def get_constraints(column_info: dict) -> list[ConstraintType]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `get_data_type`

```

def get_data_type(column_info: dict) -> WrapDataType:
    if "type" not in column_info:
```

[↑ Back to docs](utils_py_docs.md)

### `get_data_type_from_column_big_info`

```
    column_big_info = [item.strip() for item in datatype.split(",")]
    return get_data_type_from_column_big_info(column_big_info)

```

[↑ Back to docs](utils_py_docs.md)

### `get_embedding_element_type`

```

def get_embedding_element_type(element_type):
    match element_type:
```

[↑ Back to docs](utils_py_docs.md)

### `get_embedding_info`

```
            return embedding_type
            # return get_embedding_info(column_info, column_defs, column_name, index)
        case "sparse":
```

[↑ Back to docs](utils_py_docs.md)

### `get_embedding_type`

```

def get_embedding_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
```

[↑ Back to docs](utils_py_docs.md)

### `get_local_constant_expr_from_python_value`

```

def get_local_constant_expr_from_python_value(value) -> WrapConstantExpr:
    # convert numpy types
```

[↑ Back to docs](utils_py_docs.md)

### `get_local_function_expr_from_fde`

```

def get_local_function_expr_from_fde(fde_obj) -> WrapParsedExpr:
    """Create a FunctionExpr for FDE function call."""
```

[↑ Back to docs](utils_py_docs.md)

### `get_ordinary_info`

```

def get_ordinary_info(column_info_, column_defs, column_name, index):
    # "c1": {"type": "int", "constraints":["primary key", ...], "default": 1/"a...
```

[↑ Back to docs](utils_py_docs.md)

### `get_search_optional_filter_from_opt_params`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `get_sparse_info`

```
            return sparse_type
            # return get_sparse_info(column_info, column_defs, column_name, index)
        case "array":
```

[↑ Back to docs](utils_py_docs.md)

### `get_sparse_type`

```

def get_sparse_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
```

[↑ Back to docs](utils_py_docs.md)

### `got`

```
    if not isinstance(fde_obj, FDE):
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"Expected FDE object, got {type(fde_obj)}")

```

[↑ Back to docs](utils_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)


## H

### `hashable_args`

```
        arguments = []
        for value in cons.hashable_args:
            if fn:
```

[↑ Back to docs](utils_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)


## I

### `INVALID_CONSTRAINT_TYPE`

```
                else:
                    raise InfinityException(ErrorCode.INVALID_CONSTRAINT_TYPE, f"Duplicated constraint: {constraint}")
         ...
```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_DATA_TYPE`

```
        case _:
            raise InfinityException(ErrorCode.INVALID_DATA_TYPE, f"Unknown data type: {column_big_info[0]}")

```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_EMBEDDING_DATA_TYPE`

```
        case _:
            raise InfinityException(ErrorCode.INVALID_EMBEDDING_DATA_TYPE, f"Unknown element type: {element_type}")

```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_EXPRESSION`

```
            if optional_filter is not None:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                    ...
```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
    if not isinstance(name, str):
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} nam...
```

[↑ Back to docs](utils_py_docs.md)

### `Inc`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `InfinityException`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.loca...
```

[↑ Back to docs](utils_py_docs.md)

### `Invalid`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        f"Invalid filter expression '{v}', type ...
```

[↑ Back to docs](utils_py_docs.md)

### `i16`

```
            return EmbeddingDataType.kElemInt8
        case "int16" | "i16":
            return EmbeddingDataType.kElemInt16
```

[↑ Back to docs](utils_py_docs.md)

### `i32`

```
            return EmbeddingDataType.kElemInt16
        case "int32" | "int" | "i32":
            return EmbeddingDataType.kElemInt32
```

[↑ Back to docs](utils_py_docs.md)

### `i64`

```
            constant_expr.literal_type = LiteralType.kInteger
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_number:
```

[↑ Back to docs](utils_py_docs.md)

### `i64_array_idx`

```
            constant_expression.literal_type = LiteralType.kLongSparseArray
            constant_expression.i64_array_idx = indices
            consta...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_array_value`

```
            constant_expression.literal_type = LiteralType.kIntegerArray
            constant_expression.i64_array_value = value
        case [float()...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_tensor_array_value`

```
            constant_expression.literal_type = LiteralType.kSubArrayArray
            constant_expression.i64_tensor_array_value = value
        case ...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_tensor_value`

```
            constant_expression.literal_type = LiteralType.kSubArrayArray
            constant_expression.i64_tensor_value = value
        case [[floa...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_value`

```
            constant_expr.literal_type = LiteralType.kInteger
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_number:
```

[↑ Back to docs](utils_py_docs.md)

### `identifier_limit`

```
#     '数据库名',
#     ''.join('x' for i in range(identifier_limit + 1)),
#     None,
```

[↑ Back to docs](utils_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `import`

```

import re
import functools
```

[↑ Back to docs](utils_py_docs.md)

### `in_expr`

```

        in_expr = WrapInExpr()
        in_expr.left = left_operand
```

[↑ Back to docs](utils_py_docs.md)

### `in_type`

```
        in_expr.arguments = arguments
        in_expr.in_type = True

```

[↑ Back to docs](utils_py_docs.md)

### `index`

```
                arg_names = list(inspect.signature(func).parameters.keys())
                name = args[arg_names.index(arg_name)]

```

[↑ Back to docs](utils_py_docs.md)

### `index_type`

```
    element_type = column_big_info[2]
    index_type = column_big_info[3]

```

[↑ Back to docs](utils_py_docs.md)

### `indices`

```
            constant_expression.f64_tensor_array_value = value
        case SparseVector([int(), *_] as indices, [int(), *_] as values):
            c...
```

[↑ Back to docs](utils_py_docs.md)

### `infinity_embedded`

```
import numpy as np
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
```

[↑ Back to docs](utils_py_docs.md)

### `inspect`

```
import functools
import inspect
from typing import Any
```

[↑ Back to docs](utils_py_docs.md)

### `int`

```
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef, WrapDataType, LogicalType, \
    EmbeddingDataType, WrapSparseTy...
```

[↑ Back to docs](utils_py_docs.md)

### `int128`

```
                    proto_column_type.logical_type = LogicalType.kBigInt
                case "int128":
                    proto_column_type.logical_...
```

[↑ Back to docs](utils_py_docs.md)

### `int16`

```
            return EmbeddingDataType.kElemInt8
        case "int16" | "i16":
            return EmbeddingDataType.kElemInt16
```

[↑ Back to docs](utils_py_docs.md)

### `int32`

```
            return EmbeddingDataType.kElemInt16
        case "int32" | "int" | "i32":
            return EmbeddingDataType.kElemInt32
```

[↑ Back to docs](utils_py_docs.md)

### `int64`

```
            return EmbeddingDataType.kElemInt32
        case "int64" | "i64":
            return EmbeddingDataType.kElemInt64
```

[↑ Back to docs](utils_py_docs.md)

### `int8`

```
            return EmbeddingDataType.kElemBFloat16
        case "uint8" | "u8":
            return EmbeddingDataType.kElemUInt8
```

[↑ Back to docs](utils_py_docs.md)

### `integer`

```
    # convert numpy types
    if isinstance(value, np.integer):
        value = int(value)
```

[↑ Back to docs](utils_py_docs.md)

### `invalid`

```

# invalid_name_array = [
#     [],
```

[↑ Back to docs](utils_py_docs.md)

### `invalid_name_array`

```

# invalid_name_array = [
#     [],
```

[↑ Back to docs](utils_py_docs.md)

### `is_int`

```

        if cons.is_int:
            constant_expr.literal_type = LiteralType.kInteger
```

[↑ Back to docs](utils_py_docs.md)

### `is_number`

```
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_number:
            constant_expr.literal_type = LiteralType.kDouble
```

[↑ Back to docs](utils_py_docs.md)

### `is_string`

```
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string:
            constant_expr.literal_type = LiteralType.kStrin...
```

[↑ Back to docs](utils_py_docs.md)

### `isdigit`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME, f"invalid name: {name}")
    if name.isdigit():
        raise InfinityException(Err...
```

[↑ Back to docs](utils_py_docs.md)

### `isinstance`

```
def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(cons.args['this'])
```

[↑ Back to docs](utils_py_docs.md)

### `isspace`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME, f"invalid name: {name}")
    if name.isspace():
        raise InfinityException(Err...
```

[↑ Back to docs](utils_py_docs.md)

### `item`

```
    k_to_pop = []
    for k, v in opt_params.items():
        if k.lower() == "filter":
```

[↑ Back to docs](utils_py_docs.md)

### `items`

```
    k_to_pop = []
    for k, v in opt_params.items():
        if k.lower() == "filter":
```

[↑ Back to docs](utils_py_docs.md)

### `iter`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)


## J

### `join`

```
#     '数据库名',
#     ''.join('x' for i in range(identifier_limit + 1)),
#     None,
```

[↑ Back to docs](utils_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `k_to_pop`

```
    optional_filter = None
    k_to_pop = []
    for k, v in opt_params.items():
```

[↑ Back to docs](utils_py_docs.md)

### `key`

```
        function_expr.func_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and, or...
```

[↑ Back to docs](utils_py_docs.md)

### `keys`

```
                    constant_expression.literal_type = LiteralType.kLongSparseArray
                    constant_expression.i64_array_idx = [int(k) fo...
```

[↑ Back to docs](utils_py_docs.md)

### `kwargs`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            if arg_name in kwargs:
```

[↑ Back to docs](utils_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `Literal`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `LiteralType`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `LogicalType`

```
    WrapColumnExpr, WrapConstantExpr, ParsedExprType, LiteralType
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef...
```

[↑ Back to docs](utils_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `left`

```
    elif isinstance(cons, exp.In):
        left_operand = parse_expr(cons.args['this'])
        arguments = []
```

[↑ Back to docs](utils_py_docs.md)

### `left_operand`

```
    elif isinstance(cons, exp.In):
        left_operand = parse_expr(cons.args['this'])
        arguments = []
```

[↑ Back to docs](utils_py_docs.md)

### `len`

```
        case dict():
            if len(value) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
```

[↑ Back to docs](utils_py_docs.md)

### `length`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not of appropriate l...
```

[↑ Back to docs](utils_py_docs.md)

### `letter`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `letters`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](utils_py_docs.md)

### `list`

```
        value = float(value)
    elif isinstance(value, list) and isinstance(value[0], np.ndarray):
        if value[0].ndim <= 2:
```

[↑ Back to docs](utils_py_docs.md)

### `literal`

```
        constant_expr = WrapConstantExpr()
        constant_expr.literal_type = LiteralType.kBoolean
        constant_expr.bool_value = cons.this
```

[↑ Back to docs](utils_py_docs.md)

### `literal_type`

```
        constant_expr = WrapConstantExpr()
        constant_expr.literal_type = LiteralType.kBoolean
        constant_expr.bool_value = cons.this
```

[↑ Back to docs](utils_py_docs.md)

### `local_infinity`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `logic_type_to_dtype`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `logical_type`

```
        case "vector":
            column_type.logical_type = LogicalType.kEmbedding
        case "multivector":
```

[↑ Back to docs](utils_py_docs.md)

### `lower`

```
        function_expr.func_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and, or...
```

[↑ Back to docs](utils_py_docs.md)


## M

### `many`

```
                raise InfinityException(ErrorCode.INVALID_DATA_TYPE,
                                        f"Unknown datatype: {column_big_info}, to...
```

[↑ Back to docs](utils_py_docs.md)

### `match`

```
                                    f"Invalid list type: {type(value)}, ndarray dimension > 2")
    # match ConstantExpr
    constant_expression = Wra...
```

[↑ Back to docs](utils_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `member`

```
            raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                    f"Invalid list member type: {type(value[0])}, nd...
```

[↑ Back to docs](utils_py_docs.md)

### `multivector`

```
            column_type.logical_type = LogicalType.kEmbedding
        case "multivector":
            column_type.logical_type = LogicalType.kMultiVec...
```

[↑ Back to docs](utils_py_docs.md)

### `must`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name must be a string, got {type(name...
```

[↑ Back to docs](utils_py_docs.md)


## N

### `NO_COLUMN_DEFINED`

```
    if "type" not in column_info:
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, f"Column definition without data type")
    datatype = ...
```

[↑ Back to docs](utils_py_docs.md)

### `Neg`

```

    elif isinstance(cons, exp.Neg):
        func_expr = WrapFunctionExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `None`

```

def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `Not`

```
        return parsed_expr
    elif isinstance(cons, exp.Not) and isinstance(cons.args['this'], exp.In) == False:
        parsed_expr = WrapParsedExpr...
```

[↑ Back to docs](utils_py_docs.md)

### `name`

```
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
        return expr
```

[↑ Back to docs](utils_py_docs.md)

### `name_type`

```

def check_valid_name(name, name_type: str = "Table"):
    if not isinstance(name, str):
```

[↑ Back to docs](utils_py_docs.md)

### `name_validity_check`

```

def name_validity_check(arg_name: str, name_type: str = "Table"):
    def decorator(func):
```

[↑ Back to docs](utils_py_docs.md)

### `names`

```
            column_expr.star = False
        column_expr.names = column_name

```

[↑ Back to docs](utils_py_docs.md)

### `ndarray`

```
        value = float(value)
    elif isinstance(value, list) and isinstance(value[0], np.ndarray):
        if value[0].ndim <= 2:
```

[↑ Back to docs](utils_py_docs.md)

### `ndim`

```
    elif isinstance(value, list) and isinstance(value[0], np.ndarray):
        if value[0].ndim <= 2:
            value = [x.tolist() for x in value]
```

[↑ Back to docs](utils_py_docs.md)

### `next`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match next(iter(value.values())):
           ...
```

[↑ Back to docs](utils_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `null`

```
        match constraint:
            case "null":
                if ConstraintType.kNull not in res:
```

[↑ Back to docs](utils_py_docs.md)

### `numbers`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `numpy`

```
import sqlglot.expressions as exp
import numpy as np
from infinity_embedded.errors import ErrorCode
```

[↑ Back to docs](utils_py_docs.md)


## O

### `Only`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        "Only one filter is allowed in search op...
```

[↑ Back to docs](utils_py_docs.md)

### `object`

```
    if not isinstance(fde_obj, FDE):
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"Expected FDE object, got {type(fde_obj)}")

```

[↑ Back to docs](utils_py_docs.md)

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)

### `one`

```

def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `only`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `opt_params`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `optional`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `optional_filter`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `output_name`

```
            constant_expr.literal_type = LiteralType.kInteger
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_number:
```

[↑ Back to docs](utils_py_docs.md)


## P

### `Paren`

```

    elif isinstance(cons, exp.Paren):
        for value in cons.hashable_args:
```

[↑ Back to docs](utils_py_docs.md)

### `ParsedExprType`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `PhysicalType`

```
    embedding_type.dimension = int(length)
    # physical_type = ttypes.PhysicalType()
    # physical_type.embedding_type = embedding_type
```

[↑ Back to docs](utils_py_docs.md)

### `pandas`

```
from typing import Any
import pandas as pd
import polars as pl
```

[↑ Back to docs](utils_py_docs.md)

### `parameters`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        "Only one filter is allowed in search op...
```

[↑ Back to docs](utils_py_docs.md)

### `parse_expr`

```
        func_expr.func_name = '-'
        func_expr.arguments = [parse_expr(cons.hashable_args[0])]
        parsed_expr = WrapParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `parsed`

```
    if isinstance(cons, exp.Binary):
        parsed_expr = WrapParsedExpr()
        function_expr = WrapFunctionExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `parsed_expr`

```
    if isinstance(cons, exp.Binary):
        parsed_expr = WrapParsedExpr()
        function_expr = WrapFunctionExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `physical_type`

```
    embedding_type.dimension = int(length)
    # physical_type = ttypes.PhysicalType()
    # physical_type.embedding_type = embedding_type
```

[↑ Back to docs](utils_py_docs.md)

### `polars`

```
import pandas as pd
import polars as pl
from sqlglot import condition
```

[↑ Back to docs](utils_py_docs.md)

### `pop`

```
    optional_filter = None
    k_to_pop = []
    for k, v in opt_params.items():
```

[↑ Back to docs](utils_py_docs.md)

### `primary`

```
                    raise InfinityException(ErrorCode.INVALID_CONSTRAINT_TYPE, f"Duplicated constraint: {constraint}")
            case "primary key":...
```

[↑ Back to docs](utils_py_docs.md)

### `process`

```
def get_constant_expr(column_info):
    # process constant expression
    default = None
```

[↑ Back to docs](utils_py_docs.md)

### `proto_column_def`

```

    proto_column_def = WrapColumnDef()
    proto_column_def.id = index
```

[↑ Back to docs](utils_py_docs.md)

### `proto_column_type`

```
                raise InfinityException(ErrorCode.INVALID_DATA_TYPE, f"No element type for array!")
            proto_column_type = WrapDataType()
   ...
```

[↑ Back to docs](utils_py_docs.md)


## R

### `raise`

```
        else:
            raise Exception(f"unknown literal type: {cons}")

```

[↑ Back to docs](utils_py_docs.md)

### `range`

```
#     '数据库名',
#     ''.join('x' for i in range(identifier_limit + 1)),
#     None,
```

[↑ Back to docs](utils_py_docs.md)

### `raw_in`

```
    elif isinstance(cons, exp.Not) and isinstance(cons.args['this'], exp.In):
        raw_in = cons.this
        left_operand = parse_expr(raw_in.args...
```

[↑ Back to docs](utils_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `res`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `reserved`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `return`

```
        expr.alias_name = cons.alias
        return expr

```

[↑ Back to docs](utils_py_docs.md)

### `rights`

```
# Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `Series`

```
    for k, v in data_dict.items():
        data_series = pd.Series(v, dtype=logic_type_to_dtype(data_type_dict[k]))
        df_dict[k] = data_series
```

[↑ Back to docs](utils_py_docs.md)

### `SparseVector`

```
from infinity_embedded.errors import ErrorCode
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.loca...
```

[↑ Back to docs](utils_py_docs.md)

### `Star`

```
    except:
        if isinstance(expr, exp.Star):
            column_expr = WrapColumnExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `search`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `select_res_to_polars`

```

def select_res_to_polars(res) -> (pl.DataFrame, Any):
    df_dict = {}
```

[↑ Back to docs](utils_py_docs.md)

### `should`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        f"Invalid filter expression '{v}', type ...
```

[↑ Back to docs](utils_py_docs.md)

### `signature`

```
            else:
                arg_names = list(inspect.signature(func).parameters.keys())
                name = args[arg_names.index(arg_name)]
```

[↑ Back to docs](utils_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `sparse`

```
            if len(value) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match next(it...
```

[↑ Back to docs](utils_py_docs.md)

### `sparse_type`

```

def get_sparse_type(column_big_info: list[str]) -> WrapDataType:
    column_type = WrapDataType()
```

[↑ Back to docs](utils_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](utils_py_docs.md)

### `split`

```
    datatype = column_info["type"].lower()
    column_big_info = [item.strip() for item in datatype.split(",")]
    return get_data_type_from_column_b...
```

[↑ Back to docs](utils_py_docs.md)

### `sqlglot`

```
import polars as pl
from sqlglot import condition
import sqlglot.expressions as exp
```

[↑ Back to docs](utils_py_docs.md)

### `star`

```
        if cons.alias_or_name == "*":
            column_expr.star = True
        else:
```

[↑ Back to docs](utils_py_docs.md)

### `start`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](utils_py_docs.md)

### `str_value`

```
            constant_expr.literal_type = LiteralType.kString
            constant_expr.str_value = cons.output_name
        else:
```

[↑ Back to docs](utils_py_docs.md)

### `string`

```
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string:
            constant_expr.literal_type = LiteralType.kStrin...
```

[↑ Back to docs](utils_py_docs.md)

### `strip`

```
    datatype = column_info["type"].lower()
    column_big_info = [item.strip() for item in datatype.split(",")]
    return get_data_type_from_column_b...
```

[↑ Back to docs](utils_py_docs.md)


## T

### `Table`

```

def check_valid_name(name, name_type: str = "Table"):
    if not isinstance(name, str):
```

[↑ Back to docs](utils_py_docs.md)

### `True`

```
        if cons.alias_or_name == "*":
            column_expr.star = True
        else:
```

[↑ Back to docs](utils_py_docs.md)

### `target`

```

    # Create target dimension constant expression
    dim_const_expr = WrapConstantExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `target_dimension`

```
    dim_const_expr.literal_type = LiteralType.kInteger
    dim_const_expr.i64_value = fde_obj.target_dimension

```

[↑ Back to docs](utils_py_docs.md)

### `tensor`

```

    # Create tensor data constant expression (2D array)
    tensor_const_expr = WrapConstantExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `tensor_const_expr`

```
    # Create tensor data constant expression (2D array)
    tensor_const_expr = WrapConstantExpr()
    tensor_const_expr.literal_type = LiteralType.kS...
```

[↑ Back to docs](utils_py_docs.md)

### `tensor_data`

```
    tensor_const_expr.literal_type = LiteralType.kSubArrayArray
    tensor_const_expr.f64_tensor_value = fde_obj.tensor_data

```

[↑ Back to docs](utils_py_docs.md)

### `tensor_parsed_expr`

```
    # Create parsed expressions for arguments
    tensor_parsed_expr = WrapParsedExpr(ParsedExprType.kConstant)
    tensor_parsed_expr.constant_expr =...
```

[↑ Back to docs](utils_py_docs.md)

### `tensorarray`

```
            column_type.logical_type = LogicalType.kTensor
        case "tensorarray":
            column_type.logical_type = LogicalType.kTensorArray
```

[↑ Back to docs](utils_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `time`

```
                    proto_column_type.logical_type = LogicalType.kDate
                case "time":
                    proto_column_type.logical_type...
```

[↑ Back to docs](utils_py_docs.md)

### `timestamp`

```
                    proto_column_type.logical_type = LogicalType.kDateTime
                case "timestamp":
                    proto_column_type.log...
```

[↑ Back to docs](utils_py_docs.md)

### `tolist`

```
        if value[0].ndim <= 2:
            value = [x.tolist() for x in value]
        else:
```

[↑ Back to docs](utils_py_docs.md)

### `too`

```
import re
import functools
import inspect
```

[↑ Back to docs](utils_py_docs.md)

### `traverse_conditions`

```

def traverse_conditions(cons, fn=None):
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `try`

```
def parse_expr(expr):
    try:
        return traverse_conditions(expr, parse_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `ttypes`

```
    embedding_type.dimension = int(length)
    # physical_type = ttypes.PhysicalType()
    # physical_type.embedding_type = embedding_type
```

[↑ Back to docs](utils_py_docs.md)

### `type`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `types`

```
from infinity_embedded.common import InfinityException, SparseVector, Array
from infinity_embedded.local_infinity.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `typing`

```
import inspect
from typing import Any
import pandas as pd
```

[↑ Back to docs](utils_py_docs.md)


## U

### `Unknown`

```
            case _:
                raise InfinityException(ErrorCode.INVALID_CONSTRAINT_TYPE, f"Unknown constraint: {constraint}")
    return res
```

[↑ Back to docs](utils_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `uint8`

```
            return EmbeddingDataType.kElemBFloat16
        case "uint8" | "u8":
            return EmbeddingDataType.kElemUInt8
```

[↑ Back to docs](utils_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `underscores`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](utils_py_docs.md)

### `unique`

```
                    raise InfinityException(ErrorCode.INVALID_CONSTRAINT_TYPE, f"Duplicated constraint: {constraint}")
            case "unique":
    ...
```

[↑ Back to docs](utils_py_docs.md)

### `unknown`

```
        else:
            raise Exception(f"unknown literal type: {cons}")

```

[↑ Back to docs](utils_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `utils`

```
from infinity_embedded.local_infinity.types import build_result, logic_type_to_dtype
from infinity_embedded.utils import binary_exp_to_paser_exp
from ...
```

[↑ Back to docs](utils_py_docs.md)


## V

### `ValueError`

```
                return func(*args, **kwargs)
            except ValueError as e:
                raise
```

[↑ Back to docs](utils_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](utils_py_docs.md)

### `valid`

```
                raise InfinityException(ErrorCode.INVALID_EXPRESSION,
                                        f"Invalid filter expression '{v}', type ...
```

[↑ Back to docs](utils_py_docs.md)

### `value`

```
        arguments = []
        for value in cons.hashable_args:
            if fn:
```

[↑ Back to docs](utils_py_docs.md)

### `values`

```
        arguments = []
        for arg in cons.args.values():
            if arg:
```

[↑ Back to docs](utils_py_docs.md)

### `varchar`

```
                    proto_column_type.logical_type = LogicalType.kBFloat16
                case "varchar":
                    proto_column_type.logic...
```

[↑ Back to docs](utils_py_docs.md)

### `vector`

```
            if len(value) == 0:
                raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Empty sparse vector")
            match next(it...
```

[↑ Back to docs](utils_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapColumnDef`

```
    WrapColumnExpr, WrapConstantExpr, ParsedExprType, LiteralType
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapColumnExpr`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapConstantExpr`

```
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFunctionExpr, \
    WrapColumnExpr, WrapConstantExpr, ParsedExprTy...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapDataType`

```
    WrapColumnExpr, WrapConstantExpr, ParsedExprType, LiteralType
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapEmbeddingType`

```
    WrapColumnExpr, WrapConstantExpr, ParsedExprType, LiteralType
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapFunctionExpr`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapInExpr`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapParsedExpr`

```
from infinity_embedded.utils import binary_exp_to_paser_exp
from infinity_embedded.embedded_infinity_ext import WrapInExpr, WrapParsedExpr, WrapFuncti...
```

[↑ Back to docs](utils_py_docs.md)

### `WrapSparseType`

```
from infinity_embedded.embedded_infinity_ext import WrapEmbeddingType, WrapColumnDef, WrapDataType, LogicalType, \
    EmbeddingDataType, WrapSparseTy...
```

[↑ Back to docs](utils_py_docs.md)

### `whitespace`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](utils_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)

### `without`

```
    if "type" not in column_info:
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, f"Column definition without data type")
    datatype = ...
```

[↑ Back to docs](utils_py_docs.md)

### `wrapper`

```
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            if arg_name in kwargs:
```

[↑ Back to docs](utils_py_docs.md)

### `wraps`

```
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
```

[↑ Back to docs](utils_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
