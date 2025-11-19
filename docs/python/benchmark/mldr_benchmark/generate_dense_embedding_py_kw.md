# Keywords Index: generate_dense_embedding.py

**Source:** `python/benchmark/mldr_benchmark/generate_dense_embedding.py`
**Total Keywords:** 108

---


## A

### `Avaliable`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `already`

```
        if os.path.exists(dense_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
            ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `and`

```
        dense_save_file = os.path.join(embedding_save_dir, f'dense-{eval_args.begin_pos}-{eval_args.end_pos}.fvecs')
        if os.path.exists(dense_s...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `astype`

```
                                           max_length=max_passage_length)
    dense_embeddings = dense_embeddings.astype(np.float32)
    return dense_...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## B

### `BAAI`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `basename`

```
    encoder = model_args.encoder
    if os.path.basename(encoder).startswith('checkpoint-'):
        encoder = os.path.dirname(encoder) + '_' + os.pat...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `batch_size`

```
--max_passage_length 8192 \
--batch_size 1 \
--fp16 True \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `begin_pos`

```
python generate_dense_embedding.py \
--begin_pos 0 \
--end_pos 200000 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `bge`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `bool`

```
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, metadata={'help': '...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## C

### `check_languages`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `checkpoint`

```
    encoder = model_args.encoder
    if os.path.basename(encoder).startswith('checkpoint-'):
        encoder = os.path.dirname(encoder) + '_' + os.pat...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `class`

```
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `cls`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `continue`

```
            print(f'Embedding of {lang} already exists. Skip...')
            continue

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `corpus`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## D

### `Dataset`

```

def generate_dense(model: FlagModel, corpus: datasets.Dataset, max_passage_length: int, batch_size: int, begin_pos: int,
                   end_pos: ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dataclass`

```
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dataclasses`

```
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `datasets`

```
import struct
import datasets
import numpy as np
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `def`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `default`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dense`

```
"""
python generate_dense_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dense_embeddings`

```
                   end_pos: int):
    dense_embeddings = model.encode_corpus(corpus["text"][begin_pos: end_pos], batch_size=batch_size,
              ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dense_save_file`

```

def save_result(dense_embeddings, dense_save_file: str):
    with open(dense_save_file, 'wb') as f:
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `desc`

```
    with open(dense_save_file, 'wb') as f:
        for one_dense in tqdm(dense_embeddings, desc="Saving dense embeddings"):
            dim = one_dens...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dim`

```
        for one_dense in tqdm(dense_embeddings, desc="Saving dense embeddings"):
            dim = one_dense.shape[-1]
            f.write(struct.pack...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `dirname`

```
    if os.path.basename(encoder).startswith('checkpoint-'):
        encoder = os.path.dirname(encoder) + '_' + os.path.basename(encoder)

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## E

### `Embedding`

```
from tqdm import tqdm
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `EvalArgs`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `embedding`

```
"""
python generate_dense_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `embedding_save_dir`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `embeddings`

```
    pooling_method: str = field(default='cls', metadata={'help': "Pooling method. Avaliable methods: 'cls', 'mean'"})
    normalize_embeddings: bool =...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `encode_corpus`

```
                   end_pos: int):
    dense_embeddings = model.encode_corpus(corpus["text"][begin_pos: end_pos], batch_size=batch_size,
              ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `encoder`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `end_pos`

```
--begin_pos 0 \
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `eval_args`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `exists`

```
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, os.path.basename(encoder), lang)
        if not os.path.exists(embedding_save_...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## F

### `Finish`

```
    print("==================================================")
    print("Finish generating embeddings with model:")
    print(model_args.encoder)
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `FlagEmbedding`

```
from tqdm import tqdm
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `FlagModel`

```
from tqdm import tqdm
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `field`

```
from FlagEmbedding import FlagModel
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `float32`

```
                                           max_length=max_passage_length)
    dense_embeddings = dense_embeddings.astype(np.float32)
    return dense_...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `following`

```

    print('Generate embedding of following languages: ', languages)
    for lang in languages:
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `for`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `fp16`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `from`

```
import numpy as np
from tqdm import tqdm
from FlagEmbedding import FlagModel
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `fvecs`

```
            os.makedirs(embedding_save_dir)
        dense_save_file = os.path.join(embedding_save_dir, f'dense-{eval_args.begin_pos}-{eval_args.end_po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## G

### `Generate`

```

    print('Generate embedding of following languages: ', languages)
    for lang in languages:
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `generate_dense`

```
"""
python generate_dense_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `generate_dense_embedding`

```
"""
python generate_dense_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `generating`

```
    print("==================================================")
    print("Start generating embedding with model:")
    print(model_args.encoder)
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `get_model`

```

def get_model(model_args: ModelArgs):
    model = FlagModel(model_args.encoder, pooling_method=model_args.pooling_method,
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## H

### `HfArgumentParser`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `help`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## I

### `import`

```
"""
import os
import struct
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `inference`

```
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, metadata={'help': '...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `int`

```

def generate_dense(model: FlagModel, corpus: datasets.Dataset, max_passage_length: int, batch_size: int, begin_pos: int,
                   end_pos: ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## J

### `join`

```
        print("**************************************************")
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, os.path.ba...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## L

### `lang`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `languages`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `load_corpus`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## M

### `ModelArgs`

```
@dataclass
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `main`

```

def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `makedirs`

```
        if not os.path.exists(embedding_save_dir):
            os.makedirs(embedding_save_dir)
        dense_save_file = os.path.join(embedding_save_d...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `max_length`

```
    dense_embeddings = model.encode_corpus(corpus["text"][begin_pos: end_pos], batch_size=batch_size,
                                           max_l...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `max_passage_length`

```
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
--batch_size 1 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `mean`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `metadata`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `method`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `methods`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `mldr_common_tools`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `model`

```

def get_model(model_args: ModelArgs):
    model = FlagModel(model_args.encoder, pooling_method=model_args.pooling_method,
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `model_args`

```

def get_model(model_args: ModelArgs):
    model = FlagModel(model_args.encoder, pooling_method=model_args.pooling_method,
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## N

### `Name`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `Normalize`

```
    pooling_method: str = field(default='cls', metadata={'help': "Pooling method. Avaliable methods: 'cls', 'mean'"})
    normalize_embeddings: bool =...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `normalize_embeddings`

```
    pooling_method: str = field(default='cls', metadata={'help': "Pooling method. Avaliable methods: 'cls', 'mean'"})
    normalize_embeddings: bool =...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `not`

```
    pooling_method: str = field(default='cls', metadata={'help': "Pooling method. Avaliable methods: 'cls', 'mean'"})
    normalize_embeddings: bool =...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `numpy`

```
import datasets
import numpy as np
from tqdm import tqdm
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## O

### `one_dense`

```
    with open(dense_save_file, 'wb') as f:
        for one_dense in tqdm(dense_embeddings, desc="Saving dense embeddings"):
            dim = one_dens...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `open`

```
def save_result(dense_embeddings, dense_save_file: str):
    with open(dense_save_file, 'wb') as f:
        for one_dense in tqdm(dense_embeddings, de...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `overwrite`

```
        dense_save_file = os.path.join(embedding_save_dir, f'dense-{eval_args.begin_pos}-{eval_args.end_pos}.fvecs')
        if os.path.exists(dense_s...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## P

### `Pooling`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `pack`

```
            dim = one_dense.shape[-1]
            f.write(struct.pack('<i', dim))
            one_dense.astype('float32').tofile(f)
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `parser`

```
def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `path`

```
class ModelArgs:
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, me...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `pooling_method`

```
    fp16: bool = field(default=True, metadata={'help': 'Use fp16 in inference?'})
    pooling_method: str = field(default='cls', metadata={'help': "Po...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `print`

```

    print("==================================================")
    print("Start generating embedding with model:")
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `python`

```
"""
python generate_dense_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## R

### `return`

```
                      normalize_embeddings=model_args.normalize_embeddings, use_fp16=model_args.fp16)
    return model

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## S

### `Saving`

```
    with open(dense_save_file, 'wb') as f:
        for one_dense in tqdm(dense_embeddings, desc="Saving dense embeddings"):
            dim = one_dens...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `Skip`

```
        if os.path.exists(dense_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
            ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `Start`

```
    print("==================================================")
    print("Start generating embedding with model:")
    print(model_args.encoder)
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `save_result`

```

def save_result(dense_embeddings, dense_save_file: str):
    with open(dense_save_file, 'wb') as f:
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `shape`

```
        for one_dense in tqdm(dense_embeddings, desc="Saving dense embeddings"):
            dim = one_dense.shape[-1]
            f.write(struct.pack...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `startswith`

```
    encoder = model_args.encoder
    if os.path.basename(encoder).startswith('checkpoint-'):
        encoder = os.path.dirname(encoder) + '_' + os.pat...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `str`

```
import os
import struct
import datasets
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `struct`

```
import os
import struct
import datasets
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## T

### `True`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `text`

```
                   end_pos: int):
    dense_embeddings = model.encode_corpus(corpus["text"][begin_pos: end_pos], batch_size=batch_size,
              ...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `tofile`

```
            f.write(struct.pack('<i', dim))
            one_dense.astype('float32').tofile(f)

```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `tqdm`

```
import numpy as np
from tqdm import tqdm
from FlagEmbedding import FlagModel
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `transformers`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## U

### `Use`

```
    encoder: str = field(default="BAAI/bge-m3", metadata={'help': 'Name or path of encoder'})
    fp16: bool = field(default=True, metadata={'help': '...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `use_fp16`

```
    model = FlagModel(model_args.encoder, pooling_method=model_args.pooling_method,
                      normalize_embeddings=model_args.normalize_em...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


## W

### `with`

```
def save_result(dense_embeddings, dense_save_file: str):
    with open(dense_save_file, 'wb') as f:
        for one_dense in tqdm(dense_embeddings, de...
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)

### `write`

```
            dim = one_dense.shape[-1]
            f.write(struct.pack('<i', dim))
            one_dense.astype('float32').tofile(f)
```

[↑ Back to docs](generate_dense_embedding_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
