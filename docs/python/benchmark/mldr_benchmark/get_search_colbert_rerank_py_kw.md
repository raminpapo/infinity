# Keywords Index: get_search_colbert_rerank.py

**Source:** `python/benchmark/mldr_benchmark/get_search_colbert_rerank.py`
**Total Keywords:** 249

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Average`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `append`

```
                    for docid, score in zip(docid_list, score_list):
                        result.append(FakeJScoredDoc(docid, score))
             ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `apply_colbert_rerank`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `apply_func`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `apply_funcs`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `apply_funcs_list`

```

    def rerank_rff_query_func(self, query_targets_list, apply_funcs_list, rerank_target, max_hits: int, rerank_option):
        result_table = self.i...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `bit`

```
    colbert = "colbert"
    colbert_bit = "colbert_bit"

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `bm25`

```
                embedding_file = None
                if query_type != "bm25":
                    embedding_file = os.path.join(save_dir, f"query_emb...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `bool`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `but`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Colbert`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `chain`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `chars`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `check_languages`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `check_query_types`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `class`

```
import time
from dataclasses import dataclass, field
from tqdm import tqdm
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_bit`

```
    colbert = "colbert"
    colbert_bit = "colbert_bit"

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_bit_col`

```
def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'col...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_bit_rerank`

```
        rerank_options.append(RerankOption.colbert)
    if query_args.colbert_bit_rerank:
        rerank_options.append(RerankOption.colbert_bit)
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_col`

```
def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'col...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_file`

```
                        raise ValueError(f"Embedding file {embedding_file} does not exist.")
                colbert_file = os.path.join(save_dir, f"q...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_model`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_rerank`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `colbert_rerank_column_names`

```
def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'col...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `combinations`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `common`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `connect`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## D

### `data`

```
import time
from dataclasses import dataclass, field
from tqdm import tqdm
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `dataclass`

```
import time
from dataclasses import dataclass, field
from tqdm import tqdm
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `dataclasses`

```
import time
from dataclasses import dataclass, field
from tqdm import tqdm
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `decrease`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `def`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `default`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `default_db`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `dense_col`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `docid`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `docid_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `docid_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.rerank_single_query_func(query_type, query_target,
    ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `does`

```
                    if not os.path.exists(embedding_file):
                        raise ValueError(f"Embedding file {embedding_file} does not exist."...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `download`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## E

### `Embedding`

```
                    if not os.path.exists(embedding_file):
                        raise ValueError(f"Embedding file {embedding_file} does not exist."...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `element_type`

```
    return result_table.fusion(method='match_tensor', topn=max_hits,
                               fusion_params={"field": query_column_name, "query_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `embedding_file`

```
            for query_type in query_types:
                embedding_file = None
                if query_type != "bm25":
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `embedding_files_list`

```
                print(f"Start to search for fusion method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir, f"qu...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `enable`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `enabled`

```
    if 'colbert' in query_types and not query_args.with_colbert:
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `exist`

```
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
                    if not os.path.exists(emb...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `exists`

```
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
                    if not os.path.exists(emb...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## F

### `FakeJScoredDoc`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `False`

```
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total numbe...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `field`

```
import time
from dataclasses import dataclass, field
from tqdm import tqdm
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `float`

```
    return result_table.fusion(method='match_tensor', topn=max_hits,
                               fusion_params={"field": query_column_name, "query_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `fp16`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `from`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `from_iterable`

```
def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `fulltext_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `fusion`

```
    query_column_name = colbert_rerank_column_names[rerank_option]
    return result_table.fusion(method='match_tensor', topn=max_hits,
              ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `fusion_params`

```
    return result_table.fusion(method='match_tensor', topn=max_hits,
                               fusion_params={"field": query_column_name, "query_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## G

### `Get`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `get_database`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `get_queries_and_qids`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `get_table`

```
        table_name = self.test_table_name_prefix + language_suffix
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `get_test_table`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## H

### `HfArgumentParser`

```
from mldr_common_tools import query_yields, apply_funcs
from transformers import HfArgumentParser
import infinity
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `help`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `InfinityClientForSearch`

```

class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `import`

```

import os
from itertools import chain, combinations
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `inference`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `infinity`

```
from transformers import HfArgumentParser
import infinity
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `infinity_client`

```
        raise ValueError("No rerank option is enabled.")
    infinity_client = InfinityClientForSearch(query_args.with_colbert)
    for one_rerank_opt...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `infinity_db`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `infinity_obj`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `infinity_table`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `int`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `itertools`

```
import os
from itertools import chain, combinations
import time
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## J

### `jina`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `join`

```
                if query_type != "bm25":
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
    ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `LOCAL_HOST`

```
import infinity
from infinity.common import LOCAL_HOST

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `lang`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `language_suffix`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `languages`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `len`

```
def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `list`

```

def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## M

### `ModelArgs`

```
@dataclass
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `main`

```

    def main(self, languages: list[str], query_types: list[str], model_args: ModelArgs, save_dir: str, rerank_option):
        for lang in languages:
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `match_tensor`

```
    query_column_name = colbert_rerank_column_names[rerank_option]
    return result_table.fusion(method='match_tensor', topn=max_hits,
              ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `max_hits`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `metadata`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `method`

```
    query_column_name = colbert_rerank_column_names[rerank_option]
    return result_table.fusion(method='match_tensor', topn=max_hits,
              ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `methods`

```
            # fusion ops
            print("Start to search for fusion methods.")
            for query_type_comb in powerset_above_2(query_types):
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `mldr_common_tools`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `mldr_test_table_text_dense_sparse_`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `model`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `model_args`

```

    def main(self, languages: list[str], query_types: list[str], model_args: ModelArgs, save_dir: str, rerank_option):
        for lang in languages:
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## N

### `None`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `name`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `next`

```
                for qid in tqdm(qids, total=total_query_num):
                    query_target = next(query_yield)
                    rerank_target =...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `number`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `numpy`

```
from tqdm import tqdm
import numpy as np
import struct
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `one_rerank_option`

```
    infinity_client = InfinityClientForSearch(query_args.with_colbert)
    for one_rerank_option in rerank_options:
        infinity_client.main(langu...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `ops`

```
                return
            # fusion ops
            print("Start to search for fusion methods.")
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `option`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `output`

```
    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infini...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## P

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `path`

```
                if query_type != "bm25":
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
    ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `powerset_above_2`

```

def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `print`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## Q

### `QueryArgs`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `qid`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `qids`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `queries`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_args`

```
    parser = HfArgumentParser([ModelArgs, QueryArgs])
    model_args, query_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_column_name`

```
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'colbert_bit': 'colbert_bit_col'}
    query_column_name = colbert_rerank_column_names[rer...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_embedding_`

```
                if query_type != "bm25":
                    embedding_file = os.path.join(save_dir, f"query_embedding_{lang}_{query_type}.data")
    ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_result_dave_dir`

```
        infinity_client.main(languages=languages, query_types=query_types, model_args=model_args,
                             save_dir=query_args.que...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_target`

```

    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infin...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_targets_list`

```

    def rerank_rff_query_func(self, query_targets_list, apply_funcs_list, rerank_target, max_hits: int, rerank_option):
        result_table = self.i...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_tensor`

```
    return result_table.fusion(method='match_tensor', topn=max_hits,
                               fusion_params={"field": query_column_name, "query_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_type`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_type_comb`

```
            print("Start to search for fusion methods.")
            for query_type_comb in powerset_above_2(query_types):
                query_type_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_type_comb_str`

```
            for query_type_comb in powerset_above_2(query_types):
                query_type_comb_str = '_'.join(query_type_comb)
                prin...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_types`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_yield`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_yields`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `query_yields_list`

```
                colbert_file = os.path.join(save_dir, f"query_embedding_{lang}_colbert.data")
                query_yields_list = [query_yields[query_...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## R

### `RerankOption`

```

class RerankOption:
    colbert = "colbert"
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `raise`

```
                    if not os.path.exists(embedding_file):
                        raise ValueError(f"Embedding file {embedding_file} does not exist."...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `range`

```
def powerset_above_2(s: list):
    return chain.from_iterable(combinations(s, r) for r in range(2, len(s) + 1))

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_option`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_options`

```
        raise ValueError("Colbert query type is enabled but with_colbert is False.")
    rerank_options = []
    if query_args.colbert_rerank:
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_rff_query_func`

```

    def rerank_rff_query_func(self, query_targets_list, apply_funcs_list, rerank_target, max_hits: int, rerank_option):
        result_table = self.i...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_single_query_func`

```

    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infin...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_target`

```

    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infin...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_tensor`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rerank_yield`

```
                query_yield = query_yields[query_type](queries, embedding_file)
                rerank_yield = query_yields['colbert'](queries, colber...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `result`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `result_list`

```
                total_query_num: int = len(qids)
                result_list = []
                for qid in tqdm(qids, total=total_query_num):
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `result_table`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `return`

```
    query_column_name = colbert_rerank_column_names[rerank_option]
    return result_table.fusion(method='match_tensor', topn=max_hits,
              ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `rrf`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='rrf', topn=max_hits)
  ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## S

### `SCORE`

```
        result = result_table.to_pl()
        return result['docid_col'], result['SCORE']

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Save`

```
                save_path = os.path.join(save_dir, f"{lang}_{query_type}_rerank_{rerank_option}.txt")
                print(f"Save search result to: {...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Start`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `save_dir`

```

    def main(self, languages: list[str], query_types: list[str], model_args: ModelArgs, save_dir: str, rerank_option):
        for lang in languages:
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `save_path`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `save_result`

```
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_r...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `score`

```
    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infini...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `score_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.rerank_single_query_func(query_type, query_target,
    ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `search`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `self`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `sparse`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `sparse_col`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `streaming`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `struct`

```
import numpy as np
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `successfully`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `sum`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## T

### `The`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Total`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `True`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `table`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `table_name`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `tensor`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `test_db_name`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `test_table_name_prefix`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `test_table_schema`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `time`

```
from itertools import chain, combinations
import time
from dataclasses import dataclass, field
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `time_end`

```
                                                                           rerank_option=rerank_option)
                    time_end = time.time()
   ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `time_start`

```
                    rerank_target = next(rerank_yield)
                    time_start = time.time()
                    docid_list, score_list = self....
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `to_pl`

```
        result_table = apply_colbert_rerank(result_table, rerank_target, max_hits, rerank_option)
        result = result_table.to_pl()
        return...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `topn`

```
    query_column_name = colbert_rerank_column_names[rerank_option]
    return result_table.fusion(method='match_tensor', topn=max_hits,
              ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `total`

```
                print(f"Start to search for query method: {query_type}")
                total_query_time: float = 0.0
                total_query_num...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `total_query_num`

```
                total_query_time: float = 0.0
                total_query_num: int = len(qids)
                result_list = []
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `total_query_time`

```
                print(f"Start to search for query method: {query_type}")
                total_query_time: float = 0.0
                total_query_num...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `tqdm`

```
from dataclasses import dataclass, field
from tqdm import tqdm
import numpy as np
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `transformers`

```
from mldr_common_tools import query_yields, apply_funcs
from transformers import HfArgumentParser
import infinity
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `txt`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `type`

```
import struct
from mldr_common_tools import QueryArgs, check_languages, check_query_types
from mldr_common_tools import FakeJScoredDoc, get_queries_an...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Use`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## V

### `ValueError`

```
                    if not os.path.exists(embedding_file):
                        raise ValueError(f"Embedding file {embedding_file} does not exist."...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `varchar`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `vector`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `with_colbert`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## Z

### `zip`

```
        result_table = self.infinity_table.output(["docid_col", "_score"])
        for query_target, apply_func in zip(query_targets_list, apply_funcs...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


## _

### `__init__`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `_colbert`

```

def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'co...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `_fusion_`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `_rerank_`

```
def apply_colbert_rerank(result_table, rerank_tensor, max_hits: int, rerank_option):
    colbert_rerank_column_names = {'colbert': 'colbert_col', 'col...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)

### `_score`

```
    def rerank_single_query_func(self, query_type: str, query_target, rerank_target, max_hits: int, rerank_option):
        result_table = self.infini...
```

[↑ Back to docs](get_search_colbert_rerank_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
