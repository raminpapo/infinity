# Keywords Index: get_search_rrf.py

**Source:** `python/benchmark/mldr_benchmark/get_search_rrf.py`
**Total Keywords:** 265

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Average`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `append`

```
            for p, v in one_dict.items():
                tmp_list.append((int(p), float(v)))
            tmp_list.sort()
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `apply_func`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `apply_funcs`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `apply_funcs_list`

```

    def fusion_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int):
        result_table = self.infinity_table.output(["doci...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `assert`

```
    query_embedding = query_embedding['dense_vecs'].astype(np.float32)
    assert len(query_embedding.shape) == 2
    assert query_embedding.shape[0] ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `astype`

```
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False)
    query_embedding = query_embedding['...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## B

### `BAAI`

```
def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `BGEM3FlagModel`

```
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
from tqdm import tqdm
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `bge`

```

def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `bit`

```
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            self.test_table_schema["colbert_bit_col"] = {"type": "ten...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `bm25`

```

single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `bool`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `but`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Colbert`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `chain`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `chars`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `check_languages`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `check_query_types`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `class`

```
import time
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert_`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert_bit_col`

```
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            self.test_table_schema["colbert_bit_col"] = {"type": "ten...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert_col`

```
            self.test_table_name_prefix += "colbert_"
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            sel...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert_model`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `colbert_vecs`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `combinations`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `common`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `common_single_query_func`

```

    def common_single_query_func(self, query_type: str, query_target, max_hits: int):
        str_params = single_query_func_params[query_type]
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `connect`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## D

### `data`

```
import time
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `dataclass`

```
import time
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `dataclasses`

```
import time
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `decrease`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `def`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `default`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `default_db`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `dense`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `dense_col`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `dense_vecs`

```
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False)
    query_embedding = query_embedding['...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `docid`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `docid_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `docid_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.common_single_query_func(query_type, query_target, max_...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `download`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## E

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `embedding`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `embedding_file`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `embedding_files_list`

```
                print(f"Start to search for fusion method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir, f"qu...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `enable`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `enabled`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `encode`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `encode_query`

```
    model = get_colbert_model(model_args)
    query_embedding = model.encode_query(queries)
    query_embedding = query_embedding['colbert_vecs']
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `exists`

```
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
                    if not os.path.exists(emb...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## F

### `FakeJScoredDoc`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `False`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `FlagEmbedding`

```
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
from tqdm import tqdm
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `field`

```
import time
from dataclasses import dataclass, field
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `float`

```
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False)
    query_embedding = query_embedding['...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `float32`

```
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False)
    query_embedding = query_embedding['...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `fp16`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `from`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `from_iterable`

```
def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `fulltext_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `fusion`

```

    def fusion_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int):
        result_table = self.infinity_table.output(["doci...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `fusion_query`

```

    def fusion_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int):
        result_table = self.infinity_table.output(["doci...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## G

### `Get`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_bge_m3_model`

```

def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_colbert_model`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_database`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_queries_and_qids`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_table`

```
        table_name = self.test_table_name_prefix + language_suffix
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `get_test_table`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## H

### `HfArgumentParser`

```
from mldr_common_tools import query_yields, apply_funcs, get_colbert_model, save_colbert_list
from transformers import HfArgumentParser
import infinit...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `help`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `InfinityClientForSearch`

```

class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `import`

```

import os
from itertools import chain, combinations
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `inference`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `infinity`

```
from transformers import HfArgumentParser
import infinity
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `infinity_client`

```
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
    infinity_client = InfinityClientForSearch(query_args.with_col...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `infinity_db`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `infinity_obj`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `infinity_table`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None
        self.prepare_embedding_funcs =...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `int`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `items`

```
            tmp_list = []
            for p, v in one_dict.items():
                tmp_list.append((int(p), float(v)))
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `itertools`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## J

### `jina`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `join`

```
                if query_type in self.prepare_embedding_funcs:
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{q...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `LOCAL_HOST`

```
import infinity
from infinity.common import LOCAL_HOST

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `lang`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `language_suffix`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `languages`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `len`

```
    query_embedding = query_embedding['dense_vecs'].astype(np.float32)
    assert len(query_embedding.shape) == 2
    assert query_embedding.shape[0] ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `lexical_weights`

```
    query_embedding = model.encode(queries, return_dense=False, return_sparse=True, return_colbert_vecs=False)
    query_embedding = query_embedding['...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `list`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## M

### `ModelArgs`

```
@dataclass
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `main`

```

    def main(self, languages: list[str], query_types: list[str], model_args: ModelArgs, save_dir: str):
        for lang in languages:
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `max_hits`

```

    def common_single_query_func(self, query_type: str, query_target, max_hits: int):
        str_params = single_query_func_params[query_type]
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `metadata`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `method`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='rrf', topn=max_hits)
  ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `methods`

```
            # fusion ops
            print("Start to search for fusion methods.")
            for query_type_comb in powerset_above_2(query_types):
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `mldr_common_tools`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `mldr_test_table_text_dense_sparse_`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `model`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `model_args`

```

def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## N

### `None`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None
        self.prepare_embedding_funcs =...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `name`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `next`

```
                for query, qid in tqdm(zip(queries, qids), total=total_query_num):
                    query_target = next(query_yield)
              ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `number`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `numpy`

```
from tqdm import tqdm
import numpy as np
import struct
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `one_dict`

```
        f.write(struct.pack('i', len(query_embedding)))
        for one_dict in query_embedding:
            tmp_list = []
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `open`

```
    assert query_embedding.shape[1] == 1024
    with open(embedding_file, 'wb') as f:
        for single_embedding in query_embedding:
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `ops`

```
                return
            # fusion ops
            print("Start to search for fusion methods.")
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `output`

```
        str_params = single_query_func_params[query_type]
        result_table = self.infinity_table.output(["docid_col", str_params[0]])
        resu...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## P

### `pack`

```
            assert len(single_embedding) == 1024
            f.write(struct.pack('i', 1024))
            single_embedding.tofile(f)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `path`

```
                if query_type in self.prepare_embedding_funcs:
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{q...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `powerset_above_2`

```

def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `prepare`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `prepare_colbert_embedding`

```

def prepare_colbert_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_colbert_model(model_a...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `prepare_dense_embedding`

```

def prepare_dense_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_args...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `prepare_embedding_funcs`

```
        self.infinity_table = None
        self.prepare_embedding_funcs = {'dense': prepare_dense_embedding, 'sparse': prepare_sparse_embedding,
     ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `prepare_sparse_embedding`

```

def prepare_sparse_embedding(embedding_file: str, model_args: ModelArgs, queries: list[str], qids: list[int]):
    model = get_bge_m3_model(model_arg...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `print`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_rrf_py_docs.md)


## Q

### `QueryArgs`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `qid`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `qids`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `queries`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_args`

```
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_embedding`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_embedding_`

```
                if query_type in self.prepare_embedding_funcs:
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{q...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_result_dave_dir`

```
    infinity_client.main(languages=languages, query_types=query_types, model_args=model_args,
                         save_dir=query_args.query_resul...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_target`

```

    def common_single_query_func(self, query_type: str, query_target, max_hits: int):
        str_params = single_query_func_params[query_type]
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_targets_list`

```

    def fusion_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int):
        result_table = self.infinity_table.output(["doci...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_type`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_type_comb`

```
            print("Start to search for fusion methods.")
            for query_type_comb in powerset_above_2(query_types):
                query_type_...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_type_comb_str`

```
            for query_type_comb in powerset_above_2(query_types):
                query_type_comb_str = '_'.join(query_type_comb)
                prin...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_types`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_yield`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_yields`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `query_yields_list`

```
                                        query_type in query_type_comb]
                query_yields_list = [query_yields[query_type](queries, embeddin...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## R

### `raise`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `range`

```
def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `result`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `result_list`

```
                total_query_num: int = len(qids)
                result_list = []
                for query, qid in tqdm(zip(queries, qids), total=tot...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `result_table`

```
        str_params = single_query_func_params[query_type]
        result_table = self.infinity_table.output(["docid_col", str_params[0]])
        resu...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `return`

```
def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `return_colbert_vecs`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `return_dense`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `return_sparse`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `rrf`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='rrf', topn=max_hits)
  ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## S

### `SCORE`

```

single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `SIMILARITY`

```
single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILAR...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Save`

```
                save_path = os.path.join(save_dir, f"{lang}_{query_type}.txt")
                print(f"Save search result to: {save_path}")
          ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Start`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `save_colbert_list`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs, get_colbert_m...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `save_dir`

```

    def main(self, languages: list[str], query_types: list[str], model_args: ModelArgs, save_dir: str):
        for lang in languages:
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `save_path`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `save_result`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `score`

```

single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `score_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.common_single_query_func(query_type, query_target, max_...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `search`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `self`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `shape`

```
    query_embedding = query_embedding['dense_vecs'].astype(np.float32)
    assert len(query_embedding.shape) == 2
    assert query_embedding.shape[0] ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `single_embedding`

```
    with open(embedding_file, 'wb') as f:
        for single_embedding in query_embedding:
            assert len(single_embedding) == 1024
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `single_query_func_params`

```

single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `sort`

```
                tmp_list.append((int(p), float(v)))
            tmp_list.sort()
            f.write(struct.pack('i', len(tmp_list)))
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `sparse`

```
    model = get_bge_m3_model(model_args)
    query_embedding = model.encode(queries, return_dense=True, return_sparse=False, return_colbert_vecs=False...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `sparse_col`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `str_params`

```
    def common_single_query_func(self, query_type: str, query_target, max_hits: int):
        str_params = single_query_func_params[query_type]
      ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `streaming`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `struct`

```
import numpy as np
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `successfully`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `sum`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## T

### `The`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Total`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `True`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `table`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `table_name`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `tensor`

```
            self.test_table_name_prefix += "colbert_"
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            sel...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `test_db_name`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `test_table_name_prefix`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `test_table_schema`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `time`

```
from itertools import chain, combinations
import time
from dataclasses import dataclass, field
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `time_end`

```
                    docid_list, score_list = self.common_single_query_func(query_type, query_target, max_hits=1000)
                    time_end = tim...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `time_start`

```
                    query_target = next(query_yield)
                    time_start = time.time()
                    docid_list, score_list = self.co...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `tmp_list`

```
        for one_dict in query_embedding:
            tmp_list = []
            for p, v in one_dict.items():
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `to_pl`

```
        result_table = apply_funcs[query_type](result_table, query_target, max_hits)
        result = result_table.to_pl()
        return result['doci...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `tofile`

```
            f.write(struct.pack('i', 1024))
            single_embedding.tofile(f)
    return
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `topn`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='rrf', topn=max_hits)
  ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `total`

```
                print(f"Start to search for query method: {query_type}")
                total_query_time: float = 0.0
                total_query_num...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `total_query_num`

```
                total_query_time: float = 0.0
                total_query_num: int = len(qids)
                result_list = []
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `total_query_time`

```
                print(f"Start to search for query method: {query_type}")
                total_query_time: float = 0.0
                total_query_num...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `tqdm`

```
from FlagEmbedding import BGEM3FlagModel
from tqdm import tqdm
import numpy as np
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `transformers`

```
from mldr_common_tools import query_yields, apply_funcs, get_colbert_model, save_colbert_list
from transformers import HfArgumentParser
import infinit...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `txt`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `type`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Use`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `use_fp16`

```
def get_bge_m3_model(model_args: ModelArgs):
    return BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)

```

[↑ Back to docs](get_search_rrf_py_docs.md)


## V

### `ValueError`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `varchar`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `vector`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `with_colbert`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `write`

```
            assert len(single_embedding) == 1024
            f.write(struct.pack('i', 1024))
            single_embedding.tofile(f)
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## Z

### `zip`

```
        result_table = self.infinity_table.output(["docid_col", "_score"])
        for query_target, apply_func in zip(query_targets_list, apply_funcs...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


## _

### `__init__`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `_fusion_`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `_score`

```

single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILA...
```

[↑ Back to docs](get_search_rrf_py_docs.md)

### `_similarity`

```
single_query_func_params = {'colbert': ('_score', 'SCORE'), 'bm25': ('_score', 'SCORE'),
                            'dense': ('_similarity', 'SIMILAR...
```

[↑ Back to docs](get_search_rrf_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
