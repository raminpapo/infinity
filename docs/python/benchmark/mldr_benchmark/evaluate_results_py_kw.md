# Keywords Index: evaluate_results.py

**Source:** `python/benchmark/mldr_benchmark/evaluate_results.py`
**Total Keywords:** 108

---


## A

### `Avaliable`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `all_query_types`

```

all_query_types = ['bm25', 'dense', 'sparse']

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `args`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## B

### `bm25`

```

all_query_types = ['bm25', 'dense', 'sparse']

```

[↑ Back to docs](evaluate_results_py_docs.md)


## C

### `check_languages`

```
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `class`

```
from pprint import pprint
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `cmd`

```
def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `cmd_prefix`

```
def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `command`

```

        # print(f'Running command: {cmd}')
        shell = platform.system() == "Windows"
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `communicate`

```
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=shell)
        stdout, stderr = process.communicate()
  ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `continue`

```
            if not filename.startswith(f'{lang}_') or not filename.endswith('.txt'):
                continue
            query_result_path = os.path....
```

[↑ Back to docs](evaluate_results_py_docs.md)


## D

### `Dir`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `dataclass`

```
from pprint import pprint
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `dataclasses`

```
from pprint import pprint
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `decode`

```
        if stderr:
            print(stderr.decode("utf-8"))
        result_str = stdout.decode("utf-8")
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `def`

```
class EvalArgs:
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `default`

```
class EvalArgs:
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `dense`

```

all_query_types = ['bm25', 'dense', 'sparse']

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `download_evaluation_script`

```
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages
```

[↑ Back to docs](evaluate_results_py_docs.md)


## E

### `EvalArgs`

```
@dataclass
class EvalArgs:
    languages: str = field(default="en", metadata={
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `elif`

```
        return k, f'ndcg_cut.{k}'
    elif metric.lower() == 'recall':
        return k, f'recall.{k}'
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `else`

```
        return k, f'recall.{k}'
    else:
        raise ValueError(f"Unkown metric: {metric}")
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `endswith`

```
        for filename in os.listdir(query_result_dave_dir):
            if not filename.startswith(f'{lang}_') or not filename.endswith('.txt'):
      ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `eval_args`

```
    parser = HfArgumentParser([EvalArgs])
    eval_args = parser.parse_args_into_dataclasses()[0]
    eval_args: EvalArgs
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `evaluate`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `evaluating`

```
        print("*****************************")
        print(f"Start evaluating {lang} ...")
        qrels_path = os.path.join(eval_args.qrels_dir, f"...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `evaluation`

```
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `except`

```
            results[metric] = float(result_str.split(' ')[-1].split('\t')[-1])
        except:
            results[metric] = result_str
```

[↑ Back to docs](evaluate_results_py_docs.md)


## F

### `Finish`

```
    print("==================================================")
    print("Finish generating evaluation results.")

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `field`

```
from pprint import pprint
from dataclasses import dataclass, field
from transformers import HfArgumentParser
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `filename`

```
        qrels_path = os.path.join(eval_args.qrels_dir, f"qrels.mldr-v1.0-{lang}-test.tsv")
        for filename in os.listdir(query_result_dave_dir):
...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `float`

```
        try:
            results[metric] = float(result_str.split(' ')[-1].split('\t')[-1])
        except:
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `for`

```
import os
import platform
import subprocess
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `from`

```
import subprocess
from pprint import pprint
from dataclasses import dataclass, field
```

[↑ Back to docs](evaluate_results_py_docs.md)


## G

### `generating`

```
    print("==================================================")
    print("Finish generating evaluation results.")

```

[↑ Back to docs](evaluate_results_py_docs.md)


## H

### `HfArgumentParser`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `help`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## I

### `import`

```
import os
import platform
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `isfile`

```
            query_result_path = os.path.join(query_result_dave_dir, filename)
            if not os.path.isfile(query_result_path):
                co...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `isinstance`

```
    languages = check_languages(eval_args.languages)
    metrics = eval_args.metrics if isinstance(eval_args.metrics, list) else [eval_args.metrics]
 ...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## J

### `jar`

```
def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `java`

```
def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `join`

```
        print(f"Start evaluating {lang} ...")
        qrels_path = os.path.join(eval_args.qrels_dir, f"qrels.mldr-v1.0-{lang}-test.tsv")
        for f...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## L

### `Languages`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `lang`

```
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `languages`

```
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `list`

```

def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `listdir`

```
        qrels_path = os.path.join(eval_args.qrels_dir, f"qrels.mldr-v1.0-{lang}-test.tsv")
        for filename in os.listdir(query_result_dave_dir):
...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `lower`

```
    metric, k = metric.split('@')
    if metric.lower() == 'ndcg':
        return k, f'ndcg_cut.{k}'
```

[↑ Back to docs](evaluate_results_py_docs.md)


## M

### `Metrics`

```
    metrics: str = field(default="ndcg@10",
                         metadata={'help': 'Metrics to evaluate. Avaliable metrics: ndcg@k, recall@k', "na...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `main`

```

def main():
    parser = HfArgumentParser([EvalArgs])
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `map_metric`

```

def map_metric(metric: str):
    metric, k = metric.split('@')
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `mapped_metric`

```
    for metric in metrics:
        k, mapped_metric = map_metric(metric)
        args = ['-c', '-M', str(k), '-m', mapped_metric, qrels_path, query_re...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `metadata`

```
class EvalArgs:
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `metric`

```
    qrels_dir: str = field(default='./qrels', metadata={'help': 'Dir to qrels.'})
    metrics: str = field(default="ndcg@10",
                        ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `metrics`

```
    qrels_dir: str = field(default='./qrels', metadata={'help': 'Dir to qrels.'})
    metrics: str = field(default="ndcg@10",
                        ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `mldr`

```
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `mldr_common_tools`

```
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages

```

[↑ Back to docs](evaluate_results_py_docs.md)


## N

### `nargs`

```
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th z...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `ndcg`

```
    qrels_dir: str = field(default='./qrels', metadata={'help': 'Dir to qrels.'})
    metrics: str = field(default="ndcg@10",
                        ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `ndcg_cut`

```
    if metric.lower() == 'ndcg':
        return k, f'ndcg_cut.{k}'
    elif metric.lower() == 'recall':
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `not`

```
        for filename in os.listdir(query_result_dave_dir):
            if not filename.startswith(f'{lang}_') or not filename.endswith('.txt'):
      ...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## P

### `PIPE`

```
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=shell)
  ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `Popen`

```
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=shell)
  ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `parse_args_into_dataclasses`

```
    parser = HfArgumentParser([EvalArgs])
    eval_args = parser.parse_args_into_dataclasses()[0]
    eval_args: EvalArgs
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `parser`

```
def main():
    parser = HfArgumentParser([EvalArgs])
    eval_args = parser.parse_args_into_dataclasses()[0]
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `path`

```

def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `platform`

```
import os
import platform
import subprocess
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `pprint`

```
import subprocess
from pprint import pprint
from dataclasses import dataclass, field
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `print`

```
import subprocess
from pprint import pprint
from dataclasses import dataclass, field
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `process`

```
import platform
import subprocess
from pprint import pprint
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `pyserini`

```
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages
```

[↑ Back to docs](evaluate_results_py_docs.md)


## Q

### `qrels`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    qrels_dir: str = field(default='...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `qrels_dir`

```
    query_result_dave_dir: str = field(default='./query-results', metadata={'help': 'Dir to save query result.'})
    qrels_dir: str = field(default='...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `qrels_path`

```

def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `query`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `query_result_dave_dir`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `query_result_path`

```

def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]
```

[↑ Back to docs](evaluate_results_py_docs.md)


## R

### `Running`

```

        # print(f'Running command: {cmd}')
        shell = platform.system() == "Windows"
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `raise`

```
    else:
        raise ValueError(f"Unkown metric: {metric}")

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `recall`

```
    metrics: str = field(default="ndcg@10",
                         metadata={'help': 'Metrics to evaluate. Avaliable metrics: ndcg@k, recall@k', "na...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `result`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `result_str`

```
            print(stderr.decode("utf-8"))
        result_str = stdout.decode("utf-8")
        try:
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `results`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `return`

```
    if metric.lower() == 'ndcg':
        return k, f'ndcg_cut.{k}'
    elif metric.lower() == 'recall':
```

[↑ Back to docs](evaluate_results_py_docs.md)


## S

### `Start`

```
        print("*****************************")
        print(f"Start evaluating {lang} ...")
        qrels_path = os.path.join(eval_args.qrels_dir, f"...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `save`

```
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ja ko pt ru th zh', "nargs": "+"})
    query_result_dave_dir: str = ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `script_path`

```

def evaluate(script_path, qrels_path, query_result_path, metrics: list):
    cmd_prefix = ['java', '-jar', script_path]
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `shell`

```
        # print(f'Running command: {cmd}')
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PI...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `sparse`

```

all_query_types = ['bm25', 'dense', 'sparse']

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `split`

```
def map_metric(metric: str):
    metric, k = metric.split('@')
    if metric.lower() == 'ndcg':
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `startswith`

```
        for filename in os.listdir(query_result_dave_dir):
            if not filename.startswith(f'{lang}_') or not filename.endswith('.txt'):
      ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `stderr`

```
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=shell)
  ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `stdout`

```
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=shell)
  ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `str`

```
class EvalArgs:
    languages: str = field(default="en", metadata={
        'help': 'Languages to evaluate. Avaliable languages: ar de en es fr hi it ...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `subprocess`

```
import platform
import subprocess
from pprint import pprint
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `system`

```
        # print(f'Running command: {cmd}')
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PI...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## T

### `test`

```
        print(f"Start evaluating {lang} ...")
        qrels_path = os.path.join(eval_args.qrels_dir, f"qrels.mldr-v1.0-{lang}-test.tsv")
        for f...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `transformers`

```
from dataclasses import dataclass, field
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `trec_eval`

```
    metrics = eval_args.metrics if isinstance(eval_args.metrics, list) else [eval_args.metrics]
    script_path = download_evaluation_script('trec_eva...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `try`

```
        result_str = stdout.decode("utf-8")
        try:
            results[metric] = float(result_str.split(' ')[-1].split('\t')[-1])
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `tsv`

```
        print(f"Start evaluating {lang} ...")
        qrels_path = os.path.join(eval_args.qrels_dir, f"qrels.mldr-v1.0-{lang}-test.tsv")
        for f...
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `txt`

```
        for filename in os.listdir(query_result_dave_dir):
            if not filename.startswith(f'{lang}_') or not filename.endswith('.txt'):
      ...
```

[↑ Back to docs](evaluate_results_py_docs.md)


## U

### `Unkown`

```
    else:
        raise ValueError(f"Unkown metric: {metric}")

```

[↑ Back to docs](evaluate_results_py_docs.md)

### `utf`

```
        if stderr:
            print(stderr.decode("utf-8"))
        result_str = stdout.decode("utf-8")
```

[↑ Back to docs](evaluate_results_py_docs.md)

### `util`

```
from transformers import HfArgumentParser
from pyserini.util import download_evaluation_script
from mldr_common_tools import check_languages
```

[↑ Back to docs](evaluate_results_py_docs.md)


## V

### `ValueError`

```
    else:
        raise ValueError(f"Unkown metric: {metric}")

```

[↑ Back to docs](evaluate_results_py_docs.md)


## W

### `Windows`

```
        # print(f'Running command: {cmd}')
        shell = platform.system() == "Windows"
        process = subprocess.Popen(cmd, stdout=subprocess.PI...
```

[↑ Back to docs](evaluate_results_py_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
