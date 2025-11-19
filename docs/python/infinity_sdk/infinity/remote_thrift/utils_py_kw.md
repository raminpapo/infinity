# Keywords Index: utils.py

**Source:** `python/infinity_sdk/infinity/remote_thrift/utils.py`
**Total Keywords:** 500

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
def traverse_conditions(cons: exp.Condition, fn=None) -> ttypes.ParsedExpr:
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(con...
```

[↑ Back to docs](utils_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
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
from infinity.utils import binary_exp_to_paser_exp
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import Erro...
```

[↑ Back to docs](utils_py_docs.md)

### `ArrayType`

```
            array_type.physical_type = ttypes.PhysicalType()
            array_type.physical_type.array_type = ttypes.ArrayType()
            array_ty...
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
    elif isinstance(cons, exp.Column):
        match cons.alias_or_name:
            case "_row_id":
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
            expr = traverse_conditions(cons.left)
        arguments.append(expr)

```

[↑ Back to docs](utils_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `arg`

```
        function_name = expr_type.function_expr.function_name
        arguments_str = str
        for index, argument in enumerate(expr_type.function_...
```

[↑ Back to docs](utils_py_docs.md)

### `arg_key`

```
            func_name = cons.key
            for arg_key, arg_value in cons.arg_types.items():
                if arg_value:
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

### `arg_str`

```
        for index, argument in enumerate(expr_type.function_expr.arguments):
            arg_str = parsed_expression_to_string(argument)
            i...
```

[↑ Back to docs](utils_py_docs.md)

### `arg_types`

```
            func_name = cons.key
            for arg_key, arg_value in cons.arg_types.items():
                if arg_value:
```

[↑ Back to docs](utils_py_docs.md)

### `arg_value`

```
            func_name = cons.key
            for arg_key, arg_value in cons.arg_types.items():
                if arg_value:
```

[↑ Back to docs](utils_py_docs.md)

### `args`

```
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(cons.args['this'])
        expr.alias_name = cons.alias
```

[↑ Back to docs](utils_py_docs.md)

### `argument`

```
        function_name = expr_type.function_expr.function_name
        arguments_str = str
        for index, argument in enumerate(expr_type.function_...
```

[↑ Back to docs](utils_py_docs.md)

### `arguments`

```
        function_name = expr_type.function_expr.function_name
        arguments_str = str
        for index, argument in enumerate(expr_type.function_...
```

[↑ Back to docs](utils_py_docs.md)

### `arguments_str`

```
        function_name = expr_type.function_expr.function_name
        arguments_str = str
        for index, argument in enumerate(expr_type.function_...
```

[↑ Back to docs](utils_py_docs.md)

### `array`

```
            case ttypes.LiteralType.IntegerArray:
                return str(expr_type.i64_array_value)
            case ttypes.LiteralType.DoubleArra...
```

[↑ Back to docs](utils_py_docs.md)

### `array_type`

```
                raise InfinityException(ErrorCode.INVALID_DATA_TYPE, "No element type for array!")
            array_type = ttypes.DataType()
        ...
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
    column_type = ttypes.DataType()
    assert column_big_info[0] == "sparse"
    column_type.logic_type = ttypes.LogicType.Sparse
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

### `BFloat16`

```
        case "bfloat16" | "bf16":
            return ttypes.ElementType.ElementBFloat16
        case "uint8" | "u8":
```

[↑ Back to docs](utils_py_docs.md)

### `BigInt`

```
                case "int64":
                    proto_column_type.logic_type = ttypes.LogicType.BigInt
                case "int128":
```

[↑ Back to docs](utils_py_docs.md)

### `Binary`

```

    if isinstance(cons, exp.Binary):
        parsed_expr = ttypes.ParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `Boolean`

```
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bo...
```

[↑ Back to docs](utils_py_docs.md)

### `between`

```

    if expr_type.between_expr:
        value_str = parsed_expression_to_string(expr_type.between_expr.value)
```

[↑ Back to docs](utils_py_docs.md)

### `between_expr`

```

    if expr_type.between_expr:
        value_str = parsed_expression_to_string(expr_type.between_expr.value)
```

[↑ Back to docs](utils_py_docs.md)

### `bf16`

```
            return ttypes.ElementType.ElementFloat16
        case "bfloat16" | "bf16":
            return ttypes.ElementType.ElementBFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `bfloat16`

```
            return ttypes.ElementType.ElementFloat16
        case "bfloat16" | "bf16":
            return ttypes.ElementType.ElementBFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `binary_exp_to_paser_exp`

```
from infinity.remote_thrift.types import build_result, logic_type_to_dtype
from infinity.utils import binary_exp_to_paser_exp
from infinity.common imp...
```

[↑ Back to docs](utils_py_docs.md)

### `bit`

```
    match element_type:
        case "bit":
            return ttypes.ElementType.ElementBit
```

[↑ Back to docs](utils_py_docs.md)

### `bool`

```
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bool_value)
            case ttypes.LiteralType.Int64:
```

[↑ Back to docs](utils_py_docs.md)

### `bool_value`

```
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bool_value)
            case ttypes.LiteralType.Int64:
```

[↑ Back to docs](utils_py_docs.md)

### `build_result`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_type_to_dtype
from inf...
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
        return parsed_expr
    elif isinstance(cons, exp.Column):
        match cons.alias_or_name:
```

[↑ Back to docs](utils_py_docs.md)

### `ColumnDef`

```

    proto_column_def = ttypes.ColumnDef(None, None, None, [], None)
    proto_column_def.id = index
```

[↑ Back to docs](utils_py_docs.md)

### `ColumnExpr`

```
                parsed_expr = ttypes.ParsedExpr()
                column_expr = ttypes.ColumnExpr()
                column_name = [cons.alias_or_name....
```

[↑ Back to docs](utils_py_docs.md)

### `Condition`

```

def traverse_conditions(cons: exp.Condition, fn=None) -> ttypes.ParsedExpr:
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `ConstantExpr`

```
        parsed_expr = ttypes.ParsedExpr()
        constant_expr = ttypes.ConstantExpr()
        constant_expr.literal_type = ttypes.LiteralType.Boolea...
```

[↑ Back to docs](utils_py_docs.md)

### `Constraint`

```

def get_constraints(column_info: dict) -> list[ttypes.Constraint]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `Convert`

```
    # Create tensor data constant expression (2D array)
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
```

[↑ Back to docs](utils_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `Create`

```
def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity.common...
```

[↑ Back to docs](utils_py_docs.md)

### `CurlyBracketsArray`

```
            children_list = [get_remote_constant_expr_from_python_value(child) for child in value.elements]
            constant_expression = ttypes.C...
```

[↑ Back to docs](utils_py_docs.md)

### `call`

```
def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity.common...
```

[↑ Back to docs](utils_py_docs.md)

### `can`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
```

[↑ Back to docs](utils_py_docs.md)

### `case`

```
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bo...
```

[↑ Back to docs](utils_py_docs.md)

### `char_length`

```
        elif isinstance(cons, exp.Length):
            func_name = "char_length"
            this_arg = parse_expr(cons.args['this'])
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
        case Array():
            children_list = [get_remote_constant_expr_from_python_value(child) for child in value.elements]
            constant...
```

[↑ Back to docs](utils_py_docs.md)

### `children_list`

```
        case Array():
            children_list = [get_remote_constant_expr_from_python_value(child) for child in value.elements]
            constant...
```

[↑ Back to docs](utils_py_docs.md)

### `column`

```

    if expr_type.column_expr:
        if expr_type.column_expr.column_name:
```

[↑ Back to docs](utils_py_docs.md)

### `column_big_info`

```

def get_embedding_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
```

[↑ Back to docs](utils_py_docs.md)

### `column_big_info_first_str`

```
def get_data_type_from_column_big_info(column_big_info: list) -> ttypes.DataType:
    column_big_info_first_str = column_big_info[0]
    match column_...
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

    if expr_type.column_expr:
        if expr_type.column_expr.column_name:
```

[↑ Back to docs](utils_py_docs.md)

### `column_expr_str`

```
    if expr_type.knn_expr:
        column_expr_str = parsed_expression_to_string(expr_type.knn_expr.column_expr)
        return f"match_dense(column=f...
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
    if expr_type.column_expr:
        if expr_type.column_expr.column_name:
            return str(".".join(expr_type.column_expr.column_name))
```

[↑ Back to docs](utils_py_docs.md)

### `column_type`

```
def get_embedding_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
    match column_big_info[0]:
```

[↑ Back to docs](utils_py_docs.md)

### `comment`

```
    proto_column_def.constraints = get_constraints(column_info)
    proto_column_def.comment = column_info.get("comment")
    column_defs.append(proto...
```

[↑ Back to docs](utils_py_docs.md)

### `common`

```
from infinity.utils import binary_exp_to_paser_exp
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import Erro...
```

[↑ Back to docs](utils_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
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
    expr_type = expr.type
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
```

[↑ Back to docs](utils_py_docs.md)

### `constant`

```
    expr_type = expr.type
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
```

[↑ Back to docs](utils_py_docs.md)

### `constant_exp`

```
    expr_type = expr.type
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
```

[↑ Back to docs](utils_py_docs.md)

### `constant_expr`

```
    expr_type = expr.type
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
```

[↑ Back to docs](utils_py_docs.md)

### `constant_expression`

```
        case str():
            constant_expression = ttypes.ConstantExpr(literal_type=ttypes.LiteralType.String, str_value=value)
        case bool()...
```

[↑ Back to docs](utils_py_docs.md)

### `constraint`

```

def get_constraints(column_info: dict) -> list[ttypes.Constraint]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `constraints`

```

def get_constraints(column_info: dict) -> list[ttypes.Constraint]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `contain`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
```

[↑ Back to docs](utils_py_docs.md)

### `convert`

```
def get_remote_constant_expr_from_python_value(value) -> ttypes.ConstantExpr:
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
        function_expr.function_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and...
```

[↑ Back to docs](utils_py_docs.md)

### `create_timestamp`

```
                return parsed_expr
            case "_create_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="create_timesta...
```

[↑ Back to docs](utils_py_docs.md)

### `curly_brackets_array`

```
            constant_expression = ttypes.ConstantExpr(literal_type=ttypes.LiteralType.CurlyBracketsArray,
                                            ...
```

[↑ Back to docs](utils_py_docs.md)


## D

### `DataFrame`

```

def select_res_to_polars(res) -> (pl.DataFrame, Any):
    df_dict = {}
```

[↑ Back to docs](utils_py_docs.md)

### `DataType`

```

def get_embedding_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
```

[↑ Back to docs](utils_py_docs.md)

### `Date`

```
                case "date":
                    proto_column_type.logic_type = ttypes.LogicType.Date
                case "time":
```

[↑ Back to docs](utils_py_docs.md)

### `DateTime`

```
                case "datetime":
                    proto_column_type.logic_type = ttypes.LogicType.DateTime
                case "timestamp":
```

[↑ Back to docs](utils_py_docs.md)

### `Double`

```
                return str(expr_type.i64_value)
            case ttypes.LiteralType.Double:
                return str(expr_type.f64_value)
```

[↑ Back to docs](utils_py_docs.md)

### `DoubleArray`

```
                return str(expr_type.i64_array_value)
            case ttypes.LiteralType.DoubleArray:
                return str(expr_type.f64_array_...
```

[↑ Back to docs](utils_py_docs.md)

### `DoubleTensor`

```
                return str(expr_type.i64_tensor_value)
            case ttypes.LiteralType.DoubleTensor:
                return str(expr_type.f64_tens...
```

[↑ Back to docs](utils_py_docs.md)

### `DoubleTensorArray`

```
                return str(expr_type.i64_tensor_array)
            case ttypes.LiteralType.DoubleTensorArray:
                return str(expr_type.f64...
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
    # Convert 2D array to flat list for tensor representation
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

### `data_type`

```
    df_dict = {}
    data_dict, data_type_dict, extra_result = build_result(res)
    for k, v in data_dict.items():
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
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, "Column definition without data type")
    datatype = column_info["type"].lower()
    col...
```

[↑ Back to docs](utils_py_docs.md)

### `date`

```
                    proto_column_type.logic_type = ttypes.LogicType.Boolean
                case "date":
                    proto_column_type.logic_t...
```

[↑ Back to docs](utils_py_docs.md)

### `datetime`

```
                    proto_column_type.logic_type = ttypes.LogicType.Time
                case "datetime":
                    proto_column_type.logic_...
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

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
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
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, "Column definition without data type")
    datatype = c...
```

[↑ Back to docs](utils_py_docs.md)

### `delete_timestamp`

```
                return parsed_expr
            case "_delete_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="delete_timesta...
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
    dim_const_expr = ttypes.ConstantExpr(
        literal_type=ttypes.LiteralType.Int64,
```

[↑ Back to docs](utils_py_docs.md)

### `dim_parsed_expr`

```

    dim_parsed_expr = ttypes.ParsedExpr(
        type=ttypes.ParsedExprType(constant_expr=dim_const_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `dimension`

```

    # Create target dimension constant expression
    dim_const_expr = ttypes.ConstantExpr(
```

[↑ Back to docs](utils_py_docs.md)

### `distance`

```
                return parsed_expr
            case "_distance":
                func_expr = ttypes.FunctionExpr(function_name="distance", arguments=[...
```

[↑ Back to docs](utils_py_docs.md)

### `distance_factors`

```
                return parsed_expr
            case "_distance_factors":
                func_expr = ttypes.FunctionExpr(function_name="distance_facto...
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
            return ttypes.ElementType.ElementFloat32
        case "float64" | "double" | "f64":
            return ttypes.ElementType.ElementFloat64
```

[↑ Back to docs](utils_py_docs.md)

### `dtype`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_type_to_dtype
from inf...
```

[↑ Back to docs](utils_py_docs.md)


## E

### `ElementBFloat16`

```
        case "bfloat16" | "bf16":
            return ttypes.ElementType.ElementBFloat16
        case "uint8" | "u8":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementBit`

```
        case "bit":
            return ttypes.ElementType.ElementBit
        case "float32" | "float" | "f32":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementFloat16`

```
        case "float16" | "f16":
            return ttypes.ElementType.ElementFloat16
        case "bfloat16" | "bf16":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementFloat32`

```
        case "float32" | "float" | "f32":
            return ttypes.ElementType.ElementFloat32
        case "float64" | "double" | "f64":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementFloat64`

```
        case "float64" | "double" | "f64":
            return ttypes.ElementType.ElementFloat64
        case "float16" | "f16":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementInt16`

```
        case "int16" | "i16":
            return ttypes.ElementType.ElementInt16
        case "int32" | "int" | "i32":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementInt32`

```
        case "int32" | "int" | "i32":
            return ttypes.ElementType.ElementInt32
        case "int64" | "i64":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementInt64`

```
        case "int64" | "i64":
            return ttypes.ElementType.ElementInt64
        case _:
```

[↑ Back to docs](utils_py_docs.md)

### `ElementInt8`

```
        case "int8" | "i8":
            return ttypes.ElementType.ElementInt8
        case "int16" | "i16":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementType`

```
        case "bit":
            return ttypes.ElementType.ElementBit
        case "float32" | "float" | "f32":
```

[↑ Back to docs](utils_py_docs.md)

### `ElementUInt8`

```
        case "uint8" | "u8":
            return ttypes.ElementType.ElementUInt8
        case "int8" | "i8":
```

[↑ Back to docs](utils_py_docs.md)

### `Embedding`

```
        case "vector":
            column_type.logic_type = ttypes.LogicType.Embedding
        case "multivector":
```

[↑ Back to docs](utils_py_docs.md)

### `EmbeddingType`

```

    embedding_type = ttypes.EmbeddingType()
    embedding_type.element_type = get_embedding_element_type(element_type)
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
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import ErrorCode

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
        case Array():
            children_list = [get_remote_constant_expr_from_python_value(child) for child in value.elements]
            constant...
```

[↑ Back to docs](utils_py_docs.md)

### `element_data_type`

```
            array_type.physical_type.array_type = ttypes.ArrayType()
            array_type.physical_type.array_type.element_data_type = get_data_type...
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
        case Array():
            children_list = [get_remote_constant_expr_from_python_value(child) for child in value.elements]
            constant...
```

[↑ Back to docs](utils_py_docs.md)

### `elif`

```
        return parsed_expr
    elif isinstance(cons, exp.Not) and not isinstance(cons.args['this'], exp.In):
        parsed_expr = ttypes.ParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `else`

```
                arguments_str = arg_str
            else:
                arguments_str = f"{arguments_str}, {arg_str}"
```

[↑ Back to docs](utils_py_docs.md)

### `embedding_type`

```

def get_embedding_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
```

[↑ Back to docs](utils_py_docs.md)

### `enumerate`

```
        arguments_str = str
        for index, argument in enumerate(expr_type.function_expr.arguments):
            arg_str = parsed_expression_to_st...
```

[↑ Back to docs](utils_py_docs.md)

### `error_msg`

```
    if not isinstance(name, str):
        error_msg = f"{name_type} name must be a string, got {type(name)}"
        if name_type == "Table":
```

[↑ Back to docs](utils_py_docs.md)

### `errors`

```
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import ErrorCode

```

[↑ Back to docs](utils_py_docs.md)

### `etc`

```
        function_expr.function_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and...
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

### `expr_type`

```

    expr_type = expr.type
    if expr_type.constant_expr:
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

### `extend`

```
    for row in fde_obj.tensor_data:
        flat_tensor_data.extend(row)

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
def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
    """Create a FunctionExpr for FDE function call."""
    from infinity.common...
```

[↑ Back to docs](utils_py_docs.md)

### `False`

```
                else:
                    column_expr.star = False
                column_expr.column_name = column_name
```

[↑ Back to docs](utils_py_docs.md)

### `Float`

```
        case "float32" | "float" | "f32":
            return ttypes.ElementType.ElementFloat32
        case "float64" | "double" | "f64":
```

[↑ Back to docs](utils_py_docs.md)

### `Float16`

```
        case "float16" | "f16":
            return ttypes.ElementType.ElementFloat16
        case "bfloat16" | "bf16":
```

[↑ Back to docs](utils_py_docs.md)

### `Func`

```
        parsed_expr = ttypes.ParsedExpr()
        function_expr = ttypes.FunctionExpr()
        function_expr.function_name = binary_exp_to_paser_exp(
```

[↑ Back to docs](utils_py_docs.md)

### `FunctionExpr`

```
        parsed_expr = ttypes.ParsedExpr()
        function_expr = ttypes.FunctionExpr()
        function_expr.function_name = binary_exp_to_paser_exp(
```

[↑ Back to docs](utils_py_docs.md)

### `FusionExpr`

```

def fusion_to_string(fusion_expr: ttypes.FusionExpr) -> str:
    # 1: string method,
```

[↑ Back to docs](utils_py_docs.md)

### `f16`

```
            return ttypes.ElementType.ElementFloat64
        case "float16" | "f16":
            return ttypes.ElementType.ElementFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `f32`

```
            return ttypes.ElementType.ElementBit
        case "float32" | "float" | "f32":
            return ttypes.ElementType.ElementFloat32
```

[↑ Back to docs](utils_py_docs.md)

### `f64`

```
            case ttypes.LiteralType.Double:
                return str(expr_type.f64_value)
            case ttypes.LiteralType.String:
```

[↑ Back to docs](utils_py_docs.md)

### `f64_array_value`

```
            case ttypes.LiteralType.DoubleArray:
                return str(expr_type.f64_array_value)
            case ttypes.LiteralType.IntegerTens...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_tensor_array`

```
            case ttypes.LiteralType.DoubleTensorArray:
                return str(expr_type.f64_tensor_array)
            case ttypes.LiteralType.Spar...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_tensor_array_value`

```
            constant_expression = ttypes.ConstantExpr(literal_type=ttypes.LiteralType.DoubleTensorArray,
                                             ...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_tensor_value`

```
            case ttypes.LiteralType.DoubleTensor:
                return str(expr_type.f64_tensor_value)
            case ttypes.LiteralType.IntegerTe...
```

[↑ Back to docs](utils_py_docs.md)

### `f64_value`

```
            case ttypes.LiteralType.Double:
                return str(expr_type.f64_value)
            case ttypes.LiteralType.String:
```

[↑ Back to docs](utils_py_docs.md)

### `fde`

```

def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
    """Create a FunctionExpr for FDE function call."""
```

[↑ Back to docs](utils_py_docs.md)

### `fde_obj`

```

def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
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

### `flat`

```
    # Create tensor data constant expression (2D array)
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
```

[↑ Back to docs](utils_py_docs.md)

### `flat_tensor_data`

```
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
    for row in fde_obj.tensor_data:
```

[↑ Back to docs](utils_py_docs.md)

### `float`

```
            constant_expr.literal_type = ttypes.LiteralType.Double
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_...
```

[↑ Back to docs](utils_py_docs.md)

### `float16`

```
            return ttypes.ElementType.ElementFloat64
        case "float16" | "f16":
            return ttypes.ElementType.ElementFloat16
```

[↑ Back to docs](utils_py_docs.md)

### `float32`

```
            return ttypes.ElementType.ElementBit
        case "float32" | "float" | "f32":
            return ttypes.ElementType.ElementFloat32
```

[↑ Back to docs](utils_py_docs.md)

### `float64`

```
            return ttypes.ElementType.ElementFloat32
        case "float64" | "double" | "f64":
            return ttypes.ElementType.ElementFloat64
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
            case "_row_id":
                func_expr = ttypes.FunctionExpr(function_name="row_id", arguments=[])
                expr_type = ttypes.P...
```

[↑ Back to docs](utils_py_docs.md)

### `func_name`

```
        arguments = []
        func_name = ""
        if isinstance(cons, exp.Substring):
```

[↑ Back to docs](utils_py_docs.md)

### `function`

```

    if expr_type.function_expr:
        function_name = expr_type.function_expr.function_name
```

[↑ Back to docs](utils_py_docs.md)

### `function_expr`

```

    if expr_type.function_expr:
        function_name = expr_type.function_expr.function_name
```

[↑ Back to docs](utils_py_docs.md)

### `function_name`

```
    if expr_type.function_expr:
        function_name = expr_type.function_expr.function_name
        arguments_str = str
```

[↑ Back to docs](utils_py_docs.md)

### `functools`

```
import re
import functools
import inspect
```

[↑ Back to docs](utils_py_docs.md)

### `fusion`

```

    if expr_type.fusion_expr:
        return f"fusion(method={expr_type.fusion_expr.method}, options={expr_type.fusion_expr.options_text})"
```

[↑ Back to docs](utils_py_docs.md)

### `fusion_expr`

```

    if expr_type.fusion_expr:
        return f"fusion(method={expr_type.fusion_expr.method}, options={expr_type.fusion_expr.options_text})"
```

[↑ Back to docs](utils_py_docs.md)

### `fusion_expr_str`

```
        for index, fusion_expr in enumerate(search_expr.fusion_exprs):
            fusion_expr_str = parsed_expression_to_string(fusion_expr)
        ...
```

[↑ Back to docs](utils_py_docs.md)

### `fusion_exprs`

```

    if search_expr.fusion_exprs:
        fusion_exprs_str = str
```

[↑ Back to docs](utils_py_docs.md)

### `fusion_exprs_str`

```
    if search_expr.fusion_exprs:
        fusion_exprs_str = str
        for index, fusion_expr in enumerate(search_expr.fusion_exprs):
```

[↑ Back to docs](utils_py_docs.md)

### `fusion_to_string`

```

def fusion_to_string(fusion_expr: ttypes.FusionExpr) -> str:
    # 1: string method,
```

[↑ Back to docs](utils_py_docs.md)


## G

### `GenericMatchExpr`

```

def generic_match_to_string(generic_match_expr: ttypes.GenericMatchExpr) -> str:
    if generic_match_expr.match_vector_expr:
```

[↑ Back to docs](utils_py_docs.md)

### `generic_match_expr`

```

def generic_match_to_string(generic_match_expr: ttypes.GenericMatchExpr) -> str:
    if generic_match_expr.match_vector_expr:
```

[↑ Back to docs](utils_py_docs.md)

### `generic_match_to_string`

```

def generic_match_to_string(generic_match_expr: ttypes.GenericMatchExpr) -> str:
    if generic_match_expr.match_vector_expr:
```

[↑ Back to docs](utils_py_docs.md)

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

def get_constraints(column_info: dict) -> list[ttypes.Constraint]:
    if column_info.get("constraints") is None:
```

[↑ Back to docs](utils_py_docs.md)

### `get_data_type`

```

def get_data_type(column_info: dict) -> ttypes.DataType:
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

def get_embedding_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
```

[↑ Back to docs](utils_py_docs.md)

### `get_ordinary_info`

```

def get_ordinary_info(column_info_, column_defs, column_name, index):
    # "c1": {"type": "int", "constraints":["primary key", ...], "default": 1/"a...
```

[↑ Back to docs](utils_py_docs.md)

### `get_remote_constant_expr_from_python_value`

```

def get_remote_constant_expr_from_python_value(value) -> ttypes.ConstantExpr:
    # convert numpy types
```

[↑ Back to docs](utils_py_docs.md)

### `get_remote_function_expr_from_fde`

```

def get_remote_function_expr_from_fde(fde_obj) -> ttypes.FunctionExpr:
    """Create a FunctionExpr for FDE function call."""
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

def get_sparse_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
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

### `HugeInt`

```
                case "int128":
                    proto_column_type.logic_type = ttypes.LogicType.HugeInt
                case "float" | "float32":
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

### `INVALID_COLUMN_NAME`

```
        elif name_type == "Column":
            raise InfinityException(ErrorCode.INVALID_COLUMN_NAME, error_msg)
        else:
```

[↑ Back to docs](utils_py_docs.md)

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

    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Invalid search expression")

```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
        else:
            raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME, error_msg)

```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_INDEX_NAME`

```
        elif name_type == "Index":
            raise InfinityException(ErrorCode.INVALID_INDEX_NAME, error_msg)
        elif name_type == "Column":
```

[↑ Back to docs](utils_py_docs.md)

### `INVALID_TABLE_NAME`

```
        if name_type == "Table":
            raise InfinityException(ErrorCode.INVALID_TABLE_NAME, error_msg)
        elif name_type == "Index":
```

[↑ Back to docs](utils_py_docs.md)

### `InExpr`

```
                arguments.append(parse_expr(arg))
        in_expr = ttypes.InExpr(
            left_operand=left_operand,
```

[↑ Back to docs](utils_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `Index`

```
            raise InfinityException(ErrorCode.INVALID_TABLE_NAME, error_msg)
        elif name_type == "Index":
            raise InfinityException(Er...
```

[↑ Back to docs](utils_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `InfinityException`

```
from infinity.utils import binary_exp_to_paser_exp
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import Erro...
```

[↑ Back to docs](utils_py_docs.md)

### `Int64`

```
                return str(expr_type.constant_expr.bool_value)
            case ttypes.LiteralType.Int64:
                return str(expr_type.i64_val...
```

[↑ Back to docs](utils_py_docs.md)

### `Integer`

```
                return expr_type.str_value
            case ttypes.LiteralType.IntegerArray:
                return str(expr_type.i64_array_value)
```

[↑ Back to docs](utils_py_docs.md)

### `IntegerArray`

```
                return expr_type.str_value
            case ttypes.LiteralType.IntegerArray:
                return str(expr_type.i64_array_value)
```

[↑ Back to docs](utils_py_docs.md)

### `IntegerTensor`

```
                return str(expr_type.f64_array_value)
            case ttypes.LiteralType.IntegerTensor:
                return str(expr_type.i64_tens...
```

[↑ Back to docs](utils_py_docs.md)

### `IntegerTensorArray`

```
                return str(expr_type.f64_tensor_value)
            case ttypes.LiteralType.IntegerTensorArray:
                return str(expr_type.i6...
```

[↑ Back to docs](utils_py_docs.md)

### `Interval`

```
                case "interval":
                    proto_column_type.logic_type = ttypes.LogicType.Interval
                case _:
```

[↑ Back to docs](utils_py_docs.md)

### `Invalid`

```

    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Invalid search expression")

```

[↑ Back to docs](utils_py_docs.md)

### `i16`

```
            return ttypes.ElementType.ElementInt8
        case "int16" | "i16":
            return ttypes.ElementType.ElementInt16
```

[↑ Back to docs](utils_py_docs.md)

### `i32`

```
            return ttypes.ElementType.ElementInt16
        case "int32" | "int" | "i32":
            return ttypes.ElementType.ElementInt32
```

[↑ Back to docs](utils_py_docs.md)

### `i64`

```
            case ttypes.LiteralType.Int64:
                return str(expr_type.i64_value)
            case ttypes.LiteralType.Double:
```

[↑ Back to docs](utils_py_docs.md)

### `i64_array_idx`

```
            case ttypes.LiteralType.SparseIntegerArray:
                return str(expr_type.i64_array_idx)

```

[↑ Back to docs](utils_py_docs.md)

### `i64_array_value`

```
            case ttypes.LiteralType.IntegerArray:
                return str(expr_type.i64_array_value)
            case ttypes.LiteralType.DoubleArra...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_tensor_array`

```
            case ttypes.LiteralType.IntegerTensorArray:
                return str(expr_type.i64_tensor_array)
            case ttypes.LiteralType.Dou...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_tensor_array_value`

```
            constant_expression = ttypes.ConstantExpr(literal_type=ttypes.LiteralType.IntegerTensorArray,
                                            ...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_tensor_value`

```
            case ttypes.LiteralType.IntegerTensor:
                return str(expr_type.i64_tensor_value)
            case ttypes.LiteralType.DoubleTe...
```

[↑ Back to docs](utils_py_docs.md)

### `i64_value`

```
            case ttypes.LiteralType.Int64:
                return str(expr_type.i64_value)
            case ttypes.LiteralType.Double:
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

    if expr_type.in_expr:
        arguments_str = str
```

[↑ Back to docs](utils_py_docs.md)

### `in_type`

```
        left_expr_str = parsed_expression_to_string(expr_type.in_expr.left_operand)
        if expr_type.in_expr.in_type:
            return f"{left_e...
```

[↑ Back to docs](utils_py_docs.md)

### `index`

```
        arguments_str = str
        for index, argument in enumerate(expr_type.function_expr.arguments):
            arg_str = parsed_expression_to_st...
```

[↑ Back to docs](utils_py_docs.md)

### `index_type`

```
    value_type = column_big_info[2]
    index_type = column_big_info[3]

```

[↑ Back to docs](utils_py_docs.md)

### `indices`

```
                                                      f64_tensor_array_value=value)
        case SparseVector([int(), *_] as indices, [int(), *_] as v...
```

[↑ Back to docs](utils_py_docs.md)

### `infinity`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `infinity_thrift_rpc`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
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

        if cons.is_int:
            constant_expr.literal_type = ttypes.LiteralType.Int64
```

[↑ Back to docs](utils_py_docs.md)

### `int128`

```
                    proto_column_type.logic_type = ttypes.LogicType.BigInt
                case "int128":
                    proto_column_type.logic_...
```

[↑ Back to docs](utils_py_docs.md)

### `int16`

```
            return ttypes.ElementType.ElementInt8
        case "int16" | "i16":
            return ttypes.ElementType.ElementInt16
```

[↑ Back to docs](utils_py_docs.md)

### `int32`

```
            return ttypes.ElementType.ElementInt16
        case "int32" | "int" | "i32":
            return ttypes.ElementType.ElementInt32
```

[↑ Back to docs](utils_py_docs.md)

### `int64`

```
            return ttypes.ElementType.ElementInt32
        case "int64" | "i64":
            return ttypes.ElementType.ElementInt64
```

[↑ Back to docs](utils_py_docs.md)

### `int8`

```
            return ttypes.ElementType.ElementBFloat16
        case "uint8" | "u8":
            return ttypes.ElementType.ElementUInt8
```

[↑ Back to docs](utils_py_docs.md)

### `integer`

```
    # convert numpy types
    if isinstance(value, np.integer):
        value = int(value)
```

[↑ Back to docs](utils_py_docs.md)

### `interval`

```
                    proto_column_type.logic_type = ttypes.LogicType.Timestamp
                case "interval":
                    proto_column_type.l...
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
            constant_expr.literal_type = ttypes.LiteralType.Int64
```

[↑ Back to docs](utils_py_docs.md)

### `is_number`

```
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_number:
            constant_expr.literal_type = ttypes.LiteralType.D...
```

[↑ Back to docs](utils_py_docs.md)

### `is_string`

```
            constant_expr.f64_value = float(cons.output_name)
        elif cons.is_string:
            constant_expr.literal_type = ttypes.LiteralType...
```

[↑ Back to docs](utils_py_docs.md)

### `isinstance`

```
def traverse_conditions(cons: exp.Condition, fn=None) -> ttypes.ParsedExpr:
    if isinstance(cons, exp.Alias):
        expr = traverse_conditions(con...
```

[↑ Back to docs](utils_py_docs.md)

### `item`

```
            func_name = cons.key
            for arg_key, arg_value in cons.arg_types.items():
                if arg_value:
```

[↑ Back to docs](utils_py_docs.md)

### `items`

```
            func_name = cons.key
            for arg_key, arg_value in cons.arg_types.items():
                if arg_value:
```

[↑ Back to docs](utils_py_docs.md)

### `iter`

```
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
```

[↑ Back to docs](utils_py_docs.md)


## J

### `join`

```
        if expr_type.column_expr.column_name:
            return str(".".join(expr_type.column_expr.column_name))
        if expr_type.column_expr.sta...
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
        function_expr.function_name = binary_exp_to_paser_exp(
            cons.key.lower())  # key is the function name cover to >, <, >=, <=, =, and...
```

[↑ Back to docs](utils_py_docs.md)

### `keys`

```
                        literal_type=ttypes.LiteralType.SparseIntegerArray,
                        i64_array_idx=[int(k) for k in value.keys()],
    ...
```

[↑ Back to docs](utils_py_docs.md)

### `knn_expr`

```

    if expr_type.knn_expr:
        column_expr_str = parsed_expression_to_string(expr_type.knn_expr.column_expr)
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

### `LEADING`

```
            position = cons.args['position']
            if position == 'LEADING':
                func_name = "ltrim"
```

[↑ Back to docs](utils_py_docs.md)

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](utils_py_docs.md)

### `Length`

```
                arguments.append(parse_expr(arg))
        elif isinstance(cons, exp.Length):
            func_name = "char_length"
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
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bo...
```

[↑ Back to docs](utils_py_docs.md)

### `LiteralType`

```
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
                return str(expr_type.constant_expr.bo...
```

[↑ Back to docs](utils_py_docs.md)

### `LogicType`

```
        case "vector":
            column_type.logic_type = ttypes.LogicType.Embedding
        case "multivector":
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

        left_expr_str = parsed_expression_to_string(expr_type.in_expr.left_operand)
        if expr_type.in_expr.in_type:
```

[↑ Back to docs](utils_py_docs.md)

### `left_expr_str`

```

        left_expr_str = parsed_expression_to_string(expr_type.in_expr.left_operand)
        if expr_type.in_expr.in_type:
```

[↑ Back to docs](utils_py_docs.md)

### `left_operand`

```

        left_expr_str = parsed_expression_to_string(expr_type.in_expr.left_operand)
        if expr_type.in_expr.in_type:
```

[↑ Back to docs](utils_py_docs.md)

### `len`

```
            arguments.append(start_arg)
            length_arg = parse_expr(cons.args['length'])
            arguments.append(length_arg)
```

[↑ Back to docs](utils_py_docs.md)

### `length`

```
            arguments.append(start_arg)
            length_arg = parse_expr(cons.args['length'])
            arguments.append(length_arg)
```

[↑ Back to docs](utils_py_docs.md)

### `length_arg`

```
            arguments.append(start_arg)
            length_arg = parse_expr(cons.args['length'])
            arguments.append(length_arg)
```

[↑ Back to docs](utils_py_docs.md)

### `letter`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
```

[↑ Back to docs](utils_py_docs.md)

### `letters`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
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
    # Create tensor data constant expression (2D array)
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
```

[↑ Back to docs](utils_py_docs.md)

### `literal`

```
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
```

[↑ Back to docs](utils_py_docs.md)

### `literal_type`

```
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
```

[↑ Back to docs](utils_py_docs.md)

### `logic_type`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_type_to_dtype
from inf...
```

[↑ Back to docs](utils_py_docs.md)

### `logic_type_to_dtype`

```
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_type_to_dtype
from inf...
```

[↑ Back to docs](utils_py_docs.md)

### `long`

```
    if len(name) > identifier_limit:
        error_msg = f"{name_type} name '{name}' is too long, maximum length is {identifier_limit}"
        if nam...
```

[↑ Back to docs](utils_py_docs.md)

### `lower`

```
        upper_bound_str = parsed_expression_to_string(expr_type.between_expr.upper_bound)
        lower_bound_str = parsed_expression_to_string(expr_t...
```

[↑ Back to docs](utils_py_docs.md)

### `lower_bound`

```
        upper_bound_str = parsed_expression_to_string(expr_type.between_expr.upper_bound)
        lower_bound_str = parsed_expression_to_string(expr_t...
```

[↑ Back to docs](utils_py_docs.md)

### `lower_bound_str`

```
        upper_bound_str = parsed_expression_to_string(expr_type.between_expr.upper_bound)
        lower_bound_str = parsed_expression_to_string(expr_t...
```

[↑ Back to docs](utils_py_docs.md)

### `ltrim`

```
            if position == 'LEADING':
                func_name = "ltrim"
            elif position == 'TRAILING':
```

[↑ Back to docs](utils_py_docs.md)


## M

### `MatchTensorExpr`

```
    # 2: string options_text,
    # 3: optional MatchTensorExpr optional_match_tensor_expr,
    match_tensor_expr_str = None
```

[↑ Back to docs](utils_py_docs.md)

### `MultiVector`

```
        case "multivector":
            column_type.logic_type = ttypes.LogicType.MultiVector
        case "tensor":
```

[↑ Back to docs](utils_py_docs.md)

### `many`

```
                raise InfinityException(ErrorCode.INVALID_DATA_TYPE,
                                        f"Unknown datatype: {column_big_info}, to...
```

[↑ Back to docs](utils_py_docs.md)

### `match`

```
    if expr_type.constant_expr:
        match expr_type.constant_expr.literal_type:
            case ttypes.LiteralType.Boolean:
```

[↑ Back to docs](utils_py_docs.md)

### `match_dense`

```
        column_expr_str = parsed_expression_to_string(expr_type.knn_expr.column_expr)
        return f"match_dense(column=f{column_expr_str}, top={exp...
```

[↑ Back to docs](utils_py_docs.md)

### `match_expr`

```

    if expr_type.match_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_expr_str`

```
        for index, match_expr in enumerate(search_expr.match_exprs):
            match_expr_str = parsed_expression_to_string(match_expr)
            ...
```

[↑ Back to docs](utils_py_docs.md)

### `match_exprs`

```
def search_to_string(search_expr: ttypes.SearchExpr) -> str:
    if search_expr.match_exprs:
        match_exprs_str = str
```

[↑ Back to docs](utils_py_docs.md)

### `match_exprs_str`

```
    if search_expr.match_exprs:
        match_exprs_str = str
        for index, match_expr in enumerate(search_expr.match_exprs):
```

[↑ Back to docs](utils_py_docs.md)

### `match_sparse`

```

    if expr_type.match_sparse_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_sparse_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_sparse_expr`

```

    if expr_type.match_sparse_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_sparse_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_tensor`

```

    if expr_type.match_tensor_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_tensor_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_tensor_expr`

```

    if expr_type.match_tensor_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_tensor_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_tensor_expr_str`

```
    # 3: optional MatchTensorExpr optional_match_tensor_expr,
    match_tensor_expr_str = None
    if fusion_expr.optional_match_tensor_expr:
```

[↑ Back to docs](utils_py_docs.md)

### `match_text`

```
        column_expr_str = parsed_expression_to_string(expr_type.match_expr.column_expr)
        return f"match_text(column=f{column_expr_str}, top={ex...
```

[↑ Back to docs](utils_py_docs.md)

### `match_text_expr`

```

    if generic_match_expr.match_text_expr:
        column_expr_str = parsed_expression_to_string(generic_match_expr.match_text_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `match_vector_expr`

```
def generic_match_to_string(generic_match_expr: ttypes.GenericMatchExpr) -> str:
    if generic_match_expr.match_vector_expr:
        column_expr_str ...
```

[↑ Back to docs](utils_py_docs.md)

### `maximum`

```
    if len(name) > identifier_limit:
        error_msg = f"{name_type} name '{name}' is too long, maximum length is {identifier_limit}"
        if nam...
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

### `method`

```
    if expr_type.fusion_expr:
        return f"fusion(method={expr_type.fusion_expr.method}, options={expr_type.fusion_expr.options_text})"

```

[↑ Back to docs](utils_py_docs.md)

### `multivector`

```
            column_type.logic_type = ttypes.LogicType.Embedding
        case "multivector":
            column_type.logic_type = ttypes.LogicType.Mult...
```

[↑ Back to docs](utils_py_docs.md)

### `must`

```
    if not isinstance(name, str):
        error_msg = f"{name_type} name must be a string, got {type(name)}"
        if name_type == "Table":
```

[↑ Back to docs](utils_py_docs.md)


## N

### `NOT`

```
        else:
            return f"{left_expr_str} NOT IN (f{arguments_str})"

```

[↑ Back to docs](utils_py_docs.md)

### `NO_COLUMN_DEFINED`

```
    if "type" not in column_info:
        raise InfinityException(ErrorCode.NO_COLUMN_DEFINED, "Column definition without data type")
    datatype = c...
```

[↑ Back to docs](utils_py_docs.md)

### `Neg`

```
        return traverse_conditions(cons.this)
    elif isinstance(cons, exp.Neg):
        func_expr = ttypes.FunctionExpr(
```

[↑ Back to docs](utils_py_docs.md)

### `None`

```
def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
        return str()
```

[↑ Back to docs](utils_py_docs.md)

### `Not`

```
        return parsed_expr
    elif isinstance(cons, exp.Not) and not isinstance(cons.args['this'], exp.In):
        parsed_expr = ttypes.ParsedExpr()
```

[↑ Back to docs](utils_py_docs.md)

### `NotNull`

```
            case "not null":
                if ttypes.Constraint.NotNull not in res:
                    res.append(ttypes.Constraint.NotNull)
```

[↑ Back to docs](utils_py_docs.md)

### `Null`

```
    if default is None:
        constant_exp = ttypes.ConstantExpr(literal_type=ttypes.LiteralType.Null)
        return constant_exp
```

[↑ Back to docs](utils_py_docs.md)

### `name`

```
    if expr_type.column_expr:
        if expr_type.column_expr.column_name:
            return str(".".join(expr_type.column_expr.column_name))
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
                if ttypes.Constraint.Null not in res:
```

[↑ Back to docs](utils_py_docs.md)

### `numbers`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
```

[↑ Back to docs](utils_py_docs.md)

### `numpy`

```
import sqlglot.expressions as exp
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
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
def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
        return str()
```

[↑ Back to docs](utils_py_docs.md)

### `only`

```
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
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
    # 2: string options_text,
    # 3: optional MatchTensorExpr optional_match_tensor_expr,
    match_tensor_expr_str = None
```

[↑ Back to docs](utils_py_docs.md)

### `optional_filter`

```

def get_search_optional_filter_from_opt_params(opt_params: dict):
    optional_filter = None
```

[↑ Back to docs](utils_py_docs.md)

### `optional_match_tensor`

```
    # 2: string options_text,
    # 3: optional MatchTensorExpr optional_match_tensor_expr,
    match_tensor_expr_str = None
```

[↑ Back to docs](utils_py_docs.md)

### `optional_match_tensor_expr`

```
    # 2: string options_text,
    # 3: optional MatchTensorExpr optional_match_tensor_expr,
    match_tensor_expr_str = None
```

[↑ Back to docs](utils_py_docs.md)

### `options`

```
    if expr_type.fusion_expr:
        return f"fusion(method={expr_type.fusion_expr.method}, options={expr_type.fusion_expr.options_text})"

```

[↑ Back to docs](utils_py_docs.md)

### `options_text`

```
    if expr_type.fusion_expr:
        return f"fusion(method={expr_type.fusion_expr.method}, options={expr_type.fusion_expr.options_text})"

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
            constant_expr.literal_type = ttypes.LiteralType.Int64
            constant_expr.i64_value = int(cons.output_name)
        elif cons.is_num...
```

[↑ Back to docs](utils_py_docs.md)


## P

### `Paren`

```

    elif isinstance(cons, exp.Paren):
        return traverse_conditions(cons.this)
```

[↑ Back to docs](utils_py_docs.md)

### `ParsedExpr`

```

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
```

[↑ Back to docs](utils_py_docs.md)

### `ParsedExprType`

```

        parser_expr_type = ttypes.ParsedExprType()
        parser_expr_type.function_expr = function_expr
```

[↑ Back to docs](utils_py_docs.md)

### `PhysicalType`

```

    physical_type = ttypes.PhysicalType()
    physical_type.embedding_type = embedding_type
```

[↑ Back to docs](utils_py_docs.md)

### `PrimaryKey`

```
            case "primary key":
                if ttypes.Constraint.PrimaryKey not in res:
                    res.append(ttypes.Constraint.PrimaryKe...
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

    if expr_type.match_sparse_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_sparse_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `parsed`

```

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
```

[↑ Back to docs](utils_py_docs.md)

### `parsed_expr`

```

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
```

[↑ Back to docs](utils_py_docs.md)

### `parsed_expression_to_string`

```

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
```

[↑ Back to docs](utils_py_docs.md)

### `parser_expr_type`

```

        parser_expr_type = ttypes.ParsedExprType()
        parser_expr_type.function_expr = function_expr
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

    physical_type = ttypes.PhysicalType()
    physical_type.embedding_type = embedding_type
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

### `position`

```
        elif isinstance(cons, exp.Trim):
            position = cons.args['position']
            if position == 'LEADING':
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

    proto_column_def = ttypes.ColumnDef(None, None, None, [], None)
    proto_column_def.id = index
```

[↑ Back to docs](utils_py_docs.md)

### `proto_column_type`

```
                                        f"Unknown datatype: {column_big_info}, too many arguments")
            proto_column_type = ttypes.DataType()
...
```

[↑ Back to docs](utils_py_docs.md)


## R

### `raise`

```

    raise InfinityException(ErrorCode.INVALID_EXPRESSION, "Invalid search expression")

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

### `remote_thrift`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `representation`

```
    # Create tensor data constant expression (2D array)
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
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
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `return`

```
    if expr is None:
        return str()

```

[↑ Back to docs](utils_py_docs.md)

### `right`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](utils_py_docs.md)

### `row`

```
        match cons.alias_or_name:
            case "_row_id":
                func_expr = ttypes.FunctionExpr(function_name="row_id", arguments=[])
```

[↑ Back to docs](utils_py_docs.md)

### `row_id`

```
        match cons.alias_or_name:
            case "_row_id":
                func_expr = ttypes.FunctionExpr(function_name="row_id", arguments=[])
```

[↑ Back to docs](utils_py_docs.md)

### `rtrim`

```
            elif position == 'TRAILING':
                func_name = "rtrim"
            else:
```

[↑ Back to docs](utils_py_docs.md)


## S

### `SearchExpr`

```

def search_to_string(search_expr: ttypes.SearchExpr) -> str:
    if search_expr.match_exprs:
```

[↑ Back to docs](utils_py_docs.md)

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

### `SmallInt`

```
                case "int16":
                    proto_column_type.logic_type = ttypes.LogicType.SmallInt
                case "integer" | "int32" | ...
```

[↑ Back to docs](utils_py_docs.md)

### `Sparse`

```
from infinity.utils import binary_exp_to_paser_exp
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import Erro...
```

[↑ Back to docs](utils_py_docs.md)

### `SparseDoubleArray`

```
            constant_expression = ttypes.ConstantExpr(
                literal_type=ttypes.LiteralType.SparseDoubleArray,
                i64_array_id...
```

[↑ Back to docs](utils_py_docs.md)

### `SparseIntegerArray`

```
                return str(expr_type.f64_tensor_array)
            case ttypes.LiteralType.SparseIntegerArray:
                return str(expr_type.i6...
```

[↑ Back to docs](utils_py_docs.md)

### `SparseType`

```

    sparse_type = ttypes.SparseType()
    sparse_type.element_type = get_embedding_element_type(value_type)
```

[↑ Back to docs](utils_py_docs.md)

### `SparseVector`

```
from infinity.utils import binary_exp_to_paser_exp
from infinity.common import InfinityException, SparseVector, Array
from infinity.errors import Erro...
```

[↑ Back to docs](utils_py_docs.md)

### `String`

```
                return str(expr_type.f64_value)
            case ttypes.LiteralType.String:
                return expr_type.str_value
```

[↑ Back to docs](utils_py_docs.md)

### `Substring`

```
        func_name = ""
        if isinstance(cons, exp.Substring):
            func_name = cons.key
```

[↑ Back to docs](utils_py_docs.md)

### `score`

```
                return parsed_expr
            case "_score":
                func_expr = ttypes.FunctionExpr(function_name="score", arguments=[])
```

[↑ Back to docs](utils_py_docs.md)

### `score_factors`

```
                return parsed_expr
            case "_score_factors":
                func_expr = ttypes.FunctionExpr(function_name="score_factors", a...
```

[↑ Back to docs](utils_py_docs.md)

### `search`

```

    if expr_type.search_expr:
        return "search()"
```

[↑ Back to docs](utils_py_docs.md)

### `search_expr`

```

    if expr_type.search_expr:
        return "search()"
```

[↑ Back to docs](utils_py_docs.md)

### `search_to_string`

```

def search_to_string(search_expr: ttypes.SearchExpr) -> str:
    if search_expr.match_exprs:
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

### `similarity`

```
                return parsed_expr
            case "_similarity":
                func_expr = ttypes.FunctionExpr(function_name="similarity", argumen...
```

[↑ Back to docs](utils_py_docs.md)

### `similarity_factors`

```
                return parsed_expr
            case "_similarity_factors":
                func_expr = ttypes.FunctionExpr(function_name="similarity_f...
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

    if expr_type.match_sparse_expr:
        column_expr_str = parsed_expression_to_string(expr_type.match_sparse_expr.column_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `sparse_type`

```

def get_sparse_type(column_big_info: list[str]) -> ttypes.DataType:
    column_type = ttypes.DataType()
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
            return str(".".join(expr_type.column_expr.column_name))
        if expr_type.column_expr.star:
            return "*"
```

[↑ Back to docs](utils_py_docs.md)

### `start`

```
            arguments.append(this_arg)
            start_arg = parse_expr(cons.args['start'])
            arguments.append(start_arg)
```

[↑ Back to docs](utils_py_docs.md)

### `start_arg`

```
            arguments.append(this_arg)
            start_arg = parse_expr(cons.args['start'])
            arguments.append(start_arg)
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
            case ttypes.LiteralType.String:
                return expr_type.str_value
            case ttypes.LiteralType.IntegerArray:
```

[↑ Back to docs](utils_py_docs.md)

### `string`

```

def parsed_expression_to_string(expr: ttypes.ParsedExpr) -> str:
    if expr is None:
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

### `TRAILING`

```
                func_name = "ltrim"
            elif position == 'TRAILING':
                func_name = "rtrim"
```

[↑ Back to docs](utils_py_docs.md)

### `Table`

```

def check_valid_name(name, name_type: str = "Table"):
    if not isinstance(name, str):
```

[↑ Back to docs](utils_py_docs.md)

### `Tensor`

```
                return str(expr_type.f64_array_value)
            case ttypes.LiteralType.IntegerTensor:
                return str(expr_type.i64_tens...
```

[↑ Back to docs](utils_py_docs.md)

### `TensorArray`

```
                return str(expr_type.f64_tensor_value)
            case ttypes.LiteralType.IntegerTensorArray:
                return str(expr_type.i6...
```

[↑ Back to docs](utils_py_docs.md)

### `Time`

```
                case "time":
                    proto_column_type.logic_type = ttypes.LogicType.Time
                case "datetime":
```

[↑ Back to docs](utils_py_docs.md)

### `Timestamp`

```
                case "timestamp":
                    proto_column_type.logic_type = ttypes.LogicType.Timestamp
                case "interval":
```

[↑ Back to docs](utils_py_docs.md)

### `TinyInt`

```
                case "int8":
                    proto_column_type.logic_type = ttypes.LogicType.TinyInt
                case "int16":
```

[↑ Back to docs](utils_py_docs.md)

### `Trim`

```
            arguments.append(length_arg)
        elif isinstance(cons, exp.Trim):
            position = cons.args['position']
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
    dim_const_expr = ttypes.ConstantExpr(
```

[↑ Back to docs](utils_py_docs.md)

### `target_dimension`

```
        literal_type=ttypes.LiteralType.Int64,
        i64_value=fde_obj.target_dimension
    )
```

[↑ Back to docs](utils_py_docs.md)

### `tensor`

```
            case ttypes.LiteralType.IntegerTensor:
                return str(expr_type.i64_tensor_value)
            case ttypes.LiteralType.DoubleTe...
```

[↑ Back to docs](utils_py_docs.md)

### `tensor_const_expr`

```

    tensor_const_expr = ttypes.ConstantExpr(
        literal_type=ttypes.LiteralType.DoubleArray,
```

[↑ Back to docs](utils_py_docs.md)

### `tensor_data`

```
    # Convert 2D array to flat list for tensor representation
    flat_tensor_data = []
    for row in fde_obj.tensor_data:
```

[↑ Back to docs](utils_py_docs.md)

### `tensor_parsed_expr`

```
    # Create parsed expressions for arguments
    tensor_parsed_expr = ttypes.ParsedExpr(
        type=ttypes.ParsedExprType(constant_expr=tensor_cons...
```

[↑ Back to docs](utils_py_docs.md)

### `tensorarray`

```
            column_type.logic_type = ttypes.LogicType.Tensor
        case "tensorarray":
            column_type.logic_type = ttypes.LogicType.TensorA...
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

### `this_arg`

```
            func_name = cons.key
            this_arg = parse_expr(cons.args['this'])
            arguments.append(this_arg)
```

[↑ Back to docs](utils_py_docs.md)

### `time`

```
                return parsed_expr
            case "_create_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="create_timesta...
```

[↑ Back to docs](utils_py_docs.md)

### `timestamp`

```
                return parsed_expr
            case "_create_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="create_timesta...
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

### `top`

```
        column_expr_str = parsed_expression_to_string(expr_type.knn_expr.column_expr)
        return f"match_dense(column=f{column_expr_str}, top={exp...
```

[↑ Back to docs](utils_py_docs.md)

### `topn`

```
        column_expr_str = parsed_expression_to_string(expr_type.knn_expr.column_expr)
        return f"match_dense(column=f{column_expr_str}, top={exp...
```

[↑ Back to docs](utils_py_docs.md)

### `traverse_conditions`

```

def traverse_conditions(cons: exp.Condition, fn=None) -> ttypes.ParsedExpr:
    if isinstance(cons, exp.Alias):
```

[↑ Back to docs](utils_py_docs.md)

### `trim`

```
            if position == 'LEADING':
                func_name = "ltrim"
            elif position == 'TRAILING':
```

[↑ Back to docs](utils_py_docs.md)

### `try`

```
def parse_expr(expr) -> ttypes.ParsedExpr:
    try:
        return traverse_conditions(expr, parse_expr)
```

[↑ Back to docs](utils_py_docs.md)

### `ttypes`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `type`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
```

[↑ Back to docs](utils_py_docs.md)

### `types`

```
import numpy as np
import infinity.remote_thrift.infinity_thrift_rpc.ttypes as ttypes
from infinity.remote_thrift.types import build_result, logic_typ...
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

### `Unique`

```
            case "unique":
                if ttypes.Constraint.Unique not in res:
                    res.append(ttypes.Constraint.Unique)
```

[↑ Back to docs](utils_py_docs.md)

### `Unknown`

```
        else:
            raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"Unknown literal type: {cons}")

```

[↑ Back to docs](utils_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utils_py_docs.md)

### `Unnest`

```
            arguments.append(arg)
        elif isinstance(cons, exp.Unnest):
            func_name = cons.key
```

[↑ Back to docs](utils_py_docs.md)

### `uint8`

```
            return ttypes.ElementType.ElementBFloat16
        case "uint8" | "u8":
            return ttypes.ElementType.ElementUInt8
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
    if not re.match(r"^[a-zA-Z][a-zA-Z0-9_]*$", name):
        error_msg = f"{name_type} name '{name}' is not valid. It should start with a letter and...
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
    except:
        raise InfinityException(ErrorCode.INVALID_EXPRESSION, f"unknown expression type: {expr}")

```

[↑ Back to docs](utils_py_docs.md)

### `upper_bound`

```
        value_str = parsed_expression_to_string(expr_type.between_expr.value)
        upper_bound_str = parsed_expression_to_string(expr_type.between_...
```

[↑ Back to docs](utils_py_docs.md)

### `upper_bound_str`

```
        value_str = parsed_expression_to_string(expr_type.between_expr.value)
        upper_bound_str = parsed_expression_to_string(expr_type.between_...
```

[↑ Back to docs](utils_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](utils_py_docs.md)


## V

### `ValueError`

```
                return func(*args, **kwargs)
            except ValueError:
                raise
```

[↑ Back to docs](utils_py_docs.md)

### `Varchar`

```
                case "varchar":
                    proto_column_type.logic_type = ttypes.LogicType.Varchar
                    proto_column_type.phys...
```

[↑ Back to docs](utils_py_docs.md)

### `VarcharType`

```
                    proto_column_type.logic_type = ttypes.LogicType.Varchar
                    proto_column_type.physical_type = ttypes.VarcharType()...
```

[↑ Back to docs](utils_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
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


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](utils_py_docs.md)


## _

### `_create_timestamp`

```
                return parsed_expr
            case "_create_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="create_timesta...
```

[↑ Back to docs](utils_py_docs.md)

### `_delete_timestamp`

```
                return parsed_expr
            case "_delete_timestamp":
                func_expr = ttypes.FunctionExpr(function_name="delete_timesta...
```

[↑ Back to docs](utils_py_docs.md)

### `_distance`

```
                return parsed_expr
            case "_distance":
                func_expr = ttypes.FunctionExpr(function_name="distance", arguments=[...
```

[↑ Back to docs](utils_py_docs.md)

### `_distance_factors`

```
                return parsed_expr
            case "_distance_factors":
                func_expr = ttypes.FunctionExpr(function_name="distance_facto...
```

[↑ Back to docs](utils_py_docs.md)

### `_row_id`

```
        match cons.alias_or_name:
            case "_row_id":
                func_expr = ttypes.FunctionExpr(function_name="row_id", arguments=[])
```

[↑ Back to docs](utils_py_docs.md)

### `_score`

```
                return parsed_expr
            case "_score":
                func_expr = ttypes.FunctionExpr(function_name="score", arguments=[])
```

[↑ Back to docs](utils_py_docs.md)

### `_score_factors`

```
                return parsed_expr
            case "_score_factors":
                func_expr = ttypes.FunctionExpr(function_name="score_factors", a...
```

[↑ Back to docs](utils_py_docs.md)

### `_similarity`

```
                return parsed_expr
            case "_similarity":
                func_expr = ttypes.FunctionExpr(function_name="similarity", argumen...
```

[↑ Back to docs](utils_py_docs.md)

### `_similarity_factors`

```
                return parsed_expr
            case "_similarity_factors":
                func_expr = ttypes.FunctionExpr(function_name="similarity_f...
```

[↑ Back to docs](utils_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
