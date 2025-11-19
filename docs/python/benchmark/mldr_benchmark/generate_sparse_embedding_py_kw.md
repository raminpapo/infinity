# Keywords Index: generate_sparse_embedding.py

**Source:** `python/benchmark/mldr_benchmark/generate_sparse_embedding.py`
**Total Keywords:** 94

---


## A

### `already`

```
        if os.path.exists(sparse_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
           ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `and`

```
        sparse_save_file = os.path.join(embedding_save_dir, f'sparse-{eval_args.begin_pos}-{eval_args.end_pos}.json')
        if os.path.exists(sparse...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `append`

```
            one_result[p] = float(v)
        result.append(one_result)
    return result
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## B

### `BAAI`

```
def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
    return model
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `BGEM3FlagModel`

```
import datasets
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `batch_size`

```
--max_passage_length 8192 \
--batch_size 1 \
--fp16 True \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `begin_pos`

```
python generate_sparse_embedding.py \
--begin_pos 0 \
--end_pos 200000 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `bge`

```
def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
    return model
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `bool`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## C

### `check_languages`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `class`

```
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `continue`

```
            print(f'Embedding of {lang} already exists. Skip...')
            continue

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `corpus`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## D

### `Dataset`

```

def generate_sparse(model: BGEM3FlagModel, corpus: datasets.Dataset, max_passage_length: int, batch_size: int,
                    begin_pos: int, en...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `dataclass`

```
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `dataclasses`

```
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `datasets`

```
import json
import datasets
from FlagEmbedding import BGEM3FlagModel
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `def`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `default`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `dump`

```
    with open(sparse_save_file, 'w') as f:
        json.dump(sparse_embeddings, f)

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## E

### `Embedding`

```
import datasets
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `EvalArgs`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `embedding`

```
"""
python generate_sparse_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `embedding_save_dir`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `embeddings`

```

def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `encode`

```
                    begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_lengt...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `end_pos`

```
--begin_pos 0 \
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `eval_args`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `exists`

```
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, 'bge-m3', lang)
        if not os.path.exists(embedding_save_dir):
           ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## F

### `False`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `Finish`

```
    print("==================================================")
    print("Finish generating sparse embeddings with model: BAAI/bge-m3")

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `FlagEmbedding`

```
import datasets
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `field`

```
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `float`

```
        for p, v in one_dict.items():
            one_result[p] = float(v)
        result.append(one_result)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `following`

```

    print('Generate embedding of following languages: ', languages)
    for lang in languages:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `for`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `fp16`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `from`

```
import datasets
from FlagEmbedding import BGEM3FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## G

### `Generate`

```

    print('Generate embedding of following languages: ', languages)
    for lang in languages:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `generate_sparse`

```
"""
python generate_sparse_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `generate_sparse_embedding`

```
"""
python generate_sparse_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `generating`

```
    print("==================================================")
    print("Start generating sparse embedding with model: BAAI/bge-m3")

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `get_model`

```

def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## H

### `HfArgumentParser`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `help`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## I

### `import`

```
"""
import os
import json
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `inference`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `int`

```

def generate_sparse(model: BGEM3FlagModel, corpus: datasets.Dataset, max_passage_length: int, batch_size: int,
                    begin_pos: int, en...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `items`

```
        one_result = {}
        for p, v in one_dict.items():
            one_result[p] = float(v)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## J

### `join`

```
        print("**************************************************")
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, 'bge-m3', ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `json`

```
import os
import json
import datasets
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## L

### `lang`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `languages`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `lexical_weights`

```
                               return_dense=False, return_sparse=True, return_colbert_vecs=False)
    sparse_dict = result_dict['lexical_weights']
   ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `load_corpus`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## M

### `ModelArgs`

```
@dataclass
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `main`

```

def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `makedirs`

```
        if not os.path.exists(embedding_save_dir):
            os.makedirs(embedding_save_dir)
        sparse_save_file = os.path.join(embedding_save_...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `max_length`

```
                    begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_lengt...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `max_passage_length`

```
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
--batch_size 1 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `metadata`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `mldr_common_tools`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `model`

```

def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `model_args`

```

def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## N

### `not`

```
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, 'bge-m3', lang)
        if not os.path.exists(embedding_save_dir):
           ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## O

### `one_dict`

```
    result = []
    for one_dict in sparse_dict:
        one_result = {}
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `one_result`

```
    for one_dict in sparse_dict:
        one_result = {}
        for p, v in one_dict.items():
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `open`

```
def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
        json.dump(sparse_embeddings, f)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `overwrite`

```
        sparse_save_file = os.path.join(embedding_save_dir, f'sparse-{eval_args.begin_pos}-{eval_args.end_pos}.json')
        if os.path.exists(sparse...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## P

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `parser`

```
def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `path`

```
        print("**************************************************")
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, 'bge-m3', ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `print`

```
    model = get_model(model_args=model_args)
    print("==================================================")
    print("Start generating sparse embedd...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `python`

```
"""
python generate_sparse_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## R

### `result`

```
                    begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_lengt...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `result_dict`

```
                    begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_lengt...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `return`

```
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
    return model

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `return_colbert_vecs`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `return_dense`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `return_sparse`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## S

### `Skip`

```
        if os.path.exists(sparse_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
           ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `Start`

```
    print("==================================================")
    print("Start generating sparse embedding with model: BAAI/bge-m3")

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `save_result`

```

def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `sparse`

```
"""
python generate_sparse_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `sparse_dict`

```
                               return_dense=False, return_sparse=True, return_colbert_vecs=False)
    sparse_dict = result_dict['lexical_weights']
   ...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `sparse_embeddings`

```

def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `sparse_save_file`

```

def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `str`

```

def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## T

### `True`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `text`

```
                    begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_lengt...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `transformers`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## U

### `Use`

```
class ModelArgs:
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})

```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)

### `use_fp16`

```
def get_model(model_args: ModelArgs):
    model = BGEM3FlagModel("BAAI/bge-m3", use_fp16=model_args.fp16)
    return model
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


## W

### `with`

```
def save_result(sparse_embeddings, sparse_save_file: str):
    with open(sparse_save_file, 'w') as f:
        json.dump(sparse_embeddings, f)
```

[↑ Back to docs](generate_sparse_embedding_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
