# Keywords Index: get_search_weighted_sum.py

**Source:** `python/benchmark/mldr_benchmark/get_search_weighted_sum.py`
**Total Keywords:** 196

---


## A

### `ANY`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `All`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Apache`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Average`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `agreed`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `and`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `apache`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `append`

```
                    for docid, score in zip(docid_list, score_list):
                        result.append(FakeJScoredDoc(docid, score))
             ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `applicable`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `apply_func`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `apply_funcs`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `apply_funcs_list`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## B

### `BASIS`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `bit`

```
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            self.test_table_schema["colbert_bit_col"] = {"type": "ten...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `bm25`

```
            print("Start to search for weighted sum.")
            query_type_combs = [['dense', 'sparse'], ['bm25', 'dense', 'sparse']]
            w...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `bool`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## C

### `CONDITIONS`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Copyright`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `chars`

```
            print(f"Total number of queries: {len(qids)}")
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `check_languages`

```
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, sav...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `class`

```

class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `colbert_`

```
        if with_colbert:
            self.test_table_name_prefix += "colbert_"
            self.test_table_schema["colbert_col"] = {"type": "tensor,12...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `colbert_bit_col`

```
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            self.test_table_schema["colbert_bit_col"] = {"type": "ten...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `colbert_col`

```
            self.test_table_name_prefix += "colbert_"
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            sel...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `common`

```
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, sav...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `compliance`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `connect`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `copy`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## D

### `data`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `decrease`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `def`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `default_db`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `dense`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `dense_col`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `distributed`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `docid`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `docid_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `docid_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.weighted_sum_query(query_targets_list, apply_funcs_list...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `download`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## E

### `either`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `embedding_file`

```
                print(f"Start to search for weighted sum method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `embedding_files_list`

```
                print(f"Start to search for weighted sum method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `enable`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `except`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `express`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## F

### `FakeJScoredDoc`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `False`

```
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total numbe...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `file`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `float`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `for`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `from`

```
import time
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `fulltext_col`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `fusion`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='weighted_sum', topn=max...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `fusion_params`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='weighted_sum', topn=max...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## G

### `Get`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `get_database`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `get_queries_and_qids`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `get_table`

```
        table_name = self.test_table_name_prefix + language_suffix
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `get_test_table`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `governing`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## H

### `HfArgumentParser`

```
from mldr_common_tools import query_yields, apply_funcs
from transformers import HfArgumentParser
import infinity
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `https`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## I

### `Inc`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `InfiniFlow`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `InfinityClientForSearch`

```

class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `implied`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `import`

```

import os
import time
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `infinity`

```
from transformers import HfArgumentParser
import infinity
from infinity.common import LOCAL_HOST
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `infinity_client`

```
    languages = check_languages(query_args.languages)
    infinity_client = InfinityClientForSearch(query_args.with_colbert)
    infinity_client.main(...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `infinity_db`

```
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.inf...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `infinity_obj`

```
            self.test_table_schema["colbert_bit_col"] = {"type": "tensor,128,bit"}
        self.infinity_obj = infinity.connect(LOCAL_HOST)
        se...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `infinity_table`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `int`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## J

### `join`

```
            for query_type_comb, weights_str in zip(query_type_combs, weights_strs):
                query_type_comb_str = '_'.join(query_type_comb) +...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## K

### `KIND`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## L

### `LICENSE`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `LOCAL_HOST`

```
import infinity
from infinity.common import LOCAL_HOST

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `License`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Licensed`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `lang`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `language`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `language_suffix`

```

    def get_test_table(self, language_suffix: str):
        table_name = self.test_table_name_prefix + language_suffix
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `languages`

```
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, sav...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `law`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `len`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `licenses`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `limitations`

```
# See the License for the specific language governing permissions and
# limitations under the License.

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `list`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## M

### `main`

```

    def main(self, languages: list[str], save_dir: str):
        for lang in languages:
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `max_hits`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `may`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `method`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='weighted_sum', topn=max...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `mldr_common_tools`

```
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, sav...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `mldr_test_table_text_dense_sparse_`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## N

### `None`

```
        self.infinity_db = self.infinity_obj.get_database(self.test_db_name)
        self.infinity_table = None

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `next`

```
                for query, qid in tqdm(zip(queries, qids), total=total_query_num):
                    query_targets_list = [next(query_yield) for que...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `not`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `number`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## O

### `obtain`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `ops`

```
            print(f"Average query chars: {sum([len(q) for q in queries]) / len(queries)}")
            # weighted sum fusion ops
            print("St...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `org`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `output`

```
    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infin...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## P

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([QueryArgs])
    query_args: QueryArgs = parser.parse_args_into_dataclasses()[0]
    languages = check_languages(query_a...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `parser`

```
if __name__ == "__main__":
    parser = HfArgumentParser([QueryArgs])
    query_args: QueryArgs = parser.parse_args_into_dataclasses()[0]
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `path`

```
                print(f"Start to search for weighted sum method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `permissions`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `print`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## Q

### `QueryArgs`

```
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, sav...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `qid`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `qids`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `queries`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_args`

```
    parser = HfArgumentParser([QueryArgs])
    query_args: QueryArgs = parser.parse_args_into_dataclasses()[0]
    languages = check_languages(query_a...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_embedding_`

```
                print(f"Start to search for weighted sum method: {query_type_comb_str}")
                embedding_files_list = [os.path.join(save_dir...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_result_dave_dir`

```
    infinity_client = InfinityClientForSearch(query_args.with_colbert)
    infinity_client.main(languages=languages, save_dir=query_args.query_result_...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_target`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_targets_list`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_type`

```
            print("Start to search for weighted sum.")
            query_type_combs = [['dense', 'sparse'], ['bm25', 'dense', 'sparse']]
            w...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_type_comb`

```
            print("Start to search for weighted sum.")
            query_type_combs = [['dense', 'sparse'], ['bm25', 'dense', 'sparse']]
            w...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_type_comb_str`

```
            for query_type_comb, weights_str in zip(query_type_combs, weights_strs):
                query_type_comb_str = '_'.join(query_type_comb) +...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_type_combs`

```
            print("Start to search for weighted sum.")
            query_type_combs = [['dense', 'sparse'], ['bm25', 'dense', 'sparse']]
            w...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_yield`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_yields`

```
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_common_tools import query_yields, apply_funcs
from transform...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `query_yields_list`

```
                                        query_type in query_type_comb]
                query_yields_list = [query_yields[query_type](queries, embeddin...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## R

### `required`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `reserved`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `result`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `result_list`

```
                total_query_num: int = len(qids)
                result_list = []
                for query, qid in tqdm(zip(queries, qids), total=tot...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `result_table`

```
    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infin...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `return`

```
        result = result_table.to_pl()
        return result['docid_col'], result['SCORE']

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `rights`

```
# Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## S

### `SCORE`

```
        result = result_table.to_pl()
        return result['docid_col'], result['SCORE']

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Save`

```
                save_path = os.path.join(save_dir, f"{lang}_fusion_{query_type_comb_str}.txt")
                print(f"Save search result to: {save_pa...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `See`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `Start`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `save_dir`

```

    def main(self, languages: list[str], save_dir: str):
        for lang in languages:
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `save_path`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `save_result`

```
from mldr_common_tools import QueryArgs, check_languages
from mldr_common_tools import FakeJScoredDoc, get_queries_and_qids, save_result
from mldr_com...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `score`

```
    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infin...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `score_list`

```
                    time_start = time.time()
                    docid_list, score_list = self.weighted_sum_query(query_targets_list, apply_funcs_list...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `search`

```
        for lang in languages:
            print(f"Start to search for language: {lang}")
            self.get_test_table(lang)
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `self`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `software`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `sparse`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `sparse_col`

```
                                  "dense_col": {"type": "vector,1024,float"},
                                  "sparse_col": {"type": "sparse,250002,...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `specific`

```
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# lim...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `str`

```
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WA...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `streaming`

```
            self.get_test_table(lang)
            # enable streaming to decrease download time
            queries, qids = get_queries_and_qids(lang, ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `successfully`

```
        self.infinity_table = self.infinity_db.get_table(table_name)
        print(f"Get table {table_name} successfully.")

```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `sum`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## T

### `Total`

```
            queries, qids = get_queries_and_qids(lang, False)
            print(f"Total number of queries: {len(qids)}")
            print(f"Average q...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `table`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `table_name`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `tensor`

```
            self.test_table_name_prefix += "colbert_"
            self.test_table_schema["colbert_col"] = {"type": "tensor,128,float"}
            sel...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `test_db_name`

```
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `test_table_name_prefix`

```
        self.test_db_name = "default_db"
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `test_table_schema`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `the`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `this`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `time`

```
import os
import time
from tqdm import tqdm
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `time_end`

```
                                                                     max_hits=1000, weights_str=weights_str)
                    time_end = time.time(...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `time_start`

```
                    query_targets_list = [next(query_yield) for query_yield in query_yields_list]
                    time_start = time.time()
       ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `to_pl`

```
        result_table = result_table.fusion(method='weighted_sum', topn=max_hits, fusion_params={"weights": weights_str})
        result = result_table...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `topn`

```
            result_table = apply_func(result_table, query_target, max_hits)
        result_table = result_table.fusion(method='weighted_sum', topn=max...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `total`

```
                apply_funcs_list = [apply_funcs[query_type] for query_type in query_type_comb]
                total_query_time: float = 0.0
         ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `total_query_num`

```
                total_query_time: float = 0.0
                total_query_num: int = len(qids)
                result_list = []
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `total_query_time`

```
                apply_funcs_list = [apply_funcs[query_type] for query_type in query_type_comb]
                total_query_time: float = 0.0
         ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `tqdm`

```
import time
from tqdm import tqdm
from mldr_common_tools import QueryArgs, check_languages
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `transformers`

```
from mldr_common_tools import query_yields, apply_funcs
from transformers import HfArgumentParser
import infinity
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `txt`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `type`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## U

### `Unless`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `under`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `use`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## V

### `Version`

```
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `varchar`

```
        self.test_table_name_prefix = "mldr_test_table_text_dense_sparse_"
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fullte...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `vector`

```
        self.test_table_schema = {"docid_col": {"type": "varchar"}, "fulltext_col": {"type": "varchar"},
                                  "dense_col"...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## W

### `WARRANTIES`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `WITHOUT`

```
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See t...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weighted`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weighted_sum`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weighted_sum_query`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weights`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weights_str`

```

    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infi...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `weights_strs`

```
            query_type_combs = [['dense', 'sparse'], ['bm25', 'dense', 'sparse']]
            weights_strs = ['0.8,0.2', '0.5,0.35,0.15']
            ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `with`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `with_colbert`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `writing`

```
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `www`

```
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## Y

### `You`

```
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `you`

```
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain ...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## Z

### `zip`

```
        result_table = self.infinity_table.output(["docid_col", "_score"])
        for query_target, apply_func in zip(query_targets_list, apply_funcs...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


## _

### `__init__`

```
class InfinityClientForSearch:
    def __init__(self, with_colbert: bool):
        self.test_db_name = "default_db"
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `_fusion_`

```
                print(f"Average query time: {1000.0 * total_query_time / float(total_query_num)} ms.")
                save_path = os.path.join(save_d...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `_score`

```
    def weighted_sum_query(self, query_targets_list: list, apply_funcs_list: list, max_hits: int, weights_str: str):
        result_table = self.infin...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)

### `_weighted_sum`

```
            for query_type_comb, weights_str in zip(query_type_combs, weights_strs):
                query_type_comb_str = '_'.join(query_type_comb) +...
```

[↑ Back to docs](get_search_weighted_sum_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
