# Keywords Index: insert_data_50000.py

**Source:** `python/benchmark/mldr_benchmark/insert_data_50000.py`
**Total Keywords:** 202

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `analyzer`

```
        if lang == "zh":
            ft_params.append(index.InitParameter("analyzer", "chinese"))
        res = self.infinity_table.create_index("ft_i...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `append`

```
                               "dense_col": insert_dense_data, "sparse_col": SparseVector(**insert_sparse_data)}
                buffer.append(insert_...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `assert`

```
                                               ConflictType.Error)
        assert res.error_code == ErrorCode.OK
        print("Finish creating fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `BMP`

```
        print("Finish creating Hnsw index.")
        print("Start creating BMP index...")
        res = self.infinity_table.create_index("bmp_index", ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `batch_size`

```
        insert_num = total_num
        batch_size = 1024
        print("Start inserting data...")
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `begin`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `begin_idx`

```
        sparse_pair_id_next = 0
        for begin_idx in tqdm(range(0, insert_num, batch_size)):
            end_idx = min(begin_idx + batch_size, ins...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `block_size`

```
                                                                            {
                                                                        ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `bmp_index`

```
        print("Start creating BMP index...")
        res = self.infinity_table.create_index("bmp_index", index.IndexInfo("sparse_col", index.IndexType...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `bp_reorder`

```
        assert res.error_code == ErrorCode.OK
        self.infinity_table.optimize("bmp_index", {"topk": "1000", "bp_reorder": ""})
        print("Fin...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `buffer`

```
            end_idx = min(begin_idx + batch_size, insert_num)
            buffer = []
            for row_pos in range(begin_idx, end_idx):
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `ConflictType`

```
import infinity.index as index
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Create`

```
        self.infinity_table = self.infinity_db.create_table(table_name, self.test_table_schema)
        print("Create table successfully.")

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `chinese`

```
        if lang == "zh":
            ft_params.append(index.InitParameter("analyzer", "chinese"))
        res = self.infinity_table.create_index("ft_i...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `class`

```
# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
    def __init__(self):
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `column`

```

# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `common`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `compress`

```
                                                                                "block_size": "8",
                                                   ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `compress_type`

```
                                                                                "block_size": "8",
                                                   ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `connect`

```
                                  "sparse_col": {"type": "sparse,250002,float,int"}}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `continue`

```
                if int(docid_str.split('-')[-1]) >= 189796:
                    continue
                insert_dict = {"docid_col": docid_str, "fullt...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `corpus`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `corpus_text_list`

```
        docid_list = corpus["docid"]
        corpus_text_list = corpus["text"]
        del corpus
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `create_database`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType....
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `create_index`

```
            ft_params.append(index.InitParameter("analyzer", "chinese"))
        res = self.infinity_table.create_index("ft_index",
                  ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `create_table`

```
        self.infinity_db.drop_table(table_name, ConflictType.Ignore)
        self.infinity_table = self.infinity_db.create_table(table_name, self.test...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `create_test_table`

```

    def create_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `creating`

```
        del corpus_text_list
        print("Start creating fulltext index.")
        ft_params = []
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## D

### `data`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType....
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `def`

```
class InfinityClientForInsert:
    def __init__(self):
        self.test_db_name = "default_db"
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `default_db`

```
    def __init__(self):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `del`

```
        corpus_text_list = corpus["text"]
        del corpus
        print(f"Expect total number of rows: {total_num}")
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense`

```

# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_base_name`

```
                    dense_pair_id_next += 1
                    dense_base_name = f"dense-{dense_pos_part_begin}-{dense_pos_part_end}.fvecs"
         ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_col`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_data`

```
        print("Start inserting data...")
        dense_data = None
        dense_pos_part_end = 0
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_embedding_dir`

```
        print(f"Expect total number of rows: {total_num}")
        dense_embedding_dir = input("Input dense embedding data files dir: ")
        print...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_pair_id_next`

```
        dense_pos_part_end = 0
        dense_pair_id_next = 0
        sparse_data = None
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_part_begin_ends`

```
        print("Input begin and end position pairs of dense embedding data to insert:")
        dense_part_begin_ends = get_all_part_begin_ends(total_n...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_pos_part_begin`

```
                if row_pos == dense_pos_part_end:
                    dense_pos_part_begin, dense_pos_part_end = dense_part_begin_ends[dense_pair_id_n...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dense_pos_part_end`

```
        dense_data = None
        dense_pos_part_end = 0
        dense_pair_id_next = 0
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `dir`

```
        print(f"Expect total number of rows: {total_num}")
        dense_embedding_dir = input("Input dense embedding data files dir: ")
        print...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `docid`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `docid_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `docid_list`

```
        total_num = corpus.num_rows
        docid_list = corpus["docid"]
        corpus_text_list = corpus["text"]
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `docid_str`

```
                    sparse_data = read_mldr_sparse_embedding_yield(os.path.join(sparse_embedding_dir, sparse_base_name))
                docid_str = d...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `drop_table`

```
        table_name = self.test_table_name_prefix + language_suffix
        self.infinity_db.drop_table(table_name, ConflictType.Ignore)
        self.i...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## E

### `Error`

```
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `ErrorCode`

```
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Expect`

```
        del corpus
        print(f"Expect total number of rows: {total_num}")
        dense_embedding_dir = input("Input dense embedding data files di...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `ef_construction`

```
                                                                                 "m": "16",
                                                          ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `embedding`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `encode`

```
                                                                                 "metric": "ip",
                                                     ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `end`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `end_idx`

```
        for begin_idx in tqdm(range(0, insert_num, batch_size)):
            end_idx = min(begin_idx + batch_size, insert_num)
            buffer = []
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `error_code`

```
                                               ConflictType.Error)
        assert res.error_code == ErrorCode.OK
        print("Finish creating fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `errors`

```
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## F

### `Finish`

```
                del buffer
        print("Finish inserting data.")
        del dense_data
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `FullText`

```
        res = self.infinity_table.create_index("ft_index",
                                               index.IndexInfo("fulltext_col", index.IndexT...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `files`

```
        print(f"Expect total number of rows: {total_num}")
        dense_embedding_dir = input("Input dense embedding data files dir: ")
        print...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `float`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `from`

```
import os
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `ft_index`

```
            ft_params.append(index.InitParameter("analyzer", "chinese"))
        res = self.infinity_table.create_index("ft_index",
                  ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `ft_params`

```
        print("Start creating fulltext index.")
        ft_params = []
        if lang == "zh":
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `fulltext`

```

# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `fulltext_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `fvecs`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `fvecs_read_yield`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## G

### `get_all_part_begin_ends`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## H

### `Hnsw`

```
        print("Finish creating fulltext index.")
        print("Start creating Hnsw index...")
        res = self.infinity_table.create_index("hnsw_in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `hnsw_index`

```
        print("Start creating Hnsw index...")
        res = self.infinity_table.create_index("hnsw_index", index.IndexInfo("dense_col", index.IndexTyp...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## I

### `Ignore`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType....
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `IndexInfo`

```
        res = self.infinity_table.create_index("ft_index",
                                               index.IndexInfo("fulltext_col", index.IndexT...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `IndexType`

```
        res = self.infinity_table.create_index("ft_index",
                                               index.IndexInfo("fulltext_col", index.IndexT...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `InfinityClientForInsert`

```
# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
    def __init__(self):
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `InitParameter`

```
        if lang == "zh":
            ft_params.append(index.InitParameter("analyzer", "chinese"))
        res = self.infinity_table.create_index("ft_i...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Input`

```
    def main(self):
        lang = input("Input language to insert: ")
        self.create_test_table(lang)
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `import`

```

import os
from tqdm import tqdm
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `index`

```
import infinity
import infinity.index as index
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `infinity`

```
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import infinity
import infinity...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `infinity_client`

```
if __name__ == "__main__":
    infinity_client = InfinityClientForInsert()
    infinity_client.main()
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `infinity_db`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType....
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `infinity_obj`

```
                                  "sparse_col": {"type": "sparse,250002,float,int"}}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `infinity_table`

```
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType.Ignore)
        self.infinity_table = None

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `input`

```
    def main(self):
        lang = input("Input language to insert: ")
        self.create_test_table(lang)
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `insert`

```
    def main(self):
        lang = input("Input language to insert: ")
        self.create_test_table(lang)
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `insert_dense_data`

```
                docid_str = docid_list[row_pos]
                insert_dense_data = next(dense_data)
                insert_sparse_data = next(sparse_...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `insert_dict`

```
                    continue
                insert_dict = {"docid_col": docid_str, "fulltext_col": corpus_text_list[row_pos],
                       ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `insert_num`

```
        sparse_part_begin_ends = get_all_part_begin_ends(total_num)
        insert_num = total_num
        batch_size = 1024
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `insert_sparse_data`

```
                insert_dense_data = next(dense_data)
                insert_sparse_data = next(sparse_data)
                if int(docid_str.split('-'...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `inserting`

```
        batch_size = 1024
        print("Start inserting data...")
        dense_data = None
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `int`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## J

### `join`

```
                    dense_base_name = f"dense-{dense_pos_part_begin}-{dense_pos_part_end}.fvecs"
                    dense_data = fvecs_read_yield(os....
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `LOCAL_HOST`

```
import infinity.index as index
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `lang`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `language_suffix`

```

    def create_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `len`

```
                buffer.append(insert_dict)
            if len(buffer) > 0:
                self.infinity_table.insert(buffer)
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `load_corpus`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `lvq`

```
                                                                                 "metric": "ip",
                                                     ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## M

### `main`

```

    def main(self):
        lang = input("Input language to insert: ")
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `metric`

```
                                                                                 "ef_construction": "1000",
                                          ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `min`

```
        for begin_idx in tqdm(range(0, insert_num, batch_size)):
            end_idx = min(begin_idx + batch_size, insert_num)
            buffer = []
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `mldr_common_tools`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `mldr_test_table_text_dense_sparse_`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## N

### `None`

```
        self.infinity_db = self.infinity_obj.create_database(self.test_db_name, ConflictType.Ignore)
        self.infinity_table = None

```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `next`

```
        dense_pos_part_end = 0
        dense_pair_id_next = 0
        sparse_data = None
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `num_rows`

```
        corpus = load_corpus(lang)
        total_num = corpus.num_rows
        docid_list = corpus["docid"]
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `number`

```
        del corpus
        print(f"Expect total number of rows: {total_num}")
        dense_embedding_dir = input("Input dense embedding data files di...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `optimize`

```
        assert res.error_code == ErrorCode.OK
        self.infinity_table.optimize("bmp_index", {"topk": "1000", "bp_reorder": ""})
        print("Fin...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## P

### `pairs`

```
        dense_embedding_dir = input("Input dense embedding data files dir: ")
        print("Input begin and end position pairs of dense embedding dat...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `path`

```
                    dense_base_name = f"dense-{dense_pos_part_begin}-{dense_pos_part_end}.fvecs"
                    dense_data = fvecs_read_yield(os....
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `position`

```
        dense_embedding_dir = input("Input dense embedding data files dir: ")
        print("Input begin and end position pairs of dense embedding dat...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `print`

```
        self.infinity_table = self.infinity_db.create_table(table_name, self.test_table_schema)
        print("Create table successfully.")

```

[↑ Back to docs](insert_data_50000_py_docs.md)


## R

### `range`

```
        sparse_pair_id_next = 0
        for begin_idx in tqdm(range(0, insert_num, batch_size)):
            end_idx = min(begin_idx + batch_size, ins...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `read_mldr_sparse_embedding_yield`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `res`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `row_pos`

```
            buffer = []
            for row_pos in range(begin_idx, end_idx):
                if row_pos == dense_pos_part_end:
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `rows`

```
        corpus = load_corpus(lang)
        total_num = corpus.num_rows
        docid_list = corpus["docid"]
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## S

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `SparseVector`

```
import infinity.index as index
from infinity.common import ConflictType, LOCAL_HOST, SparseVector
from infinity.errors import ErrorCode
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `Start`

```
        batch_size = 1024
        print("Start inserting data...")
        dense_data = None
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `self`

```
class InfinityClientForInsert:
    def __init__(self):
        self.test_db_name = "default_db"
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse`

```
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
import in...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_base_name`

```
                    sparse_pair_id_next += 1
                    sparse_base_name = f"sparse-{sparse_pos_part_begin}-{sparse_pos_part_end}.data"
     ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_col`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_data`

```
        dense_pair_id_next = 0
        sparse_data = None
        sparse_pos_part_end = 0
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_embedding_dir`

```
        dense_part_begin_ends = get_all_part_begin_ends(total_num)
        sparse_embedding_dir = input("Input sparse embedding data files dir: ")
   ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_pair_id_next`

```
        sparse_pos_part_end = 0
        sparse_pair_id_next = 0
        for begin_idx in tqdm(range(0, insert_num, batch_size)):
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_part_begin_ends`

```
        print("Input begin and end position pairs of sparse embedding data to insert:")
        sparse_part_begin_ends = get_all_part_begin_ends(total...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_pos_part_begin`

```
                if row_pos == sparse_pos_part_end:
                    sparse_pos_part_begin, sparse_pos_part_end = sparse_part_begin_ends[sparse_pair...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `sparse_pos_part_end`

```
        sparse_data = None
        sparse_pos_part_end = 0
        sparse_pair_id_next = 0
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `split`

```
                insert_sparse_data = next(sparse_data)
                if int(docid_str.split('-')[-1]) >= 189796:
                    continue
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `successfully`

```
        self.infinity_table = self.infinity_db.create_table(table_name, self.test_table_schema)
        print("Create table successfully.")

```

[↑ Back to docs](insert_data_50000_py_docs.md)


## T

### `table`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `table_name`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `test_db_name`

```
    def __init__(self):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `test_table_name_prefix`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `test_table_schema`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `text`

```

# fulltext column, dense embedding column, sparse embedding column
class InfinityClientForInsert:
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `topk`

```
        assert res.error_code == ErrorCode.OK
        self.infinity_table.optimize("bmp_index", {"topk": "1000", "bp_reorder": ""})
        print("Fin...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `total`

```
        corpus = load_corpus(lang)
        total_num = corpus.num_rows
        docid_list = corpus["docid"]
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `total_num`

```
        corpus = load_corpus(lang)
        total_num = corpus.num_rows
        docid_list = corpus["docid"]
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `tqdm`

```
import os
from tqdm import tqdm
from mldr_common_tools import load_corpus, fvecs_read_yield, read_mldr_sparse_embedding_yield, get_all_part_begin_ends
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `type`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `varchar`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `vector`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](insert_data_50000_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](insert_data_50000_py_docs.md)


## _

### `__init__`

```
class InfinityClientForInsert:
    def __init__(self):
        self.test_db_name = "default_db"
```

[↑ Back to docs](insert_data_50000_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
