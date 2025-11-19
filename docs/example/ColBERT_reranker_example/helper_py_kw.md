# Keywords Index: helper.py

**Source:** `example/ColBERT_reranker_example/helper.py`
**Total Keywords:** 230

---


## A

### `ANALYZER`

```
        #                                      index.IndexInfo(self.inner_col_txt, index.IndexType.FullText,
        #                                ...
```

[↑ Back to docs](helper_py_docs.md)

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)

### `append`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `are`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `arr`

```
        self.inner_col_txt = "inner_hidden_colbert_text_for_bm25"
        self.inner_col_float = "inner_hidden_colbert_tensor_array_float"
        sel...
```

[↑ Back to docs](helper_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](helper_py_docs.md)

### `bit`

```
        self.inner_col_float = None
        self.inner_col_bit = None
        self.infinity_obj = None
```

[↑ Back to docs](helper_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `Checkpoint`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](helper_py_docs.md)

### `ColBERT`

```

class InfinityHelperForColBERT:
    def __init__(self):
```

[↑ Back to docs](helper_py_docs.md)

### `ColBERTConfig`

```
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/...
```

[↑ Back to docs](helper_py_docs.md)

### `Column`

```
        if self.inner_col_txt in schema:
            raise ValueError(f"Column name {self.inner_col_txt} is reserved for internal use.")
        if se...
```

[↑ Back to docs](helper_py_docs.md)

### `ConflictType`

```
        self.infinity_obj = infinity.connect()
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.ConflictType.Ignore)
       ...
```

[↑ Back to docs](helper_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `check`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `checkpoint`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](helper_py_docs.md)

### `chinese`

```
                                             infinity.common.ConflictType.Error)
        # please enable the following statement to use chinese text
 ...
```

[↑ Back to docs](helper_py_docs.md)

### `chunk`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `chunk_overlap`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `chunk_size`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `chunks`

```
        list_bit_tensor_array = []
        chunks = self.text_splitter.create_documents([text_for_colbert])
        text_chunks = [chunk.page_content ...
```

[↑ Back to docs](helper_py_docs.md)

### `ckpt`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](helper_py_docs.md)

### `class`

```

class InfinityHelperForColBERT:
    def __init__(self):
```

[↑ Back to docs](helper_py_docs.md)

### `clear`

```

    # clear the test environment for ColBERT
    def clear_test_env(self):
```

[↑ Back to docs](helper_py_docs.md)

### `clear_test_env`

```
    # clear the test environment for ColBERT
    def clear_test_env(self):
        self.colbert_test_db.drop_table(self.test_table_name)
```

[↑ Back to docs](helper_py_docs.md)

### `colbert`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](helper_py_docs.md)

### `colbert_config`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](helper_py_docs.md)

### `colbert_test_db`

```
        self.infinity_obj = None
        self.colbert_test_db = None
        self.colbert_test_table = None
```

[↑ Back to docs](helper_py_docs.md)

### `colbert_test_table`

```
        self.colbert_test_db = None
        self.colbert_test_table = None

```

[↑ Back to docs](helper_py_docs.md)

### `colbertv2`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](helper_py_docs.md)

### `column`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `columns`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `common`

```
# enable the following import statement to use remote infinity
# from infinity.common import LOCAL_HOST

```

[↑ Back to docs](helper_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `connect`

```
        #import infinity
        self.infinity_obj = infinity.connect()
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.Con...
```

[↑ Back to docs](helper_py_docs.md)

### `continue`

```
                # if torch.count_nonzero(arr) == 0:
                #     continue
                list_v = arr.tolist()
```

[↑ Back to docs](helper_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](helper_py_docs.md)

### `count_nonzero`

```
                    raise ValueError("Dimension error.")
                # if torch.count_nonzero(arr) == 0:
                #     continue
```

[↑ Back to docs](helper_py_docs.md)

### `create`

```

    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for Col...
```

[↑ Back to docs](helper_py_docs.md)

### `create_database`

```
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.ConflictType.Ignore)
        self.colbert_test_db = self.infinity_obj.creat...
```

[↑ Back to docs](helper_py_docs.md)

### `create_documents`

```
        list_bit_tensor_array = []
        chunks = self.text_splitter.create_documents([text_for_colbert])
        text_chunks = [chunk.page_content ...
```

[↑ Back to docs](helper_py_docs.md)

### `create_index`

```
        # NOTICE: the following statement is for english text
        self.colbert_test_table.create_index("test_ft_index",
                          ...
```

[↑ Back to docs](helper_py_docs.md)

### `create_table`

```
        self.colbert_test_db = self.infinity_obj.create_database(self.test_db_name)
        self.colbert_test_table = self.colbert_test_db.create_tabl...
```

[↑ Back to docs](helper_py_docs.md)

### `create_test_env`

```
    # schema: a dictionary of column names and types except the column for text which is reserved for ColBERT
    def create_test_env(self, schema: di...
```

[↑ Back to docs](helper_py_docs.md)


## D

### `Dimension`

```
                if arr.dim() != 1 or arr.size(0) != 128:
                    raise ValueError("Dimension error.")
                # if torch.count_non...
```

[↑ Back to docs](helper_py_docs.md)

### `data`

```
        self.infinity_obj = infinity.connect()
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.ConflictType.Ignore)
       ...
```

[↑ Back to docs](helper_py_docs.md)

### `def`

```
class InfinityHelperForColBERT:
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
```

[↑ Back to docs](helper_py_docs.md)

### `dict`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `dictionary`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `dim`

```
            for arr in tensor:
                if arr.dim() != 1 or arr.size(0) != 128:
                    raise ValueError("Dimension error.")
```

[↑ Back to docs](helper_py_docs.md)

### `disconnect`

```
        self.infinity_obj.drop_database(self.test_db_name)
        self.infinity_obj.disconnect()

```

[↑ Back to docs](helper_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](helper_py_docs.md)

### `drop_database`

```
        self.infinity_obj = infinity.connect()
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.ConflictType.Ignore)
       ...
```

[↑ Back to docs](helper_py_docs.md)

### `drop_table`

```
    def clear_test_env(self):
        self.colbert_test_db.drop_table(self.test_table_name)
        self.infinity_obj.drop_database(self.test_db_name)
```

[↑ Back to docs](helper_py_docs.md)


## E

### `Empty`

```
            if len(list_float_tensor) == 0 or len(list_bit_tensor) == 0:
                raise ValueError("Empty tensor.")
            list_float_tens...
```

[↑ Back to docs](helper_py_docs.md)

### `Error`

```
        if self.inner_col_txt in schema:
            raise ValueError(f"Column name {self.inner_col_txt} is reserved for internal use.")
        if se...
```

[↑ Back to docs](helper_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `element_type`

```
            fusion_params={"field": target_col_name, "query_tensor": query_tensor.numpy(force=True),
                           "element_type": "float...
```

[↑ Back to docs](helper_py_docs.md)

### `else`

```
                list_float_tensor.append(list_v)
                list_bit_tensor.append([1 if x > 0 else 0 for x in list_v])
            if len(list_f...
```

[↑ Back to docs](helper_py_docs.md)

### `enable`

```
# this statement is for local infinity
# enable the following import statement to use remote infinity
# from infinity.common import LOCAL_HOST
```

[↑ Back to docs](helper_py_docs.md)

### `english`

```
        self.colbert_test_table = self.colbert_test_db.create_table(self.test_table_name, schema, infinity.common.ConflictType.Error)
        # NOTICE...
```

[↑ Back to docs](helper_py_docs.md)

### `environment`

```

    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for Col...
```

[↑ Back to docs](helper_py_docs.md)

### `error`

```
                if arr.dim() != 1 or arr.size(0) != 128:
                    raise ValueError("Dimension error.")
                # if torch.count_non...
```

[↑ Back to docs](helper_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `excluding`

```
    # insert data into the test table
    # insert_data: data to insert for a row, excluding the text for ColBERT
    # text_for_colbert: text for Col...
```

[↑ Back to docs](helper_py_docs.md)

### `experiments`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](helper_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)


## F

### `False`

```
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512, chunk_overlap=0, length_function=len,
                                    ...
```

[↑ Back to docs](helper_py_docs.md)

### `FullText`

```
        self.colbert_test_table.create_index("test_ft_index",
                                             infinity.index.IndexInfo(self.inner_col_txt...
```

[↑ Back to docs](helper_py_docs.md)

### `field`

```
            method='match_tensor', topn=final_top_n,
            fusion_params={"field": target_col_name, "query_tensor": query_tensor.numpy(force=Tru...
```

[↑ Back to docs](helper_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `final_top_n`

```

    def query_fusion(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int,
                     target_col_name:...
```

[↑ Back to docs](helper_py_docs.md)

### `first_stage_top_n`

```

    def query_fusion(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int,
                     target_col_name:...
```

[↑ Back to docs](helper_py_docs.md)

### `float`

```
        self.inner_col_txt = None
        self.inner_col_float = None
        self.inner_col_bit = None
```

[↑ Back to docs](helper_py_docs.md)

### `following`

```
# this statement is for local infinity
# enable the following import statement to use remote infinity
# from infinity.common import LOCAL_HOST
```

[↑ Back to docs](helper_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `force`

```
        query_result = self.colbert_test_table.output(output_columns).match_tensor(target_col_name,
                                                  ...
```

[↑ Back to docs](helper_py_docs.md)

### `from`

```

from typing import Union
# NOTICE: please check which infinity you are using, local or remote
```

[↑ Back to docs](helper_py_docs.md)

### `fusion`

```

    def query_fusion(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int,
                     target_col_name:...
```

[↑ Back to docs](helper_py_docs.md)

### `fusion_params`

```
            method='match_tensor', topn=final_top_n,
            fusion_params={"field": target_col_name, "query_tensor": query_tensor.numpy(force=Tru...
```

[↑ Back to docs](helper_py_docs.md)


## G

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)


## H

### `hidden`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)


## I

### `INNER_HIDDEN_ColBERT_TENSOR_ARRAY_BIT`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `Ignore`

```
        self.infinity_obj = infinity.connect()
        self.infinity_obj.drop_database(self.test_db_name, infinity.common.ConflictType.Ignore)
       ...
```

[↑ Back to docs](helper_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `IndexInfo`

```
        self.colbert_test_table.create_index("test_ft_index",
                                             infinity.index.IndexInfo(self.inner_col_txt...
```

[↑ Back to docs](helper_py_docs.md)

### `IndexType`

```
        self.colbert_test_table.create_index("test_ft_index",
                                             infinity.index.IndexInfo(self.inner_col_txt...
```

[↑ Back to docs](helper_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `InfinityHelperForColBERT`

```

class InfinityHelperForColBERT:
    def __init__(self):
```

[↑ Back to docs](helper_py_docs.md)

### `InitParameter`

```
        #                                      index.IndexInfo(self.inner_col_txt, index.IndexType.FullText,
        #                                ...
```

[↑ Back to docs](helper_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `import`

```

from typing import Union
# NOTICE: please check which infinity you are using, local or remote
```

[↑ Back to docs](helper_py_docs.md)

### `index`

```
        # NOTICE: the following statement is for english text
        self.colbert_test_table.create_index("test_ft_index",
                          ...
```

[↑ Back to docs](helper_py_docs.md)

### `infinity`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `infinity_embedded`

```
        # NOTICE: the following statement is for local infinity
        import infinity_embedded as infinity
        # enable the following statement ...
```

[↑ Back to docs](helper_py_docs.md)

### `infinity_obj`

```
        self.inner_col_bit = None
        self.infinity_obj = None
        self.colbert_test_db = None
```

[↑ Back to docs](helper_py_docs.md)

### `infra`

```
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/...
```

[↑ Back to docs](helper_py_docs.md)

### `inner_col_bit`

```
        self.inner_col_float = None
        self.inner_col_bit = None
        self.infinity_obj = None
```

[↑ Back to docs](helper_py_docs.md)

### `inner_col_float`

```
        self.inner_col_txt = None
        self.inner_col_float = None
        self.inner_col_bit = None
```

[↑ Back to docs](helper_py_docs.md)

### `inner_col_txt`

```
        self.test_table_name = None
        self.inner_col_txt = None
        self.inner_col_float = None
```

[↑ Back to docs](helper_py_docs.md)

### `inner_hidden_colbert_tensor_array_bit`

```
        self.inner_col_float = "inner_hidden_colbert_tensor_array_float"
        self.inner_col_bit = "inner_hidden_colbert_tensor_array_bit"
        ...
```

[↑ Back to docs](helper_py_docs.md)

### `inner_hidden_colbert_tensor_array_float`

```
        self.inner_col_txt = "inner_hidden_colbert_text_for_bm25"
        self.inner_col_float = "inner_hidden_colbert_tensor_array_float"
        sel...
```

[↑ Back to docs](helper_py_docs.md)

### `inner_hidden_colbert_text_for_bm25`

```
        self.test_table_name = "colbert_test_table"
        self.inner_col_txt = "inner_hidden_colbert_text_for_bm25"
        self.inner_col_float = "...
```

[↑ Back to docs](helper_py_docs.md)

### `input`

```
        # output: split text_for_colbert into text_chunks
        print(f'split input text into {len(text_chunks)} chunks')
        subtext_tensor = s...
```

[↑ Back to docs](helper_py_docs.md)

### `insert`

```

    # insert data into the test table
    # insert_data: data to insert for a row, excluding the text for ColBERT
```

[↑ Back to docs](helper_py_docs.md)

### `insert_data`

```
    # insert data into the test table
    # insert_data: data to insert for a row, excluding the text for ColBERT
    # text_for_colbert: text for Col...
```

[↑ Back to docs](helper_py_docs.md)

### `int`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](helper_py_docs.md)

### `internal`

```
        if self.inner_col_txt in schema:
            raise ValueError(f"Column name {self.inner_col_txt} is reserved for internal use.")
        if se...
```

[↑ Back to docs](helper_py_docs.md)

### `into`

```

    # insert data into the test table
    # insert_data: data to insert for a row, excluding the text for ColBERT
```

[↑ Back to docs](helper_py_docs.md)

### `is_separator_regex`

```
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512, chunk_overlap=0, length_function=len,
                                    ...
```

[↑ Back to docs](helper_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)

### `LOCAL_HOST`

```
# enable the following import statement to use remote infinity
# from infinity.common import LOCAL_HOST

```

[↑ Back to docs](helper_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `langchain`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](helper_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `len`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `length_function`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](helper_py_docs.md)

### `list`

```
    # text_for_colbert: text for ColBERT
    def insert_data(self, insert_data: dict[str, Union[str, int, float, list[Union[int, float]]]],
          ...
```

[↑ Back to docs](helper_py_docs.md)

### `list_bit_tensor`

```
        list_float_tensor_array = []
        list_bit_tensor_array = []
        chunks = self.text_splitter.create_documents([text_for_colbert])
```

[↑ Back to docs](helper_py_docs.md)

### `list_bit_tensor_array`

```
        list_float_tensor_array = []
        list_bit_tensor_array = []
        chunks = self.text_splitter.create_documents([text_for_colbert])
```

[↑ Back to docs](helper_py_docs.md)

### `list_float_tensor`

```
        insert_data[self.inner_col_txt] = text_for_colbert
        list_float_tensor_array = []
        list_bit_tensor_array = []
```

[↑ Back to docs](helper_py_docs.md)

### `list_float_tensor_array`

```
        insert_data[self.inner_col_txt] = text_for_colbert
        list_float_tensor_array = []
        list_bit_tensor_array = []
```

[↑ Back to docs](helper_py_docs.md)

### `list_v`

```
                #     continue
                list_v = arr.tolist()
                list_float_tensor.append(list_v)
```

[↑ Back to docs](helper_py_docs.md)

### `local`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)


## M

### `match_tensor`

```

    def query_match_tensor(self, query_str: str, output_columns: list[str], top_n: int, target_col_name: str):
        if '_row_id' not in output_col...
```

[↑ Back to docs](helper_py_docs.md)

### `match_text`

```
            output_columns.append('_score')
        query_result = self.colbert_test_table.output(output_columns).match_text(self.inner_col_txt, query...
```

[↑ Back to docs](helper_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `method`

```
                                                                                 first_stage_top_n).fusion(
            method='match_tensor', topn=fi...
```

[↑ Back to docs](helper_py_docs.md)

### `modeling`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](helper_py_docs.md)


## N

### `NOTICE`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `None`

```
                                                            is_separator_regex=False)
        self.test_db_name = None
        self.test_table_name = ...
```

[↑ Back to docs](helper_py_docs.md)

### `name`

```
                                                            is_separator_regex=False)
        self.test_db_name = None
        self.test_table_name = ...
```

[↑ Back to docs](helper_py_docs.md)

### `names`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `numpy`

```
        query_result = self.colbert_test_table.output(output_columns).match_tensor(target_col_name,
                                                  ...
```

[↑ Back to docs](helper_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](helper_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)

### `output`

```
        text_chunks = [chunk.page_content for chunk in chunks]
        # output: split text_for_colbert into text_chunks
        print(f'split input t...
```

[↑ Back to docs](helper_py_docs.md)

### `output_columns`

```

    def query_bm25(self, query_str: str, output_columns: list[str], top_n: int):
        if '_row_id' not in output_columns:
```

[↑ Back to docs](helper_py_docs.md)


## P

### `page_content`

```
        chunks = self.text_splitter.create_documents([text_for_colbert])
        text_chunks = [chunk.page_content for chunk in chunks]
        # outp...
```

[↑ Back to docs](helper_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `please`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `print`

```
        # output: split text_for_colbert into text_chunks
        print(f'split input text into {len(text_chunks)} chunks')
        subtext_tensor = s...
```

[↑ Back to docs](helper_py_docs.md)


## Q

### `query_bit`

```

    def query_bit(self, query_str: str, output_columns: list[str], top_n: int):
        target_col_name = self.inner_col_bit
```

[↑ Back to docs](helper_py_docs.md)

### `query_bm25`

```

    def query_bm25(self, query_str: str, output_columns: list[str], top_n: int):
        if '_row_id' not in output_columns:
```

[↑ Back to docs](helper_py_docs.md)

### `query_float`

```

    def query_float(self, query_str: str, output_columns: list[str], top_n: int):
        target_col_name = self.inner_col_float
```

[↑ Back to docs](helper_py_docs.md)

### `query_fusion`

```

    def query_fusion(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int,
                     target_col_name:...
```

[↑ Back to docs](helper_py_docs.md)

### `query_match_tensor`

```

    def query_match_tensor(self, query_str: str, output_columns: list[str], top_n: int, target_col_name: str):
        if '_row_id' not in output_col...
```

[↑ Back to docs](helper_py_docs.md)

### `query_rerank_bit`

```

    def query_rerank_bit(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int):
        target_col_name = self.i...
```

[↑ Back to docs](helper_py_docs.md)

### `query_rerank_float`

```

    def query_rerank_float(self, query_str: str, output_columns: list[str], final_top_n: int, first_stage_top_n: int):
        target_col_name = self...
```

[↑ Back to docs](helper_py_docs.md)

### `query_result`

```
            output_columns.append('_score')
        query_result = self.colbert_test_table.output(output_columns).match_text(self.inner_col_txt, query...
```

[↑ Back to docs](helper_py_docs.md)

### `query_str`

```

    def query_bm25(self, query_str: str, output_columns: list[str], top_n: int):
        if '_row_id' not in output_columns:
```

[↑ Back to docs](helper_py_docs.md)

### `query_tensor`

```
            output_columns.append('_score')
        query_tensor = self.ckpt.queryFromText([query_str])[0]
        if query_tensor.dim() != 2 or query...
```

[↑ Back to docs](helper_py_docs.md)


## R

### `RecursiveCharacterTextSplitter`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](helper_py_docs.md)

### `raise`

```
        if self.inner_col_txt in schema:
            raise ValueError(f"Column name {self.inner_col_txt} is reserved for internal use.")
        if se...
```

[↑ Back to docs](helper_py_docs.md)

### `remote`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `result`

```
    def show_data(self):
        result = self.colbert_test_table.output(['*']).to_pl()
        print(result)
```

[↑ Back to docs](helper_py_docs.md)

### `return`

```
        print(result)
        return result

```

[↑ Back to docs](helper_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](helper_py_docs.md)

### `root`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](helper_py_docs.md)

### `row`

```
    # insert data into the test table
    # insert_data: data to insert for a row, excluding the text for ColBERT
    # text_for_colbert: text for Col...
```

[↑ Back to docs](helper_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `schema`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `self`

```
class InfinityHelperForColBERT:
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
```

[↑ Back to docs](helper_py_docs.md)

### `show_data`

```

    def show_data(self):
        result = self.colbert_test_table.output(['*']).to_pl()
```

[↑ Back to docs](helper_py_docs.md)

### `size`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](helper_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](helper_py_docs.md)

### `split`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](helper_py_docs.md)

### `statement`

```
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
# enable the following import statement to...
```

[↑ Back to docs](helper_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](helper_py_docs.md)

### `subtext_tensor`

```
        print(f'split input text into {len(text_chunks)} chunks')
        subtext_tensor = self.ckpt.docFromText(text_chunks)
        for tensor in su...
```

[↑ Back to docs](helper_py_docs.md)


## T

### `True`

```
        query_result = self.colbert_test_table.output(output_columns).match_tensor(target_col_name,
                                                  ...
```

[↑ Back to docs](helper_py_docs.md)

### `table`

```
        self.test_db_name = None
        self.test_table_name = None
        self.inner_col_txt = None
```

[↑ Back to docs](helper_py_docs.md)

### `target_col_name`

```

    def query_match_tensor(self, query_str: str, output_columns: list[str], top_n: int, target_col_name: str):
        if '_row_id' not in output_col...
```

[↑ Back to docs](helper_py_docs.md)

### `tensor`

```
        self.inner_col_txt = "inner_hidden_colbert_text_for_bm25"
        self.inner_col_float = "inner_hidden_colbert_tensor_array_float"
        sel...
```

[↑ Back to docs](helper_py_docs.md)

### `tensorarray`

```
        schema[self.inner_col_txt] = {"type": "varchar"}
        schema[self.inner_col_float] = {"type": "tensorarray,128,float"}
        schema[self....
```

[↑ Back to docs](helper_py_docs.md)

### `test`

```
                                                            is_separator_regex=False)
        self.test_db_name = None
        self.test_table_name = ...
```

[↑ Back to docs](helper_py_docs.md)

### `test_db_name`

```
                                                            is_separator_regex=False)
        self.test_db_name = None
        self.test_table_name = ...
```

[↑ Back to docs](helper_py_docs.md)

### `test_ft_index`

```
        # NOTICE: the following statement is for english text
        self.colbert_test_table.create_index("test_ft_index",
                          ...
```

[↑ Back to docs](helper_py_docs.md)

### `test_table_name`

```
        self.test_db_name = None
        self.test_table_name = None
        self.inner_col_txt = None
```

[↑ Back to docs](helper_py_docs.md)

### `text`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](helper_py_docs.md)

### `text_chunks`

```
        chunks = self.text_splitter.create_documents([text_for_colbert])
        text_chunks = [chunk.page_content for chunk in chunks]
        # outp...
```

[↑ Back to docs](helper_py_docs.md)

### `text_for_colbert`

```
    # insert_data: data to insert for a row, excluding the text for ColBERT
    # text_for_colbert: text for ColBERT
    def insert_data(self, insert_...
```

[↑ Back to docs](helper_py_docs.md)

### `text_splitter`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](helper_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `to_pl`

```
    def show_data(self):
        result = self.colbert_test_table.output(['*']).to_pl()
        print(result)
```

[↑ Back to docs](helper_py_docs.md)

### `tolist`

```
                #     continue
                list_v = arr.tolist()
                list_float_tensor.append(list_v)
```

[↑ Back to docs](helper_py_docs.md)

### `top_n`

```

    def query_bm25(self, query_str: str, output_columns: list[str], top_n: int):
        if '_row_id' not in output_columns:
```

[↑ Back to docs](helper_py_docs.md)

### `topn`

```
                                                                                 first_stage_top_n).fusion(
            method='match_tensor', topn=fi...
```

[↑ Back to docs](helper_py_docs.md)

### `torch`

```
                    raise ValueError("Dimension error.")
                # if torch.count_nonzero(arr) == 0:
                #     continue
```

[↑ Back to docs](helper_py_docs.md)

### `two`

```
    def create_test_env(self, schema: dict):
        # append two hidden columns: "INNER_HIDDEN_ColBERT_TENSOR_ARRAY_FLOAT", "INNER_HIDDEN_ColBERT_TEN...
```

[↑ Back to docs](helper_py_docs.md)

### `type`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `types`

```
    # create a test environment for ColBERT
    # schema: a dictionary of column names and types except the column for text which is reserved for ColB...
```

[↑ Back to docs](helper_py_docs.md)

### `typing`

```

from typing import Union
# NOTICE: please check which infinity you are using, local or remote
```

[↑ Back to docs](helper_py_docs.md)


## U

### `Union`

```

from typing import Union
# NOTICE: please check which infinity you are using, local or remote
```

[↑ Back to docs](helper_py_docs.md)

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `using`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)


## V

### `ValueError`

```
        if self.inner_col_txt in schema:
            raise ValueError(f"Column name {self.inner_col_txt} is reserved for internal use.")
        if se...
```

[↑ Back to docs](helper_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](helper_py_docs.md)

### `varchar`

```
            raise ValueError(f"Column name {self.inner_col_bit} is reserved for internal use.")
        schema[self.inner_col_txt] = {"type": "varchar...
```

[↑ Back to docs](helper_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](helper_py_docs.md)

### `which`

```
from typing import Union
# NOTICE: please check which infinity you are using, local or remote
# this statement is for local infinity
```

[↑ Back to docs](helper_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](helper_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](helper_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](helper_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](helper_py_docs.md)


## _

### `__init__`

```
class InfinityHelperForColBERT:
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
```

[↑ Back to docs](helper_py_docs.md)

### `_row_id`

```
    def query_bm25(self, query_str: str, output_columns: list[str], top_n: int):
        if '_row_id' not in output_columns:
            output_column...
```

[↑ Back to docs](helper_py_docs.md)

### `_score`

```
            output_columns.append('_row_id')
        if '_score' not in output_columns:
            output_columns.append('_score')
```

[↑ Back to docs](helper_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
