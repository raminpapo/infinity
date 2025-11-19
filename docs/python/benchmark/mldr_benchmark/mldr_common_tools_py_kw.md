# Keywords Index: mldr_common_tools.py

**Source:** `python/benchmark/mldr_benchmark/mldr_common_tools.py`
**Total Keywords:** 314

---


## A

### `Available`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `again`

```
        if pos_now >= new_pos or new_pos > total_row_count:
            print("Invalid value. Input again.")
            continue
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `all`

```
        query_types = [query_types]
    if 'all' in query_types:
        return available_query_types
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `alpha`

```
def apply_sparse(table, query_embedding: dict, max_hits: int):
    return table.match_sparse("sparse_col", SparseVector(**query_embedding), "ip", max_...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `and`

```

def get_queries_and_qids(lang: str, streaming: bool = False):
    if streaming:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `append`

```
    for data in dataset:
        qids.append(data['query_id'])
        queries.append(data['query'])
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `apply_bm25`

```

def apply_bm25(table, query_str: str, max_hits: int):
    return table.match_text('fulltext_col', query_str, max_hits)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `apply_colbert`

```

def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `apply_dense`

```

def apply_dense(table, query_embedding, max_hits: int):
    return table.match_dense("dense_col", query_embedding, "float", "ip", max_hits, {"ef": st...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `apply_funcs`

```

apply_funcs = {'bm25': apply_bm25, 'dense': apply_dense, 'sparse': apply_sparse, 'colbert': apply_colbert}

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `apply_sparse`

```

def apply_sparse(table, query_embedding: dict, max_hits: int):
    return table.match_sparse("sparse_col", SparseVector(**query_embedding), "ip", max...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `assert`

```
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                assert dims == len(vec)
                yield list(vec)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `astype`

```
                f.write(struct.pack('<i', dim))
                vec.astype('float32').tofile(f)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `available_languages`

```
        languages = [languages]
    available_languages = ['ar', 'de', 'en', 'es', 'fr', 'hi', 'it', 'ja', 'ko', 'pt', 'ru', 'th', 'zh']
    for lang ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `available_query_types`

```
def check_query_types(query_types):
    available_query_types = ['bm25', 'dense', 'sparse', 'colbert']
    if isinstance(query_types, str):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## B

### `BAAI`

```
        from FlagEmbedding import BGEM3FlagModel
        self.bge_m3 = BGEM3FlagModel("BAAI/bge-m3", use_fp16=use_fp16)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `BGEM3FlagModel`

```

class FakeBGEM3FlagModelColBERTV2:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Begin`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `batch`

```
    max_passage_length: int = field(default=8192, metadata={'help': 'Max passage length.'})
    batch_size: int = field(default=1, metadata={'help': '...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `batch_size`

```
    max_passage_length: int = field(default=8192, metadata={'help': 'Max passage length.'})
    batch_size: int = field(default=1, metadata={'help': '...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `begin_pos`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `beta`

```
def apply_sparse(table, query_embedding: dict, max_hits: int):
    return table.match_sparse("sparse_col", SparseVector(**query_embedding), "ip", max_...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bge`

```
        from FlagEmbedding import BGEM3FlagModel
        self.bge_m3 = BGEM3FlagModel("BAAI/bge-m3", use_fp16=use_fp16)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bge_m3`

```
        from FlagEmbedding import BGEM3FlagModel
        self.bge_m3 = BGEM3FlagModel("BAAI/bge-m3", use_fp16=use_fp16)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bit`

```
    colbert_rerank: bool = field(default=False, metadata={'help': 'Whether to use colbert to rerank.'})
    colbert_bit_rerank: bool = field(default=F...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bm25`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    query_types: str = field(default...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bm25_query_yield`

```

def bm25_query_yield(queries: list[str], embedding_file: str):
    for query in queries:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `bool`

```
    batch_size: int = field(default=1, metadata={'help': 'Inference batch size.'})
    overwrite: bool = field(default=False, metadata={'help': 'Wheth...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `break`

```
            except struct.error:
                break

```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## C

### `Checkpoint`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `ColBERT`

```

class FakeBGEM3FlagModelColBERTV2:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `ColBERTConfig`

```
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `check_languages`

```

def check_languages(languages):
    if isinstance(languages, str):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `check_query_types`

```

def check_query_types(query_types):
    available_query_types = ['bm25', 'dense', 'sparse', 'colbert']
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `checkpoint`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `chunk`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `chunk_overlap`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `chunk_size`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `chunks`

```
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.create_documents([one_text])
  ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `ckpt`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `class`

```
import datasets
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert`

```
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
    languages: str = field(default="en", metadat...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_bit_rerank`

```
    colbert_rerank: bool = field(default=False, metadata={'help': 'Whether to use colbert to rerank.'})
    colbert_bit_rerank: bool = field(default=F...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_col`

```
def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, q...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_config`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_model`

```

def get_colbert_model(model_args):
    if model_args.colbert_model == "BAAI/bge-m3":
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_query_yield`

```

def colbert_query_yield(queries: list[str], embedding_file: str):
    return read_colbert_data_yield(embedding_file)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_rerank`

```
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "nargs": "+"})
    colbert_rerank: bool = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_result`

```
        assert return_colbert_vecs is True and return_dense is False and return_sparse is False
        colbert_result = []
        for one_text in tq...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbert_vecs`

```
    def encode(self, text: list[str], batch_size: int, max_length: int, return_dense: bool, return_sparse: bool,
               return_colbert_vecs: b...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `colbertv2`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `column_name`

```
def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, q...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `common`

```
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `concatenate`

```
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=True)[0].numpy() for chunk in chunks]
            # now concatenate t...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `concatenated`

```
            # now concatenate them together
            concatenated = np.concatenate(subtext_tensor)
            assert concatenated.ndim == 2 and co...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `contains`

```
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
    languages: str = field(default="en", metadat...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `continue`

```
            print("Invalid value. Input again.")
            continue
        result.append((pos_now, new_pos))
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `copy`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `corpus`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `create_documents`

```
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.create_documents([one_text])
  ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## D

### `Dir`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `DownloadConfig`

```
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   download_config=datasets.Downlo...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `data`

```
from tqdm import tqdm
import datasets
from dataclasses import dataclass, field
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dataclass`

```
import datasets
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dataclasses`

```
import datasets
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dataset`

```
from tqdm import tqdm
import datasets
from dataclasses import dataclass, field
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `datasets`

```
from tqdm import tqdm
import datasets
from dataclasses import dataclass, field
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `def`

```
    end_pos: int = field(metadata={'help': 'End position of the corpus to evaluate.'})
    languages: str = field(default="en", metadata={
        'he...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `default`

```
    end_pos: int = field(metadata={'help': 'End position of the corpus to evaluate.'})
    languages: str = field(default="en", metadata={
        'he...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dense`

```
    query_types: str = field(default="bm25",
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "n...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dense_col`

```
def apply_dense(table, query_embedding, max_hits: int):
    return table.match_dense("dense_col", query_embedding, "float", "ip", max_hits, {"ef": str...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dense_query_yield`

```

def dense_query_yield(queries: list[str], embedding_file: str):
    return fvecs_read_yield(embedding_file)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `desc`

```
        colbert_result = []
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.cre...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dict`

```

# return list of dict[int, float]
def read_mldr_sparse_embedding_list_dict(file_path: str):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dim`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dims`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `doc_maxlen`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("jinaai/jina-colbert-v1-en", colbert_config=ColBERTConfig(doc_maxlen=81...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `docid`

```
class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
        self.docid = docid
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `download_config`

```
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   download_config=datasets.Downlo...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `dtype`

```
def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## E

### `Embedding`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `End`

```
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': 'End position of...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `EvalArgs`

```
@dataclass
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `elif`

```
                result.append(one_result)
    elif file_suffix == 'data':
        with open(file_path, 'rb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `else`

```
        dataset = datasets.load_dataset('Shitao/MLDR', lang, split='test', streaming=streaming)
    else:
        dataset = datasets.load_dataset('Shi...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `embedding`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    embedding_save_dir: str = fie...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `embedding_file`

```

def bm25_query_yield(queries: list[str], embedding_file: str):
    for query in queries:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `embedding_save_dir`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    embedding_save_dir: str = fie...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `embeddings`

```
        colbert_result = []
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.cre...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `emvb_threshold_final`

```
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, query_data_type='float',
                              topn=max_hits...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `emvb_threshold_first`

```
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, query_data_type='float',
                              topn=max_hits...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `encode`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `encode_query`

```

    def encode_query(self, text: list[str]):
        colbert_result = []
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `encoder_name`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `end`

```
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': 'End position of...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `end_pos`

```
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': 'End position of...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `error`

```
                yield list(vec)
            except struct.error:
                break
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `evaluate`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `except`

```
                yield list(vec)
            except struct.error:
                break
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `experiments`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `extra_option`

```
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, query_data_type='float',
                              topn=max_hits...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## F

### `Faiss`

```
    output_writer = get_output_writer(result_save_path, OutputFormat(OutputFormat.TREC.value), 'w',
                                      max_hits=max...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `FakeBGEM3FlagModel`

```

class FakeBGEM3FlagModelColBERTV2:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `FakeBGEM3FlagModelColBERTV2`

```

class FakeBGEM3FlagModelColBERTV2:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `FakeBGEM3FlagModelJinaColBERT`

```

class FakeBGEM3FlagModelJinaColBERT:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `FakeJScoredDoc`

```

class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `False`

```
    batch_size: int = field(default=1, metadata={'help': 'Inference batch size.'})
    overwrite: bool = field(default=False, metadata={'help': 'Wheth...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `FlagEmbedding`

```
    def __init__(self, use_fp16: bool):
        from FlagEmbedding import BGEM3FlagModel
        self.bge_m3 = BGEM3FlagModel("BAAI/bge-m3", use_fp16=...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `field`

```
import datasets
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `file`

```
def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `file_path`

```
# return list of dict[int, float]
def read_mldr_sparse_embedding_list_dict(file_path: str):
    result = None
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `file_suffix`

```
    result = None
    file_suffix = file_path.split('.')[-1]
    if file_suffix == 'json':
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `filename`

```

def fvecs_read_yield(filename):
    with open(filename, 'rb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `float`

```
class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
        self.docid = docid
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `float32`

```
def fvecs_read(fname: str):
    return ivecs_read(fname).view('float32')

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `float_array`

```

def get_bit_array(float_array: list[list]):
    return [[1 if x > 0.0 else 0 for x in one_list] for one_list in float_array]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fname`

```

def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `for`

```
    available_languages = ['ar', 'de', 'en', 'es', 'fr', 'hi', 'it', 'ja', 'ko', 'pt', 'ru', 'th', 'zh']
    for lang in languages:
        if lang no...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `format`

```
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
                asse...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fp16`

```
class FakeBGEM3FlagModel:
    def __init__(self, use_fp16: bool):
        from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `from`

```
import numpy as np
from tqdm import tqdm
import datasets
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fromfile`

```
def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fulltext_col`

```
def apply_bm25(table, query_str: str, max_hits: int):
    return table.match_text('fulltext_col', query_str, max_hits)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fvecs_read`

```

def fvecs_read(fname: str):
    return ivecs_read(fname).view('float32')
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `fvecs_read_yield`

```

def fvecs_read_yield(filename):
    with open(filename, 'rb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## G

### `Generating`

```
        colbert_result = []
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.cre...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `get_all_part_begin_ends`

```

def get_all_part_begin_ends(total_row_count: int):
    result = []
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `get_bit_array`

```

def get_bit_array(float_array: list[list]):
    return [[1 if x > 0.0 else 0 for x in one_list] for one_list in float_array]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `get_colbert_model`

```

def get_colbert_model(model_args):
    if model_args.colbert_model == "BAAI/bge-m3":
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `get_output_writer`

```
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `get_queries_and_qids`

```

def get_queries_and_qids(lang: str, streaming: bool = False):
    if streaming:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## H

### `help`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `here`

```
# search_results: List[Tuple[str, List[JScoredDoc]]]
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qi...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `hits`

```
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_out...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## I

### `Inference`

```
    max_passage_length: int = field(default=8192, metadata={'help': 'Max passage length.'})
    batch_size: int = field(default=1, metadata={'help': '...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Input`

```
        if pos_now >= new_pos or new_pos > total_row_count:
            print("Invalid value. Input again.")
            continue
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Invalid`

```
        if pos_now >= new_pos or new_pos > total_row_count:
            print("Invalid value. Input again.")
            continue
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `import`

```
import json
import struct
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `indices`

```

# indices values format
def read_mldr_sparse_embedding(file_path: str):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `infinity`

```
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `infra`

```
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `input`

```
    while pos_now < total_row_count:
        new_pos = int(input("input part end position: "))
        if pos_now >= new_pos or new_pos > total_row_co...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `int`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `int32`

```
def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
    d = a[0]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `is_separator_regex`

```
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512, chunk_overlap=0, length_function=len,
                                    ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `isinstance`

```
def check_languages(languages):
    if isinstance(languages, str):
        languages = [languages]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `items`

```
                one_result = {}
                for p, v in one_dict.items():
                    one_result[int(p)] = v
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `ivecs_read`

```

def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## J

### `JScoredDoc`

```

class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `jina`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("jinaai/jina-colbert-v1-en", colbert_config=ColBERTConfig(doc_maxlen=81...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `jinaai`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("jinaai/jina-colbert-v1-en", colbert_config=ColBERTConfig(doc_maxlen=81...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `json`

```
import json
import struct
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## L

### `Language`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Languages`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `List`

```

# search_results: List[Tuple[str, List[JScoredDoc]]]
# here, JScoredDoc needs .docid, .score
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `lang`

```
    end_pos: int = field(metadata={'help': 'End position of the corpus to evaluate.'})
    languages: str = field(default="en", metadata={
        'he...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `langchain`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `languages`

```
    end_pos: int = field(metadata={'help': 'End position of the corpus to evaluate.'})
    languages: str = field(default="en", metadata={
        'he...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `len`

```
        'help': 'Dir to save embedding. Embedding will be saved to `embedding_save_dir/{encoder_name}/{lang}/`.'})
    max_passage_length: int = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `length`

```
        'help': 'Dir to save embedding. Embedding will be saved to `embedding_save_dir/{encoder_name}/{lang}/`.'})
    max_passage_length: int = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `length_function`

```
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        self.text_splitter = RecursiveCharacterTextSplitter(chunk_size=512,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `list`

```
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_out...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `load`

```

def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `load_corpus`

```

def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `load_dataset`

```
def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   dow...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## M

### `MLDR`

```
def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   dow...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Max`

```
        'help': 'Dir to save embedding. Embedding will be saved to `embedding_save_dir/{encoder_name}/{lang}/`.'})
    max_passage_length: int = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Model`

```

class FakeBGEM3FlagModelColBERTV2:
    def __init__(self):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `maketrans`

```
text_to_replace_with = " " * len(text_to_replace)
query_translation_table = str.maketrans(text_to_replace, text_to_replace_with)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `match_dense`

```
def apply_dense(table, query_embedding, max_hits: int):
    return table.match_dense("dense_col", query_embedding, "float", "ip", max_hits, {"ef": str...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `match_sparse`

```
def apply_sparse(table, query_embedding: dict, max_hits: int):
    return table.match_sparse("sparse_col", SparseVector(**query_embedding), "ip", max_...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `match_tensor`

```
def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, q...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `match_text`

```
def apply_bm25(table, query_str: str, max_hits: int):
    return table.match_text('fulltext_col', query_str, max_hits)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `max_hits`

```
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_out...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `max_length`

```

    def encode(self, text: list[str], batch_size: int, max_length: int, return_dense: bool, return_sparse: bool,
               return_colbert_vecs: ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `max_passage_delimiter`

```
                                      use_max_passage=False,
                                      max_passage_delimiter='#',
                        ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `max_passage_hits`

```
                                      max_passage_delimiter='#',
                                      max_passage_hits=1000)
    with output_writer:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `max_passage_length`

```
        'help': 'Dir to save embedding. Embedding will be saved to `embedding_save_dir/{encoder_name}/{lang}/`.'})
    max_passage_length: int = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `metadata`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `method`

```
    query_types: str = field(default="bm25",
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "n...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `methods`

```
    query_types: str = field(default="bm25",
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "n...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `model_args`

```

def get_colbert_model(model_args):
    if model_args.colbert_model == "BAAI/bge-m3":
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `modeling`

```
    def __init__(self):
        from colbert.modeling.checkpoint import Checkpoint
        from colbert.infra import ColBERTConfig
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `multivec`

```

def save_colbert_list(multivec_embeddings, multivec_save_file: str):
    with open(multivec_save_file, 'wb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `multivec_embeddings`

```

def save_colbert_list(multivec_embeddings, multivec_save_file: str):
    with open(multivec_save_file, 'wb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `multivec_save_file`

```

def save_colbert_list(multivec_embeddings, multivec_save_file: str):
    with open(multivec_save_file, 'wb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## N

### `None`

```
def read_mldr_sparse_embedding_list_dict(file_path: str):
    result = None
    file_suffix = file_path.split('.')[-1]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `nargs`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `ndim`

```
            concatenated = np.concatenate(subtext_tensor)
            assert concatenated.ndim == 2 and concatenated.shape[1] == 128
            colbe...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `needs`

```
# search_results: List[Tuple[str, List[JScoredDoc]]]
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qi...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `new_pos`

```
    while pos_now < total_row_count:
        new_pos = int(input("input part end position: "))
        if pos_now >= new_pos or new_pos > total_row_co...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `not`

```
    for lang in languages:
        if lang not in available_languages:
            raise ValueError(f"Language `{lang}` is not supported. Available la...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `now`

```
    result = []
    pos_now = 0
    while pos_now < total_row_count:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `numpy`

```
import struct
import numpy as np
from tqdm import tqdm
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## O

### `OutputFormat`

```
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_dict`

```
            sparse_json = json.load(f)
            for one_dict in sparse_json:
                one_result = {}
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_list`

```
def get_bit_array(float_array: list[list]):
    return [[1 if x > 0.0 else 0 for x in one_list] for one_list in float_array]

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_multivec`

```
    with open(multivec_save_file, 'wb') as f:
        for one_multivec in tqdm(multivec_embeddings, desc="Saving multivec embeddings"):
            l,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_result`

```
            for one_dict in sparse_json:
                one_result = {}
                for p, v in one_dict.items():
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_tensor`

```
                tensor_len = struct.unpack('<i', f.read(4))[0]
                one_tensor = []
                for i in range(tensor_len):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `one_text`

```
        colbert_result = []
        for one_text in tqdm(text, desc="Generating ColBERT-v2.0 embeddings"):
            chunks = self.text_splitter.cre...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `open`

```
def fvecs_read_yield(filename):
    with open(filename, 'rb') as f:
        while True:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `output_writer`

```
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `overwrite`

```
    batch_size: int = field(default=1, metadata={'help': 'Inference batch size.'})
    overwrite: bool = field(default=False, metadata={'help': 'Wheth...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## P

### `pack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `page_content`

```
            chunks = self.text_splitter.create_documents([one_text])
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `part`

```

def get_all_part_begin_ends(total_row_count: int):
    result = []
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `passage`

```
        'help': 'Dir to save embedding. Embedding will be saved to `embedding_save_dir/{encoder_name}/{lang}/`.'})
    max_passage_length: int = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `pos_now`

```
    result = []
    pos_now = 0
    while pos_now < total_row_count:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `position`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `print`

```
        if pos_now >= new_pos or new_pos > total_row_count:
            print("Invalid value. Input again.")
            continue
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `pyserini`

```
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## Q

### `Query`

```
@dataclass
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `QueryArgs`

```
@dataclass
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `qids`

```

def get_queries_and_qids(lang: str, streaming: bool = False):
    if streaming:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `queries`

```

def get_queries_and_qids(lang: str, streaming: bool = False):
    if streaming:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_data`

```
def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, q...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_data_type`

```
def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, q...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_embedding`

```

def apply_dense(table, query_embedding, max_hits: int):
    return table.match_dense("dense_col", query_embedding, "float", "ip", max_hits, {"ef": st...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_id`

```
    for data in dataset:
        qids.append(data['query_id'])
        queries.append(data['query'])
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_result_dave_dir`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_str`

```

def apply_bm25(table, query_str: str, max_hits: int):
    return table.match_text('fulltext_col', query_str, max_hits)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_tensor`

```

def apply_colbert(table, query_tensor: list[list], max_hits: int):
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_translation_table`

```
text_to_replace_with = " " * len(text_to_replace)
query_translation_table = str.maketrans(text_to_replace, text_to_replace_with)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_type`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    query_types: str = field(default...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_types`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    query_types: str = field(default...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `query_yields`

```

query_yields = {'bm25': bm25_query_yield, 'dense': dense_query_yield, 'sparse': sparse_query_yield,
                'colbert': colbert_query_yield}
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## R

### `RecursiveCharacterTextSplitter`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `raise`

```
        if lang not in available_languages:
            raise ValueError(f"Language `{lang}` is not supported. Available languages: {available_languag...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `range`

```
            total_num = struct.unpack('<i', f.read(4))[0]
            for i in range(total_num):
                ll = struct.unpack('<i', f.read(4))[0...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `read`

```

def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `read_colbert_data_yield`

```

def read_colbert_data_yield(file_path: str):
    with open(file_path, 'rb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `read_mldr_sparse_embedding`

```
# return list of dict[int, float]
def read_mldr_sparse_embedding_list_dict(file_path: str):
    result = None
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `read_mldr_sparse_embedding_list_dict`

```
# return list of dict[int, float]
def read_mldr_sparse_embedding_list_dict(file_path: str):
    result = None
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `read_mldr_sparse_embedding_yield`

```

def read_mldr_sparse_embedding_yield(file_path: str):
    file_suffix = file_path.split('.')[-1]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `rerank`

```
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "nargs": "+"})
    colbert_rerank: bool = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `reshape`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `result`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `result_save_path`

```
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_out...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `results`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `resume_download`

```
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   download_config=datasets.Downlo...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `return`

```
            raise ValueError(f"Language `{lang}` is not supported. Available languages: {available_languages}")
    return languages

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `return_colbert_vecs`

```
    def encode(self, text: list[str], batch_size: int, max_length: int, return_dense: bool, return_sparse: bool,
               return_colbert_vecs: b...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `return_dense`

```

    def encode(self, text: list[str], batch_size: int, max_length: int, return_dense: bool, return_sparse: bool,
               return_colbert_vecs: ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `return_sparse`

```

    def encode(self, text: list[str], batch_size: int, max_length: int, return_dense: bool, return_sparse: bool,
               return_colbert_vecs: ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `root`

```
        from colbert.infra import ColBERTConfig
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiment...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## S

### `Saving`

```
    with open(multivec_save_file, 'wb') as f:
        for one_multivec in tqdm(multivec_embeddings, desc="Saving multivec embeddings"):
            l,...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Shitao`

```
def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   dow...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `SparseVector`

```
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `save`

```
        'help': 'Languages to evaluate. Available languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    embedding_save_dir: str = fie...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `save_colbert_list`

```

def save_colbert_list(multivec_embeddings, multivec_save_file: str):
    with open(multivec_save_file, 'wb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `save_result`

```
# here, JScoredDoc needs .docid, .score
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_out...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `saved`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `score`

```
class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
        self.docid = docid
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `search_results`

```

# search_results: List[Tuple[str, List[JScoredDoc]]]
# here, JScoredDoc needs .docid, .score
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `self`

```
class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
        self.docid = docid
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `shape`

```
    d = a[0]
    return a.reshape(-1, d + 1)[:, 1:].copy()

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `size`

```
    max_passage_length: int = field(default=8192, metadata={'help': 'Max passage length.'})
    batch_size: int = field(default=1, metadata={'help': '...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `sparse`

```
    query_types: str = field(default="bm25",
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "n...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `sparse_col`

```
def apply_sparse(table, query_embedding: dict, max_hits: int):
    return table.match_sparse("sparse_col", SparseVector(**query_embedding), "ip", max_...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `sparse_json`

```
            result = []
            sparse_json = json.load(f)
            for one_dict in sparse_json:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `sparse_query_yield`

```

def sparse_query_yield(queries: list[str], embedding_file: str):
    return read_mldr_sparse_embedding_yield(embedding_file)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `split`

```
def load_corpus(lang: str):
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   dow...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `str`

```
import json
import struct
import numpy as np
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `streaming`

```

def get_queries_and_qids(lang: str, streaming: bool = False):
    if streaming:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `struct`

```
import json
import struct
import numpy as np
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `subtext_tensor`

```
            chunks = self.text_splitter.create_documents([one_text])
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `supported`

```
        if lang not in available_languages:
            raise ValueError(f"Language `{lang}` is not supported. Available languages: {available_languag...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## T

### `TREC`

```
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_output_writer(result_save_path, OutputForma...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `True`

```
    corpus = datasets.load_dataset('Shitao/MLDR', f'corpus-{lang}', split='corpus',
                                   download_config=datasets.Downlo...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `Tuple`

```

# search_results: List[Tuple[str, List[JScoredDoc]]]
# here, JScoredDoc needs .docid, .score
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `table`

```
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
    languages: str = field(default="en", metadat...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `tag`

```
    output_writer = get_output_writer(result_save_path, OutputFormat(OutputFormat.TREC.value), 'w',
                                      max_hits=max...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `tensor_len`

```
            try:
                tensor_len = struct.unpack('<i', f.read(4))[0]
                one_tensor = []
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `test`

```
    if streaming:
        dataset = datasets.load_dataset('Shitao/MLDR', lang, split='test', streaming=streaming)
    else:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `text`

```

text_to_replace = "&|!+-–():\'\"?~^"
text_to_replace_with = " " * len(text_to_replace)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `text_splitter`

```
        self.ckpt = Checkpoint("colbert-ir/colbertv2.0", colbert_config=ColBERTConfig(root="experiments"))
        from langchain.text_splitter import...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `text_tensor`

```
            chunks = self.text_splitter.create_documents([one_text])
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `text_to_replace`

```

text_to_replace = "&|!+-–():\'\"?~^"
text_to_replace_with = " " * len(text_to_replace)
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `text_to_replace_with`

```
text_to_replace = "&|!+-–():\'\"?~^"
text_to_replace_with = " " * len(text_to_replace)
query_translation_table = str.maketrans(text_to_replace, text_t...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `the`

```
class EvalArgs:
    begin_pos: int = field(metadata={'help': 'Begin position of the corpus to evaluate.'})
    end_pos: int = field(metadata={'help': ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `them`

```
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=True)[0].numpy() for chunk in chunks]
            # now concatenate t...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `to_cpu`

```
            chunks = self.text_splitter.create_documents([one_text])
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `tofile`

```
                f.write(struct.pack('<i', dim))
                vec.astype('float32').tofile(f)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `together`

```
            subtext_tensor = [self.ckpt.docFromText([chunk.page_content], to_cpu=True)[0].numpy() for chunk in chunks]
            # now concatenate t...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `topic`

```
    output_writer = get_output_writer(result_save_path, OutputFormat(OutputFormat.TREC.value), 'w',
                                      max_hits=max...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `topics`

```
    output_writer = get_output_writer(result_save_path, OutputFormat(OutputFormat.TREC.value), 'w',
                                      max_hits=max...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `topn`

```
    return table.match_tensor(column_name="colbert_col", query_data=query_tensor, query_data_type='float',
                              topn=max_hits...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `total_num`

```
            result = []
            total_num = struct.unpack('<i', f.read(4))[0]
            for i in range(total_num):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `total_row_count`

```

def get_all_part_begin_ends(total_row_count: int):
    result = []
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `tqdm`

```
import numpy as np
from tqdm import tqdm
import datasets
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `translate`

```
    for query in queries:
        yield query.translate(query_translation_table)

```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `try`

```
        while True:
            try:
                dims = struct.unpack('i', f.read(4))[0]
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `type`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    query_types: str = field(default...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `types`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    query_types: str = field(default...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## U

### `Unsupported`

```
    else:
        raise ValueError(f"Unsupported file: {file_path}")
    return result
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `unpack`

```
            try:
                dims = struct.unpack('i', f.read(4))[0]
                vec = struct.unpack('{}f'.format(dims), f.read(4 * dims))
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `use`

```
                             metadata={'help': 'Query method. Available methods: bm25, dense, sparse', "nargs": "+"})
    colbert_rerank: bool = field...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `use_fp16`

```
class FakeBGEM3FlagModel:
    def __init__(self, use_fp16: bool):
        from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `use_max_passage`

```
                                      max_hits=max_hits, tag='Faiss', topics=qids,
                                      use_max_passage=False,
      ...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## V

### `ValueError`

```
        if lang not in available_languages:
            raise ValueError(f"Language `{lang}` is not supported. Available languages: {available_languag...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `value`

```
def save_result(search_results, result_save_path: str, qids: list, max_hits: int):
    output_writer = get_output_writer(result_save_path, OutputForma...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `values`

```

# indices values format
def read_mldr_sparse_embedding(file_path: str):
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `vec`

```

def ivecs_read(fname: str):
    a = np.fromfile(fname, dtype='int32')
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `view`

```
def fvecs_read(fname: str):
    return ivecs_read(fname).view('float32')

```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## W

### `Whether`

```
    batch_size: int = field(default=1, metadata={'help': 'Inference batch size.'})
    overwrite: bool = field(default=False, metadata={'help': 'Wheth...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `while`

```
    with open(filename, 'rb') as f:
        while True:
            try:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `will`

```
    embedding_save_dir: str = field(default='./corpus-embedding', metadata={
        'help': 'Dir to save embedding. Embedding will be saved to `embed...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `with`

```
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
    languages: str = field(default="en", metadat...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `with_colbert`

```
class QueryArgs:
    with_colbert: bool = field(metadata={'help': 'Whether table contains colbert.'})
    languages: str = field(default="en", metadat...
```

[↑ Back to docs](mldr_common_tools_py_docs.md)

### `write`

```
from dataclasses import dataclass, field
from pyserini.output_writer import get_output_writer, OutputFormat
from infinity.common import SparseVector
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## Y

### `yield`

```

def fvecs_read_yield(filename):
    with open(filename, 'rb') as f:
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


## _

### `__init__`

```
class FakeJScoredDoc:
    def __init__(self, docid: str, score: float):
        self.docid = docid
```

[↑ Back to docs](mldr_common_tools_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
