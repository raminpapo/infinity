# Keywords Index: infinity_http.py

**Source:** `python/infinity_http.py`
**Total Keywords:** 500

---


## A

### `API`

```
    def list_snapshots(self):
        """List all snapshots via HTTP API"""
        url = "snapshots"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Add`

```

        # Add timing measurement for network transfer and JSON parsing
        import time
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Any`

```
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing import Optional, Any
from infinity.errors import ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Asc`

```
                                        "order_by_expr_list must be a list of [column_name, sort_type]")
            if order_by_expr[1] not in [SortT...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Avg`

```
                row_count = len(result_json["output"])
                print(f"  Rows: {row_count:,}, Avg row size: {response_size / row_count:.1f} by...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `accept`

```
        url = "admin/node/current"
        h = self.net.set_up_header(["accept", "content-type"])
        d = self.net.set_up_data([], {"role": "stand...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `actual`

```
            logging.debug(
                f"expect: {expect['status_code']}, actual: {resp.status_code}"
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `adapter`

```
        except:
            raise InfinityException(ErrorCode.SYNTAX_ERROR, "http adapter create table parse error")
        # print(fields)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `add_columns`

```

    def add_columns(self, columns_definition={}):
        url = f"databases/{self.database_name}/tables/{self.table_name}/columns"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `address`

```
        h = self.net.set_up_header(["accept", "content-type"])
        d = self.net.set_up_data([], {"role": "follower", "name": node_name, "address":...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `admin`

```
    def set_role_standalone(self, node_name):
        url = "admin/node/current"
        h = self.net.set_up_header(["accept", "content-type"])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `after`

```
            else:
                raise Exception(f"Cannot connect to {url} after {self.retry_time} retries")
            return response
```

[↑ Back to docs](infinity_http_py_docs.md)

### `all`

```
    def list_snapshots(self):
        """List all snapshots via HTTP API"""
        url = "snapshots"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `alter_index`

```

    def alter_index(self, index_name="", alter_index_options={}):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{in...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `alter_index_options`

```

    def alter_index(self, index_name="", alter_index_options={}):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{in...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `and`

```
import numpy as np
import pandas as pd
import polars as pl
```

[↑ Back to docs](infinity_http_py_docs.md)

### `any`

```

    def set_config(self, config_name: str, config_value: any):
        url = "configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `api`

```
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
import numpy as np
```

[↑ Back to docs](infinity_http_py_docs.md)

### `append`

```

                snapshots.append(SnapshotInfo(snapshot_info.get("name", "")))

```

[↑ Back to docs](infinity_http_py_docs.md)

### `appropriate`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not of appropriate l...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `args`

```

    def match(self, *args, **kwargs):
        deprecated_api("match is deprecated, please use match_text instead")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `array`

```
                    elif isinstance(value[key],
                                    np.ndarray):  # trans np array to list since http api can not pars...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `asc`

```
            if order_by_expr[1] == SortType.Asc:
                tmp[order_by_expr[0]] = "asc"
            else:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `assert`

```
            )
            assert resp.status_code == expect["status_code"]
        else:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ast`

```
                elif is_list(v):
                    new_tup = tup + (ast.literal_eval(v),)
                elif is_date(v):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `astype`

```
        start_df = time.perf_counter()
        df = pd.DataFrame(df_dict).astype(df_type)
        end_df = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `attribute`

```
            for snapshot_info in response_data["snapshots"]:
                # Create a simple object with name attribute
                class Snapsh...
```

[↑ Back to docs](infinity_http_py_docs.md)


## B

### `base_url`

```
    def __init__(self, url: str = default_url):
        self.base_url = url
        self.retry = False
```

[↑ Back to docs](infinity_http_py_docs.md)

### `blocks`

```

    def show_blocks(self, segment_id: int):
        url = f"databases/{self.database_name}/tables/{self.table_name}/segments/{segment_id}/blocks"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `bool`

```

    def set_retry(self, retry: bool = True):
        self.retry = retry
```

[↑ Back to docs](infinity_http_py_docs.md)

### `bool_functions`

```
                        df_type[k] = function_return_type(function_name, None)
                    if (function_name in bool_functions):
             ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `break`

```
                else:
                    break
                logging.debug(f"retry {i} times")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `bytes`

```
            print(
                f"HTTP Timing - Network: {network_time:.2f}ms, Parse: {parse_time:.2f}ms, Size: {response_size:,} bytes")
         ...
```

[↑ Back to docs](infinity_http_py_docs.md)


## C

### `Cannot`

```
            else:
                raise Exception(f"Cannot connect to {url} after {self.retry_time} retries")
            return response
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ConflictType`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Construction`

```
            print(
                f"HTTP DataFrame Timing - Processing: {result_time:.2f}ms, Construction: {df_time:.2f}ms, Rows: {len(df):,}")

```

[↑ Back to docs](infinity_http_py_docs.md)

### `Convert`

```
                    if isinstance(value[key], FDE):
                        # Convert FDE object to HTTP API format
                        fde_obj = ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Create`

```
            d = self.net.set_up_data(
                ["create_option"], {"create_option": baseCreateOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `call`

```

        # Time the to_result() call (data processing)
        start_result = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `can`

```
                if item is None:
                    logging.warning("can't find header param: " + param[i])
                    continue
```

[↑ Back to docs](infinity_http_py_docs.md)

### `cannot`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `case`

```
        match method:
            case "get":
                response = requests.get(url, headers=header, json=data)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `catalogs`

```

    def show_admin_catalogs(self):
        url = "admin/catalogs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `characters`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `check_valid_name`

```
    def show_table(self, table_name):
        check_valid_name(table_name)
        url = f"databases/{self.database_name}/tables/{table_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `class`

```
from typing import List
from dataclasses import dataclass
from collections import namedtuple
```

[↑ Back to docs](infinity_http_py_docs.md)

### `col`

```
from dataclasses import dataclass
from collections import namedtuple

```

[↑ Back to docs](infinity_http_py_docs.md)

### `col_name`

```
            for col in res:
                col_name = next(iter(col))
                v = col[col_name]
```

[↑ Back to docs](infinity_http_py_docs.md)

### `col_types`

```
        df_dict = {}
        col_types = self.table_http.show_columns_type()
        for output_col in self._output:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `collections`

```
from dataclasses import dataclass
from collections import namedtuple

```

[↑ Back to docs](infinity_http_py_docs.md)

### `cols`

```
            k1 = k1.replace("-", " ")
            cols = k1.split(" ")
            cols = [col for col in cols if col != ""]
```

[↑ Back to docs](infinity_http_py_docs.md)

### `column_count`

```
    'store_dir',
    'column_count',
    'segment_count'
```

[↑ Back to docs](infinity_http_py_docs.md)

### `column_name`

```
        create_index_info = {}
        fields.append(index_info.column_name)
        create_index_info["type"] = index_type_transfrom[index_info.index...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `column_names`

```
        h = self.net.set_up_header(["accept", "content-type"])
        d = self.net.set_up_data([], {"column_names": column_name})
        r = self.ne...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `columns`

```
            table_name,
            columns_definition={},
            conflict_type=ConflictType.Error,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `columns_definition`

```
            table_name,
            columns_definition={},
            conflict_type=ConflictType.Error,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `comment`

```
        self.net.raise_exception(r)
        res = {"name": [], "type": [], "default": [], "comment": []}
        print(r.json())
```

[↑ Back to docs](infinity_http_py_docs.md)

### `common`

```
import logging
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
```

[↑ Back to docs](infinity_http_py_docs.md)

### `common_data`

```
import logging
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
```

[↑ Back to docs](infinity_http_py_docs.md)

### `compact`

```

    def compact(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/compact"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `composed`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name cannot be composed of whitespace...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `config`

```

    def set_config(self, config_name: str, config_value: any):
        url = "configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `config_name`

```

    def set_config(self, config_name: str, config_value: any):
        url = "configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `config_value`

```

    def set_config(self, config_name: str, config_value: any):
        url = "configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `configs`

```
    def set_config(self, config_name: str, config_value: any):
        url = "configs"
        config = dict({config_name: config_value})
```

[↑ Back to docs](infinity_http_py_docs.md)

### `conflict_type`

```
            columns_definition={},
            conflict_type=ConflictType.Error,
    ):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `connect`

```
            else:
                raise Exception(f"Cannot connect to {url} after {self.retry_time} retries")
            return response
```

[↑ Back to docs](infinity_http_py_docs.md)

### `construction`

```

        # Time DataFrame construction
        start_df = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `contain`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `content`

```
        url = "admin/node/current"
        h = self.net.set_up_header(["accept", "content-type"])
        d = self.net.set_up_data([], {"role": "stand...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `continue`

```
                    logging.warning("can't find header param: " + param[i])
                    continue
                header[param[i]] = item
```

[↑ Back to docs](infinity_http_py_docs.md)

### `convert_to_list_tables_result`

```
        self.net.raise_exception(r)
        return convert_to_list_tables_result(r.json())

```

[↑ Back to docs](infinity_http_py_docs.md)

### `convert_to_show_table_result`

```
        self.net.raise_exception(r)
        return convert_to_show_table_result(r.json())

```

[↑ Back to docs](infinity_http_py_docs.md)

### `copt`

```
    ):
        copt = conflict_type
        if type(conflict_type) != type([]) and type(conflict_type) != type({}) and type(conflict_type) != type(())...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create`

```
                elif resp.status_code == 404:
                    # create_database("") return status_code 404 with no json
                    print(...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_database`

```
                elif resp.status_code == 404:
                    # create_database("") return status_code 404 with no json
                    print(...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_database_snapshot`

```

    def create_database_snapshot(self, db_name, snapshot_name):
        """Create a snapshot of an entire database"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_index`

```
    # index
    def create_index(
            self,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_index_info`

```
        fields = []
        create_index_info = {}
        fields.append(index_info.column_name)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_option`

```
            d = self.net.set_up_data(
                ["create_option"], {"create_option": baseCreateOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_system_snapshot`

```

    def create_system_snapshot(self, snapshot_name):
        """Create a system-wide snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_table`

```
    # table
    def create_table(
            self,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `create_table_snapshot`

```
    # table snapshot operations
    def create_table_snapshot(self, snapshot_name, table_name):
        """Create a snapshot of a specific table"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `csv`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `current`

```
    def set_role_standalone(self, node_name):
        url = "admin/node/current"
        h = self.net.set_up_header(["accept", "content-type"])
```

[↑ Back to docs](infinity_http_py_docs.md)


## D

### `DB_NOT_EXIST`

```
        except:
            raise InfinityException(ErrorCode.DB_NOT_EXIST)

```

[↑ Back to docs](infinity_http_py_docs.md)

### `DISTANCE`

```
                df_type[k] = type_to_dtype(col_types[k])
            if k in ["DISTANCE", "SCORE", "SIMILARITY"]:
                df_type[k] = dtype('...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Data`

```
    response_dict = baseResponse
    data_dict = baseData

```

[↑ Back to docs](infinity_http_py_docs.md)

### `DataFrame`

```
            res["comment"].append(col["comment"])
        res = pl.from_pandas(pd.DataFrame(res))
        return res
```

[↑ Back to docs](infinity_http_py_docs.md)

### `DataFrames`

```

        # Print timing for large DataFrames
        if len(df) > 1000:  # Only print for DataFrames with > 1000 rows
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Desc`

```
                                        "order_by_expr_list must be a list of [column_name, sort_type]")
            if order_by_expr[1] not in [SortT...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Documents`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Drop`

```
            d = self.net.set_up_data(
                ["drop_option"], {"drop_option": baseDropOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `data`

```
import logging
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
```

[↑ Back to docs](infinity_http_py_docs.md)

### `data_dict`

```
    response_dict = baseResponse
    data_dict = baseData

```

[↑ Back to docs](infinity_http_py_docs.md)

### `data_path`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `database`

```
                elif resp.status_code == 404:
                    # create_database("") return status_code 404 with no json
                    print(...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `database_http`

```
            self.net.raise_exception(r)
            return database_http(self.net, database_name=r.json()["database_name"])
        except:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `database_name`

```
            self.net.raise_exception(r)
            return database_http(self.net, database_name=r.json()["database_name"])
        except:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `database_result`

```

    def get_database_result(self, resp, expect={}):
        try:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `databases`

```
    def create_database(self, db_name, opt=ConflictType.Error):
        url = f"databases/{db_name}"
        h = self.net.set_up_header(["accept", "co...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dataclass`

```
from typing import List
from dataclasses import dataclass
from collections import namedtuple
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dataclasses`

```
from typing import List
from dataclasses import dataclass
from collections import namedtuple
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dataframe`

```
    def to_pl(self):
        dataframe, extra_result = self.to_df()
        return pl.from_pandas(dataframe), extra_result
```

[↑ Back to docs](infinity_http_py_docs.md)

### `datasets`

```

        # Print timing for large datasets
        if len(self.output_res) > 1000:  # Only print for datasets with > 1000 rows
```

[↑ Back to docs](infinity_http_py_docs.md)

### `db_name`

```
    # database
    def create_database(self, db_name, opt=ConflictType.Error):
        url = f"databases/{db_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `db_names`

```
                 data={}, nodes=[], error_msg="", snapshots=[], config_value: Any = None):
        self.db_names = list
        self.database_name = d...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `debug`

```
                data[item[0]] = item[1]
        # logging.debug(data)
        return data
```

[↑ Back to docs](infinity_http_py_docs.md)

### `def`

```

    def __init__(self, url: str = default_url):
        self.base_url = url
```

[↑ Back to docs](infinity_http_py_docs.md)

### `default`

```

    def __init__(self, url: str = default_url):
        self.base_url = url
```

[↑ Back to docs](infinity_http_py_docs.md)

### `default_url`

```

    def __init__(self, url: str = default_url):
        self.base_url = url
```

[↑ Back to docs](infinity_http_py_docs.md)

### `delete`

```
                response = requests.put(url, headers=header, json=data)
            case "delete":
                response = requests.delete(url, hea...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `delete_rows`

```
        error_code = json_res['error_code']
        delete_rows = json_res['deleted_rows']
        return database_result(error_code=error_code, delet...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `deleted_rows`

```
        error_code = json_res['error_code']
        delete_rows = json_res['deleted_rows']
        return database_result(error_code=error_code, delet...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `delimiter`

```
        data["header"] = False
        data["delimiter"] = ","
        if import_options is not None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dense`

```

    def match_dense(self, fields: str, query_vector: list, element_type: str, metric_type: str, top_k: int,
                    opt_params: Optional[...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `deprecated`

```
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
import numpy as np
```

[↑ Back to docs](infinity_http_py_docs.md)

### `deprecated_api`

```
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
import numpy as np
```

[↑ Back to docs](infinity_http_py_docs.md)

### `desc`

```
            else:
                tmp[order_by_expr[0]] = "desc"
            self._sort.append(tmp)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `details`

```
    def show_snapshot(self, snapshot_name):
        """Show details of a specific snapshot via HTTP API"""
        url = f"snapshots/{snapshot_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `development`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `df_dict`

```

        df_dict = {}
        col_types = self.table_http.show_columns_type()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `df_time`

```

        df_time = (end_df - start_df) * 1000

```

[↑ Back to docs](infinity_http_py_docs.md)

### `df_type`

```

        df_type = {}
        for k in df_dict:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dict`

```
class http_network_util:
    header_dict = baseHeader
    response_dict = baseResponse
```

[↑ Back to docs](infinity_http_py_docs.md)

### `different`

```
            # )
            # different exception type
            # <ExceptionInfo InfinityException(3074, 'Invalid create option: 1.1') tblen=3>
```

[↑ Back to docs](infinity_http_py_docs.md)

### `disconnect`

```

    def disconnect(self):
        print("disconnect")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `distance_type`

```

    def match_sparse(self, vector_column_name: str, sparse_data: SparseVector | dict, distance_type: str, topn: int,
                     opt_params:...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `docs`

```

        url = f"databases/{self.database_name}/tables/{self.table_name}/docs"
        h = self.net.set_up_header(["accept", "content-type"])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_columns`

```

    def drop_columns(self, column_name: list[str] | str):
        if isinstance(column_name, str):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_database`

```

    def drop_database(self, db_name, opt=ConflictType.Error):
        url = f"databases/{db_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_index`

```

    def drop_index(
            self,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_option`

```
            d = self.net.set_up_data(
                ["drop_option"], {"drop_option": baseDropOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_snapshot`

```

    def drop_snapshot(self, snapshot_name):
        """Drop a snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `drop_table`

```

    def drop_table(
            self,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dtype`

```
            if k in col_types:  # might be object
                df_type[k] = type_to_dtype(col_types[k])
            if k in ["DISTANCE", "SCORE", "...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dump`

```

    def dump_index(self, index_name):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{index_name}/dump"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dump_index`

```

    def dump_index(self, index_name):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{index_name}/dump"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `dumps`

```
    def option(self, option: {}):
        # option_str = json.dumps(option)
        # option_str = str(option)
```

[↑ Back to docs](infinity_http_py_docs.md)


## E

### `Error`

```
from typing import Optional, Any
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ErrorCode`

```
from typing import Optional, Any
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Exception`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ExceptionInfo`

```
            # different exception type
            # <ExceptionInfo InfinityException(3074, 'Invalid create option: 1.1') tblen=3>

```

[↑ Back to docs](infinity_http_py_docs.md)

### `ExplainType`

```
import pyarrow as pa
from infinity.table import ExplainType
from typing import List
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ExplainType_transfrom`

```

        tmp["explain_type"] = ExplainType_transfrom(ExplainType)
        # print(tmp)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Extract`

```

        # Extract snapshots from response
        snapshots = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `element_type`

```
        tmp_match_tensor = {"match_method": "tensor", "field": column_name, "query_tensor": query_data,
                            "element_type": qu...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `elif`

```
                        raise InfinityException(resp_json["error_code"], "")
                elif resp.status_code == 404:
                    # creat...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `else`

```
                        pass
                    else:
                        raise e
```

[↑ Back to docs](infinity_http_py_docs.md)

### `empty`

```
                df_dict[output_col] = ()
        # when output["*"] and output_res is empty
        for output_col in self._output:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `end_df`

```
        df = pd.DataFrame(df_dict).astype(df_type)
        end_df = time.perf_counter()

```

[↑ Back to docs](infinity_http_py_docs.md)

### `end_network`

```
        r = self.table_http.net.request(url, "get", h, d)
        end_network = time.perf_counter()

```

[↑ Back to docs](infinity_http_py_docs.md)

### `end_parse`

```
        result_json = r.json()
        end_parse = time.perf_counter()

```

[↑ Back to docs](infinity_http_py_docs.md)

### `end_process`

```

        end_process = time.perf_counter()
        process_time = (end_process - start_process) * 1000
```

[↑ Back to docs](infinity_http_py_docs.md)

### `end_result`

```
        df_dict, df_type, extra_result = self.to_result()
        end_result = time.perf_counter()

```

[↑ Back to docs](infinity_http_py_docs.md)

### `entire`

```
    def create_database_snapshot(self, db_name, snapshot_name):
        """Create a snapshot of an entire database"""
        url = "snapshots/databas...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `error`

```
from typing import Optional, Any
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
```

[↑ Back to docs](infinity_http_py_docs.md)

### `error_code`

```
                except InfinityException as e:
                    if e.error_code == ErrorCode.INFINITY_IS_INITING:
                        pass
```

[↑ Back to docs](infinity_http_py_docs.md)

### `error_msg`

```
                    resp_json = resp.json()
                    if "error_msg" in resp_json:
                        print(500, resp_json["error_code"...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `errors`

```
from typing import Optional, Any
from infinity.errors import ErrorCode
from infinity.utils import deprecated_api
```

[↑ Back to docs](infinity_http_py_docs.md)

### `eval`

```
        # option_str.replace("'\"'", "")
        # eval(option_str)
        # option_str.replace("'", "")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `except`

```
                    response = self.request_inner(url, method, header, data)
                    self.raise_exception(response)
                except...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `exception`

```
                    response = self.request_inner(url, method, header, data)
                    self.raise_exception(response)
                except...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `exists`

```
        if type(conflict_type) != type([]) and type(conflict_type) != type({}) and type(conflict_type) != type(()):
            exists = baseCreateOpt...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `expect`

```

    def raise_exception(self, resp, expect={}):
        logging.debug("status_code:" + str(resp.status_code))
```

[↑ Back to docs](infinity_http_py_docs.md)

### `explain`

```

    def explain(self, ExplainType=ExplainType.Physical):
        url = f"databases/{self.table_http.database_name}/tables/{self.table_http.table_name...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `explain_type`

```

        tmp["explain_type"] = ExplainType_transfrom(ExplainType)
        # print(tmp)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `export_data`

```

    def export_data(self, data_path="", export_options={}, columns=[]):
        data = {}
```

[↑ Back to docs](infinity_http_py_docs.md)

### `export_options`

```

    def export_data(self, data_path="", export_options={}, columns=[]):
        data = {}
```

[↑ Back to docs](infinity_http_py_docs.md)

### `extra_option`

```
    def match_tensor(self, column_name: str, query_data, query_data_type: str, topn: int,
                     extra_option: Optional[dict] = None):
 ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `extra_result`

```
        # print(df_dict)
        extra_result = None
        if self.total_hits_count is not None:
```

[↑ Back to docs](infinity_http_py_docs.md)


## F

### `FDE`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `False`

```
        self.base_url = url
        self.retry = False

```

[↑ Back to docs](infinity_http_py_docs.md)

### `false`

```
                        v = True
                    elif v.lower() == 'false':
                        v = False
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fde`

```
                        # Convert FDE object to HTTP API format
                        fde_obj = value[key]
                        value[key] = {
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fde_obj`

```
                        # Convert FDE object to HTTP API format
                        fde_obj = value[key]
                        value[key] = {
```

[↑ Back to docs](infinity_http_py_docs.md)

### `field`

```
        try:
            fields = []
            for col in columns_definition:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fields`

```
        try:
            fields = []
            for col in columns_definition:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `file_path`

```
        data = {}
        data["file_path"] = data_path
        data["file_type"] = "csv"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `file_type`

```
        data["file_path"] = data_path
        data["file_type"] = "csv"
        data["header"] = False
```

[↑ Back to docs](infinity_http_py_docs.md)

### `filter`

```

    def delete(self, filter=""):
        url = f"databases/{self.database_name}/tables/{self.table_name}/docs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `filter_expr`

```

    def filter(self, filter_expr):
        self._filter = filter_expr
```

[↑ Back to docs](infinity_http_py_docs.md)

### `filter_str`

```

    def update(self, filter_str: str, update: dict[str, Any]):
        url = f"databases/{self.database_name}/tables/{self.table_name}/docs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `find`

```
                if item is None:
                    logging.warning("can't find header param: " + param[i])
                    continue
```

[↑ Back to docs](infinity_http_py_docs.md)

### `float`

```
                    continue
                if isinstance(v, (int, float)):
                    new_tup = tup + (v,)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `float32`

```
            if k in ["DISTANCE", "SCORE", "SIMILARITY"]:
                df_type[k] = dtype('float32')
            # "(c1 + c2)", "sqrt(c1), round(c1)...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `float64`

```
                    df_type[k] = function_return_type(function_name, df_type[k])
                elif col.strip().isdigit() and df_type[k] != dtype('f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `follower`

```

    def set_role_follower(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `for`

```
        if len(param) != 0:
            for i in range(len(param)):
                item = self.header_dict.get(param[i])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `format`

```
                    if isinstance(value[key], FDE):
                        # Convert FDE object to HTTP API format
                        fde_obj = ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `from`

```
import logging
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
```

[↑ Back to docs](infinity_http_py_docs.md)

### `from_pandas`

```
            res["comment"].append(col["comment"])
        res = pl.from_pandas(pd.DataFrame(res))
        return res
```

[↑ Back to docs](infinity_http_py_docs.md)

### `function`

```
                        value[key] = {
                            "function": "fde",
                            "tensor_data": fde_obj.tensor_data,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `function_name`

```

            function_name = ""
            for col in cols:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `function_return_type`

```
                    df_type[k] = type_to_dtype(col_types[col.strip()])
                    df_type[k] = function_return_type(function_name, df_type[k]...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `functions`

```
                    function_name = col.strip().lower()
                    if (function_name in functions):
                        df_type[k] = func...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fusion`

```
        self._filter = ""
        self._fusion = []
        self._knn = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fusion_method`

```
    def fusion(self, method: str, topn: int, fusion_params: Optional[dict] = None):
        tmp_fusion_expr = {"fusion_method": method, "topn": topn}
...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `fusion_params`

```

    def fusion(self, method: str, topn: int, fusion_params: Optional[dict] = None):
        tmp_fusion_expr = {"fusion_method": method, "topn": topn}
```

[↑ Back to docs](infinity_http_py_docs.md)


## G

### `get`

```
            for i in range(len(param)):
                item = self.header_dict.get(param[i])
                if item is None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `get_all_tables`

```

    def get_all_tables(self):
        url = f"databases/{self.database_name}/tables"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `get_database`

```

    def get_database_result(self, resp, expect={}):
        try:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `get_database_result`

```

    def get_database_result(self, resp, expect={}):
        try:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `get_table`

```

    def get_table(self, table_name):
        check_valid_name(table_name)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `global`

```

    def show_global_variables(self):
        url = "variables/global"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `got`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name must be a string, got {type(name...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `group_by`

```
        self._sort = []
        self._group_by = []
        self._having = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `group_by_list`

```

    def group_by(self, group_by_list):
        self._group_by = group_by_list
```

[↑ Back to docs](infinity_http_py_docs.md)


## H

### `HTTP`

```
    def list_snapshots(self):
        """List all snapshots via HTTP API"""
        url = "snapshots"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `handle`

```
                              "element_type": fusion_params["element_type"]}
            # handle left params
            fusion_params.pop("field")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `having`

```
        self._group_by = []
        self._having = []
        self._limit = None
```

[↑ Back to docs](infinity_http_py_docs.md)

### `having_expr`

```

    def having(self, having_expr):
        self._having = having_expr
```

[↑ Back to docs](infinity_http_py_docs.md)

### `header`

```
class http_network_util:
    header_dict = baseHeader
    response_dict = baseResponse
```

[↑ Back to docs](infinity_http_py_docs.md)

### `header_dict`

```
class http_network_util:
    header_dict = baseHeader
    response_dict = baseResponse
```

[↑ Back to docs](infinity_http_py_docs.md)

### `headers`

```
            case "get":
                response = requests.get(url, headers=header, json=data)
            case "post":
```

[↑ Back to docs](infinity_http_py_docs.md)

### `highlight`

```
        self._output = output
        self._highlight = []
        self._filter = ""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `home`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `http`

```

class http_network_util:
    header_dict = baseHeader
```

[↑ Back to docs](infinity_http_py_docs.md)

### `http_network_util`

```

class http_network_util:
    header_dict = baseHeader
```

[↑ Back to docs](infinity_http_py_docs.md)


## I

### `INFINITY_IS_INITING`

```
                except InfinityException as e:
                    if e.error_code == ErrorCode.INFINITY_IS_INITING:
                        pass
```

[↑ Back to docs](infinity_http_py_docs.md)

### `INVALID_CONFLICT_TYPE`

```
            except:
                raise InfinityException(ErrorCode.INVALID_CONFLICT_TYPE)
            # d = self.net.set_up_data(
```

[↑ Back to docs](infinity_http_py_docs.md)

### `INVALID_IDENTIFIER_NAME`

```
                    print(404)
                    raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME)
                else:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `INVALID_INDEX_PARAM`

```
                if not isinstance(value, str):
                    raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"parameter value: {value} i...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `INVALID_PARAMETER`

```
            if len(order_by_expr) != 2:
                raise InfinityException(ErrorCode.INVALID_PARAMETER,
                                        "...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Ignore`

```
        h = self.net.set_up_header(["accept", "content-type"])
        if opt in [ConflictType.Error, ConflictType.Ignore, ConflictType.Replace]:
    ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `InfinityException`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Invalid`

```
            # different exception type
            # <ExceptionInfo InfinityException(3074, 'Invalid create option: 1.1') tblen=3>

```

[↑ Back to docs](infinity_http_py_docs.md)

### `identifier_limit`

```

identifier_limit = 65536

```

[↑ Back to docs](infinity_http_py_docs.md)

### `idx`

```
                    elif isinstance(value[key], list):
                        for idx in range(len(value[key])):
                            if isins...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `import`

```
import re
import time
```

[↑ Back to docs](infinity_http_py_docs.md)

### `import_data`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `import_options`

```
    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_options...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index`

```

    # index
    def create_index(
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_comment`

```
            conflict_type=ConflictType.Error,
            index_comment: str = ""
    ):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_info`

```
            index_name,
            index_info,
            conflict_type=ConflictType.Error,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_list`

```
        r_json = r.json()
        index_list = []
        exists = r_json.get("indexes", None)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_name`

```
            self,
            index_name,
            index_info,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_names`

```
                index_list.append(t["index_name"])
        return database_result(index_names=index_list)

```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_type`

```
        fields.append(index_info.column_name)
        create_index_info["type"] = index_type_transfrom[index_info.index_type.value]
        if index_i...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `index_type_transfrom`

```
        fields.append(index_info.column_name)
        create_index_info["type"] = index_type_transfrom[index_info.index_type.value]
        if index_i...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `indexes`

```

        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{index_name}"
        h = self.net.set_up_header(
```

[↑ Back to docs](infinity_http_py_docs.md)

### `infiniflow`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `infinity`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `infinity_http`

```

class infinity_http:
    def __init__(self, *, net: http_network_util = None):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `information`

```

        # Print timing information for large responses
        if response_size > 100000:  # Only print for responses > 100KB
```

[↑ Back to docs](infinity_http_py_docs.md)

### `insert`

```

    def insert(self, values=[]):
        if isinstance(values, list):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `instead`

```
    def match(self, *args, **kwargs):
        deprecated_api("match is deprecated, please use match_text instead")
        return self.match_text(*arg...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `int`

```
                    if "error_msg" in resp_json:
                        print(500, resp_json["error_code"], resp_json["error_msg"])
                 ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `int32`

```
                elif col.strip().isdigit() and df_type[k] != dtype('float64'):
                    df_type[k] = dtype('int32')
                    df_...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `invalid`

```
    if name is None:
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME, f"invalid name: {name}")
    if name.isspace():
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_date`

```
                    new_tup = tup + (ast.literal_eval(v),)
                elif is_date(v):
                    new_tup = tup + (v,)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_datetime`

```
                    new_tup = tup + (v,)
                elif is_datetime(v):
                    new_tup = tup + (v,)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_float`

```
                    df_type[k] = function_return_type(function_name, df_type[k])
                elif is_float(col.strip()):
                    df_ty...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_list`

```
                    new_tup = tup + (v,)
                elif is_list(v):
                    new_tup = tup + (ast.literal_eval(v),)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_sparse`

```
                    new_tup = tup + (v,)
                elif is_sparse(v):  # sparse vector
                    sparse_vec = str2sparse(v)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `is_time`

```
                    new_tup = tup + (v,)
                elif is_time(v):
                    new_tup = tup + (v,)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `isdigit`

```
                    df_type[k] = function_return_type(function_name, df_type[k])
                elif col.strip().isdigit() and df_type[k] != dtype('f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `isinstance`

```
            for key, value in index_info.params.items():
                if not isinstance(value, str):
                    raise InfinityException(Er...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `isn`

```
                if not isinstance(value, str):
                    raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"parameter value: {value} i...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `isspace`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME, f"invalid name: {name}")
    if name.isspace():
        raise InfinityException(Err...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `item`

```
            for i in range(len(param)):
                item = self.header_dict.get(param[i])
                if item is None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `items`

```
        if len(tp) != 0:
            for item in dict.items():
                header[item[0]] = item[1]
```

[↑ Back to docs](infinity_http_py_docs.md)

### `iter`

```
        data["header"] = False
        data["delimiter"] = ","
        if import_options is not None:
```

[↑ Back to docs](infinity_http_py_docs.md)


## J

### `JSON`

```

        # Add timing measurement for network transfer and JSON parsing
        import time
```

[↑ Back to docs](infinity_http_py_docs.md)

### `json`

```
            case "get":
                response = requests.get(url, headers=header, json=data)
            case "post":
```

[↑ Back to docs](infinity_http_py_docs.md)

### `json_res`

```
        self.net.raise_exception(r)
        json_res = r.json()
        error_code = json_res['error_code']
```

[↑ Back to docs](infinity_http_py_docs.md)


## K

### `key`

```
        if index_info.params is not None:
            for key, value in index_info.params.items():
                if not isinstance(value, str):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `knn`

```
        self._fusion = []
        self._knn = []
        self._match = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `kwargs`

```

    def match(self, *args, **kwargs):
        deprecated_api("match is deprecated, please use match_text instead")
```

[↑ Back to docs](infinity_http_py_docs.md)


## L

### `List`

```
from infinity.table import ExplainType
from typing import List
from dataclasses import dataclass
```

[↑ Back to docs](infinity_http_py_docs.md)

### `large`

```

        # Print timing information for large responses
        if response_size > 100000:  # Only print for responses > 100KB
```

[↑ Back to docs](infinity_http_py_docs.md)

### `leader`

```

    def set_role_leader(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `leader_addr`

```

    def set_role_follower(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `learner`

```

    def set_role_learner(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `left`

```
                              "element_type": fusion_params["element_type"]}
            # handle left params
            fusion_params.pop("field")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `len`

```
        header = {}
        if len(param) != 0:
            for i in range(len(param)):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `length`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not of appropriate l...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `letter`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `letters`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `limit`

```
        data["header"] = False
        data["delimiter"] = ","
        if import_options is not None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `limit_num`

```

    def limit(self, limit_num):
        self._limit = limit_num
```

[↑ Back to docs](infinity_http_py_docs.md)

### `line_i`

```

        line_i = 0
        for res in self.output_res:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list`

```

    def list_databases(self):
        url = "databases"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_databases`

```

    def list_databases(self):
        url = "databases"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_indexes`

```

    def list_indexes(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_nodes`

```

    def list_nodes(self):
        url = "admin/nodes"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_snapshots`

```

    def list_snapshots(self):
        """List all snapshots via HTTP API"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_tables`

```

    def list_tables(self):
        url = f"databases/{self.database_name}/tables"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `list_tables_result`

```
        self.net.raise_exception(r)
        return convert_to_list_tables_result(r.json())

```

[↑ Back to docs](infinity_http_py_docs.md)

### `literal_eval`

```
                elif is_list(v):
                    new_tup = tup + (ast.literal_eval(v),)
                elif is_date(v):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `logging`

```
import requests
import logging
from test_pysdk.common.common_data import *
```

[↑ Back to docs](infinity_http_py_docs.md)

### `logs`

```

    def show_admin_catalogs(self):
        url = "admin/catalogs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `lower`

```

    def set_role_follower(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)


## M

### `match`

```
    def request_inner(self, url, method, header={}, data={}):
        match method:
            case "get":
```

[↑ Back to docs](infinity_http_py_docs.md)

### `match_dense`

```

    def match_dense(self, fields: str, query_vector: list, element_type: str, metric_type: str, top_k: int,
                    opt_params: Optional[...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `match_method`

```
    def match_text(self, fields: str, query: str, topn: int, opt_params: Optional[dict] = None):
        tmp_match_expr = {"match_method": "text", "fi...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `match_sparse`

```
        self._match_tensor = []
        self._match_sparse = []
        self._search_exprs = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `match_tensor`

```
        self._match = []
        self._match_tensor = []
        self._match_sparse = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `match_text`

```

    def match_text(self, fields: str, query: str, topn: int, opt_params: Optional[dict] = None):
        tmp_match_expr = {"match_method": "text", "f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `matching_text`

```
    def match_text(self, fields: str, query: str, topn: int, opt_params: Optional[dict] = None):
        tmp_match_expr = {"match_method": "text", "fi...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `measurement`

```

        # Add timing measurement for network transfer and JSON parsing
        import time
```

[↑ Back to docs](infinity_http_py_docs.md)

### `message`

```
        self.table_http.net.raise_exception(r)
        message = ""
        sign = 0
```

[↑ Back to docs](infinity_http_py_docs.md)

### `meta`

```
    def explain(self, ExplainType=ExplainType.Physical):
        url = f"databases/{self.table_http.database_name}/tables/{self.table_http.table_name}...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `method`

```

    def request(self, url, method, header={}, data={}):
        if header is None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `metric_type`

```
        tmp_match_sparse = {"match_method": "sparse", "fields": vector_column_name,
                            "query_vector": sparse_data.to_dict(),...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `might`

```
        for k in df_dict:
            if k in col_types:  # might be object
                df_type[k] = type_to_dtype(col_types[k])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `must`

```
                raise InfinityException(ErrorCode.INVALID_PARAMETER,
                                        "order_by_expr_list must be a list of [co...
```

[↑ Back to docs](infinity_http_py_docs.md)


## N

### `Network`

```
            print(
                f"HTTP Timing - Network: {network_time:.2f}ms, Parse: {parse_time:.2f}ms, Size: {response_size:,} bytes")
         ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `None`

```
                item = self.header_dict.get(param[i])
                if item is None:
                    logging.warning("can't find header param: "...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `name`

```
from dataclasses import dataclass
from collections import namedtuple

```

[↑ Back to docs](infinity_http_py_docs.md)

### `name_type`

```

def check_valid_name(name, name_type: str = "Table"):
    if not isinstance(name, str):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `namedtuple`

```
from dataclasses import dataclass
from collections import namedtuple

```

[↑ Back to docs](infinity_http_py_docs.md)

### `names`

```
        r = self.net.request(url, "get", h)
        # return all db names
        ret = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `ndarray`

```
                    elif isinstance(value[key],
                                    np.ndarray):  # trans np array to list since http api can not pars...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `net`

```

class http_network_util:
    header_dict = baseHeader
```

[↑ Back to docs](infinity_http_py_docs.md)

### `network`

```

class http_network_util:
    header_dict = baseHeader
```

[↑ Back to docs](infinity_http_py_docs.md)

### `network_time`

```

        network_time = (end_network - start_network) * 1000
        response_size = len(r.content)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `new_table_name`

```

    def rename(self, new_table_name):
        check_valid_name(new_table_name)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `new_tup`

```
                if isinstance(v, (int, float)):
                    new_tup = tup + (v,)
                elif is_list(v):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `next`

```
            for col in res:
                col_name = next(iter(col))
                v = col[col_name]
```

[↑ Back to docs](infinity_http_py_docs.md)

### `node`

```

    def set_role_standalone(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `node_name`

```

    def set_role_standalone(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `node_role`

```
        # print(r.json())
        return database_result(node_name=r.json()["node"]["name"], node_role=r.json()["node"]["role"],
                     ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `node_status`

```
        return database_result(node_name=r.json()["node"]["name"], node_role=r.json()["node"]["role"],
                               node_status=r.js...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `nodes`

```

    def show_nodes(self):
        url = "admin/nodes"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `not`

```
            else:
                raise Exception(f"Cannot connect to {url} after {self.retry_time} retries")
            return response
```

[↑ Back to docs](infinity_http_py_docs.md)

### `numbers`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `numpy`

```
from infinity.utils import deprecated_api
import numpy as np
import pandas as pd
```

[↑ Back to docs](infinity_http_py_docs.md)


## O

### `Only`

```
        # Print timing information for large responses
        if response_size > 100000:  # Only print for responses > 100KB
            print(
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Optional`

```
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing import Optional, Any
from infinity.errors import ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `object`

```
            for snapshot_info in response_data["snapshots"]:
                # Create a simple object with name attribute
                class Snapsh...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `offset`

```
            data["delimiter"] = export_options["delimiter"]
        if "offset" in export_options:
            data["offset"] = export_options["offset...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `only`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `operation`

```
        return data
        # Post operation

```

[↑ Back to docs](infinity_http_py_docs.md)

### `operations`

```

    # table snapshot operations
    def create_table_snapshot(self, snapshot_name, table_name):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `opt`

```
    # database
    def create_database(self, db_name, opt=ConflictType.Error):
        url = f"databases/{db_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `opt_opt`

```
        h = self.net.set_up_header(["accept", "content-type"])
        opt_opt = {"alter_index_options": alter_index_options}
        r = self.net.req...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `opt_params`

```

    def match_text(self, fields: str, query: str, topn: int, opt_params: Optional[dict] = None):
        tmp_match_expr = {"match_method": "text", "f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `optimize`

```

    def optimize(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/optimize"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `option`

```
            d = self.net.set_up_data(
                ["create_option"], {"create_option": baseCreateOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `option_str`

```
    def option(self, option: {}):
        # option_str = json.dumps(option)
        # option_str = str(option)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `order_by_expr`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]):
        for order_by_expr in order_by_expr_list:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `order_by_expr_list`

```

    def sort(self, order_by_expr_list: Optional[List[list[str, SortType]]]):
        for order_by_expr in order_by_expr_list:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `output`

```

    def output(
            self,
```

[↑ Back to docs](infinity_http_py_docs.md)

### `output_col`

```
        col_types = self.table_http.show_columns_type()
        for output_col in self._output:
            if output_col in col_types:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `output_res`

```

        self.output_res = []
        self._output = output
```

[↑ Back to docs](infinity_http_py_docs.md)


## P

### `Parse`

```
            print(
                f"HTTP Timing - Network: {network_time:.2f}ms, Parse: {parse_time:.2f}ms, Size: {response_size:,} bytes")
         ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Physical`

```

    def explain(self, ExplainType=ExplainType.Physical):
        url = f"databases/{self.table_http.database_name}/tables/{self.table_http.table_name...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Post`

```
        return data
        # Post operation

```

[↑ Back to docs](infinity_http_py_docs.md)

### `Print`

```

        # Print timing information for large responses
        if response_size > 100000:  # Only print for responses > 100KB
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Processing`

```
        if len(self.output_res) > 1000:  # Only print for datasets with > 1000 rows
            print(f"HTTP Data Processing - Time: {process_time:.2f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `pandas`

```
import numpy as np
import pandas as pd
import polars as pl
```

[↑ Back to docs](infinity_http_py_docs.md)

### `param`

```

    def set_up_header(self, param=[], tp={}):
        header = {}
```

[↑ Back to docs](infinity_http_py_docs.md)

### `param_name`

```
                tmp = {"name": col}
                for param_name in columns_definition[col]:
                    tmp[param_name.lower()] = columns_d...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `parameter`

```
                if not isinstance(value, str):
                    raise InfinityException(ErrorCode.INVALID_INDEX_PARAM, f"parameter value: {value} i...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `params`

```
        create_index_info["type"] = index_type_transfrom[index_info.index_type.value]
        if index_info.params is not None:
            for key, v...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `parse`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `parse_time`

```

        parse_time = (end_parse - start_parse) * 1000

```

[↑ Back to docs](infinity_http_py_docs.md)

### `parser`

```

        # parser
        try:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `parsing`

```

        # Add timing measurement for network transfer and JSON parsing
        import time
```

[↑ Back to docs](infinity_http_py_docs.md)

### `pass`

```
                    if e.error_code == ErrorCode.INFINITY_IS_INITING:
                        pass
                    else:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `perf_counter`

```
        # Time the network transfer
        start_network = time.perf_counter()
        r = self.table_http.net.request(url, "get", h, d)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `please`

```
    def match(self, *args, **kwargs):
        deprecated_api("match is deprecated, please use match_text instead")
        return self.match_text(*arg...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `polars`

```
import pandas as pd
import polars as pl
import pyarrow as pa
```

[↑ Back to docs](infinity_http_py_docs.md)

### `pop`

```
            # handle left params
            fusion_params.pop("field")
            fusion_params.pop("query_tensor")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `post`

```
                response = requests.get(url, headers=header, json=data)
            case "post":
                response = requests.post(url, headers...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `print`

```
                    if "error_msg" in resp_json:
                        print(500, resp_json["error_code"], resp_json["error_msg"])
                 ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `process_time`

```
        end_process = time.perf_counter()
        process_time = (end_process - start_process) * 1000

```

[↑ Back to docs](infinity_http_py_docs.md)

### `processing`

```

        # Time the data processing
        start_process = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `put`

```
                response = requests.post(url, headers=header, json=data)
            case "put":
                response = requests.put(url, headers=...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `pyarrow`

```
import polars as pl
import pyarrow as pa
from infinity.table import ExplainType
```

[↑ Back to docs](infinity_http_py_docs.md)

### `pysdk_test`

```

    def import_data(self, data_path="/home/infiniflow/Documents/development/infinity/test/data/csv/pysdk_test.csv",
                    import_option...
```

[↑ Back to docs](infinity_http_py_docs.md)


## Q

### `query`

```

    def match_text(self, fields: str, query: str, topn: int, opt_params: Optional[dict] = None):
        tmp_match_expr = {"match_method": "text", "f...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `query_data`

```

    def match_tensor(self, column_name: str, query_data, query_data_type: str, topn: int,
                     extra_option: Optional[dict] = None):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `query_data_type`

```

    def match_tensor(self, column_name: str, query_data, query_data_type: str, topn: int,
                     extra_option: Optional[dict] = None):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `query_tensor`

```
                     extra_option: Optional[dict] = None):
        tmp_match_tensor = {"match_method": "tensor", "field": column_name, "query_tensor":...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `query_vector`

```
        tmp_match_sparse = {"match_method": "sparse", "fields": vector_column_name,
                            "query_vector": sparse_data.to_dict(),...
```

[↑ Back to docs](infinity_http_py_docs.md)


## R

### `Replace`

```
        h = self.net.set_up_header(["accept", "content-type"])
        if opt in [ConflictType.Error, ConflictType.Ignore, ConflictType.Replace]:
    ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Restore`

```
    def restore_database_snapshot(self, snapshot_name):
        """Restore a database from a snapshot"""
        url = "snapshots/database/restore"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Rows`

```
                row_count = len(result_json["output"])
                print(f"  Rows: {row_count:,}, Avg row size: {response_size / row_count:.1f} by...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `r_json`

```
        ret = []
        r_json = r.json()
        if r_json.get("tables", None) is None:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `raise`

```
                    response = self.request_inner(url, method, header, data)
                    self.raise_exception(response)
                except...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `raise_exception`

```
                    response = self.request_inner(url, method, header, data)
                    self.raise_exception(response)
                except...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `range`

```
        if len(param) != 0:
            for i in range(len(param)):
                item = self.header_dict.get(param[i])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `remove_node`

```

    def remove_node(self, node_name):
        url = f"admin/node/{node_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `rename`

```

    def rename(self, new_table_name):
        check_valid_name(new_table_name)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `replace`

```
        # option_str = str(option)
        # option_str.replace("'\"'", "")
        # eval(option_str)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `request`

```

import requests
import logging
```

[↑ Back to docs](infinity_http_py_docs.md)

### `request_inner`

```
                try:
                    response = self.request_inner(url, method, header, data)
                    self.raise_exception(response)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `requests`

```

import requests
import logging
```

[↑ Back to docs](infinity_http_py_docs.md)

### `res`

```
    header_dict = baseHeader
    response_dict = baseResponse
    data_dict = baseData
```

[↑ Back to docs](infinity_http_py_docs.md)

### `resp`

```
    header_dict = baseHeader
    response_dict = baseResponse
    data_dict = baseData
```

[↑ Back to docs](infinity_http_py_docs.md)

### `resp_json`

```
                if resp.status_code == 500:
                    resp_json = resp.json()
                    if "error_msg" in resp_json:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `response`

```
    header_dict = baseHeader
    response_dict = baseResponse
    data_dict = baseData
```

[↑ Back to docs](infinity_http_py_docs.md)

### `response_data`

```
        self.net.raise_exception(r)
        response_data = r.json()

```

[↑ Back to docs](infinity_http_py_docs.md)

### `response_dict`

```
    header_dict = baseHeader
    response_dict = baseResponse
    data_dict = baseData
```

[↑ Back to docs](infinity_http_py_docs.md)

### `response_size`

```
        network_time = (end_network - start_network) * 1000
        response_size = len(r.content)

```

[↑ Back to docs](infinity_http_py_docs.md)

### `responses`

```

        # Print timing information for large responses
        if response_size > 100000:  # Only print for responses > 100KB
```

[↑ Back to docs](infinity_http_py_docs.md)

### `restore`

```

    def restore_database_snapshot(self, snapshot_name):
        """Restore a database from a snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `restore_database_snapshot`

```

    def restore_database_snapshot(self, snapshot_name):
        """Restore a database from a snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `restore_system_snapshot`

```

    def restore_system_snapshot(self, snapshot_name):
        """Restore system from a snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `restore_table_snapshot`

```

    def restore_table_snapshot(self, snapshot_name):
        """Restore a table from a snapshot"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `result_json`

```
        start_parse = time.perf_counter()
        result_json = r.json()
        end_parse = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `result_time`

```

        result_time = (end_result - start_result) * 1000

```

[↑ Back to docs](infinity_http_py_docs.md)

### `ret`

```
        self.base_url = url
        self.retry = False

```

[↑ Back to docs](infinity_http_py_docs.md)

### `retries`

```
            else:
                raise Exception(f"Cannot connect to {url} after {self.retry_time} retries")
            return response
```

[↑ Back to docs](infinity_http_py_docs.md)

### `retry`

```
        self.base_url = url
        self.retry = False

```

[↑ Back to docs](infinity_http_py_docs.md)

### `retry_sleep`

```
            self.retry_time = 100
            self.retry_sleep = 0.5

```

[↑ Back to docs](infinity_http_py_docs.md)

### `retry_time`

```
        if (self.retry):
            self.retry_time = 100
            self.retry_sleep = 0.5
```

[↑ Back to docs](infinity_http_py_docs.md)

### `return`

```

        return header

```

[↑ Back to docs](infinity_http_py_docs.md)

### `role`

```

    def set_role_standalone(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `round`

```
                df_type[k] = dtype('float32')
            # "(c1 + c2)", "sqrt(c1), round(c1)"
            k1 = k.replace("(", " ")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `row`

```
import polars as pl
import pyarrow as pa
from infinity.table import ExplainType
```

[↑ Back to docs](infinity_http_py_docs.md)

### `row_count`

```
            if "output" in result_json:
                row_count = len(result_json["output"])
                print(f"  Rows: {row_count:,}, Avg row ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `row_limit`

```
            data["limit"] = export_options["limit"]
        if "row_limit" in export_options:
            data["row_limit"] = export_options["row_limi...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `rows`

```
        error_code = json_res['error_code']
        delete_rows = json_res['deleted_rows']
        return database_result(error_code=error_code, delet...
```

[↑ Back to docs](infinity_http_py_docs.md)


## S

### `SCORE`

```
                df_type[k] = type_to_dtype(col_types[k])
            if k in ["DISTANCE", "SCORE", "SIMILARITY"]:
                df_type[k] = dtype('...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `SIMILARITY`

```
                df_type[k] = type_to_dtype(col_types[k])
            if k in ["DISTANCE", "SCORE", "SIMILARITY"]:
                df_type[k] = dtype('...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `SYNTAX_ERROR`

```
        except:
            raise InfinityException(ErrorCode.SYNTAX_ERROR, "http adapter create table parse error")
        # print(fields)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Show`

```
    def show_snapshot(self, snapshot_name):
        """Show details of a specific snapshot via HTTP API"""
        url = f"snapshots/{snapshot_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Size`

```
            print(
                f"HTTP Timing - Network: {network_time:.2f}ms, Parse: {parse_time:.2f}ms, Size: {response_size:,} bytes")
         ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `SnapshotInfo`

```
                # Create a simple object with name attribute
                class SnapshotInfo:
                    def __init__(self, name):
```

[↑ Back to docs](infinity_http_py_docs.md)

### `SortType`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `SparseVector`

```
from test_pysdk.common.common_data import *
from infinity.common import ConflictType, InfinityException, SparseVector, SortType, FDE
from typing impor...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `search`

```
        self._match_sparse = []
        self._search_exprs = []
        self._sort = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `segment_count`

```
    'column_count',
    'segment_count'
])
```

[↑ Back to docs](infinity_http_py_docs.md)

### `segment_id`

```

    def show_blocks(self, segment_id: int):
        url = f"databases/{self.database_name}/tables/{self.table_name}/segments/{segment_id}/blocks"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `segments`

```

    def show_segments(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/segments"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `select`

```

    def select(self):
        url = f"databases/{self.table_http.database_name}/tables/{self.table_http.table_name}/docs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `self`

```

    def __init__(self, url: str = default_url):
        self.base_url = url
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_config`

```

    def set_config(self, config_name: str, config_value: any):
        url = "configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_retry`

```

    def set_retry(self, retry: bool = True):
        self.retry = retry
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_role_admin`

```

    def set_role_admin(self):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_role_follower`

```

    def set_role_follower(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_role_leader`

```

    def set_role_leader(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_role_learner`

```

    def set_role_learner(self, node_name, leader_addr):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_role_standalone`

```

    def set_role_standalone(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_up_data`

```

    def set_up_data(self, param=[], tp={}):
        data = {}
```

[↑ Back to docs](infinity_http_py_docs.md)

### `set_up_header`

```

    def set_up_header(self, param=[], tp={}):
        header = {}
```

[↑ Back to docs](infinity_http_py_docs.md)

### `should`

```
        raise InfinityException(ErrorCode.INVALID_IDENTIFIER_NAME,
                                f"{name_type} name '{name}' is not valid. It should...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_admin_catalogs`

```

    def show_admin_catalogs(self):
        url = "admin/catalogs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_admin_configs`

```

    def show_admin_configs(self):
        url = "admin/configs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_admin_logs`

```

    def show_admin_logs(self):
        url = "admin/logs"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_admin_variables`

```

    def show_admin_variables(self):
        url = "admin/variables"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_blocks`

```

    def show_blocks(self, segment_id: int):
        url = f"databases/{self.database_name}/tables/{self.table_name}/segments/{segment_id}/blocks"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_columns`

```

    def show_columns(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/columns"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_columns_type`

```

    def show_columns_type(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/columns"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_config`

```

    def show_config(self, config_name: str):
        url = f"configs/{config_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_current_node`

```

    def show_current_node(self):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_database`

```

    def show_database(self, db_name):
        url = f"databases/{db_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_global_variable`

```

    def show_global_variables(self):
        url = "variables/global"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_global_variables`

```

    def show_global_variables(self):
        url = "variables/global"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_index`

```

    def show_index(self, index_name):
        url = f"databases/{self.database_name}/tables/{self.table_name}/indexes/{index_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_node`

```

    def show_nodes(self):
        url = "admin/nodes"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_nodes`

```

    def show_nodes(self):
        url = "admin/nodes"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_segments`

```

    def show_segments(self):
        url = f"databases/{self.database_name}/tables/{self.table_name}/segments"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_snapshot`

```

    def show_snapshot(self, snapshot_name):
        """Show details of a specific snapshot via HTTP API"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_table`

```

    def show_table(self, table_name):
        check_valid_name(table_name)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `show_table_result`

```
        self.net.raise_exception(r)
        return convert_to_show_table_result(r.json())

```

[↑ Back to docs](infinity_http_py_docs.md)

### `sign`

```
        message = ""
        sign = 0
        for res in r.json()["output"]:
```

[↑ Back to docs](infinity_http_py_docs.md)

### `simple`

```
            for snapshot_info in response_data["snapshots"]:
                # Create a simple object with name attribute
                class Snapsh...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `since`

```
                    elif isinstance(value[key],
                                    np.ndarray):  # trans np array to list since http api can not pars...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `size`

```
        network_time = (end_network - start_network) * 1000
        response_size = len(r.content)

```

[↑ Back to docs](infinity_http_py_docs.md)

### `sleep`

```
            self.retry_time = 100
            self.retry_sleep = 0.5

```

[↑ Back to docs](infinity_http_py_docs.md)

### `snapshot`

```

    def list_snapshots(self):
        """List all snapshots via HTTP API"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `snapshot_info`

```
        if "snapshots" in response_data:
            for snapshot_info in response_data["snapshots"]:
                # Create a simple object with na...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `snapshot_name`

```

    def show_snapshot(self, snapshot_name):
        """Show details of a specific snapshot via HTTP API"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `snapshots`

```

    def list_snapshots(self):
        """List all snapshots via HTTP API"""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sort`

```
        self._search_exprs = []
        self._sort = []
        self._group_by = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sort_type`

```
                raise InfinityException(ErrorCode.INVALID_PARAMETER,
                                        "order_by_expr_list must be a list of [co...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sparse`

```
        self._match_tensor = []
        self._match_sparse = []
        self._search_exprs = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sparse_data`

```

    def match_sparse(self, vector_column_name: str, sparse_data: SparseVector | dict, distance_type: str, topn: int,
                     opt_params:...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sparse_vec`

```
                elif is_sparse(v):  # sparse vector
                    sparse_vec = str2sparse(v)
                    new_tup = tup + (sparse_vec,)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `specific`

```
    def show_snapshot(self, snapshot_name):
        """Show details of a specific snapshot via HTTP API"""
        url = f"snapshots/{snapshot_name}"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `split`

```
            k1 = k1.replace("-", " ")
            cols = k1.split(" ")
            cols = [col for col in cols if col != ""]
```

[↑ Back to docs](infinity_http_py_docs.md)

### `sqrt`

```
                df_type[k] = dtype('float32')
            # "(c1 + c2)", "sqrt(c1), round(c1)"
            k1 = k.replace("(", " ")
```

[↑ Back to docs](infinity_http_py_docs.md)

### `standalone`

```

    def set_role_standalone(self, node_name):
        url = "admin/node/current"
```

[↑ Back to docs](infinity_http_py_docs.md)

### `start`

```
        # Time the network transfer
        start_network = time.perf_counter()
        r = self.table_http.net.request(url, "get", h, d)
```

[↑ Back to docs](infinity_http_py_docs.md)

### `start_df`

```
        # Time DataFrame construction
        start_df = time.perf_counter()
        df = pd.DataFrame(df_dict).astype(df_type)
```

[↑ Back to docs](infinity_http_py_docs.md)


## T

### `Table`

```
        dataframe, extra_result = self.to_df()
        return pa.Table.from_pandas(dataframe), extra_result

```

[↑ Back to docs](infinity_http_py_docs.md)

### `Time`

```

        # Time the network transfer
        start_network = time.perf_counter()
```

[↑ Back to docs](infinity_http_py_docs.md)

### `Timing`

```
            print(
                f"HTTP Timing - Network: {network_time:.2f}ms, Parse: {parse_time:.2f}ms, Size: {response_size:,} bytes")
         ...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `True`

```

    def set_retry(self, retry: bool = True):
        self.retry = retry
```

[↑ Back to docs](infinity_http_py_docs.md)


## _

### `__init__`

```

    def __init__(self, url: str = default_url):
        self.base_url = url
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_db_name`

```
        self.database_name = database_name
        self._db_name = database_name

```

[↑ Back to docs](infinity_http_py_docs.md)

### `_filter`

```
        self._highlight = []
        self._filter = ""
        self._fusion = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_fusion`

```
        self._filter = ""
        self._fusion = []
        self._knn = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_group_by`

```
        self._sort = []
        self._group_by = []
        self._having = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_having`

```
        self._group_by = []
        self._having = []
        self._limit = None
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_highlight`

```
        self._output = output
        self._highlight = []
        self._filter = ""
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_knn`

```
        self._fusion = []
        self._knn = []
        self._match = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_limit`

```
            data["limit"] = export_options["limit"]
        if "row_limit" in export_options:
            data["row_limit"] = export_options["row_limi...
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_match`

```
        self._knn = []
        self._match = []
        self._match_tensor = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_match_sparse`

```
        self._match_tensor = []
        self._match_sparse = []
        self._search_exprs = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_match_tensor`

```
        self._match = []
        self._match_tensor = []
        self._match_sparse = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_offset`

```
        self._limit = None
        self._offset = None
        self._option = None
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_option`

```
            d = self.net.set_up_data(
                ["create_option"], {"create_option": baseCreateOptions[opt]}
            )
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_output`

```
        self.output_res = []
        self._output = output
        self._highlight = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_search_exprs`

```
        self._match_sparse = []
        self._search_exprs = []
        self._sort = []
```

[↑ Back to docs](infinity_http_py_docs.md)

### `_sort`

```
        self._search_exprs = []
        self._sort = []
        self._group_by = []
```

[↑ Back to docs](infinity_http_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
