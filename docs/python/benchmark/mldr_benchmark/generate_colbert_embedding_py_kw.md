# Keywords Index: generate_colbert_embedding.py

**Source:** `python/benchmark/mldr_benchmark/generate_colbert_embedding.py`
**Total Keywords:** 103

---


## A

### `already`

```
        if os.path.exists(colbert_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
          ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `and`

```
        colbert_save_file = os.path.join(embedding_save_dir, f'colbert-{eval_args.begin_pos}-{eval_args.end_pos}.data')
        if os.path.exists(colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## B

### `BAAI`

```
    print(f"Start generating colbert embedding with model: {model_args.colbert_model} ...")
    if model_args.colbert_model == "BAAI/bge-m3":
        ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `batch_size`

```
--max_passage_length 8192 \
--batch_size 1 \
--fp16 True \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `begin_pos`

```
python generate_colbert_embedding.py \
--begin_pos 0 \
--end_pos 200000 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `bge`

```
    print(f"Start generating colbert embedding with model: {model_args.colbert_model} ...")
    if model_args.colbert_model == "BAAI/bge-m3":
        ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `bool`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## C

### `check_languages`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `class`

```
from tqdm import tqdm
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbert`

```
"""
python generate_colbert_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbert_embeddings`

```

        colbert_embeddings = generate_multivec(model=model, corpus=corpus,
                                               max_passage_length=eval_arg...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbert_model`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbert_save_file`

```
            os.makedirs(embedding_save_dir)
        colbert_save_file = os.path.join(embedding_save_dir, f'colbert-{eval_args.begin_pos}-{eval_args.en...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbert_vecs`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `colbertv2`

```
        save_dir_name = "bge-m3"
    elif model_args.colbert_model == "colbertv2.0":
        save_dir_name = "colbertv2"
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `continue`

```
            print(f'Embedding of {lang} already exists. Skip...')
            continue

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `corpus`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## D

### `Dataset`

```

def generate_multivec(model, corpus: datasets.Dataset, max_passage_length: int, batch_size: int,
                      begin_pos: int, end_pos: int):
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `data`

```
import numpy as np
import datasets
from tqdm import tqdm
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `dataclass`

```
from tqdm import tqdm
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `dataclasses`

```
from tqdm import tqdm
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `datasets`

```
import numpy as np
import datasets
from tqdm import tqdm
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `def`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `default`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## E

### `Embedding`

```
        if os.path.exists(colbert_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
          ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `English`

```
        if languages != ["en"]:
            raise ValueError(f"Model {model_args.colbert_model} only supports English language.")
    model = get_colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `EvalArgs`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `elif`

```
        save_dir_name = "bge-m3"
    elif model_args.colbert_model == "colbertv2.0":
        save_dir_name = "colbertv2"
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `else`

```
        save_dir_name = "jina-colbert"
    else:
        raise ValueError(f"Model {model_args.colbert_model} is not supported.")
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `embedding`

```
"""
python generate_colbert_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `embedding_save_dir`

```
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `embeddings`

```

        colbert_embeddings = generate_multivec(model=model, corpus=corpus,
                                               max_passage_length=eval_arg...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `encode`

```
                      begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_len...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `end_pos`

```
--begin_pos 0 \
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `eval_args`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `exists`

```
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, save_dir_name, lang)
        if not os.path.exists(embedding_save_dir):
      ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## F

### `False`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `Finish`

```
    print("==================================================")
    print(f"Finish generating colbert embeddings with model: {model_args.colbert_model...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `field`

```
from tqdm import tqdm
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `following`

```
        raise ValueError(f"Model {model_args.colbert_model} is not supported.")
    print('Generate embedding of following languages: ', languages)
  ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `for`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `fp16`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `from`

```
import datasets
from tqdm import tqdm
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## G

### `Generate`

```
        raise ValueError(f"Model {model_args.colbert_model} is not supported.")
    print('Generate embedding of following languages: ', languages)
  ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `generate_colbert_embedding`

```
"""
python generate_colbert_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `generate_multivec`

```

def generate_multivec(model, corpus: datasets.Dataset, max_passage_length: int, batch_size: int,
                      begin_pos: int, end_pos: int):
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `generating`

```
    print("==================================================")
    print(f"Start generating colbert embedding with model: {model_args.colbert_model} ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `get_colbert_model`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## H

### `HfArgumentParser`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `help`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## I

### `import`

```
"""
import os
import struct
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `inference`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `int`

```

def generate_multivec(model, corpus: datasets.Dataset, max_passage_length: int, batch_size: int,
                      begin_pos: int, end_pos: int):
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## J

### `jina`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `join`

```
        print("**************************************************")
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, save_dir_n...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## L

### `lang`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `language`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `languages`

```
--end_pos 200000 \
--languages ar de en es fr hi it ja ko pt ru th zh \
--embedding_save_dir ./corpus-embedding \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `load_corpus`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## M

### `Model`

```
@dataclass
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `ModelArgs`

```
@dataclass
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `main`

```

def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `makedirs`

```
        if not os.path.exists(embedding_save_dir):
            os.makedirs(embedding_save_dir)
        colbert_save_file = os.path.join(embedding_save...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `max_length`

```
                      begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_len...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `max_passage_length`

```
--embedding_save_dir ./corpus-embedding \
--max_passage_length 8192 \
--batch_size 1 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `metadata`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `mldr_common_tools`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `model`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `model_args`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## N

### `name`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `not`

```
    else:
        raise ValueError(f"Model {model_args.colbert_model} is not supported.")
    print('Generate embedding of following languages: ', lan...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `numpy`

```
import struct
import numpy as np
import datasets
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## O

### `only`

```
        if languages != ["en"]:
            raise ValueError(f"Model {model_args.colbert_model} only supports English language.")
    model = get_colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `overwrite`

```
        colbert_save_file = os.path.join(embedding_save_dir, f'colbert-{eval_args.begin_pos}-{eval_args.end_pos}.data')
        if os.path.exists(colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## P

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
    model_args: ModelArgs
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `parser`

```
def main():
    parser = HfArgumentParser([ModelArgs, EvalArgs])
    model_args, eval_args = parser.parse_args_into_dataclasses()
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `path`

```
        print("**************************************************")
        embedding_save_dir = os.path.join(eval_args.embedding_save_dir, save_dir_n...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `print`

```
    model = get_colbert_model(model_args=model_args)
    print("==================================================")
    print(f"Start generating colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `python`

```
"""
python generate_colbert_embedding.py \
--begin_pos 0 \
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## R

### `raise`

```
        if languages != ["en"]:
            raise ValueError(f"Model {model_args.colbert_model} only supports English language.")
    model = get_colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `result_dict`

```
                      begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_len...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `return`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `return_colbert_vecs`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `return_dense`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `return_sparse`

```
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_length=max_passage_length,
                             ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## S

### `Skip`

```
        if os.path.exists(colbert_save_file) and not eval_args.overwrite:
            print(f'Embedding of {lang} already exists. Skip...')
          ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `Start`

```
    print("==================================================")
    print(f"Start generating colbert embedding with model: {model_args.colbert_model} ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `save_colbert_list`

```
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpus, get_colbert_model, save_colbert_list

```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `save_dir_name`

```
    if model_args.colbert_model == "BAAI/bge-m3":
        save_dir_name = "bge-m3"
    elif model_args.colbert_model == "colbertv2.0":
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `str`

```
import os
import struct
import numpy as np
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `struct`

```
import os
import struct
import numpy as np
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `supported`

```
    else:
        raise ValueError(f"Model {model_args.colbert_model} is not supported.")
    print('Generate embedding of following languages: ', lan...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `supports`

```
        if languages != ["en"]:
            raise ValueError(f"Model {model_args.colbert_model} only supports English language.")
    model = get_colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## T

### `The`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `True`

```
--batch_size 1 \
--fp16 True \
"""
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `text`

```
                      begin_pos: int, end_pos: int):
    result_dict = model.encode(corpus["text"][begin_pos: end_pos], batch_size=batch_size, max_len...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `the`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `tqdm`

```
import datasets
from tqdm import tqdm
from dataclasses import dataclass, field
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `transformers`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from mldr_common_tools import EvalArgs, check_languages, load_corpu...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## U

### `Use`

```
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = field(default=True...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)

### `use`

```
class ModelArgs:
    colbert_model: str = field(default="jina-colbert", metadata={'help': 'The name of the colbert model to use.'})
    fp16: bool = f...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## V

### `ValueError`

```
        if languages != ["en"]:
            raise ValueError(f"Model {model_args.colbert_model} only supports English language.")
    model = get_colb...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


## W

### `with`

```
    print("==================================================")
    print(f"Start generating colbert embedding with model: {model_args.colbert_model} ...
```

[↑ Back to docs](generate_colbert_embedding_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
